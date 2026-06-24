---
name: rakko
description: 記事やテキストに「整理・比較・内省・選択・知識の体系化」が登場する場面で、ラッコスタイルの挿絵ショットリストと英語プロンプトを生成する。学習法・情報整理・優先順位設定・AIとの距離感・詩的エッセイの記事に対応。ユーザーが記事・URL・テーマを渡したら、ショットリストを先に出し、生成依頼があればプロンプトを生成する。
---

# ABOUTME: ラッコスタイルのSkillエントリーポイント。機械可読トリガーと人間可読ガイドの2部構成。

---

## TRIGGER / ACTIVATION CONDITIONS

Use this skill when:
- The user requests a "ラッコ" or "rakko" style illustration explicitly
- The article theme is one of: learning methods / information organization / note-taking / knowledge management / priority setting / self-reflection / introspection / poetic essay / AI relationship / human-AI distance / team collaboration / reading techniques / knowledge structuring
- The user requests an illustration of something being "organized", "compared", "held carefully", or "reflected upon"
- The shot list includes concepts like: sorting, comparing, choosing, holding, arranging, prioritizing, reflecting, pausing, structuring, categorizing
- The illustration purpose is to show a quiet intellectual companion holding, organizing, or considering something
- The requested tone is: calm / intellectual / reflective / introspective / thoughtful / quiet / organized / contemplative
- The paragraph describes "thinking about how to learn", "sorting through information", "deciding what matters most", "reflecting on a relationship with AI", or "pausing to consider"
- The user asks for something to accompany a poetic or essay-style article about learning, knowledge, or personal practice

Do NOT use when:
- The content is about active experimentation, prototyping, or PoC (use kodanuki instead)
- The article tone is energetic, iterative, or hands-on with physical making (use kodanuki instead)
- An authoritative, guiding companion style is requested (use mame-tengu instead)
- Strong emotional expression is the primary goal (grief, celebration, romance)
- Data visualization (charts, graphs, numerical data) is the main goal
- The illustration needs to convey trust, reliability, or established authority (use mame-tengu instead)
- The article is about step-by-step process improvement with active iteration (use kodanuki instead)
- The user requests a different style from this library (mame-tengu / kodanuki / chat-illustrations)

---

## ラッコスタイル 使い方ガイド

このガイドは3〜5分で読めるよう設計されています。ラッコスタイルで挿絵を作る際の全体像を掴んでから、各リファレンスファイルに進んでください。

---

### ラッコとはどんなキャラクターか

ラッコは「静かで知的な整理の相棒・比べながら考える存在・大切なものを抱えて離さない」というコンセプトを持つ手描き鉛筆スケッチ風キャラクターです。丸い顔・小さな手・ふっくらした胴体・シンプルな点の目。「胸元で物を持つ」という行為が、整理・安心・知的な伴走のすべてを表現します。

**ラッコが最も輝く場面**: 学習法を考えるとき・情報を整理するとき・優先順位を決めるとき・AIとの距離感を考えるとき・静かに内省するとき・詩的なエッセイの伴走者として

---

### どんな記事に使うか

以下のテーマと深い親和性があります:

- **学習法・読書術**: 本の読み方・ノートの取り方・知識の整理法
- **情報整理・ノート整理**: 情報を分類する・体系化する・まとめる
- **優先順位・意思決定**: 何を先にやるか・どれを選ぶか・フォーカスする
- **内省・自己観察**: 自分の学び方を知る・振り返りの習慣・内省ノート
- **AIとの距離感・付き合い方**: AIとどう関わるか・心理的な距離感・依存と活用のバランス
- **チームとの関係・協働**: 役割の整理・知識を渡す・互いに持ち寄る
- **詩的エッセイ・思考の記録**: 静かなトーンで書かれた個人的な考察記事

---

### 3ステップで使い始める

**Step 1: キャラの動作状態と持ち物を確認する**

→ [`references/character-rules.md`](references/character-rules.md)

段落の中心行為（整理する・比べる・内省する・選ぶ・積む）から、ラッコの動作状態と持ち物を1つ選びます。持ち物は石・ノート・カード・箱・ボール・リスト・ペンから選択し、「なぜこの物か」を1文で言える状態にします。

**Step 2: 構図パターンを選ぶ**

→ [`references/composition-patterns.md`](references/composition-patterns.md)

6つ以上のパターンから段落の論点に対応するものを1つ選びます。ラッコは「整理・比較・内省・選択・向き合い」のパターンが最も機能します。試作中・実験中のパターンは子狸に委ねます。

**Step 3: テンプレートにあてはめてプロンプトを作る**

→ [`references/prompt-templates.md`](references/prompt-templates.md)

RK-01〜RK-08から対応するテンプレートを選び、変数を埋めます。生成後に [`references/qa-checklist.md`](references/qa-checklist.md) の共通QA＋ラッコ固有QAでチェックします。特に「海洋的すぎないか」「胸元の持ち物が動作と連動しているか」を必ず確認します。

---

### スタイルの核を一文で

「ラッコは大切なものを胸元に抱えたまま、静かにあなたの横に立つ。」

---

### 各ファイルの役割

