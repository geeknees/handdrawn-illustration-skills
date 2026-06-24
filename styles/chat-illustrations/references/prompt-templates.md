# ABOUTME: チャット挿絵スタイルの英語プロンプトテンプレート集。CH-01〜CH-08の8本以上を定義する。
# プロンプトテンプレート — チャット挿絵

---

## 使い方

1. 記事のテーマと段落の論点を確認する
2. 対応するテンプレートを選ぶ（用途説明を読む）
3. `{変数}` を実際の値に置き換える
4. 生成後にQAチェックリスト（`qa-checklist.md`）でブランド模倣・発話数・感情変化の3点を必ず確認する

**固定キーワード（全テンプレート共通）:**
`original bubble design, no brand logos, no real app UI, hand-drawn chat illustration, fictional messenger style, sketch quality, white background, simple circular avatars`

---

## Template CH-01: コーチングの問い直し（Coaching Pivot）

**用途:** コーチや上司が問いを重ねることで相手の認識が変わる瞬間を描く。「転換点の瞬間」構図に対応。

**変数:**
- `{COACH_ROLE}`: 左側話者の役割（例: "coach", "mentor", "manager"）
- `{LEARNER_ROLE}`: 右側話者の役割（例: "coachee", "team member", "student"）
- `{PIVOT_TOPIC}`: 転換のテーマ（例: "goal clarification", "assumption challenge", "self-awareness"）
- `{EMOTIONAL_SHIFT}`: 感情変化の説明（例: "defensive to reflective", "closed to open"）

**プロンプト:**
```
Hand-drawn chat interface illustration, two speakers, left bubble (speaker A: {COACH_ROLE})
and right bubble (speaker B: {LEARNER_ROLE}), conversation about {PIVOT_TOPIC},
showing {EMOTIONAL_SHIFT}, the final bubble has a rounder softer shape than the first,
bubble shape changes at the turning point, simple circular avatars, white or minimal
background, 3 exchanges maximum, original bubble design, no brand logos, no real app UI,
hand-drawn chat illustration, fictional messenger style, sketch quality
```

---

## Template CH-02: AI対話の気づき（AI Dialogue Insight）

**用途:** 人間とAIの対話で、AIの問いや返答が人間の思考を変える瞬間を描く。AIのアバターは幾何学的な記号で区別する。

**変数:**
- `{AI_LABEL}`: AIを示すラベル（例: "AI", "assistant", "system"）
- `{HUMAN_LABEL}`: 人間を示すラベル（例: "you", "user", "person"）
- `{DIALOGUE_TOPIC}`: 対話のテーマ（例: "writing process", "decision making", "creative work"）
- `{INSIGHT_TYPE}`: 気づきの種類（例: "unexpected angle", "clarifying question", "reframing"）

**プロンプト:**
```
Hand-drawn chat interface illustration, two speakers, left bubble (speaker A: {AI_LABEL},
geometric icon avatar), right bubble (speaker B: {HUMAN_LABEL}, simple circle avatar),
conversation about {DIALOGUE_TOPIC} with {INSIGHT_TYPE} moment, AI bubble slightly
angular or geometric in shape, human bubble becomes larger and rounder after the insight,
minimal background, 2-3 exchanges, original bubble design, no brand logos, no real app UI,
hand-drawn chat illustration, fictional messenger style, sketch quality
```

---

## Template CH-03: フィードバックの受け取り（Receiving Feedback）

**用途:** フィードバックを送る側と受け取る側の非対称な心理状態を、吹き出しの形変化で見せる。「感情変化の時系列」構図に対応。

**変数:**
- `{GIVER_ROLE}`: フィードバックを送る側（例: "reviewer", "manager", "colleague"）
- `{RECEIVER_ROLE}`: 受け取る側（例: "designer", "writer", "team member"）
- `{FEEDBACK_CONTEXT}`: フィードバックの文脈（例: "project work", "presentation", "written report"）
- `{ARC}`: 心理変化の弧（例: "guarded to receptive", "resistant to understanding"）

**プロンプト:**
```
Hand-drawn chat interface illustration, two speakers, left bubble (speaker A: {GIVER_ROLE})
giving feedback about {FEEDBACK_CONTEXT}, right bubble (speaker B: {RECEIVER_ROLE})
showing {ARC}, first right bubble small and slightly angular, last right bubble larger
and softer in shape, emotional arc visible through bubble shape progression, simple
circular avatars, white background, 3 exchanges maximum, original bubble design,
no brand logos, no real app UI, hand-drawn chat illustration, fictional messenger style,
sketch quality
```

