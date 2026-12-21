# The Design of UAG, a Provider-Neutral Agent Runtime
## Integrating Memory, the Execution Loop, Sub-Agents, and A2A

**Author:** H. Ukawa, NTT DATA SBC Corporation
**Status:** Draft, 2026-12-19 (revised 2026-12-21). Japanese version: `PAPER.ja.md`

> This paper describes the design of UAG (Universal AI Gateway), an open-source agent runtime (repository `awaku7/agentcli`, PyPI package `uag`). The description is based on the design documents and code on the `main` branch as of 2026-12-21 (UAG 0.8.31). UAG contains both implemented mechanisms and mechanisms still at the design stage; this paper distinguishes the two throughout, and §8.3 and Table 2 summarize the distinction.

---

## Abstract

Agent runtimes built on large language models (LLMs) are usually constructed tightly coupled to a single model provider's SDK. As a result, replacing a model entails rewriting the execution loop and the tool layer, and the handling of memory and authority varies from provider to provider. This paper describes the design of UAG, an agent runtime that places provider neutrality at its center. UAG is characterized by four points: (1) it separates the LLM, tools, sessions, and tasks into distinct state machines, localizing provider differences outside the execution loop; (2) it avoids context collapse over long tasks through three layers of memory — short-term context, session, and long-term memory — together with compaction that is not deletion (structured compaction and provider-side compaction); (3) it classifies tools by side effect and controls execution under an authority model in which unknown capabilities fail closed; and (4) it treats sub-agents and DAG-based parallel execution, and inter-agent delegation via the A2A protocol, under a single task model. In addition, knowledge of per-model capabilities (tool search, server-side compaction, prompt caching, and so on) is not hand-written into the runtime's code but is externalized into a catalog, llmcapa, where an unrecorded capability is treated as "unknown" rather than "unsupported" and is decided on the safe side. In addition, internationalization is not limited to localizing display text: the entire dialogue with the LLM, including the system prompt and tool descriptions, is conducted in the user's language of use, so that the strengths of models specialized for individual languages can be used without machine translation in between. Device protocols, deployment and startup forms including headless servers and an embedded form, and support for small local models (SLMs) also make UAG usable as the execution layer for physical AI running next to real equipment. This paper is a design description of a single system; quantitative evaluation is positioned as future work.

**Keywords**: agent runtime, provider neutrality, internationalization, physical AI, long-term memory, context compaction, multi-agent systems, A2A

---

## 1. Introduction

Implementing an LLM agent is, on the surface, "a loop that calls a model, executes tools, and returns the results." In practice, many problems gather around this simple loop.

- **Provider differences.** API formats (Chat Completions / Responses / Messages, among others), the representation of tool calls, reasoning parameters, and the mechanisms of caching and compaction differ by provider — and, within a single provider, by model and by surface.
- **Finite context.** As work lengthens, conversation history and tool results exceed the context window. Naive truncation loses exactly the information that continuation needs: goals and decisions.
- **Tool safety.** Tools with side effects, such as writing files or sending data externally, cannot be executed in parallel, or without confirmation, in the same way as read-only tools.
- **Trustworthy memory.** Which facts should persist across sessions, and how should they be retrieved? The cleverer the retention mechanism becomes, the less the user can predict what will remain and what will disappear.
- **Inter-agent delegation.** When work does not complete within a single agent, tasks must be delegated to other machines or other agents, their state tracked, and cancellation must be possible.

Provider vendors offer agent SDKs for their own models. These suffice when a single provider is the whole story, but when several models — including local models — are to be used interchangeably, an execution environment bound to one provider is itself a constraint.

UAG is a runtime that takes this position. UAG is not a model provider but an agent execution layer: it connects the model the user chooses to real tools — files, code, browsers, MCP, skills, IoT — under local execution and human confirmation. The contributions of this paper are as follows.

1. A design that separates provider differences into three places: the execution loop, the capability catalog, and provider projection (§2, §4, §5.5).
2. A memory design — retention, retrieval, and compaction — deliberately simplified in favor of predictability, together with a record of the reasoning behind that simplification (§5).
3. A task model that runs through sub-agents and A2A alike, based on tool side-effect classification and rules for the inheritance of authority (§6, §7).

## 2. Design philosophy

UAG's design decisions reduce to the following principles.

### 2.1 Provider neutrality and the localization of differences

