# ABOUTME: まめ天狗スタイルの入口。初めて使う人が3分で使い始められる概要ガイド。
# まめ天狗スタイル

まめ天狗は「小さな観察者・伴走者・職人的な相棒」として機能する手描き墨絵風キャラクタースタイルです。丸い頭・小さなくちばし・短い羽織・点の目で構成された小さなシルエットが、静かに仕組みを整理し読者に手渡します。感情を演じず、目立ちすぎず、余白を守ることが最大の特徴です。AIエージェント・教育・ソフトウェア設計・チーム運営・思考整理をテーマにした記事の挿絵に最も向いています。

---

## いつ使うか

以下のいずれかに当てはまる場合に選んでください:

- 記事テーマが「仕組みの説明・工程の案内・概念の整理・構造の図解」である
- 挿絵に求めるトーンが「静かな・職人的な・分析的な・落ち着いた」である
- AIエージェント・自動化・教育・プロダクト改善・チーム運営・内省エッセイの記事である
- キャラクターに「観察者」「伴走者」の役割を求めている

**向かない場合**: 感情表現が主役・賑やかなカラーイラスト・データビジュアライゼーション

---

## 使い方（3ステップ）

### Step 1: 段落の論点を確認し、持ち物を選ぶ

[`references/character-rules.md`](references/character-rules.md) の「持ち物選択ルール」を参照し、文脈（分析中・修正中・記録中・探索中）から持ち物を1つ決めます。

### Step 2: 構図パターンを選ぶ

[`references/composition-patterns.md`](references/composition-patterns.md) から段落の「中心動詞」に対応するパターンを1つ選びます（例: 流れを見せる→Workflow、接続を示す→Bridge）。

### Step 3: テンプレートでプロンプトを作り、QAで確認する

[`references/prompt-templates.md`](references/prompt-templates.md) の対応テンプレート（MT-01〜MT-10）に変数を埋め、英語プロンプトを完成させます。生成後は [`references/qa-checklist.md`](references/qa-checklist.md) で確認します。

---

## ファイル構成と各ファイルの役割

```
styles/mame-tengu/
├── README.md                          ← 今読んでいるファイル（最初に読む）
├── SKILL.md                           ← トリガー条件と使い方ガイド（機械・人間両対応）
├── references/
│   ├── style-dna.md                   ← スタイルの核・色・背景・用途・NG例
│   ├── character-rules.md             ← キャラ造形・持ち物・姿勢・禁止事項
│   ├── composition-patterns.md        ← 相性の良い8構図パターンの使い方
│   ├── prompt-templates.md            ← 英語プロンプトテンプレート MT-01〜MT-10
│   └── qa-checklist.md               ← 生成後QA（固有10項目＋失敗例5例）
└── examples/
    ├── prompts.md                     ← 実際の依頼例10本以上
    └── shot-lists.md                  ← サンプル記事3本のショットリスト
```

---

## 最初に読むファイル

1. **このREADME.md** — 全体像の把握（今読んでいます）
2. **`references/style-dna.md`** — スタイルの核と使用ルールの確認
3. **`references/character-rules.md`** — キャラの造形・持ち物選択
4. **`references/prompt-templates.md`** — テンプレートで即作成開始

実例から入りたい場合は **`examples/prompts.md`** を先に読むことも有効です。
