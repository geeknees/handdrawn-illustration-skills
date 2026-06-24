# ABOUTME: 子狸スタイルの英語プロンプトテンプレート集。KD-01〜KD-08の8本を定義する。
# プロンプトテンプレート — 子狸

---

## 使い方

1. 記事のテーマと段落の論点を確認する
2. 段落の「中心動詞」を1語で言える状態にする（試す・変える・繰り返す・改善する等）
3. 対応するテンプレートを選ぶ（用途説明を読む）
4. `{変数}` を実際の値に置き換える
5. 生成後にQAチェックリスト（`qa-checklist.md`）で検証する

**固定キーワード（全テンプレート共通）:**
`hand-drawn sketch illustration, small round tanuki character, round face, dot eyes, fluffy oval tail, tiny ears, simplified body with slight line imperfection, white background, sketch quality, generous whitespace, no photorealistic style, no cute mascot style, no more than 5 labels total, each label 3 words max`

**試作感を出す追加キーワード（積極的に使う）:**
`dashed arrows, rough handwritten annotation, unfinished components, tape marks, prototype parts scattered`

---

## Template KD-01: Prototype in Progress（試作中図）

**用途:** 子狸が試作物・部品・工具を使って何かを作っている途中の場面。PoC実施・試作の流れ・プロトタイプの工程を論じる段落に対応する。

**変数:**
- `{TOPIC}`: 試作のテーマ（例: "PoC implementation", "service prototype", "minimum viable product"）
- `{PROP}`: 持ち物（例: "small screwdriver", "tape roll", "pencil"）
- `{OBJECT}`: 試作対象の概略（例: "a small unfinished prototype component", "an incomplete circuit-like object", "a rough paper model"）

**プロンプト:**
```
Hand-drawn sketch illustration, small round tanuki character, round face, dot eyes,
fluffy oval tail swaying slightly, tiny ears, holding {PROP}, leaning forward and
working on {OBJECT}, focused prototyping posture, unfinished parts scattered nearby,
white background, minimal style, {TOPIC} theme, dashed connectors if flow is shown,
rough handwritten labels only if essential, generous whitespace, sketch quality
```

---

## Template KD-02: Hypothesis Test Loop（仮説検証ループ図）

**用途:** 仮説→試作→検証→改善のサイクルを子狸が回している場面。仮説検証・PDCAサイクル・反復改善の段落に対応する。

**変数:**
- `{TOPIC}`: サイクルのテーマ（例: "hypothesis-test-learn cycle", "A/B test loop", "improvement iteration"）
- `{CYCLE_STEPS}`: サイクルの主要ステップ（例: "hypothesis, prototype, test, refine", "try, measure, adjust"）
- `{ACTIVE_STEP}`: 子狸が今いるステップ（例: "prototype", "test", "refine"）
- `{PROP}`: 持ち物（例: "small tool", "rough notepad", "pencil"）

**プロンプト:**
```
Hand-drawn sketch illustration, circular feedback loop with dashed-arrow steps
representing {TOPIC} ({CYCLE_STEPS}), small round tanuki character inside the
'{ACTIVE_STEP}' step, round face, dot eyes, fluffy oval tail swaying, holding {PROP},
active working posture engaged in that step, white background, minimal style,
generous whitespace, minimal step labels in rough handwriting, sketch quality
```

---

## Template KD-03: Before / After Transformation（変化の途中図）

**用途:** 業務改善・プロセス変更・試作改善の前後を示す図で、子狸が「変化を起こしている途中」として描く。業務改善・Before/Afterを論じる段落に対応する。

**変数:**
- `{TOPIC}`: 変化のテーマ（例: "workflow simplification", "process improvement", "product iteration"）
- `{BEFORE_STATE}`: 変化前の状態（例: "piled documents in disarray", "tangled steps", "manual scattered elements"）
- `{AFTER_STATE}`: 変化後の状態（例: "organized digital flow", "clean linear steps", "structured arrangement"）
- `{PROP}`: 持ち物（例: "tape roll", "small screwdriver", "rough notebook"）

**プロンプト:**
```
Hand-drawn sketch illustration, split composition, left side showing {BEFORE_STATE},
right side showing {AFTER_STATE}, small round tanuki character between them holding
{PROP}, round face, dot eyes, fluffy oval tail swaying, mid-action fixing posture
closer to the left (Before) side, applying change in progress, white background,
minimal style, {TOPIC} theme, thin dotted dividing line, rough transition marks,
generous whitespace, sketch quality
```

---

## Template KD-04: Transformation Metaphor（「化ける」比喩図）

**用途:** 変化・視点転換・コンセプトシフトを「化ける」メタファーで表現する図。試行錯誤・発想転換・アプローチ変更の段落に対応する。

**変数:**
- `{CONCEPT}`: 変化する概念（例: "sprint approach", "business model pivot", "learning method"）
- `{BEFORE_FORM}`: 変化前の形（例: "a rigid box shape", "a straight rigid line", "a closed circle"）
- `{AFTER_FORM}`: 変化後の形（例: "a flexible loop", "a branching path", "an open spiral"）