Internal representations are independent of any specific provider's API format. The internal representation of context compaction, for example, does not depend on the formats of OpenAI, Anthropic, or Gemini; conversion to each API format happens at the final stage, as a projection. Provider-specific processing is placed under dedicated execution modules, and the goal is a structure in which the execution loop itself never calls a provider SDK directly (§4.1).

### 2.2 Local-first, and the user's control

Execution happens in the user's environment. Credentials are kept in an encrypted store, and external sends and destructive operations pass through a confirmation callback. UAG does not equate "runs locally" with "nothing leaves the machine." Model calls and connected-service calls do go outside, depending on configuration, and this premise is not hidden from the user.

### 2.3 The unknown fails closed

When a provider capability is unknown, it must not be treated as supported. Unknown tools are handled conservatively: serial execution, oriented toward confirmation. A catalog item that has not been obtained is not "unsupported" but "unknown," and must not be treated as supported in any safety-relevant decision. This principle recurs in tool classification (§4.2), the capability catalog (§5.5), and the ownership boundary of memory (§5.3).

### 2.4 Do not reimplement what exists; separate the state machines

The purpose of the runtime design is not to add new features but to integrate the existing Memory, Skill, MCP, Session, Timer, and A2A facilities into a task-unit execution model. In doing so, the LLM, tools, sessions, and tasks are treated as separate state machines with explicit boundaries. A dispersion of state responsibilities cannot be avoided entirely; the convention is therefore to relate each piece of state by task ID.

### 2.5 Display and the dialogue with the LLM, both in the user's language

The point of UAG's internationalization (i18n) is that the user's language of use carries not only the display but the entire dialogue with the LLM. The locale is resolved at each entry point (CLI, Web, GUI, A2A) and propagated through the execution context (context variables and thread-local state), reaching sub-agents and asynchronous processing.

The locale determines more than the text shown to the user. The sentences that compose the system prompt, and the tool descriptions and search keywords presented to the LLM, are also selected in the user's language. The dialogue therefore proceeds in one language from end to end: the language the user writes in, the language of the instructions the model receives, and the language of its replies all agree. UAG's i18n is characterized by treating the language of the dialogue itself, and not only the localization of the display, as an object of design.

This design pays off when using LLMs specialized for individual languages. A model specialized for a particular language performs as intended only when it receives its instructions and tool descriptions in that language. By keeping the entire dialogue in that language, without machine translation in between, the strengths of a specialized model can be used as they are.

Some things, by contrast, must not vary with language. Identifiers — tool names, event codes, API status values, and field names — are kept as machine-readable stable values, independent of language, and are not translated. This separation makes automation and auditing possible on the same identifiers no matter which language is in use. The display-text catalog covers 38 locales.

For cases where a model works better in another language, a separate auxiliary feature bridges the dialogue by machine translation (TO_LLM / FROM_LLM). It is not part of i18n proper and is described separately, in Section 4.5.

### 2.6 Predictability takes precedence over cleverness

In the design of long-term memory retention, a three-tier scheme modeled on human memory — short-term, provisional, consolidated — was initially considered. But the more the chain of judgments grows (what to pick up, how to scope it, whether it was used, expiry and promotion), the less the user can predict what will remain and what will disappear. Memory that cannot be predicted cannot be trusted. The final design cut the chain of judgments down to three points only: pick up at boundaries, do not filter by scope, and show what was saved (§5.2). This is a criterion that runs through UAG as a whole: predictable behavior is preferred to clever layers.

## 3. System overview

Table 1 lists UAG's components and their relations. There are four entry points — CLI, Web, GUI, and the A2A server — all connecting to the same runtime. Sessions, tasks, and long-term memory have separate stores; even when they share one SQLite file, their tables and APIs keep separate responsibilities.

**Table 1: Main components**

| Component | Role |
|---|---|
| Entry points (CLI / Web / GUI / A2A) | Locale resolution, authentication, starting execution |
| Execution loop | Per-round context planning, provider projection, stream normalization |
| Tool layer | Discovery, authority decisions, confirmation, execution, classification/storage/projection of results |
| Session Store | Conversation, tool calls, tool results, artifact references, summaries (SQLite) |
| Task machinery | Execution state, checkpoints, retries, parent–child relations |
| Memory Store | Knowledge reused across sessions (SQLite) |
| llmcapa | Capability catalog per model × surface (external package) |
| A2A / AG-UI | Inter-agent task delegation, and integration via a typed event stream |