| ファイル | 役割 | 最初に読む優先度 |
|---------|------|----------------|
| [`references/style-dna.md`](references/style-dna.md) | スタイルの核・色・海洋化防止・用途定義・NG例 | ★★★★★ |
| [`references/character-rules.md`](references/character-rules.md) | キャラ造形・持ち物・動作状態・持ち方バリエーション | ★★★★★ |
| [`references/composition-patterns.md`](references/composition-patterns.md) | 構図パターンの選び方（整理・比較・内省・向き合いを中心に） | ★★★★☆ |
| [`references/prompt-templates.md`](references/prompt-templates.md) | 英語プロンプトのテンプレート集 RK-01〜RK-08 | ★★★★☆ |
| [`references/qa-checklist.md`](references/qa-checklist.md) | 生成後のQA確認リスト（海洋化・持ち物連動チェック含む） | ★★★☆☆ |
| [`examples/prompts.md`](examples/prompts.md) | 実際の依頼例10本以上 | ★★★☆☆ |
| [`examples/shot-lists.md`](examples/shot-lists.md) | サンプル記事3本のショットリスト | ★★☆☆☆ |
| [`../shared/prompt-design-rules.md`](../shared/prompt-design-rules.md) | 画像生成プロンプトの共通設計ルール（注釈上限: 3語/ラベル・5ラベル/枚） | ★★☆☆☆ |

---

### よくある間違いとその回避

| 間違い | 正しい方向 |
|--------|----------|
| ラッコを海・水の中に描く | 純白またはクリーム背景のみ。水・波・魚は禁止 |
| 胸元に何も持たせない | 持ち物が動作と論点を繋ぐ。持ち物なしは「ただの動物絵」 |
| 鮮やかな水色・ターコイズを使う | ミドルグレー・青みのある白・鉛筆グレーの3色以内 |
| ラッコを大きく描きすぎる | 30%以内。物が主役で、ラッコは伴走者 |
| 試作・実験中の動作を描く | 子狸に委ねる。ラッコは静かに整理・内省する存在 |

詳細な失敗例と改善方向は [`references/qa-checklist.md`](references/qa-checklist.md) を参照してください。

---

### 実例を見る

すぐに使える依頼例（日本語の依頼文＋完成英語プロンプト）は [`examples/prompts.md`](examples/prompts.md) を参照してください。記事テーマ別ショットリストは [`examples/shot-lists.md`](examples/shot-lists.md) にあります。

---

## 実行ワークフロー

記事テキスト・URL・Notion内容・テーマを受け取ったとき、以下の順で動く。

### 1. 記事を消化する

渡されたテキスト・URLを読む。以下を抽出する：

- 記事の核心的な主張は何か
- どの段落が「整理・内省・選択・比較」を含むか（整理する・比べる・選ぶ・内省する・積む・向き合う）
- どの段落は実験・試作要素が強く、子狸の方が向くか

ラッコが機能する認知アクション：整理する・比べる・内省する・選ぶ・積む・抱える・向き合う・静かに考える

### 2. ショットリストを先に出す

ユーザーが記事を渡しただけ、または「ショットリスト出して」「どこに入れるか考えて」と言った場合は、まずショットリストを出力する。

各ショットに以下を記載する：

| フィールド | 内容 |
|---|---|
| **配置場所** | どの段落の後か |
| **論点** | 何を図にするか（一文） |
| **なぜ図に向くか** | 文字では伝わりにくい理由 |
| **推奨構図** | Compare / Arrange / Reflection / Holdling / Workflow / Before-After 等 |
| **ラッコの中心動作** | 何を持ち・どの動作状態か（整理中・比較中・選択中・内省中） |
| **注釈の方向性** | ラベルが必要か・何語か |

デフォルト3〜5枚。短い記事は1〜3枚。7枚を超えない。

### 3. 画像を生成する

確認を待たずに、ショットリストの各ショットに対して1枚ずつ直接生成する。

`references/prompt-templates.md` の RK-01〜RK-08 から対応するテンプレートを選び、変数を具体化してからプロンプトを完成させる。

**環境判定（ショットごとに実行）:**

- `image_gen` ツールが使える場合（Codex 環境）: そのまま `image_gen` を呼ぶ
- `image_gen` が使えない場合（Claude Code 環境）: `codex exec` 経由で呼ぶ（ChatGPT Plus 以上のサブスク・`codex login` 済みが前提）

```bash
SAVE_PATH="$(pwd)/outputs/<article-slug>/rakko/<shot-slug>.png" && \
mkdir -p "$(dirname "$SAVE_PATH")" && \
codex exec --sandbox workspace-write --skip-git-repo-check \
  '$imagegen <完成プロンプト>。'"${SAVE_PATH}"' に保存してください。' \
  < /dev/null
```

`codex` コマンドが見つからない場合は `brew install --cask codex && codex login` を促してから再実行する。

生成制約（両環境共通）:
- 1枚1概念を守る。複数ショットを1枚に詰め込まない
- 胸元の持ち物が動作と論点を連動させる（持ち物なし禁止）
- 水・波・海洋要素をプロンプトに含めない（背景は白またはクリーム）
- 1枚ずつ独立して生成する。まとめて1枚に出力しない

### 4. QAチェック

`references/qa-checklist.md` の固有チェックを確認する。特に「海洋的すぎないか」「胸元の持ち物が動作と連動しているか」「試作・実験中の動作を描いていないか」を確認する。問題があれば修正プロンプトを再出力する。

### 5. 保存

workspace内で作業している場合、出力を以下に保存する：

```
outputs/<article-slug>/rakko/
  shotlist.md
  01-<topic-slug>.txt
  02-<topic-slug>.txt
```

---

## 出力フォーマット

**ショットリスト出力時：** 上記テーブル形式で出力 → 確認を待たずにそのまま Step 3 へ進んで `image_gen` で生成する。

**画像生成時：** 1枚ずつ `image_gen` を呼ぶ。生成後にQAチェックを行い、問題があればそのショットだけ再生成する。

長い解説は不要。画像を出すことを優先する。
