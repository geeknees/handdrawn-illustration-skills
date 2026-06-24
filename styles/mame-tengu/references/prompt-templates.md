# ABOUTME: まめ天狗スタイルの英語プロンプトテンプレート集。MT-01〜MT-10の10本を定義する。
# プロンプトテンプレート — まめ天狗

---

## 使い方

1. 記事のテーマと段落の論点を確認する
2. 対応するテンプレートを選ぶ（用途説明を読む）
3. `{変数}` を実際の値に置き換える
4. 生成後にQAチェックリスト（`qa-checklist.md`）で検証する

**固定キーワード（全テンプレート共通）:**
`hand-drawn ink illustration, small tengu-inspired character, round head, tiny beak, short dark haori cloak, dot eyes, minimal features, white background, sketch quality, generous whitespace, no photorealistic style, no more than 5 labels total, each label 3 words max`

---

## Template MT-01: Single Observation（単一観察図）

**用途:** 1つの対象・概念・状態をまめ天狗が観察している様子を描く。記事の「ここを見てください」という指示的な段落に対応する。

**変数:**
- `{TOPIC}`: 観察対象となるテーマや概念（例: "AI agent task queue", "log file", "feedback loop"）
- `{PROP}`: 持ち物（例: "magnifying glass", "small lantern"）
- `{OBJECT}`: 図の中に描かれる具体的な対象物（例: "a small stack of task cards", "a simple pipe with flow arrows"）

**プロンプト:**
```
Hand-drawn ink illustration, small tengu-inspired character, round head, tiny beak,
short dark haori cloak, dot eyes, holding {PROP}, leaning slightly forward and
examining {OBJECT} closely, white background, minimal style, centered composition,
{TOPIC} theme, one concept only, generous whitespace, no text labels, sketch quality
```

---

## Template MT-02: Workflow Guide（工程案内図）

**用途:** 3〜4ステップの工程・手順をまめ天狗が案内する図。AIエージェント・学習手順・業務フロー等の「流れ」を持つ段落に対応する。

**変数:**
- `{TOPIC}`: 工程のテーマ（例: "AI task execution", "code review process", "learning cycle"）
- `{STEP_COUNT}`: ステップ数（例: "3", "4"）
- `{PROP}`: 持ち物（例: "small lantern", "magnifying glass"）
- `{FLOW_DIRECTION}`: 流れの方向（例: "left to right", "top to bottom"）

**プロンプト:**
```
Hand-drawn ink illustration, small tengu-inspired character, round head, tiny beak,
short dark haori cloak, dot eyes, holding {PROP}, standing at the start of a
{FLOW_DIRECTION} workflow, {STEP_COUNT} simple steps connected by thin arrows,
guiding posture pointing toward the flow, white background, minimal style,
{TOPIC} theme, generous whitespace, minimal labels only if essential, sketch quality
```

---

## Template MT-03: Before / After（改善対比図）

**用途:** 変化・改善・修正の前後を対比する図。プロダクト改善・習慣変化・設計見直しの段落に対応する。

**変数:**
- `{TOPIC}`: 変化のテーマ（例: "code quality improvement", "team communication", "workflow efficiency"）
- `{BEFORE_STATE}`: 変化前の状態説明（例: "tangled nodes and arrows", "disconnected elements", "cluttered items"）
- `{AFTER_STATE}`: 変化後の状態説明（例: "clean ordered nodes", "connected flow", "organized rows"）
- `{PROP}`: 持ち物（例: "wrench", "notebook"）

**プロンプト:**
```
Hand-drawn ink illustration, split composition, left side showing {BEFORE_STATE},
right side showing {AFTER_STATE}, small tengu-inspired character in center holding
{PROP}, round head, tiny beak, short dark haori cloak, dot eyes, bridging the two
states, white background, minimal style, {TOPIC} theme, thin dividing line,
generous whitespace, sketch quality
```

---

## Template MT-04: Concept Metaphor（概念比喩図）

**用途:** 抽象概念を身近な具体物に置き換えた比喩イラスト。新しい概念を初めて導入する段落に対応する。

**変数:**
- `{CONCEPT}`: 説明する抽象概念（例: "context window", "agent memory", "feedback loop"）
- `{METAPHOR_OBJECT}`: 比喩に使う具体物（例: "a small box with a fixed capacity", "a scroll with limited length", "a circular track"）
- `{PROP}`: 持ち物（例: "magnifying glass", "thread"）

**プロンプト:**
```
Hand-drawn ink illustration, {METAPHOR_OBJECT} as central element representing
{CONCEPT}, small tengu-inspired character beside it, round head, tiny beak,
short dark haori cloak, dot eyes, holding {PROP}, pointing at or examining the
metaphor object, white background, minimal style, one concept only, metaphor
composition, generous whitespace, no text labels, sketch quality
```

---

## Template MT-05: Compare / Sort（比較・整理図）

**用途:** 2〜3の選択肢・アプローチ・要素を比較または整理した図。技術選択・方針比較・カテゴリ分類の段落に対応する。

**変数:**
- `{TOPIC}`: 比較のテーマ（例: "three deployment strategies", "two team models", "automation levels"）
- `{ITEM_COUNT}`: 比較する要素数（例: "two", "three"）
- `{ITEMS}`: 比較要素の概略（例: "manual, semi-auto, fully-auto", "synchronous and asynchronous"）
- `{PROP}`: 持ち物（例: "notebook", "magnifying glass"）

**プロンプト:**
```
Hand-drawn ink illustration, {ITEM_COUNT} simple items arranged for comparison
({ITEMS}), small tengu-inspired character at top right, round head, tiny beak,
short dark haori cloak, dot eyes, holding {PROP}, observing the comparison,
neutral posture not favoring either side, white background, minimal style,
{TOPIC} theme, generous whitespace, minimal axis labels only if essential,
sketch quality
```

