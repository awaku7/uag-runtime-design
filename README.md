# The Design of UAG, a Provider-Neutral Agent Runtime

**Status:** Draft paper, published for discussion (2026-12-19)
**Author:** H. Ukawa, NTT DATA SBC Corporation
**License:** CC BY 4.0 (see `LICENSE`)

A design paper on UAG (Universal AI Gateway), an open-source,
local-first agent runtime that is not bound to a single model
provider. It describes how UAG integrates four things under one
design: memory (three layers, retention at boundaries, and
compaction that is not deletion), the execution loop (rounds and
tasks as separate state machines, and a tool pipeline classified by
side effect), sub-agents (parallel execution under inherited
authority), and A2A (inter-agent delegation under the same task
model as local sub-agents). A recurring theme is that per-model
capability knowledge is not hand-written into the runtime but
externalized into the llmcapa catalog, where an unrecorded
capability is "unknown" and fails closed. It also describes an
internationalization design in which not only the display but the
whole dialogue with the LLM, including the system prompt and tool
descriptions, is conducted in the user's language of use, so that
models specialized for individual languages can be used without
machine translation in between. It also covers support for physical
AI: device protocols, deployment and startup forms including
headless servers and an embedded form, and small local models
(SLMs), so the runtime can work next to real equipment.

The paper distinguishes implemented mechanisms from design-stage
ones; Table 2 of the paper summarizes the implementation status as
of 2026-12-21.

## Read the paper

- English: [PAPER.md](PAPER.md)
- Japanese: [PAPER.ja.md](PAPER.ja.md)

## Related repositories

- [agentcli](https://github.com/awaku7/agentcli) — UAG itself.
- [llmcapa](https://github.com/awaku7/llmcapa) — the capability catalog per model × surface.
- uag-sdk (private) — the developer SDK centered on the AG-UI event stream.

---

# プロバイダ中立なエージェントランタイム UAG の設計

**状態:** ドラフト論文、議論のために公開（2026-12-19）
**著者:** H. Ukawa（株式会社NTTデータSBC）
**ライセンス:** CC BY 4.0（`LICENSE` を参照）

オープンソースのエージェントランタイム UAG（Universal AI
Gateway）の設計についての論文です。UAG は特定のモデルプロバイダに
縛られない、ローカルファーストの実行環境です。本稿は、記憶
（3層、区切りでの保存、削除ではない圧縮）、実行ループ（ラウンドと
タスクを分けた状態機械、副作用で分類するツールの実行手順）、
サブエージェント（権限を継承する並列実行）、A2A（ローカルの
サブエージェントと同じタスクモデルでのエージェント間連携）の
4つを、1つの設計のもとに統合する話です。モデルごとの能力の知識を
ランタイムに手書きせず、能力カタログ llmcapa へ外部化し、記録が
無い能力は「不明」として安全側に倒すことも、通して現れる考え方です。
国際化についても、表示だけでなく、システムプロンプトやツールの
説明を含む LLM との対話全体を使用言語で通す設計とし、各言語に
特化したモデルを機械翻訳なしに使えるようにしています。
また、機器プロトコルへの対応、画面なしサーバと組み込み形態を
含む配置・起動、SLM への対応により、実機のそばで動くフィジカル
AI の実行層としても使える設計です。

実装済みの機構と設計段階の機構は分けて書いてあり、論文の表2に
2026-12-21 時点の実装状況をまとめています。

## 読む

- 日本語: [PAPER.ja.md](PAPER.ja.md)
- 英語: [PAPER.md](PAPER.md)

## 関連リポジトリ

- [agentcli](https://github.com/awaku7/agentcli) — UAG 本体。
- [llmcapa](https://github.com/awaku7/llmcapa) — モデル×提供面の能力カタログ。
- uag-sdk（非公開） — AG-UI イベントストリームを中心とする開発者向け SDK。
