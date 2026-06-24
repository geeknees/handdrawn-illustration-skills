# ABOUTME: チャット挿絵スタイルの入口。初めて使う人が3分で使い始められる概要ガイド。
# チャット挿絵スタイル

チャット挿絵は「会話という形式を使って感情・認識・心理変化を1枚で見せる」手描き風イラストスタイルです。実在するメッセージアプリのUIを再現するのではなく、吹き出し・配置・形の変化だけを使って「会話の本質的な瞬間」をスケッチとして表現します。コーチング・教育・AI対話・チームコミュニケーション・フィードバックをテーマにした記事の挿絵に最も向いています。

**重要**: このスタイルはオリジナルデザインです。LINE・WhatsApp・iMessage等の実在アプリのコピーではありません。架空の「会話インスパイアド」デザインとして常に設計してください。

---

## いつ使うか

以下のいずれかに当てはまる場合に選んでください:

- 記事テーマが「会話・対話・コミュニケーション」を中心に持つ
- 「一言で何かが変わった」「すれ違いが起きた」「気づきの瞬間があった」場面を図にしたい
- 感情・認識・トーンの変化を視覚化したい
- 2者間の会話を通じて論点を伝えたい記事である

**向かない場合**: 工程・フロー・アーキテクチャの説明 / データビジュアライゼーション / 感情表現のないプロセス説明 / 1人称の静かな内省（その場合はまめ天狗の方が向く）

---

## 使い方（3ステップ）

### Step 1: UIルールを確認し、ブランド回避を念頭に置く

[`references/ui-rules.md`](references/ui-rules.md) の「吹き出しの形状ルール」と「ブランド模倣回避チェックリスト」を確認します。プロンプト作成前に5つのブランドセーフキーワード（`original bubble design` / `no brand logos` / `no real app UI` / `hand-drawn chat illustration` / `fictional messenger style`）を手元に用意します。

### Step 2: 「会話のどの瞬間を切り取るか」を決め、構図パターンを選ぶ

[`references/composition-patterns.md`](references/composition-patterns.md) から段落の「中心的な会話の動き」に対応するパターンを1つ選びます（例: 気づきが起きた→転換点の瞬間、すれ違いを見せたい→すれ違い・認識のずれ）。

### Step 3: テンプレートでプロンプトを作り、QAで確認する

[`references/prompt-templates.md`](references/prompt-templates.md) の対応テンプレート（CH-01〜CH-10）に変数を埋め、英語プロンプトを完成させます。生成後は [`references/qa-checklist.md`](references/qa-checklist.md) でブランド模倣・発話数・感情変化の3点を必ず確認します。

---

## ファイル構成と各ファイルの役割

```
styles/chat-illustrations/
├── README.md                          ← 今読んでいるファイル（最初に読む）
├── SKILL.md                           ← トリガー条件と使い方ガイド（機械・人間両対応）
├── references/
│   ├── style-dna.md                   ← スタイルの核・色・背景・用途・NG例
│   ├── ui-rules.md                    ← 吹き出し・アバター・省略ルール・ブランド模倣回避
│   ├── composition-patterns.md        ← 会話形式に特有の8構図パターン
│   ├── prompt-templates.md            ← 英語プロンプトテンプレート CH-01〜CH-10
│   └── qa-checklist.md               ← 生成後QA（11項目＋失敗例6例）
└── examples/
    ├── prompts.md                     ← 実際の依頼例10本以上
    └── shot-lists.md                  ← サンプル記事3本のショットリスト
```

---

## オリジナルUIデザインについての重要な注意

チャット挿絵スタイルは、メッセージアプリの「体験」（会話・吹き出し・感情変化）からインスピレーションを得ていますが、いかなる実在アプリのデザインも模倣しません。

- LINEのグリーン・WhatsAppのUI・iMessageのバブルは使用禁止
- 既読マーク・タイムスタンプ・通知バッジはすべて省略
- アバターはシンプルな円形のみ（写実的な顔・ブランドキャラクター禁止）
- 吹き出しの形・色は架空のオリジナルデザイン

プロンプトには必ず `original bubble design, no brand logos, no real app UI, fictional messenger style` を含めること。

---

## 最初に読むファイル

1. **このREADME.md** — 全体像の把握（今読んでいます）
2. **`references/ui-rules.md`** — ブランド模倣回避ルールの確認（最優先）
3. **`references/style-dna.md`** — スタイルの核と使用ルールの確認
4. **`references/prompt-templates.md`** — テンプレートで即作成開始

実例から入りたい場合は **`examples/prompts.md`** を先に読むことも有効です。