---

## Template MT-06: Bridge / Connection（橋渡し・接続図）

**用途:** 2つの異なる概念・チーム・システムをつなぐ役割を図解する。API・インターフェース・チーム連携・翻訳の段落に対応する。

**変数:**
- `{TOPIC}`: 接続のテーマ（例: "AI and human review", "design and engineering", "data pipeline stages"）
- `{LEFT_ELEMENT}`: 左側の要素（例: "AI processing node", "design sketch", "raw data"）
- `{RIGHT_ELEMENT}`: 右側の要素（例: "human reviewer", "code component", "structured output"）
- `{PROP}`: 持ち物（例: "thread", "wrench"）

**プロンプト:**
```
Hand-drawn ink illustration, simple bridge connecting {LEFT_ELEMENT} on the left
and {RIGHT_ELEMENT} on the right, small tengu-inspired character on the bridge
holding {PROP}, round head, tiny beak, short dark haori cloak, dot eyes,
connecting both sides, white background, minimal style, {TOPIC} theme,
generous whitespace, no text labels, sketch quality
```

---

## Template MT-07: Map / Roadmap（全体地図・ロードマップ図）

**用途:** 全体構造・学習ロードマップ・フェーズ概観を俯瞰する図。「全体を見渡す」段落や記事冒頭の導入図に対応する。

**変数:**
- `{TOPIC}`: 地図・ロードマップのテーマ（例: "learning roadmap", "project phases", "skill levels"）
- `{PHASE_COUNT}`: フェーズ・段階の数（例: "three", "four"）
- `{PROP}`: 持ち物（例: "ink brush", "small lantern"）

**プロンプト:**
```
Hand-drawn ink illustration, simple {PHASE_COUNT}-phase roadmap or map structure
representing {TOPIC}, small tengu-inspired character in the corner holding {PROP},
round head, tiny beak, short dark haori cloak, dot eyes, positioned as if having
drawn the map, white background, minimal style, generous whitespace, minimal
phase labels only, sketch quality
```

---

## Template MT-08: Loop / Feedback Cycle（反復サイクル図）

**用途:** PDCAサイクル・改善ループ・継続的プロセスを円形・楕円の流れで示す。アジャイル・学習ループ・習慣形成の段落に対応する。

**変数:**
- `{TOPIC}`: サイクルのテーマ（例: "hypothesis-test-learn cycle", "continuous improvement", "agile sprint loop"）
- `{CYCLE_STEPS}`: サイクルの主要ステップ（例: "plan, act, check, adjust", "try, observe, refine"）
- `{PROP}`: 持ち物（例: "notebook", "magnifying glass"）

**プロンプト:**
```
Hand-drawn ink illustration, circular flow diagram representing {TOPIC} cycle
({CYCLE_STEPS}), small tengu-inspired character standing beside the cycle holding
{PROP}, round head, tiny beak, short dark haori cloak, dot eyes, observing the
loop from the side, white background, minimal style, generous whitespace,
minimal step labels, sketch quality
```

---

## Template MT-09: Ladder / Growth Path（段階・成長図）

**用途:** 習熟度・レベルアップ・フェーズの上昇を段階的に示す図。学習進度・スキル成長・キャリアパスの段落に対応する。

**変数:**
- `{TOPIC}`: 成長・段階のテーマ（例: "AI literacy levels", "team maturity", "skill progression"）
- `{STEP_COUNT}`: 段階数（例: "three", "four"）
- `{PROP}`: 持ち物（例: "small lantern", "notebook"）
- `{CHARACTER_POSITION}`: まめ天狗の位置（例: "at the base pointing upward", "beside the middle step"）

**プロンプト:**
```
Hand-drawn ink illustration, {STEP_COUNT}-step ladder or staircase representing
{TOPIC} progression, small tengu-inspired character {CHARACTER_POSITION},
round head, tiny beak, short dark haori cloak, dot eyes, holding {PROP},
guiding upward without being on the highest step, white background, minimal style,
generous whitespace, minimal step labels, sketch quality
```

---

## Template MT-10: Quiet Companion（静かな伴走図）

**用途:** キャラクターが概念に寄り添い、読者に余白を与える詩的・内省的な図。エッセイの冒頭・結尾・思考整理の段落に対応する。

**変数:**
- `{TOPIC}`: エッセイ・内省のテーマ（例: "uncertainty in decision-making", "the value of slow thinking", "working alongside AI"）
- `{ATMOSPHERE}`: 雰囲気を示す言葉（例: "contemplative", "still", "patient"）
- `{PROP}`: 持ち物または省略（例: "small lantern", "no prop, hands at sides"）

**プロンプト:**
```
Hand-drawn ink illustration, small tengu-inspired character, round head, tiny beak,
short dark haori cloak, dot eyes, {PROP}, {ATMOSPHERE} posture, standing in large
white space, not performing any active task, quiet presence, white background,
minimal style, {TOPIC} atmosphere, very generous whitespace, character occupying
less than 20% of the frame, no text labels, sketch quality
```

---

## 変数早見表

| 用途 | テンプレート | 推奨PROP |
|------|------------|---------|
| 観察・分析 | MT-01 | magnifying glass |
| 工程・フロー | MT-02 | lantern / magnifying glass |
| 改善・修正 | MT-03 | wrench |
| 概念比喩 | MT-04 | magnifying glass / thread |
| 比較・整理 | MT-05 | notebook |
| 接続・翻訳 | MT-06 | thread |
| 全体地図 | MT-07 | ink brush / lantern |
| ループ | MT-08 | notebook |
| 成長・段階 | MT-09 | lantern |
| 詩的伴走 | MT-10 | lantern / none |
