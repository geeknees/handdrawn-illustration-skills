# ABOUTME: ラッコスタイルの英語プロンプトテンプレート集。RK-01〜RK-08の8本以上を定義する。
# プロンプトテンプレート — ラッコ

---

## 使い方

1. 記事のテーマと段落の論点を確認する
2. 段落の「中心行為」を1語で言える状態にする（整理する・比べる・選ぶ・抱える・向き合う等）
3. 対応するテンプレートを選ぶ（用途説明を読む）
4. `{変数}` を実際の値に置き換える
5. 生成後にQAチェックリスト（`qa-checklist.md`）で検証する

**固定キーワード（全テンプレート共通）:**
`hand-drawn sketch illustration, small round otter character, round face, dot eyes, small rounded ears, chubby body, tiny arms, white background, sketch quality, generous whitespace, no photorealistic style, no cute mascot style, no ocean or water elements, no more than 5 labels total, each label 3 words max`

**整理感・静けさを出す追加キーワード（積極的に使う）:**
`firmly held, cradled against chest, calm organized posture, quiet intellectual tone, items arranged neatly`

---

## Template RK-01: One Concept Hold（1概念を抱える）

**用途:** ラッコが1つの重要な物（概念・軸・テーマ）を胸元にしっかり抱えている場面。記事の中心テーマを「離さないもの」として視覚化する。学習の軸・信念・核心的な問いを論じる段落に対応する。

**変数:**
- `{TOPIC}`: 記事・段落のテーマ（例: "learning principles", "core priority", "key insight"）
- `{OBJECT}`: 抱える物（例: "small rounded stone", "thin notebook", "small ball"）
- `{ANNOTATION}`: 物に付ける注釈（省略可）（例: "the one thing", "holds close"）

**プロンプト:**
```
Hand-drawn sketch illustration, small round otter character, round face, dot eyes,
small rounded ears, chubby body, tiny arms cradling {OBJECT} firmly against chest,
both arms wrapped gently around it, calm still posture, looking at it quietly,
{TOPIC} theme, white background, minimal style, generous whitespace,
{ANNOTATION} as small handwritten annotation if needed, sketch quality,
no ocean or water elements
```

---

## Template RK-02: Comparison Hold（2択を両手で比べる）

**用途:** ラッコが左右の手にそれぞれ1つずつ物を持ち、天秤のように水平に差し出している場面。2つの選択肢・比較・トレードオフを論じる段落に対応する。

**変数:**
- `{TOPIC}`: 比較のテーマ（例: "two learning methods", "analog vs digital notes", "depth vs breadth"）
- `{ITEM_A}`: 左に持つ物（例: "small card labeled A", "stone", "thin book"）
- `{ITEM_B}`: 右に持つ物（例: "small card labeled B", "notebook", "small box"）

**プロンプト:**
```
Hand-drawn sketch illustration, small round otter character, round face, dot eyes,
chubby body, holding {ITEM_A} in left outstretched arm and {ITEM_B} in right
outstretched arm, both held at equal height like a gentle balance, calm weighing
posture, looking between the two, not yet decided, {TOPIC} comparison theme,
white background, minimal style, generous whitespace, small handwritten labels
near each item if needed, sketch quality, no ocean or water elements
```

---

## Template RK-03: Arrange and Sort（並べて整理する）

**用途:** ラッコが複数の物を地面・机面に横一列または順序良く並べている場面。情報整理・分類・リスト化・ノート整理を論じる段落に対応する。

**変数:**
- `{TOPIC}`: 整理のテーマ（例: "information sorting", "note organization", "categorizing ideas"）
- `{ITEM_COUNT}`: 並べる物の数（例: "three", "four"）
- `{ITEMS}`: 物の種類（例: "small cards", "stones of different sizes", "short paper strips"）

**プロンプト:**
```
Hand-drawn sketch illustration, small round otter character, round face, dot eyes,
chubby body, carefully placing {ITEMS} in a neat {ITEM_COUNT}-item row on a flat
surface, arranging with both small arms, attentive sorting posture, looking at
the arrangement, {TOPIC} organizing theme, white background, minimal style,
generous whitespace, faint horizontal surface line if needed,
small handwritten labels below each item if essential, sketch quality,
no ocean or water elements
```

---

## Template RK-04: Stack and Layer（積み上げ・優先順位）

**用途:** ラッコが物を縦に積み上げている、または最も重要な物を最上部に保持している場面。優先順位付け・段階的な整理・蓄積を論じる段落に対応する。

**変数:**
- `{TOPIC}`: 優先順位・段階のテーマ（例: "priority setting", "learning progression", "knowledge building"）
- `{LAYER_COUNT}`: 積み上げの段数（例: "three", "four"）
- `{TOP_ITEM}`: 一番上（最優先）の物（例: "small card", "stone", "thin strip"）

**プロンプト:**
```
Hand-drawn sketch illustration, small round otter character, round face, dot eyes,
chubby body, carefully balancing a stack of {LAYER_COUNT} items against chest,
{TOP_ITEM} on top, lower items supporting it, stable neat pile, gentle upright
posture maintaining the stack, {TOPIC} priority theme, white background,
minimal style, generous whitespace, small handwritten rank labels beside stack
if needed, sketch quality, no ocean or water elements
```