## 4. The execution loop

### 4.1 Rounds and tasks

Generation in UAG proceeds in units of a "round." A round is processed as: context plan → provider projection → serialized request → normalized stream events → round result. Provider-specific processing sits under a registry, and the goal is that the round's entry point be provider-independent.

Above the rounds sits a layer of "tasks." A task holds a goal, a status, the current step, the next action, the provider and model in use, an authority level, a reference to a checkpoint, and retry state. Interruption and resumption of long tasks, and the persistence of tool results and artifacts, are handled at this layer.

At present, the new round contract and the compatibility path (the traditional main loop) coexist, and migration is proceeding in stages. This dual structure is recorded as an issue in the runtime design document itself (§8.2).

### 4.2 The tool execution pipeline

Tool execution separates discovery from execution and enforces the following order:

```text
discover → authorize → confirm → execute → classify → persist → project
```

Tools are classified by side effect (`READ_ONLY`, `IDEMPOTENT_WRITE`, `EXTERNAL_SEND`, `DESTRUCTIVE`). Only read-only tools may be executed in parallel by default, and external sends and destructive operations require confirmation. A tool's origin (built-in, MCP, skill, A2A, provider-native) does not imply authority. The important point is that origin and authority are separated: an MCP tool is not automatically permitted, and a built-in tool is not automatically safe. Unknown tools are treated conservatively, toward serial execution and confirmation.

Authority has levels, `NONE < READ_ONLY < PROPOSE_ONLY < WRITE < ADMIN`; `PROPOSE_ONLY` may produce a proposed change but does not execute it. Authority decisions are recorded in the session and the audit log.

### 4.3 Interruption, resumption, and recovery

Interruption by the user, tool loop guards, and provider errors are handled in the round's state machine. On resumption, a provider-side continuation ID (such as the Responses API's `previous_response_id`) must not be confused with a task checkpoint. The former is used only to continue an unfinished tool call, and it is discarded when any of the following occurs: user interruption, loop-guard activation, provider error, provider or model switch, missing tool output, a mismatch in context projection, or migration of the task to another worker. After a process restart, recovery takes the saved checkpoints and sessions as authoritative.

### 4.4 A dynamic tool surface

Not every tool definition needs to be sent on every turn. UAG provides search over a tool catalog and on-demand loading that enables only the tools a task needs, reducing the amount of context that tool definitions occupy. On providers that support it, server-side tool search (native Tool Search) can also be used. Which model supports which method is decided by the capability catalog (§5.5).

### 4.5 Translating the dialogue with the LLM (TO_LLM / FROM_LLM)

Machine translation of the dialogue is an auxiliary feature, separate from i18n proper as described in Section 2.5. It is implemented as an optional layer and is disabled by default. When enabled, it behaves as follows.

The scope of translation is limited. TO_LLM translates the text of the system, user, and assistant messages sent to the model in each round; tool-call results and structured blocks are not included. This transform is provider-neutral and sits before the projection into each provider's message format. Critically, translation is applied only to the copy sent in that call; the stored conversation history is never rewritten. Because the history remains in the user's language, the original text is preserved for auditing and reproduction, and changing the model or the translation settings mid-way does not alter the meaning of the history. The cost is that past utterances are translated again on every round.

FROM_LLM works in the opposite direction, translating the model's final output into the user's language per round. It does not translate streaming fragments; while translation is enabled, streaming display is disabled, avoiding inconsistency between partial output and the translated result.

Translation is performed by a provider and model chosen independently of the dialogue itself. The target language is configured per direction (TO_LLM: the model's language; FROM_LLM: the user's language), and the work may be delegated to a small, dedicated model. Because translation is a peripheral function that can lose meaning, it must never stop the main path: on failure, the original text is returned unchanged and only a diagnostic is recorded. Internal prompts for judgment, written in English, are excluded from translation.

### 4.6 Support for physical AI

UAG's tools reach into the physical world. It carries tools for device protocols — BACnet, Modbus, OPC UA, MQTT, ECHONET Lite, and Matter — whose counterpart is not a software API but actual equipment. Acting on real equipment differs from acting on software, both in the cost of failure and in response times, so device-facing tools are handled with the following care.