---

## Template CH-04: チーム認識ずれ（Team Misalignment）

**用途:** 同じテーマについて話しているのに前提が違う2者のすれ違いを見せる。「すれ違い・認識のずれ」構図に対応。

**変数:**
- `{MEMBER_A}`: 話者Aの役割（例: "engineer", "manager", "designer"）
- `{MEMBER_B}`: 話者Bの役割（例: "PM", "developer", "stakeholder"）
- `{SHARED_TOPIC}`: 両者が話しているテーマ（例: "deadline", "priority", "quality standard"）
- `{MISALIGNMENT}`: ずれの内容（例: "different assumptions about scope", "different timelines in mind"）

**プロンプト:**
```
Hand-drawn chat interface illustration, two speakers, left bubble (speaker A: {MEMBER_A})
and right bubble (speaker B: {MEMBER_B}), both talking about {SHARED_TOPIC} but
showing {MISALIGNMENT}, asymmetric bubble sizes left and right, bubbles slightly
misaligned in height suggesting disconnect, not fully facing each other,
simple circular avatars, white or minimal background, 2-3 exchanges maximum,
original bubble design, no brand logos, no real app UI, hand-drawn chat illustration,
fictional messenger style, sketch quality
```

---

## Template CH-05: 教師と生徒の気づき（Teacher-Student Discovery）

**用途:** 教師の問いが生徒の中の答えを引き出す瞬間、または生徒の発言が教師に気づきを与える場面を描く。

**変数:**
- `{TEACHER_LABEL}`: 教師側のラベル（例: "teacher", "instructor", "facilitator"）
- `{STUDENT_LABEL}`: 生徒側のラベル（例: "student", "learner", "participant"）
- `{SUBJECT}`: 教育的テーマ（例: "critical thinking", "problem solving", "self-expression"）
- `{DISCOVERY}`: 発見の種類（例: "student finds own answer", "teacher learns from student"）

**プロンプト:**
```
Hand-drawn chat interface illustration, two speakers, left bubble (speaker A: {TEACHER_LABEL})
and right bubble (speaker B: {STUDENT_LABEL}), exchange about {SUBJECT} showing {DISCOVERY},
student bubble grows larger in the final exchange suggesting growing confidence or insight,
simple circular avatars, minimal annotation labels inside bubbles (max 3 words),
white background, 2-3 exchanges, original bubble design, no brand logos, no real app UI,
hand-drawn chat illustration, fictional messenger style, sketch quality
```

---

## Template CH-06: 顧客サポートの転換（Support Resolution）

**用途:** 困惑した顧客が問い合わせ、サポート担当者のひと言で状況が変わる場面を描く。

**変数:**
- `{SUPPORT_ROLE}`: サポート側の役割（例: "support agent", "helpdesk", "advisor"）
- `{CUSTOMER_ROLE}`: 顧客側の役割（例: "customer", "user", "client"）
- `{ISSUE}`: 問題のコンテキスト（例: "technical issue", "billing question", "usage confusion"）
- `{RESOLUTION_TONE}`: 解決のトーン（例: "clarification leads to relief", "single question changes understanding"）

**プロンプト:**
```
Hand-drawn chat interface illustration, two speakers, left bubble (speaker A: {SUPPORT_ROLE})
and right bubble (speaker B: {CUSTOMER_ROLE}), conversation about {ISSUE} with
{RESOLUTION_TONE}, customer bubble starts small and slightly tense, ends softer and
larger after support response, simple circular avatars, white or minimal background,
2-3 exchanges, original bubble design, no brand logos, no real app UI,
hand-drawn chat illustration, fictional messenger style, sketch quality
```

---

## Template CH-07: 自己対話（Inner Dialogue）

**用途:** 同一人物の2つの声・視点を左右に配置して、内省・葛藤・自問自答を見せる構図。吹き出しは点線で描く。

**変数:**
- `{VOICE_A}`: 左側の内なる声（例: "inner critic", "fearful voice", "habitual thinking"）
- `{VOICE_B}`: 右側の内なる声（例: "curious voice", "new perspective", "reframed view"）
- `{INNER_TOPIC}`: 自己対話のテーマ（例: "changing habits", "risk taking", "learning from failure"）

