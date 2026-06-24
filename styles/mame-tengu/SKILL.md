---
name: mame-tengu
description: 記事やテキストに「観察・整理・構造の案内・概念の比喩化」が必要な場面で、まめ天狗スタイルの挿絵ショットリストと英語プロンプトを生成する。AIエージェント・教育・ソフトウェア設計・プロダクト改善・チーム運営・思考整理・詩的エッセイの記事に対応。ユーザーが記事・URL・テーマを渡したら、ショットリストを先に出し、生成依頼があればプロンプトを生成する。
---

# ABOUTME: まめ天狗スタイルのSkillエントリーポイント。機械可読トリガーと人間可読ガイドの2部構成。

---

## TRIGGER / ACTIVATION CONDITIONS

Use this skill when:
- The user requests a "まめ天狗" style illustration explicitly
- The article theme is one of: AI agents / AI automation / education / learning design / software architecture / product improvement / team operations / thought organization / introspective essay
- The user requests a "観察者" (observer) or "伴走者" (companion) style character for the illustration
- The shot list includes concepts like: observing, annotating, organizing, fixing, tracing, measuring, guiding, connecting
- The illustration purpose is to explain a process, structure, comparison, or concept — not to evoke strong emotion
- The requested tone is: calm / craftsman-like / methodical / quiet / analytical

Do NOT use when:
- The content requires emotional expression as the primary focus (grief, excitement, romance, celebration)
- A colorful, vibrant, or expressive illustration style is explicitly requested
- Data visualization (charts, graphs, numerical data) is the main goal
- The illustration needs a "cute mascot" feel or child-friendly character
- The article theme is strongly narrative or emotional storytelling
- The user requests a different style from this library (kodanuki / rakko / chat-illustrations)

---

## まめ天狗スタイル 使い方ガイド

このガイドは3〜5分で読めるよう設計されています。まめ天狗スタイルで挿絵を作る際の全体像を掴んでから、各リファレンスファイルに進んでください。

---

### まめ天狗とはどんなキャラクターか

まめ天狗は「小さな観察者・伴走者・職人的な相棒」です。先生ぶらず、目立ちすぎず、静かに観察し、整理し、読者の横に立って概念を手渡します。丸い頭、小さなくちばし、短い羽織、点の目。感情を「演じる」のではなく「滲ませる」存在です。

**まめ天狗が最も輝く場面**: 仕組みを説明する・工程を案内する・概念を比喩に変換する・複数の選択肢を整理する

---

### どんな記事に使うか

以下のテーマと深い親和性があります:

- **AIエージェント・自動化**: タスク分解・ワークフロー・ループの図解
- **ソフトウェア設計**: アーキテクチャ概念・インターフェース・構造の説明
- **教育・学習設計**: 段階的な習熟・ロードマップ・問いの立て方
- **プロダクト改善**: Before/After・修正プロセス・品質チェック
- **チーム運営**: 役割分担・認識の整理・フロー改善
- **思考整理・詩的エッセイ**: 静かな伴走・余白のある哲学的図

---

### 3ステップで使い始める

**Step 1: キャラ定義と持ち物を確認する**

→ [`references/character-rules.md`](references/character-rules.md)

まめ天狗のシルエット・持ち物選択ルール・禁止事項を確認します。段落の文脈（分析中・修正中・整理中）から持ち物を1つ選びます。

**Step 2: 構図パターンを選ぶ**

→ [`references/composition-patterns.md`](references/composition-patterns.md)

8つのパターンから段落の論点に対応するものを1つ選びます。「この段落の中心動詞は何か」を問いかけると選びやすくなります。

**Step 3: テンプレートにあてはめてプロンプトを作る**

→ [`references/prompt-templates.md`](references/prompt-templates.md)

MT-01〜MT-10から対応するテンプレートを選び、変数を埋めます。生成後に [`references/qa-checklist.md`](references/qa-checklist.md) の共通QA＋まめ天狗固有QAでチェックします。

---

### スタイルの核を一文で

「まめ天狗は静かに案内するだけ。答えを読者が見つけるための余白を守ること。」

---

### 各ファイルの役割