- Writes to devices are excluded from parallel execution and pass through confirmation under the authority model (§4.2). Discovery and reading are separate tools from writing, and are bounded by short timeouts and result limits, so that slow or low-powered equipment is not loaded continuously.
- Write tools are not placed on the default tool surface; they are loaded on demand when needed (§4.4), so that the means to move real equipment is not within reach at all times during ordinary dialogue.

Deployment at the site is also considered. Entry points include not only the interactive CLI but also headless server forms (A2A and Web), so a runtime can be stationed on a small computer next to the equipment. There is also an embedded form, in which UAG runs inside a host application without interactive commands. Runs started by the A2A server use this form as well, and operations that presuppose interaction, such as loading tools, are left to the host. To keep startup light, tools are loaded lazily, and heavy provider SDKs are not loaded until needed. State is kept in a single-file database, so no large infrastructure has to be brought to the site.

On the model side, UAG assumes the use of small local models (SLMs). For models with a small context, the tool surface is narrowed by search and on-demand loading (§4.4), and history is kept within bounds by compaction (§5.4). Because the capability catalog holds each model's abilities, including context length, the runtime can adjust its behavior to the model's size. For small models specialized for individual languages, the internationalization that keeps the dialogue in the user's language (§2.5) applies as it is. Replacing the model with a larger one leaves the same care in place.

## 5. Memory and context

### 5.1 Three layers of memory

UAG's memory has three layers.

- **Short-term**: the current LLM context itself.
- **Session**: work history, decisions, failures, and artifacts. These are stored structurally in the Session Store, and credentials and tokens are redacted before persistence.
- **Long-term**: user settings, project knowledge, and facts to be reused. These are stored in the Memory Store and used across sessions.

The dividing line is "a rule, or a fact." How the agent should behave (constraints and preferences) is a profile, in effect on every turn; what the agent knows (facts and cautions) is long-term memory, of which only the relevant items are selected and presented.

### 5.2 Retaining long-term memory: pick up at boundaries

Long-term memory is lost when retention depends on the agent's in-the-moment judgment to call a save tool. The consolidation process that compensates for this was given additional trigger points, at meaningful boundaries:

- The natural completion of a run (a turn stopped by the user, and a turn that ended in error, do not count as boundaries).
- A new utterance after a gap (by default 10 minutes) — a resumption after idleness.
- Session end and compaction time, as before.

In addition, the gate for starting consolidation was lowered from "at least two user utterances" to one. A single utterance can state a fact worth keeping; whether it is worth keeping is judged on the extraction side. As for scope, retention does not sort records by working directory: the working directory is attached merely as a mark. Narrowing is the job of the reading side, which ranks records carrying the current mark first but still includes the others — scope is a ranking, not a boundary. Records belonging to a different owner are still never presented. Finally, whichever path saved a record, its content is shown to the user in one line. If saving is visible, the user can notice and correct a mistaken memory.

### 5.3 Retrieval and projection

Retrieval of long-term memory is, by default, deterministic and tokenizer-free. Normalized exact and phrase matches rank highest; where reliable word boundaries exist, word-level matches follow; for scripts in which spaces are not sufficient boundaries (Japanese, Chinese, Thai, and others), a character n-gram fallback is used. Relevant memory and profile guidance are projected into the provider-facing context for one turn only, and are not added to the persisted conversation history. The conceptual order of projection is: base policy → user guidance → authorized memory evidence → working context → the current request.

In the authenticated Web form, the owner of memory is the principal resolved by the server; the browser and model payloads are not allowed to choose the owner. In addition to personal memory, there are read-only grants to specific users and room-scoped memory, so that the identity boundary and the authority boundary are handled separately. This multi-user memory is also accessible through the A2A / AG-UI surface. The owner there is not freely claimable per connection: it is limited to a principal fixed in the server's configuration, and when that is unset, the surface itself is not registered. Agent runs also execute as that principal and read that person's shelves.

### 5.4 Context compaction

Keeping context within its bounds is a combination of several layers.

