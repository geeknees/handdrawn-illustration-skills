# リポジトリマップ

## このファイルの使い方

このファイルはリポジトリ全体のナビゲーションマップです。どのファイルがどこにあり、何をするものかを一覧で把握できます。読み始める前にここを確認することで、目的のファイルに最短で到達できます。新規参加者はまず「初学者向けの読み順」を、急ぎで作業したい場合は「実務で急いで使いたい人向けの最短導線」を参照してください。

---

## 各ファイルの役割一覧

### ルート

| ファイルパス | 一行説明 |
|---|---|
| `README.md` | リポジトリの目的・4スタイルの概要・使い始め方の入口ドキュメント |

### docs/

| ファイルパス | 一行説明 |
|---|---|
| `docs/overview.md` | 4スタイル（まめ天狗・子狸・ラッコ・チャット挿絵）の役割と共通設計思想を解説する概論文書 |
| `docs/style-selection-guide.md` | 記事のトーン・目的から使うべきスタイルを選ぶためのフローチャートと判断基準 |
| `docs/workflow.md` | 記事を受け取ってから挿絵を納品するまでの9ステップの作業フローを定義した手順書 |
| `docs/usage-patterns.md` | 実際の利用シーン別（連載・単発・チーム共有など）のスキル活用パターン集 |
| `docs/repository-map.md` | 本ファイル。リポジトリ全ファイルの役割と読み順を示すナビゲーションマップ |

### shared/

| ファイルパス | 一行説明 |
|---|---|
| `shared/principles.md` | 全スタイル横断の設計哲学（1枚1概念・本文理解優先・キャラクター独自性 等）を定義する基礎文書 |
| `shared/article-analysis-workflow.md` | 記事テキストからシーン候補・感情トーン・挿絵ポイントを抽出するための分析手順 |
| `shared/composition-patterns-common.md` | 12の共通構図パターン（俯瞰・横並び対比・クローズアップ 等）をカタログ形式で収録 |
| `shared/prompt-design-rules.md` | スタイルを問わず適用されるプロンプト構文・禁止表現・優先順位のルール集 |
| `shared/qa-global.md` | 生成後に全スタイル共通で確認するQAチェックリスト（キャラクター一貫性・構図・テキスト整合性 等） |
| `shared/naming-and-output-conventions.md` | 出力ファイルの命名規則・保存フォルダ構成・メタデータの記録方法を定めた規約文書 |

### styles/mame-tengu/（まめ天狗）

| ファイルパス | 一行説明 |
|---|---|
| `styles/mame-tengu/README.md` | まめ天狗の外見・口調・適用シーン（AI/教育/ソフトウェア/チーム）を人間向けに説明する紹介文書 |
| `styles/mame-tengu/SKILL.md` | まめ天狗スタイルの機械可読な定義。AIが直接参照してプロンプトを構築するための構造化ファイル |
| `styles/mame-tengu/references/style-dna.md` | まめ天狗の視覚的DNA（線質・配色・小物・表情パターン）を詳細に記述した参照文書 |
| `styles/mame-tengu/references/character-rules.md` | まめ天狗キャラクターの描写ルール（禁止事項・必須要素・バリエーション制限）を定義 |
| `styles/mame-tengu/references/composition-patterns.md` | まめ天狗スタイル固有の構図パターンと、共通パターンとの使い分け基準 |
| `styles/mame-tengu/references/prompt-templates.md` | まめ天狗用の再利用可能なプロンプトテンプレート集（シーン別に穴埋め形式で提供） |
| `styles/mame-tengu/references/qa-checklist.md` | まめ天狗固有のQA項目（羽・装束・職人感の表現確認 等）を追加したチェックリスト |
| `styles/mame-tengu/examples/prompts.md` | まめ天狗で実際に使用したプロンプトの実例集（記事テーマ・意図・結果コメント付き） |
| `styles/mame-tengu/examples/shot-lists.md` | まめ天狗スタイルで作成したショットリストのサンプル（複数カット構成の例） |

### styles/kodanuki/（子狸）

同構造。`character-rules.md` は子狸（実験者・PoC/改善シーン）の描写ルールを定義。`style-dna.md` は子狸の丸みと好奇心を体現する視覚要素を記述。

### styles/rakko/（ラッコ）

同構造。`character-rules.md` はラッコ（知的な思索者・振り返り/エッセイ）の描写ルールを定義。`style-dna.md` はラッコの穏やかさと深みのある表情を記述。

### styles/chat-illustrations/（チャット挿絵）

