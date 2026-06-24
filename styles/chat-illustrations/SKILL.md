---
name: chat-illustrations
description: 記事やテキストに「会話・対話・フィードバック・認識のすれ違い・AIとの対話」が登場する場面で、チャット挿絵スタイルのショットリストと英語プロンプトを生成する。コーチング・教育・AIダイアログ・チームコミュニケーションの記事に対応。ユーザーが記事・URL・テーマを渡したら、ショットリストを先に出し、生成依頼があればプロンプトを生成する。必ず5つのブランドセーフキーワードを含める。
---

# ABOUTME: チャット挿絵スタイルのSkillエントリーポイント。機械可読トリガーと人間可読ガイドの2部構成。

---

## TRIGGER / ACTIVATION CONDITIONS

Use this skill when:
- The user requests a "チャット挿絵" or "chat-illustrations" style illustration explicitly
- The article theme is one of: coaching conversations / teacher-student dynamics / classroom interactions / AI dialogue / team misalignment / customer support / feedback giving and receiving
- The user wants to show a conversation between two parties where a shift in understanding or emotion is key
- The shot list includes moments like: realization through dialogue / a question that changed everything / a moment of misalignment / receiving difficult feedback / AI asking a clarifying question
- The illustration purpose is to represent interpersonal communication, the exchange of ideas, or the emotional arc of a conversation
- The requested tone is: empathic / relational / psychologically nuanced / conversational

Do NOT use when:
- The content requires a workflow, system architecture, or process diagram (use まめ天狗)
- A character-driven or cute mascot illustration is needed (use 子狸 or ラッコ)
- Data visualization, charts, or numerical comparisons are the main goal
- The article does not involve conversation or dialogue as a central concept
- A colorful, expressive, or highly narrative illustration style is explicitly requested
- The user requests a different style from this library (mame-tengu / kodanuki / rakko)

---

## チャット挿絵スタイル 使い方ガイド

このガイドは3〜5分で読めるよう設計されています。チャット挿絵スタイルで挿絵を作る際の全体像を掴んでから、各リファレンスファイルに進んでください。

---

### チャット挿絵とはどんなスタイルか

チャット挿絵は「会話という形式が感情・認識・心理変化を直接見せる」という発想に基づく手描き風イラストスタイルです。実在するメッセージアプリのコピーではなく、会話の本質（吹き出し・配置・形の変化）だけを抽出した「架空のチャット画面のスケッチ」として機能します。

主役は「誰が何を言ったか」ではなく「吹き出しの形と配置がどう変わったか」です。感情・トーンの変化は文字量ではなく構造で伝えます。

**チャット挿絵が最も輝く場面**: 一言で何かが変わった瞬間・すれ違いが見えた瞬間・フィードバックを受け取った瞬間・AIの問いが人間を動かした瞬間

---

### どんな記事に使うか

以下のテーマと深い親和性があります:

- **コーチング**: 問いかけと気づきの往復、問い直しの瞬間
- **教師と生徒**: 関係性の中での発見、教える側が学ぶ逆転
- **親と教室**: 先生と保護者・子どもの対話の可視化
- **AIとの対話**: 人間とAIの対話で起きる認識変化・問いの深化
- **チーム内認識ずれ**: 同じ言葉の前提が違うことで起きる断絶
- **顧客サポート**: 不満→理解への会話の弧
- **フィードバック**: 送る側と受け取る側の非対称な心理状態

---

### 3ステップで使い始める

**Step 1: UIルールとスタイルDNAを確認する**

→ [`references/ui-rules.md`](references/ui-rules.md)
→ [`references/style-dna.md`](references/style-dna.md)

吹き出しの形状ルール・アバター設計・ブランド模倣回避のチェックリストを確認します。特にブランド模倣回避チェックリストは生成前後に必ず確認します。

**Step 2: 構図パターンを選ぶ**

→ [`references/composition-patterns.md`](references/composition-patterns.md)

8つのパターンから「この会話のどの瞬間を切り取るか」に対応するものを1つ選びます。「この段落で見せたい感情変化は何か」を問いかけると選びやすくなります。

**Step 3: テンプレートにあてはめてプロンプトを作る**

→ [`references/prompt-templates.md`](references/prompt-templates.md)

CH-01〜CH-10から対応するテンプレートを選び、変数を埋めます。5つのブランドセーフキーワードが含まれているかを必ず確認します。生成後に [`references/qa-checklist.md`](references/qa-checklist.md) でQAを行います。

---

### スタイルの核を一文で

「チャット挿絵は、たった一言が会話を変えた瞬間を、吹き出しの形として見せる。」

---

### 各ファイルの役割