1. **Tool results become artifacts.** A large text result is not placed in full into the context; it is stored as an artifact, and only a reference with a ranged preview is passed to the model. Needed parts can be re-fetched by range.
2. **Binary separation.** Binaries such as images and audio are not placed into the text context; they are replaced by a short marker. The same removal happens at persistence time, so reloading does not re-inflate the context.
3. **History summarization.** When the message count or the estimated token count reaches a limit, older history is summarized and folded forward. When summarization is unavailable, a deterministic fallback keeps the leading system message and the most recent messages. In neither case is a tool-call boundary broken.
4. **Structured compaction.** Summaries are held not as free text but as structured records (CompactionRecord). The design principles are: (a) compaction is not deletion — the original history, tool results, and artifacts remain on the persistent side; (b) information only an LLM can know (goals, decisions, constraints, next steps) is separated from information the runtime can aggregate deterministically (files read and written, artifact references, execution metadata), and the latter is never left for the LLM to guess; (c) the internal representation is provider-neutral, with projection at the end; and (d) if compaction fails, the original history takes precedence.
5. **Provider-side compaction.** On providers that support it, server-side compaction is used. There are two forms: a threshold form that engages automatically at a threshold, and an on-demand form that is invoked explicitly. The OpenAI / Azure Responses routes use the threshold form; Claude and Grok (xAI) use the on-demand form. The on-demand form engages on a resumption after idleness when the history is large, and thereafter the compaction result is sent in place of the history. If the history no longer matches, if the model is changed, or if the provider rejects the result, the compaction result is discarded and the full history is sent. Which models are eligible is decided by the capability catalog, llmcapa (for Claude, a model-name rule is used only for models the catalog does not know).

These layers are not implemented as a single unified context manager. What a unified layer still lacks (importance-based eviction, deterministic semantic summarization, and others) remains on the design roadmap, and is treated in this paper as a limitation (§8.3).

### 5.5 The llmcapa capability catalog: externalizing capability knowledge

If capabilities that vary by model × surface are hand-written into the runtime's code, the code ages with every model generation. UAG separates this knowledge into an external catalog, llmcapa. For each model record, llmcapa holds — per surface — tool search, server-side compaction (whether supported, and in which form), granularity of reasoning, context length, and more. Values are to be derived from the vendors' official documentation; no hand-written fixed tables are kept. An item with no record is "unknown," and is used, per the principle of §2.3, on the safe side.

The effect of this separation is that adding a capability becomes a catalog update rather than a runtime change. For example, once a server-side compaction item was added to llmcapa, UAG could replace its hand-written model checks with catalog lookups and extend eligibility from Claude to xAI and others. Conversely, for a capability for which the catalog has no item at all, the runtime absorbs the gap with a fallback that learns from rejections at run time. Per-surface prompt caching and TTL for Bedrock was initially in this state and was absorbed by that provisional layer; records have since been added to the catalog (llmcapa 0.6.23 and later), and the Converse route now follows the catalog records. The provisional layer remains as a safeguard for models without records.

## 6. Sub-agents and parallel execution

### 6.1 Local parallel execution

UAG can run independent agent tasks concurrently and return results keyed by stable names. Duplicate names are rejected, and the handling of failure — stop immediately, or collect exceptions as results — can be chosen. Procedures with dependencies between tool steps can be executed as a DAG: nodes whose dependencies are complete run concurrently and receive the results of their predecessors. Cycles, duplicate IDs, and missing dependencies are detected and stopped before execution begins.

The scope of parallelization is limited by the authority model. DAG parallelization is limited to processing that is read-only, or that can explicitly be judged safe.

### 6.2 Inheritance of authority

A sub-agent is treated as a child task of a parent task. Each child has a task ID, a parent task ID, an authority level, a work scope (workspace / artifacts), a cancellation mechanism, a reference to its result, and a checkpoint. The basic rule is that a child's authority never exceeds its parent's. This prevents authority from widening along a chain of delegation.

There is also a form in which sub-agent definitions (role, system prompt, available tools) are supplied at the start of a run; in AG-UI-based execution, sub-agents defined by the application side are raised by the main agent as a tool, and this is implemented.

### 6.3 A minimal primitive for distributed coordination

Between runtimes sharing a filesystem, a small single-leader lease (LeaderLease) is used. Only the owner may renew or release it, and an expired lease may be taken over. The design document itself states plainly that this is an intentionally conservative primitive and not a replacement for a full consensus system such as etcd or ZooKeeper. UAG's coordination follows a policy of placing the smallest necessary parts, honestly labeled.

### 6.4 Discovery and coordination among runtimes on one machine