**プロンプト:**
```
Hand-drawn chat interface illustration, single person's inner dialogue as two voices,
left dotted-outline bubble ({VOICE_A}) and right dotted-outline bubble ({VOICE_B}),
both about {INNER_TOPIC}, bubbles not connected by arrows, positioned at slightly
different heights showing they are not in direct reply, both avatars are variants of
same simple circle, white background, generous whitespace, 2 exchanges maximum,
original bubble design, no brand logos, no real app UI, hand-drawn chat illustration,
fictional messenger style, sketch quality
```

---

## Template CH-08: 問いの深化（Deepening Question）

**用途:** コーチや対話者が同じ話者から段階的に深い問いを重ねるシーンを描く。「問いの連鎖」構図に対応。

**変数:**
- `{QUESTIONER}`: 問う側の役割（例: "coach", "AI", "teacher"）
- `{RESPONDER}`: 答える側の役割（例: "client", "user", "student"）
- `{TOPIC}`: 問いのテーマ（例: "career direction", "creative block", "team challenge"）

**プロンプト:**
```
Hand-drawn chat interface illustration, two speakers, left bubble (speaker A: {QUESTIONER})
asking deepening questions about {TOPIC}, right bubble (speaker B: {RESPONDER}) with
short reflective responses, two left-side bubbles each slightly larger than the previous,
suggesting increasing depth of questioning, simple circular avatars, white background,
3 exchanges maximum, original bubble design, no brand logos, no real app UI,
hand-drawn chat illustration, fictional messenger style, sketch quality
```

---

## Template CH-09: 一言の転換（Single-Line Shift）

**用途:** たった1〜2語の発話が会話の流れを変えた事実を、最小限の構成で見せる。余白が大きい最もシンプルな構図。

**変数:**
- `{SPEAKER_A}`: 話者Aの役割（例: "colleague", "mentor", "manager"）
- `{SPEAKER_B}`: 話者Bの役割（例: "team member", "learner", "direct report"）
- `{SHIFT_CONTEXT}`: 転換のコンテキスト（例: "one word that changed the meeting", "single question that reframed everything"）

**プロンプト:**
```
Hand-drawn chat interface illustration, only two speech bubbles, left bubble (speaker A:
{SPEAKER_A}) with 1-2 word label, right bubble (speaker B: {SPEAKER_B}) with 1-2 word
response showing {SHIFT_CONTEXT}, right bubble slightly different shape from left,
large empty space surrounding both bubbles, minimalist composition, simple circular
avatars, white background, original bubble design, no brand logos, no real app UI,
hand-drawn chat illustration, fictional messenger style, sketch quality
```

---

## Template CH-10: 沈黙と問い（Silence as Answer）

**用途:** 質問の後に「…」という沈黙が続く構図。問いが重すぎて即答できない場面・内省を促す問いの視覚化。

**変数:**
- `{ASKER}`: 問いかける側（例: "coach", "AI", "facilitator"）
- `{RECEIVER}`: 問いを受け取る側（例: "participant", "user", "person"）
- `{QUESTION_WEIGHT}`: 問いの重さのコンテキスト（例: "life direction question", "deep assumption challenge", "core values question"）

**プロンプト:**
```
Hand-drawn chat interface illustration, two speakers, left bubble (speaker A: {ASKER})
with a meaningful question about {QUESTION_WEIGHT}, right bubble (speaker B: {RECEIVER})
showing only "..." or near-empty minimal response, generous empty space below both
bubbles suggesting ongoing thought, simple circular avatars, white background,
pause and reflection mood, 2 exchanges only, original bubble design, no brand logos,
no real app UI, hand-drawn chat illustration, fictional messenger style, sketch quality
```

---

## 変数早見表

| 用途 | テンプレート | 推奨構図パターン |
|------|------------|---------------|
| コーチング・問い直し | CH-01 | 転換点の瞬間 |
| AI対話 | CH-02 | 問いと沈黙 / 転換点の瞬間 |
| フィードバック受け取り | CH-03 | 感情変化の時系列 |
| チーム認識ずれ | CH-04 | すれ違い・認識のずれ |
| 教師と生徒 | CH-05 | 役割の逆転・転換点の瞬間 |
| 顧客サポート | CH-06 | 感情変化の時系列 |
| 自己対話 | CH-07 | 平行する独白 |
| 問いの深化 | CH-08 | 問いの連鎖 |
| 一言の転換 | CH-09 | 一言の転換 |
| 沈黙と問い | CH-10 | 問いと沈黙 |