**プロンプト:**
```
Hand-drawn sketch illustration, central object mid-transformation from {BEFORE_FORM}
toward {AFTER_FORM}, representing {CONCEPT} change, small round tanuki character
beside it holding a small leaf, round face, dot eyes, fluffy oval tail straight up
and alert, crouching slightly, change-about-to-happen posture, white background,
minimal style, one concept only, metaphor composition, generous whitespace,
no text labels, sketch quality
```

---

## Template KD-05: Workflow with Prototype（試作の工程図）

**用途:** 試作・実験・実証の工程を子狸が進行中の工程として示す図。PoC実施の流れ・改善の手順・実験的プロジェクトの段落に対応する。

**変数:**
- `{TOPIC}`: 工程のテーマ（例: "PoC execution flow", "product prototype steps", "experiment workflow"）
- `{STEP_COUNT}`: ステップ数（例: "3", "4"）
- `{ACTIVE_STEP_POSITION}`: 子狸がいるステップの位置（例: "second", "middle", "third"）
- `{PROP}`: 持ち物（例: "small tool", "pencil", "rough notepad"）

**プロンプト:**
```
Hand-drawn sketch illustration, {STEP_COUNT}-step left-to-right workflow with
dashed arrow connectors representing {TOPIC}, small round tanuki character inside
the {ACTIVE_STEP_POSITION} step, round face, dot eyes, fluffy oval tail swaying,
holding {PROP}, active working posture, unfinished quality to the workflow,
white background, minimal style, rough handwritten step labels, generous whitespace,
sketch quality
```

---

## Template KD-06: Compare / Experiment（実験的比較図）

**用途:** 複数の試作バージョン・アプローチを「まだ選んでいる途中」として比較する図。A/Bテスト・改善案の評価・試行結果の比較の段落に対応する。

**変数:**
- `{TOPIC}`: 比較のテーマ（例: "two approach options", "three prototype versions", "before and after test results"）
- `{ITEM_COUNT}`: 比較要素数（例: "two", "three"）
- `{ITEMS}`: 比較要素の概略（例: "version A and version B", "manual and automated methods"）

**プロンプト:**
```
Hand-drawn sketch illustration, {ITEM_COUNT} items arranged for comparison
({ITEMS}), small round tanuki character in front, round face, dot eyes,
fluffy oval tail swaying, holding rough notebook with scribbled in-progress notes,
mid-evaluation posture not yet decided, question mark annotations visible,
white background, minimal style, {TOPIC} theme, generous whitespace,
rough sketch-style labels, sketch quality
```

---

## Template KD-07: Discovery / Flag Planting（発見・気づき図）

**用途:** 実験中に何かを発見した瞬間・気づいた瞬間を表現する図。課題発見・改善ポイントの特定・実験の転換点の段落に対応する。

**変数:**
- `{TOPIC}`: 発見のテーマ（例: "bottleneck discovery", "key insight from test", "improvement opportunity"）
- `{OBJECT}`: 発見した対象の概略（例: "a blocked flow point", "a highlighted step in a process", "an unexpected result"）

**プロンプト:**
```
Hand-drawn sketch illustration, small round tanuki character planting a tiny flag
or pointing at {OBJECT}, round face, dot eyes, fluffy oval tail straight upright,
discovery posture with slight forward lean, alert expression, {TOPIC} context,
the discovered element visually emphasized with rough circle or arrow,
white background, minimal style, generous whitespace, rough annotation nearby,
sketch quality
```

---

## Template KD-08: Iteration Ladder（段階的改善図）

**用途:** 小さな改善を積み上げて段階的に成長するプロセスを示す図。「まず1つ変える」「小さく試す」「スプリントで改善する」段落に対応する。

**変数:**
- `{TOPIC}`: 成長・段階のテーマ（例: "incremental improvement", "sprint-based progress", "small wins accumulation"）
- `{STEP_COUNT}`: 段階数（例: "three", "four"）
- `{CHARACTER_POSITION}`: 子狸の位置（例: "on the second step", "between second and third step", "climbing toward the next step"）
- `{PROP}`: 持ち物（例: "small flag", "pencil", "tiny hammer"）

**プロンプト:**
```
Hand-drawn sketch illustration, {STEP_COUNT}-step staircase representing {TOPIC}
incremental progress, small round tanuki character {CHARACTER_POSITION},
round face, dot eyes, fluffy oval tail raised and alert, holding {PROP},
active climbing posture, white background, minimal style, generous whitespace,
rough step labels, slightly uneven staircase lines for hand-drawn feel, sketch quality
```

※ フラグを使って現在位置を示したい場合は `{PROP}=small flag planted on current step` を指定

---

## 変数早見表

| 用途 | テンプレート | 推奨PROP |
|------|------------|---------|
| 試作・PoC実施 | KD-01 | small screwdriver / tape roll |
| 仮説検証ループ | KD-02 | rough notepad / pencil |
| 業務改善Before/After | KD-03 | tape roll / small screwdriver |
| 変化・比喩化 | KD-04 | leaf |
| 試作工程フロー | KD-05 | small tool / pencil |
| 実験的比較 | KD-06 | rough notebook |
| 発見・気づき | KD-07 | tiny flag |
| 段階的改善 | KD-08 | small flag / tiny hammer |