For cases where several UAG processes (CLI, GUI, Web, A2A) run at once under the same user on the same machine, UAG provides discovery and messaging through a shared database. Each runtime registers its own endpoint at startup and keeps writing its liveness, so that other runtimes can find it as a UAG currently running. The scope is limited to the same machine and the same user, and the database itself lives in a location private to that user.

Two kinds of messages are exchanged: status queries and work requests. A query is answered automatically with the status the runtime publishes — an explicitly set purpose, or, failing that, an automatic status such as "waiting for input" or the name of the tool currently running. A request is actually executed, as the input of the receiving runtime's next turn. Text arriving from another runtime is, however, never treated as a plain instruction: it is fenced and passed as untrusted external data. It does not interrupt a running turn; it queues behind it. A request that cannot be delivered falls back to the automatic status answer, so that it does not silently disappear.

Participation is on by default; a runtime that does not want to take part opts out. Web endpoints are bound to the authenticated principal and room, and the connection is revalidated immediately before delivery (fail closed). A2A does not participate by default; even when enabled, it is limited to retrieving status replies, and requests are left in the inbox rather than swallowed.

## 7. A2A: inter-agent delegation

### 7.1 The task model and state transitions

A2A (Agent2Agent) is a protocol for delegating tasks between agents. UAG's A2A tasks have atomic state transitions, taking only the paths `IN_PROGRESS → SUCCEEDED | FAILED`, or `IN_PROGRESS → CANCEL_REQUESTED → CANCELLED`. Internal state — runtime handles, cancellation events, locale — is not exposed in API task records.

A remote agent is handled under the same task model as a local sub-agent. Submission, waiting by polling, subscription via SSE, listing, cancellation, and checkpoint get/save are provided, and retries use bounded backoff. Remote execution remains subject to the other side's authentication, tool policy, enterprise policy, cancellation, and task-store rules.

### 7.2 Discovery and authentication

Delegation presupposes discovery of, and authentication to, the other party. The other party is identified by its agent card (`/.well-known/agent-card.json`), and access control is borne by the A2A Bearer token. On a local network, there is an extension for discovery via SSDP (UPnP): a server advertises itself, and the discovering side fetches the agent card, confirms that the server is a UAG A2A server, and only then registers it. Tokens never travel on the discovery path. The checkpoint get/save endpoints are likewise authenticated, and their payloads and error codes are machine-readable stable values.

### 7.3 AG-UI and the SDK

Where A2A bears "discovery, authentication, and task submission," AG-UI bears the role of delivering the course of execution as a stream of typed events. UAG's SDK is centered on this event stream, and handles — through run-start inputs and events — per-run model selection, prompt appendices, maximum turns, usage reporting, structured output, the human-in-the-loop round trip, and the execution of tools defined on the application side. Human confirmation is expressed as a round trip: a question event is emitted, and the answer is received in a separate request. Permission modes (normal / plan) can also be switched per run. This division of roles between A2A and AG-UI allows delegation compatibility and execution observability to be designed separately. The surface has since widened beyond starting and observing runs — settings, tool enablement, logs, memories (personal, project, and room), profiles, and image-generation progress notifications — bringing what the SDK can handle in line with what the Web UI can handle.

## 8. Discussion

### 8.1 Position relative to related systems

- **Provider vendors' agent SDKs** integrate deeply with their own models, but the execution environment is bound to that provider. UAG takes the opposite trade: replaceability of models is the execution layer's responsibility, and it chooses breadth over depth.
- **MCP (Model Context Protocol)** is a standard for connecting tools; it is a component of UAG, not a competitor. UAG connects tools as an MCP client, and at the same time places MCP-originated tools under the same authority model, under the rule that origin does not imply authority.
- **A2A** is an inter-agent standard. UAG is an implementation of it, and, by handling local sub-agents and remote agents under one task model, unifies the inside and the outside of the standard.
- **The separation of the capability catalog** is an answer to a problem specific to agent runtimes: the aging of model knowledge. As long as capabilities are embedded in code, every model update is a code change. Cataloging turns the update into a problem of data derivation and verification.

### 8.2 Trade-offs

