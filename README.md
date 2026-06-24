# handdrawn-illustration-skills

手描き風キャラクターによるAI記事挿絵スキル集。日本語ブログ・Notionドキュメント・教育/AI/プロダクト系記事に使う4スタイルのキャラクター定義と、画像自動生成ワークフローをまとめたモノレポです。

---

## できること

記事URL・テキスト・テーマを Claude Code に渡すだけで、4スタイルの手描き挿絵を `outputs/` に自動生成します。

```
記事を渡す → ショットリスト自動生成 → 画像生成（codex exec） → outputs/ に保存
```

**実際の出力例:**

```
outputs/
└── ethlabs-ef-restructuring/   ← Ethereum Foundation 再編記事
    ├── mame-tengu/             (3枚)
    ├── kodanuki/               (3枚)
    ├── rakko/                  (3枚)
    └── chat-illustrations/     (2枚)
```

---

## 4スタイル一覧

| スタイル | フォルダ | 役割 | 向いているシーン |
|---------|---------|------|----------------|
| **まめ天狗** | `styles/mame-tengu/` | 観察・整理・構造案内 | 技術解説、仕組み図解、アーキテクチャ紹介 |
| **子狸** | `styles/kodanuki/` | 試作・実験・PoC途中 | 実装ログ、改善サイクル、試行錯誤記事 |
| **ラッコ** | `styles/rakko/` | 整理・比較・内省 | まとめ記事、振り返り、選択肢の比較 |
| **チャット挿絵** | `styles/chat-illustrations/` | 会話・対話・フィードバック | Q&A、フィードバック場面、AIとの対話 |

スタイル選定のフローチャートは [docs/style-selection-guide.md](docs/style-selection-guide.md) を参照してください。

---

## 前提条件

- **Claude Code** （スキル呼び出しに使用）
- **ChatGPT Plus 以上のサブスクリプション** （画像生成に使用）
- **Codex CLI** のインストールと `codex login` 済み

```bash
# Codex CLI のインストール（未インストールの場合）
brew install --cask codex
codex login
```

---

## セットアップ

### 1. リポジトリをクローン

```bash
git clone https://github.com/your-org/handdrawn-illustration-skills.git
cd handdrawn-illustration-skills
```

### 2. スキルを Claude Code に登録

```bash
# スキルディレクトリを作成
mkdir -p ~/.claude-chibatech/skills

# 4スタイルをシンボリックリンクで登録
ln -s "$(pwd)/styles/mame-tengu"        ~/.claude/skills/mame-tengu
ln -s "$(pwd)/styles/kodanuki"          ~/.claude/skills/kodanuki
ln -s "$(pwd)/styles/rakko"             ~/.claude/skills/rakko
ln -s "$(pwd)/styles/chat-illustrations" ~/.claude/skills/chat-illustrations
```

登録後、Claude Code を再起動するとスキルが読み込まれます。

---

## 使い方

### 基本：記事を渡すだけ

Claude Code のセッションで記事URLまたはテキストを渡します。スキルが自動的に起動します。

```
このURLの記事で全スタイルの挿絵を作って。
https://example.com/article
```

Claude Code が以下を自動で実行します：

1. 記事を読んで論点を抽出
2. 各スタイルのショットリストを生成
3. `codex exec` で画像を生成
4. `outputs/<article-slug>/<style>/` に保存

### スタイルを指定して呼び出す

特定スタイルだけ使いたい場合は、スキル名を明示します。

```
まめ天狗スタイルでこの記事の挿絵を作って。
【記事テキスト or URL】
```

### ショットリストだけ出す

画像生成前に構成を確認したい場合：

```
ラッコスタイルでショットリストだけ出して。
【記事テキスト】
```

---

## 画像生成の仕組み

画像生成は内部で以下のコマンドを実行しています。Claude Code 環境では `image_gen` ツールが使えないため、`codex exec` 経由で ChatGPT の画像生成機能を呼び出します。

```bash
SAVE_PATH="$(pwd)/outputs/<article-slug>/<style>/<shot-slug>.png" && \
mkdir -p "$(dirname "$SAVE_PATH")" && \
codex exec --sandbox workspace-write --skip-git-repo-check \
  '$imagegen <プロンプト>。'"${SAVE_PATH}"' に保存してください。' \
  < /dev/null
```

Codex 環境（Codex CLI から直接呼び出す場合）では、`$imagegen` ツールが直接呼ばれます。SKILL.md が環境を自動判定して切り替えます。

---

## リポジトリ構成

```
handdrawn-illustration-skills/
├── README.md                      ← このファイル
├── styles/
│   ├── mame-tengu/
│   │   ├── SKILL.md               ← スキル定義（トリガー条件＋実行ワークフロー）
│   │   ├── README.md              ← 人間向けガイド
│   │   └── references/            ← キャラ定義・構図・プロンプトテンプレート・QA
│   ├── kodanuki/                  ← 同構成
│   ├── rakko/                     ← 同構成
│   └── chat-illustrations/        ← 同構成
├── shared/
│   └── prompt-design-rules.md     ← 全スタイル共通のプロンプト設計ルール
├── docs/
│   └── style-selection-guide.md   ← スタイル選定フローチャート
├── examples/                      ← 横断的なサンプル
└── outputs/                       ← 生成済み画像の保存先（git管理外）
```

---

## 各スタイルへの導線

- [まめ天狗スタイル](styles/mame-tengu/README.md) — 観察・整理・構造案内
- [子狸スタイル](styles/kodanuki/README.md) — 試作・実験・PoC途中
- [ラッコスタイル](styles/rakko/README.md) — 整理・比較・内省
- [チャット挿絵スタイル](styles/chat-illustrations/README.md) — 会話・対話・フィードバック

---

## 自動化できること／人間が判断すること

**Claude Code が自動化できること:**
- 記事からショットリストの生成
- SKILL.md テンプレートに基づくプロンプト構築
- 全スタイルの画像を `outputs/` へ一括生成

**人間が確認すること:**
- どのスタイルを記事に使うかの最終決定
- 生成画像が記事のトーンと合っているかの確認
- 公開前の品質確認（視覚的な混雑、情報過多がないか）

---

## 注意事項

- **著作権** — 定義するキャラクターは独自創作です。既存キャラクター・企業マスコットとの類似が生じないようにプロンプトを使用してください。
- **ブランドUIの模倣禁止** — 実在する企業のロゴ・UIデザインを挿絵に含めないでください。チャット挿絵スタイルは `original bubble design, no brand logos, no real app UI` を必ず含めます。
- **情報過多への注意** — 1枚の挿絵の注釈は5ラベル・1ラベル3語以内を守ってください（全スタイル共通ルール）。
- **商用利用** — 生成画像の商用利用は、使用している画像生成AIサービスの利用規約を確認してください。本リポジトリはプロンプト定義のみを提供します。
- **Usage Limit** — ChatGPT Plus には月次の画像生成上限があります。上限に達した場合はリセット後に再実行してください。