| ファイル | 役割 | 最初に読む優先度 |
|---------|------|----------------|
| [`references/style-dna.md`](references/style-dna.md) | スタイルの核・色・背景・用途の定義 | ★★★★★ |
| [`references/character-rules.md`](references/character-rules.md) | キャラ造形・持ち物・姿勢・禁止事項 | ★★★★★ |
| [`references/composition-patterns.md`](references/composition-patterns.md) | 構図パターンの選び方 | ★★★★☆ |
| [`references/prompt-templates.md`](references/prompt-templates.md) | 英語プロンプトのテンプレート集 | ★★★★☆ |
| [`references/qa-checklist.md`](references/qa-checklist.md) | 生成後のQA確認リスト | ★★★☆☆ |
| [`examples/prompts.md`](examples/prompts.md) | 実際の依頼例10本以上 | ★★★☆☆ |
| [`examples/shot-lists.md`](examples/shot-lists.md) | サンプル記事のショットリスト | ★★☆☆☆ |
| [`../shared/prompt-design-rules.md`](../shared/prompt-design-rules.md) | 画像生成プロンプトの共通設計ルール（注釈上限: 3語/ラベル・5ラベル/枚） | ★★☆☆☆ |

---

### よくある間違いとその回避

| 間違い | 正しい方向 |
|--------|----------|
| まめ天狗を大きく中央に描く | 占有率15〜30%。余白を守る |
| 感情的なポーズを取らせる | 観察・指示・手渡しの動作に限定 |
| 吹き出しでしゃべらせる | まめ天狗は言葉を発しない |
| 背景に場所を描く | 純白背景を守る |
| 複数の持ち物を持たせる | 1つの持ち物＝1つの文脈 |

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
- どの段落が「認知アクション」を含むか（仕組みを説明する・工程を示す・概念を比べる・変化を示す・論点を整理する）
- どの段落は文字で十分で、図にしない方がいいか

まめ天狗が機能する認知アクション：観察する・整理する・測る・繋ぐ・案内する・修正する・並べる・記録する

### 2. ショットリストを先に出す

ユーザーが記事を渡しただけ、または「ショットリスト出して」「どこに入れるか考えて」と言った場合は、まずショットリストを出力する。

各ショットに以下を記載する：

| フィールド | 内容 |
|---|---|
| **配置場所** | どの段落の後か |
| **論点** | 何を図にするか（一文） |
| **なぜ図に向くか** | 文字では伝わりにくい理由 |
| **推奨構図** | Workflow / Before-After / Map / Bridge / Compare / Metaphor 等 |
| **まめ天狗の中心動作** | 何を持ち・何をしているか |
| **注釈の方向性** | ラベルが必要か・何語か |

デフォルト3〜5枚。短い記事は1〜3枚。7枚を超えない。

### 3. 画像を生成する

確認を待たずに、ショットリストの各ショットに対して1枚ずつ直接生成する。

`references/prompt-templates.md` の MT-01〜MT-10 から対応するテンプレートを選び、変数を具体化してからプロンプトを完成させる。

**環境判定（ショットごとに実行）:**

- `image_gen` ツールが使える場合（Codex 環境）: そのまま `image_gen` を呼ぶ
- `image_gen` が使えない場合（Claude Code 環境）: `codex exec` 経由で呼ぶ（ChatGPT Plus 以上のサブスク・`codex login` 済みが前提）

```bash
SAVE_PATH="$(pwd)/outputs/<article-slug>/mame-tengu/<shot-slug>.png" && \
mkdir -p "$(dirname "$SAVE_PATH")" && \
codex exec --sandbox workspace-write --skip-git-repo-check \
  '$imagegen <完成プロンプト>。'"${SAVE_PATH}"' に保存してください。' \
  < /dev/null
```

`codex` コマンドが見つからない場合は `brew install --cask codex && codex login` を促してから再実行する。

生成制約（両環境共通）:
- 1枚1概念を守る。複数ショットを1枚に詰め込まない
- まめ天狗の占有率は15〜30%。余白を守る
- 1枚ずつ独立して生成する。まとめて1枚に出力しない

### 4. QAチェック

`references/qa-checklist.md` の固有チェックを確認する。特に「まめ天狗が中心動作をしているか」「ヒーロー化していないか」「吹き出しで喋っていないか」を確認する。問題があれば修正プロンプトを再出力する。

### 5. 保存

workspace内で作業している場合、出力を以下に保存する：

```
outputs/<article-slug>/mame-tengu/
  shotlist.md
  01-<topic-slug>.txt
  02-<topic-slug>.txt
```

---

## 出力フォーマット

**ショットリスト出力時：** 上記テーブル形式で出力 → 確認を待たずにそのまま Step 3 へ進んで `image_gen` で生成する。

**画像生成時：** 1枚ずつ `image_gen` を呼ぶ。生成後にQAチェックを行い、問題があればそのショットだけ再生成する。

長い解説は不要。画像を出すことを優先する。