---

## Template RK-05: Reflection Pause（内省・立ち止まり）

**用途:** ラッコが1つの物を胸元に抱えたまま静止し、伏し目または遠くを見ている場面。内省・自己観察・立ち止まって考えることを論じる段落に対応する。特に詩的エッセイ・内省ノートの記事に有効。

**変数:**
- `{TOPIC}`: 内省のテーマ（例: "self-reflection", "learning review", "introspection"）
- `{OBJECT}`: 抱える物（例: "small notebook", "rounded stone", "small ball"）
- `{ANNOTATION}`: 問いかけ注釈（省略可）（例: "how do I learn?", "what matters?", "why?"）

**プロンプト:**
```
Hand-drawn sketch illustration, small round otter character, round face, dot eyes
looking slightly downward, chubby body, holding {OBJECT} gently against chest,
still and quiet posture, not moving, calm reflective expression, {TOPIC} theme,
{ANNOTATION} as small soft handwritten annotation floating nearby if needed,
white background, minimal style, very generous whitespace, quiet intellectual
tone, sketch quality, no ocean or water elements
```

---

## Template RK-06: Choosing from Options（選択中）

**用途:** ラッコが複数の並べられた物の前に立ち、どれを持つか考えている場面。優先順位の決定・学習法の選択・AIツールの選び方を論じる段落に対応する。

**変数:**
- `{TOPIC}`: 選択のテーマ（例: "choosing a note-taking method", "selecting priorities", "picking the right tool"）
- `{OPTION_COUNT}`: 選択肢の数（例: "three", "four"）
- `{OPTIONS}`: 選択肢の物（例: "small cards labeled with options", "notebooks of different sizes"）

**プロンプト:**
```
Hand-drawn sketch illustration, small round otter character, round face, dot eyes,
chubby body, standing before {OPTION_COUNT} arranged {OPTIONS}, one small arm
gently reaching toward one option but pausing, hesitant considering posture,
not yet chosen, {TOPIC} selection theme, white background, minimal style,
generous whitespace, small handwritten labels beside each option,
soft question mark annotation visible, sketch quality, no ocean or water elements
```

---

## Template RK-07: Facing the Concept（概念と向き合う）

**用途:** ラッコが画面片側に立ち、反対側の大きな抽象形（概念の象徴）と静かに向き合っている場面。AIとの距離感・大きなテーマと個人の関係・学習の壁に向き合う段落に対応する。

**変数:**
- `{TOPIC}`: 向き合うテーマ（例: "relationship with AI", "learning a complex skill", "facing uncertainty"）
- `{CONCEPT_FORM}`: 概念を表す抽象形（例: "a large soft geometric shape", "a simple rounded rectangle", "a large circle"）
- `{OBJECT}`: ラッコが持つ物（例: "small stone", "thin notebook"）
- `{DISTANCE}`: 間の距離感（例: "a comfortable gap", "arm's length away"）

**プロンプト:**
```
Hand-drawn sketch illustration, small round otter character on the left, round face,
dot eyes, chubby body, holding {OBJECT} gently against chest, looking calmly toward
{CONCEPT_FORM} on the right, {DISTANCE} between them, not merged and not avoiding,
calm composed facing posture, {TOPIC} theme, white background, minimal style,
generous whitespace, soft handwritten label near the concept shape if needed,
sketch quality, no ocean or water elements
```

---

## Template RK-08: Passing and Receiving（渡す・受け取る）

**用途:** 2体のラッコが物を静かに渡し合っている場面、またはラッコが物を相手に差し出している場面。チームとの協働・知識の継承・相互依存関係を論じる段落に対応する。

**変数:**
- `{TOPIC}`: 渡し合いのテーマ（例: "team knowledge sharing", "passing insights to others", "collaboration"）
- `{OBJECT}`: 渡す物（例: "small card", "notebook", "stone"）

**プロンプト:**
```
Hand-drawn sketch illustration, two small round otter characters, both round faces,
dot eyes, chubby bodies, left otter gently extending {OBJECT} toward right otter,
right otter's arms reaching to receive it, calm mutual posture, neither rushing,
{TOPIC} collaboration theme, white background, minimal style, generous whitespace,
small handwritten label near the object if needed, sketch quality,
no ocean or water elements
```

---

## 変数早見表

| 用途 | テンプレート | 推奨OBJECT |
|------|------------|-----------|
| 核心テーマを抱える・学習の軸 | RK-01 | small rounded stone / thin notebook |
| 2択の比較・トレードオフ | RK-02 | small cards / stone + notebook |
| 情報整理・ノート整理・分類 | RK-03 | small cards / paper strips |
| 優先順位・段階的蓄積 | RK-04 | stacked cards / stones |
| 内省・エッセイ・立ち止まり | RK-05 | small notebook / rounded stone |
| 選択・学習法の選び方 | RK-06 | cards labeled with options |
| AIとの距離感・大きな概念との対話 | RK-07 | small stone / thin notebook |
| チーム・知識継承・協働 | RK-08 | small card / notebook |
