---
name: kodanuki
description: 記事やテキストに「試作中・仮説検証・業務改善・変化の途中・PoC実施」が登場する場面で、子狸スタイルの挿絵ショットリストと英語プロンプトを生成する。試行錯誤・実験・スプリント・改善サイクルの記事に対応。ユーザーが記事・URL・テーマを渡したら、ショットリストを先に出し、生成依頼があればプロンプトを生成する。
---

# ABOUTME: 子狸スタイルのSkillエントリーポイント。機械可読トリガーと人間可読ガイドの2部構成。

---

## TRIGGER / ACTIVATION CONDITIONS

Use this skill when:
- The user requests a "子狸" or "kodanuki" style illustration explicitly
- The article theme is one of: PoC execution / business process improvement / hypothesis testing / product prototyping / sprint-based development / experiment-driven iteration / educational improvement / AI product development cycle
- The user requests an illustration of something "in-progress", "being tried", or "not yet complete"
- The shot list includes concepts like: prototyping, testing, iterating, fixing, discovering, trying, changing, improving
- The illustration purpose is to show a process that is actively ongoing — not a completed state
- The requested tone is: experimental / iterative / work-in-progress / hypothesis-driven / hands-on
- The paragraph describes "doing something small first", "testing before committing", "learning by doing", or "failing and trying again"

Do NOT use when:
- The content showcases a completed, polished, or authoritative methodology
- A calm, quiet, observational companion style is requested (use mame-tengu instead)
- Strong emotional expression is the primary goal (grief, celebration, romance)
- Data visualization (charts, graphs, numerical data) is the main goal
- The illustration needs to convey trust, reliability, or established authority
- The article tone is reflective, poetic, or introspective without action (use mame-tengu instead)
- The user requests a different style from this library (mame-tengu / rakko / chat-illustrations)

---

## 子狸スタイル 使い方ガイド

このガイドは3〜5分で読めるよう設計されています。子狸スタイルで挿絵を作る際の全体像を掴んでから、各リファレンスファイルに進んでください。

---

### 子狸とはどんなキャラクターか

子狸は「小さな実験者・試作する相棒・仮説検証の象徴」です。答えを持っていない。完成品も持っていない。今まさに試みている途中の存在として読者の横に立ちます。丸い顔、ふわっとした尻尾、点の目。「化ける」能力は試行錯誤・視点変化の象徴であり、欺きではありません。

**子狸が最も輝く場面**: PoC実施中・業務改善の途中・仮説を試している瞬間・失敗から学んでいる過程・スプリントの中

---

### どんな記事に使うか

以下のテーマと深い親和性があります:

- **PoC・プロトタイプ**: 試作の流れ・PoCの進め方・実証実験の設計
- **業務改善**: まず1つ変える・小さく始める・改善サイクル
- **仮説検証**: A/Bテスト・試行と観察・フィードバックループ
- **AIプロダクト開発**: スプリント・試作・ユーザーテスト・反復改善
- **教育改善**: 授業実験・カリキュラム改善・学習サイクル
- **チームの試行実験**: 新しいやり方を小さく試す・チームでPoC

---

### 3ステップで使い始める

**Step 1: キャラの動作状態と持ち物を確認する**

→ [`references/character-rules.md`](references/character-rules.md)

段落の中心動詞（試す・変える・改善する・発見する）から、子狸の動作状態（試作中・実験中・失敗直後・改善中）と持ち物を1つ選びます。「化ける」を使う場合は葉っぱ。

**Step 2: 構図パターンを選ぶ**

→ [`references/composition-patterns.md`](references/composition-patterns.md)

8つのパターンから段落の論点に対応するものを1つ選びます。子狸は「途中感」があるパターン（Loop・Workflow・Before/After中間・Ladder途中）が最も機能します。

**Step 3: テンプレートにあてはめてプロンプトを作る**

→ [`references/prompt-templates.md`](references/prompt-templates.md)

KD-01〜KD-08から対応するテンプレートを選び、変数を埋めます。生成後に [`references/qa-checklist.md`](references/qa-checklist.md) の共通QA＋子狸固有QAでチェックします。特に「試作感が出ているか」「"化ける"が誤解されていないか」を必ず確認します。

---

### スタイルの核を一文で

「子狸は答えを持っていない。今まさに試みている途中の姿だけを描く。」

---

### 各ファイルの役割