| ファイル | 役割 | 最初に読む優先度 |
|---------|------|----------------|
| [`references/style-dna.md`](references/style-dna.md) | スタイルの核・色・背景・用途・NG例 | ★★★★★ |
| [`references/ui-rules.md`](references/ui-rules.md) | 吹き出し・アバター・省略ルール・ブランド回避 | ★★★★★ |
| [`references/composition-patterns.md`](references/composition-patterns.md) | 構図パターンの選び方（8パターン） | ★★★★☆ |
| [`references/prompt-templates.md`](references/prompt-templates.md) | 英語プロンプトのテンプレート集（CH-01〜CH-10） | ★★★★☆ |
| [`references/qa-checklist.md`](references/qa-checklist.md) | 生成後のQA確認リスト（11項目＋失敗例6例） | ★★★☆☆ |
| [`examples/prompts.md`](examples/prompts.md) | 実際の依頼例10本以上 | ★★★☆☆ |
| [`examples/shot-lists.md`](examples/shot-lists.md) | サンプル記事3本のショットリスト | ★★☆☆☆ |
| [`../shared/prompt-design-rules.md`](../shared/prompt-design-rules.md) | 画像生成プロンプトの共通設計ルール（注釈上限: 3語/ラベル・5ラベル/枚） | ★★☆☆☆ |

---

### よくある間違いとその回避

| 間違い | 正しい方向 |
|--------|----------|
| 実在アプリのUIを参照したプロンプトを使う | `original bubble design, no real app UI` を必ずつける |
| 発話数が4以上になる | 転換点の1〜2発話に絞る。残りは本文の仕事 |
| 全吹き出しが同じ形・大きさ | 感情変化を表す発話の吹き出し形状を明示的に変える |
| 吹き出しに長文テキストを入れる | 最大3語。文脈は本文に委ねる |
| アバターに写実的な顔を描く | `simple circular avatars, no faces` を追加 |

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
- どの段落が「会話・対話・フィードバック・認識のすれ違い」を含むか
- どの会話シーンが「一言で何かが変わった瞬間」として切り取れるか

チャット挿絵が機能する認知アクション：問いかける・答える・受け取る・すれ違う・気づく・変わる・フィードバックを渡す

### 2. ショットリストを先に出す

ユーザーが記事を渡しただけ、または「ショットリスト出して」「どこに入れるか考えて」と言った場合は、まずショットリストを出力する。

各ショットに以下を記載する：

| フィールド | 内容 |
|---|---|
| **配置場所** | どの段落の後か |
| **論点** | 何を図にするか（一文） |
| **なぜ図に向くか** | 文字では伝わりにくい理由 |
| **推奨構図** | Dialogue-Shift / Misalignment / Question-Moment / Feedback-Arc / AI-Turn 等 |
| **吹き出しの変化** | どの吹き出しが変形・拡大・縮小するか |
| **注釈の方向性** | ラベルが必要か・何語か |

デフォルト2〜4枚。発話は1〜2往復に絞る。

### 3. 画像を生成する

確認を待たずに、ショットリストの各ショットに対して1枚ずつ直接生成する。

`references/prompt-templates.md` の CH-01〜CH-10 から対応するテンプレートを選び、変数を具体化してからプロンプトを完成させる。

**ブランドセーフ必須キーワード（全プロンプトに必ず含める）:**
- `original bubble design`
- `no brand logos`
- `no real app UI`
- `hand-drawn chat illustration`
- `fictional messenger style`

これら5語が含まれていないプロンプトで生成ツールを呼ばない。

**環境判定（ショットごとに実行）:**

- `image_gen` ツールが使える場合（Codex 環境）: そのまま `image_gen` を呼ぶ
- `image_gen` が使えない場合（Claude Code 環境）: `codex exec` 経由で呼ぶ（ChatGPT Plus 以上のサブスク・`codex login` 済みが前提）

```bash
SAVE_PATH="$(pwd)/outputs/<article-slug>/chat-illustrations/<shot-slug>.png" && \
mkdir -p "$(dirname "$SAVE_PATH")" && \
codex exec --sandbox workspace-write --skip-git-repo-check \
  '$imagegen <完成プロンプト>。'"${SAVE_PATH}"' に保存してください。' \
  < /dev/null
```

`codex` コマンドが見つからない場合は `brew install --cask codex && codex login` を促してから再実行する。

生成制約（両環境共通）:
- 1枚1シーン（1往復）を守る。複数シーンを1枚に詰め込まない
- アバターは `simple circular avatars, no faces` を付ける
- 吹き出しテキストは最大3語
- 1枚ずつ独立して生成する。まとめて1枚に出力しない

### 4. QAチェック

`references/qa-checklist.md` の固有チェックを確認する。特に「5つのブランドセーフキーワードが全て入っているか」「実在アプリのUIを連想させる要素がないか」「吹き出しテキストが3語以内か」を確認する。問題があれば修正プロンプトを再出力する。

### 5. 保存

workspace内で作業している場合、出力を以下に保存する：

```
outputs/<article-slug>/chat-illustrations/
  shotlist.md
  01-<topic-slug>.txt
  02-<topic-slug>.txt
```

---

## 出力フォーマット

**ショットリスト出力時：** 上記テーブル形式で出力 → 確認を待たずにそのまま Step 3 へ進んで `image_gen` で生成する。

**画像生成時：** 1枚ずつ `image_gen` を呼ぶ。ブランドセーフ5語チェック後に生成。問題があればそのショットだけ再生成する。

長い解説は不要。画像を出すことを優先する。
