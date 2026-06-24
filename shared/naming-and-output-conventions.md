# ABOUTME: 出力ファイルの命名規則とディレクトリ構造。量産時の整理とバリエーション管理を定義する。
# 命名・出力規則

本ドキュメントは、生成した画像ファイル・shot list・関連ドキュメントの命名規則と保存場所を定義します。量産時の整理とバリエーション管理の方法も含みます。

---

## 画像保存先の命名規則

```
outputs/{slug}/{style}/{shot-id}.png
```

**各要素の定義**:
- `outputs/` — すべての生成画像の保存先ルート
- `{slug}` — 記事のslug（後述の命名規則に従う）
- `{style}` — 使用スタイル名（`mame-tengu` / `kodanuki` / `rakko` / `chat-illustrations`）
- `{shot-id}` — shot list で定義した shot ID（`s01`, `s02` ...）

**例**:
```
outputs/2024-05-10-rag-basics/mame-tengu/s01.png
outputs/2024-05-10-rag-basics/mame-tengu/s02.png
outputs/2024-05-10-rag-basics/kodanuki/s03.png
```

---

## shot list の命名規則

```
{slug}-shotlist.md
```

**例**:
```
2024-05-10-rag-basics-shotlist.md
2024-08-22-team-feedback-shotlist.md
2025-01-15-habit-loop-shotlist.md
```

shot list は記事slug と同じディレクトリに置くか、プロジェクト管理用のフォルダにまとめます。

---

## 記事slugの付け方

slug は **日付-キーワード形式** で付けます。

```
YYYY-MM-DD-keyword
```

**ルール**:
- 日付は記事の作成日または公開予定日を使う（`YYYY-MM-DD`形式）
- キーワードは記事の主題を2〜4語で表す英語の小文字、単語間はハイフンで接続
- 日本語タイトルから翻訳する場合は意訳よりも直訳に近い形で

**例**:
| 記事タイトル（日本語） | slug |
|---|---|
| RAGの基本を理解する | `2024-05-10-rag-basics` |
| チームのフィードバック文化をつくる | `2024-08-22-team-feedback` |
| 習慣ループの構造 | `2025-01-15-habit-loop` |
| プロンプトエンジニアリング入門 | `2024-11-03-prompt-engineering-intro` |

---

## 出力ファイル名例

### 例 1: RAG解説記事のまめ天狗挿絵

```
outputs/2024-05-10-rag-basics/mame-tengu/s01.png
outputs/2024-05-10-rag-basics/mame-tengu/s02.png
outputs/2024-05-10-rag-basics/kodanuki/s03.png
```

### 例 2: チームフィードバック記事のチャット挿絵

```
outputs/2024-08-22-team-feedback/chat-illustrations/s01.png
outputs/2024-08-22-team-feedback/chat-illustrations/s02.png
outputs/2024-08-22-team-feedback/rakko/s03.png
```

### 例 3: 習慣ループ記事のラッコ挿絵（バリエーションあり）

```
outputs/2025-01-15-habit-loop/rakko/s01-v1.png
outputs/2025-01-15-habit-loop/rakko/s01-v2.png
outputs/2025-01-15-habit-loop/rakko/s02.png
```

---

## 量産時の整理方法

記事が増えると `outputs/` 内のディレクトリが増えます。以下の構造を基本とします。

```
outputs/
├── 2024-05-10-rag-basics/
│   ├── mame-tengu/
│   │   ├── s01.png
│   │   └── s02.png
│   └── kodanuki/
│       └── s03.png
├── 2024-08-22-team-feedback/
│   ├── chat-illustrations/
│   │   ├── s01.png
│   │   └── s02.png
│   └── rakko/
│       └── s03.png
└── 2025-01-15-habit-loop/
    └── rakko/
        ├── s01.png
        └── s02.png
```

**shot list ファイルの配置先（推奨）**:
```
shot-lists/
├── 2024-05-10-rag-basics-shotlist.md
├── 2024-08-22-team-feedback-shotlist.md
└── 2025-01-15-habit-loop-shotlist.md
```

または、各記事ディレクトリ内に置く場合:
```
outputs/2024-05-10-rag-basics/
├── shotlist.md
├── mame-tengu/
│   ├── s01.png
│   └── s02.png
└── kodanuki/
    └── s03.png
```

どちらの方式でもよいですが、プロジェクト内で統一してください。

---

## バリエーション管理方法

同一 shot のバリエーションが複数ある場合、以下のルールで管理します。

### バージョンサフィックス

```
{shot-id}-v{番号}.png
```

例: `s01-v1.png`, `s01-v2.png`, `s01-v3.png`

バージョン番号は生成順に付けます。意味的な違いをファイル名で表現しようとしない（`s01-darker.png` のような命名は避ける）。

### selected / candidate の分け方

採用済みのファイルと検討中のファイルを区別するには、サブディレクトリで管理します。

```
outputs/2024-05-10-rag-basics/mame-tengu/
├── selected/
│   └── s01.png        # 採用確定
└── candidates/
    ├── s01-v1.png     # 検討中
    ├── s01-v2.png     # 検討中
    └── s01-v3.png     # 検討中
```

採用確定後は `candidates/` から `selected/` にファイルをコピー（またはリネーム）します。`candidates/` は生成後の最終確認まで削除しないでください。

### バリエーション数の目安

- 通常: 1〜2バリエーション（生成のブレを確認する程度）
- 重要な shot（記事の冒頭・最重要概念）: 3〜4バリエーション
- 5つ以上のバリエーションが必要な場合は、プロンプト設計に問題がある可能性が高いです。`qa-global.md` に戻って構図と概念を見直してください。