Provider neutrality is not free. Unification always carries the risk of drifting toward a lowest common denominator, and advanced provider-specific features (per-surface cache rules, native tool search, and the like) must be absorbed continuously by the fineness of the projection layer and the catalog. Migration under compatibility constraints also produced a dual structure — the traditional main loop alongside the new round contract. This coexistence is recognized as an issue in the design documents, and the policy is to converge in stages, with boundary tests placed at each stage so that nothing is broken on the way.

### 8.3 Limitations and future work

This description has the following limitations.

**Table 2: Implementation status of the items described (as of 2026-12-21)**

| Item | Status |
|---|---|
| Tool side-effect classification and confirmation; limits on parallel execution | Implemented |
| Session / long-term memory storage, deterministic retrieval, projection | Implemented |
| The three fixes to memory retention (boundaries, scope, visibility) | Implemented (2026-12-16) |
| Structured compaction record format and principles | Implemented. A unified context manager is unfinished |
| Server-side compaction (Claude / Grok on-demand; OpenAI / Azure threshold) | Implemented. Eligibility decided by llmcapa lookup |
| Cataloging per-surface prompt cache / TTL for Bedrock, and UAG-side consumption | Implemented (llmcapa 0.6.23 and later) |
| Sub-agent parallel execution, DAG | Implemented (in-memory). Integration with persistent tasks is in migration |
| A2A task delegation, checkpoints, SSDP discovery | Implemented |
| Discovery and messaging among runtimes on one machine (status queries and requests) | Implemented |
| Support for physical AI (device protocols, deployment and startup including an embedded form, SLM support) | Implemented |
| AG-UI run inputs and the SDK | Implemented |
| Full migration to persistent tasks under a Task Supervisor | In design / staged migration |

Quantitative evaluation is outside the scope of this paper. An evaluation mechanism for memory retrieval (regression checks on hit rates) exists in the repository, but an evaluation comparing the whole agent's success rates and costs against other systems is future work. This paper is also written from a position close to the system's designer, and is not accompanied by third-party reproduction.

## 9. Conclusion

UAG's design starts from the premise that models are replaceable, and, as a consequence, separates the execution loop, capability knowledge, and authority into independent layers. For memory, a judgment in favor of predictability over cleverness runs throughout. The same stance appears in internationalization: not only the display but the language of the dialogue itself is kept in the user's language, so that models specialized for individual languages can be used as they are, without machine translation. Care in acting on real equipment, and deployment forms including an embedded form, also make UAG usable as physical AI running next to real machines. Sub-agents and A2A are the inside and the outside of a single task model, and their common foundation is that authority does not widen along a chain of delegation. These decisions are hard to see under a single-provider premise; they are the kind that take effect the longer agents are run across multiple models and multiple machines.

## References

1. UAG (agentcli) repository. https://github.com/awaku7/agentcli — `docs/ARCHITECTURE.md` (architecture and operational invariants); `docs/AGENT_RUNTIME_DESIGN.md` (agent runtime design).
2. Ibid. `docs/MEMORY.ja.md` (Memory and Profile); `docs/UAG_MEMORY_SAVING_DESIGN.md` (design memo on making long-term memory saving reliable; implemented 2026-12-16).
3. Ibid. `docs/CONTEXT_COMPRESSION.ja.md` (context compression and bounded model context); `docs/UAG_STRUCTURED_COMPACTION_DESIGN.md` (structured compaction / checkpoint / handoff design).
4. Ibid. `docs/MULTI_AGENT_RUNTIME.md`; `docs/DAG_SCHEDULER.md`; `docs/DISTRIBUTED_COORDINATION.md`.
5. Ibid. `docs/A2A_UPNP_DISCOVERY_GUIDE.md`; `docs/A2A_UPNP_DISCOVERY_EXTENSION.ja.md` (SSDP discovery extension for A2A).
6. llmcapa repository. https://github.com/awaku7/llmcapa — a capability catalog per model × surface.
7. UAG SDK repository (private). A developer SDK centered on the AG-UI event stream.
8. Agent2Agent (A2A) Protocol. https://a2a-protocol.org/
9. Model Context Protocol. https://modelcontextprotocol.io/
10. AG-UI Protocol. https://docs.ag-ui.com/

---

*About this draft: the structure and claims are based on UAG's design documents. Numerical values (thresholds and defaults) are the defaults recorded in those documents and include values that can be changed by configuration. Formatting for a specific venue (a conference, arXiv, etc.), and the addition of quantitative evaluation, are left to a later stage.*