| ファイル | 役割 | 最初に読む優先度 |
|---------|------|----------------|
| [`references/style-dna.md`](references/style-dna.md) | スタイルの核・色・試作感の表現方法・用途定義 | ★★★★★ |
| [`references/character-rules.md`](references/character-rules.md) | キャラ造形・持ち物・動作状態・尻尾・禁止事項 | ★★★★★ |
| [`references/composition-patterns.md`](references/composition-patterns.md) | 構図パターンの選び方（途中感・進行感を中心に） | ★★★★☆ |
| [`references/prompt-templates.md`](references/prompt-templates.md) | 英語プロンプトのテンプレート集 KD-01〜KD-08 | ★★★★☆ |
| [`references/qa-checklist.md`](references/qa-checklist.md) | 生成後のQA確認リスト（試作感・化けるチェック含む） | ★★★☆☆ |
| [`examples/prompts.md`](examples/prompts.md) | 実際の依頼例10本以上 | ★★★☆☆ |
| [`examples/shot-lists.md`](examples/shot-lists.md) | サンプル記事3本のショットリスト | ★★☆☆☆ |
| [`../shared/prompt-design-rules.md`](../shared/prompt-design-rules.md) | 画像生成プロンプトの共通設計ルール（注釈上限: 3語/ラベル・5ラベル/枚） | ★★☆☆☆ |

---

### よくある間違いとその回避

| 間違い | 正しい方向 |
|--------|----------|
| 子狸に完成品を持たせる | 試作中・仮組み中の姿勢に留める |
| 「化ける」をネガティブに使う | 葉っぱ＝変化の試みの手前・視点転換の象徴 |
| きれいな直線矢印の図に配置する | 点線・走り書き・散らばり要素で試作感を出す |
| かわいらしい色使いにする | 土色・薄茶・鉛筆グレーの3色以内 |
| 本文と無関係に狸を置く | 子狸の動作動詞が段落と対応しない場合は使わない |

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
- どの段落が「変化・試行・途中感」を含むか（実験する・試す・失敗する・改善する・変わる・発見する）
- どの段落は完成形を示しており、子狸より別スタイルが向くか

子狸が機能する認知アクション：試す・変える・試作する・仮説を立てる・失敗から学ぶ・少しずつ改善する・化ける（視点を変える）

### 2. ショットリストを先に出す

ユーザーが記事を渡しただけ、または「ショットリスト出して」「どこに入れるか考えて」と言った場合は、まずショットリストを出力する。

各ショットに以下を記載する：

| フィールド | 内容 |
|---|---|
| **配置場所** | どの段落の後か |
| **論点** | 何を図にするか（一文） |
| **なぜ図に向くか** | 文字では伝わりにくい理由 |
| **推奨構図** | Loop / Before-After / Workflow / Ladder / Metaphor 等 |
| **子狸の中心動作** | 何を持ち・どの動作状態か（試作中・実験中・失敗直後・改善中） |
| **注釈の方向性** | ラベルが必要か・何語か |

デフォルト3〜5枚。短い記事は1〜3枚。7枚を超えない。

### 3. 画像を生成する

確認を待たずに、ショットリストの各ショットに対して1枚ずつ直接生成する。

`references/prompt-templates.md` の KD-01〜KD-08 から対応するテンプレートを選び、変数を具体化してからプロンプトを完成させる。

**環境判定（ショットごとに実行）:**

- `image_gen` ツールが使える場合（Codex 環境）: そのまま `image_gen` を呼ぶ
- `image_gen` が使えない場合（Claude Code 環境）: `codex exec` 経由で呼ぶ（ChatGPT Plus 以上のサブスク・`codex login` 済みが前提）

```bash
SAVE_PATH="$(pwd)/outputs/<article-slug>/kodanuki/<shot-slug>.png" && \
mkdir -p "$(dirname "$SAVE_PATH")" && \
codex exec --sandbox workspace-write --skip-git-repo-check \
  '$imagegen <完成プロンプト>。'"${SAVE_PATH}"' に保存してください。' \
  < /dev/null
```

`codex` コマンドが見つからない場合は `brew install --cask codex && codex login` を促してから再実行する。

生成制約（両環境共通）:
- 1枚1概念を守る。複数ショットを1枚に詰め込まない
- 試作感・未完成感を必ず出す（点線・走り書き・散らばり要素）
- 「化ける」を使う場合は葉っぱをプロンプトに含める
- 1枚ずつ独立して生成する。まとめて1枚に出力しない

### 4. QAチェック

`references/qa-checklist.md` の固有チェックを確認する。特に「試作感が出ているか」「"化ける"が誤解されていないか」「完成品を持たせていないか」を確認する。問題があれば修正プロンプトを再出力する。

### 5. 保存

workspace内で作業している場合、出力を以下に保存する：

```
outputs/<article-slug>/kodanuki/
  shotlist.md
  01-<topic-slug>.txt
  02-<topic-slug>.txt
```

---

## 出力フォーマット

**ショットリスト出力時：** 上記テーブル形式で出力 → 確認を待たずにそのまま Step 3 へ進んで `image_gen` で生成する。

**画像生成時：** 1枚ずつ `image_gen` を呼ぶ。生成後にQAチェックを行い、問題があればそのショットだけ再生成する。

長い解説は不要。画像を出すことを優先する。