| ファイルパス | 一行説明 |
|---|---|
| `styles/chat-illustrations/README.md` | チャット挿絵スタイルの特徴（対話形式・コーチング/チームシーン向け）を説明する紹介文書 |
| `styles/chat-illustrations/SKILL.md` | チャット挿絵の機械可読な定義ファイル |
| `styles/chat-illustrations/references/style-dna.md` | チャット挿絵の視覚DNA（吹き出し・UI要素・会話レイアウト）を記述 |
| `styles/chat-illustrations/references/ui-rules.md` | **チャット挿絵固有のファイル。**他3スタイルの `character-rules.md`（キャラクター描写ルール）に相当するが、こちらはUI要素・吹き出しデザイン・テキスト配置のルールを定義する。人物ではなくインターフェースが主役のため別名を採用。 |
| `styles/chat-illustrations/references/composition-patterns.md` | チャット挿絵固有の構図パターン（左右対話・縦スクロール・マルチパネル 等） |
| `styles/chat-illustrations/references/prompt-templates.md` | チャット挿絵用プロンプトテンプレート集（対話シーン・フィードバックシーン別） |
| `styles/chat-illustrations/references/qa-checklist.md` | チャット挿絵固有のQA（UI整合性・吹き出し読み順・情報密度 等）を追加したチェックリスト |
| `styles/chat-illustrations/examples/prompts.md` | チャット挿絵の実際のプロンプト実例集 |
| `styles/chat-illustrations/examples/shot-lists.md` | チャット挿絵のショットリストサンプル |

### examples/

| ファイルパス | 一行説明 |
|---|---|
| `examples/cross-style-comparison.md` | 同じ記事テーマに対して4スタイルそれぞれで作成した挿絵を並べ、スタイル選択の参考にするための比較事例集 |
| `examples/sample-article-1.md` | 実際の記事テキストと、そこから作成した挿絵プロンプト・ショットリストのセット事例（その1） |
| `examples/sample-article-2.md` | 実際の記事テキストと挿絵プロセス全体のセット事例（その2） |
| `examples/sample-article-3.md` | 実際の記事テキストと挿絵プロセス全体のセット事例（その3） |
| `examples/style-chooser-cases.md` | スタイル選択を迷ったケースとその判断根拠をまとめた意思決定ログ |

---

## 初学者向けの読み順

1. **`README.md`** — リポジトリの全体像と目的を把握する。  
   なぜここから：何のためのリポジトリかを知らずに個別ファイルを読むと方向を見失う。最初の1分で全体像を掴む。

2. **`docs/overview.md`** — 4スタイルの役割と共通思想を理解する。  
   なぜここから：スタイルが「なぜ4つあるのか」「それぞれどんな記事に向くのか」を理解することで、以降の読み進めに軸ができる。

3. **`docs/style-selection-guide.md`** — どのスタイルを使うかを決める。  
   なぜここから：スタイルを絞ることで、読むべきファイル量が約4分の1になる。早期に絞ることが重要。

4. **`shared/principles.md`** — 共通の設計哲学を読む。  
   なぜここから：個別スタイルのルールは全てこの哲学を前提にしている。土台を知らずにテンプレートだけ使うと判断がブレる。

5. **選んだスタイルの `README.md`** — そのキャラクターの外見・温度感を理解する。  
   なぜここから：プロンプトを書く前に「このキャラクターはどういう存在か」を人間的に把握しておくと、機械的な定義ファイルの解釈が正確になる。

6. **選んだスタイルの `SKILL.md`** — 機械可読な定義を確認する。  
   なぜここから：AIが参照する構造化定義を自分でも読むことで、AIがどう解釈するかを把握できる。誤差の原因を事前に潰せる。

7. **`docs/workflow.md`** — 記事から挿絵を作るまでの9ステップを読む。  
   なぜここから：実際の作業手順全体を把握することで、どのファイルをいつ使うかの文脈がわかる。

8. **選んだスタイルの `examples/prompts.md`** — 実際のプロンプト例を参照して1枚目を作る。  
   なぜここから：理論より実例を見てから手を動かす方が習得が速い。最初の1枚を完成させることで残りの概念が具体化する。

---

## 実務で急いで使いたい人向けの最短導線

1. **スタイルがすでに決まっている場合** → 使うスタイルの `SKILL.md` を直接開く（例：`styles/mame-tengu/SKILL.md`）
2. **スタイルに迷っている場合** → `docs/style-selection-guide.md` のフローチャートだけ見る（所要時間：約2分）
3. **シーンが決まったらプロンプトを構築する** → `styles/[スタイル名]/references/prompt-templates.md` の最も近いテンプレートをコピーして編集する
4. **生成後にQAする** → `shared/qa-global.md` のチェックリストを使い、必要なら選んだスタイルの `references/qa-checklist.md` も参照する
5. **保存する** → `shared/naming-and-output-conventions.md` の命名規則に従いファイルを保存する

> 初めて使う場合でも、このルートで30分以内に最初の1枚が出せる。

---

## ファイル間の依存関係

- `docs/workflow.md` は `shared/` の全6ファイル（principles・article-analysis-workflow・composition-patterns-common・prompt-design-rules・qa-global・naming-and-output-conventions）を順番に参照しており、実質的に shared/ の統合ガイドとして機能している。
- 各スタイルの `SKILL.md` は `shared/principles.md` の哲学を前提にしており、個別ルールが哲学と矛盾する場合は `principles.md` が優先される。
- 各スタイルの `references/composition-patterns.md` は `shared/composition-patterns-common.md` を差分形式で拡張しており、共通パターンの上にスタイル固有のパターンを追加する構造になっている。
- `examples/` 配下の全ファイルは `styles/` と `shared/` の定義を実装した事例集であり、定義ファイルが更新された際は対応する事例も見直しが必要になる。
- `examples/cross-style-comparison.md` と `examples/style-chooser-cases.md` は `docs/style-selection-guide.md` の判断基準の実例を補完する関係にある。
