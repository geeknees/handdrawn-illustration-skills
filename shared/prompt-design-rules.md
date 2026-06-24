# ABOUTME: 画像生成プロンプトの設計ルール。構造・スタイル・キャラ・色・一貫性の各要素を定義する。
# プロンプト設計ルール

本ドキュメントは画像生成プロンプトの構造・書き方・制御方法を定義します。スタイルごとのプロンプトテンプレートはスタイル層の各ディレクトリを参照してください。

---

## 良い画像生成プロンプトの考え方

プロンプトは「目的 → 構図 → スタイル → キャラ → 背景 → 色」の順に組み立てます。この順序は意図を明確にするためのものであり、必ずしも文章として全要素を直列に書く必要はありません。それぞれの要素が生成に与える影響を意識しながら書くことが重要です。

| 順序 | 要素 | 問い |
|------|------|------|
| 1 | 目的 | このイラストは何を伝えるために存在するか |
| 2 | 構図 | 空間をどう分割し、視線をどこに誘導するか |
| 3 | スタイル | どの視覚言語（線・色調・タッチ）を使うか |
| 4 | キャラ | 誰が・何をしているか |
| 5 | 背景 | 空間的な文脈は何か（原則 white background） |
| 6 | 色 | 色が情報の意味を担っているか |

---

## スタイル記述のルール

スタイル記述は**英語キーワードのカンマ区切りリスト**として書きます。自然言語の文章ではなく、視覚属性のキーワードを積み重ねる形式が生成の安定性を高めます。

**フォーマット**:
```
hand-drawn illustration, sketch style, simple line art, [スタイル固有キーワード], monochrome, white background, minimal detail, flat design
```

**スタイルごとの固定キーワード例**:
- まめ天狗: `tengu character, craftsman aesthetic, small figure, notebook or whiteboard props`
- 子狸: `tanuki character, curious expression, experimental tools, dynamic pose`
- ラッコ: `otter character, floating on water, calm expression, notepad or book props`
- チャット挿絵: `chat bubbles, speech balloon layout, no character body, minimalist UI`

**禁止キーワード**: `photorealistic`, `3D render`, `detailed background`, `gradient shading`, `brand logo`, `specific IP character name`

---

## 構図記述のルール

構図は「空間分割・視線誘導・フォーカルポイント」の3要素で記述します。

### 空間分割

画面を論理的に分割することで、要素間の関係を示します。

- **左右分割**: Before/After・比較・対話に使う (`left side ... right side ...`)
- **上下分割**: 上位概念と下位概念・入力と出力 (`top ... bottom ...`)
- **中心配置**: 1つの概念を強調する (`centered figure ...`)
- **流れ型**: 左→右または上→下の視線誘導 (`left to right flow ...`)

### 視線誘導

読者の目が自然に動く方向を指定します。

- `arrow pointing from A to B` — 流れや因果を示す
- `character looking at [対象]` — 重要な対象に視線を向かせる
- `focus on [対象], background minimized` — フォーカルポイントの強調

### フォーカルポイント

1枚のイラストに「一番目が行く場所」を1つだけ作ります。複数の要素が同等に目立つ構図は避けてください。

```
[フォーカルポイント] in center, surrounded by minimal elements
```

---

## キャラの役割記述

キャラクターの記述は**状態ではなく行為**で書きます。「いる」「ある」「している」の違いが構図の力強さに直結します。

**NG（状態の記述）**:
```
a tanuki character is near a pipe
```

**OK（行為の記述）**:
```
a tanuki character pointing at a clogged pipe with a puzzled expression
```

**行為記述の構造**:
```
[キャラ名] + [動作動詞] + [対象] + [付随する状態・表情]
```

**動作動詞の例**: pointing at / drawing on / handing over / examining / comparing / writing / climbing / bridging / peering into / sitting beside

---

## 注釈量の制御

ラベル・テキスト注釈の量は以下の上限を守ります。

- **1ラベルあたりの語数**: 最大3語（英語の場合）、漢字・ひらがなで4文字程度が目安
- **1枚あたりのラベル数**: 最大5個
- **ラベルの配置**: 要素に直接添付する（吹き出しや枠で囲む）

上限を超えそうな場合は、ラベルを削って本文側で補うか、イラストを複数枚に分割してください。

**プロンプト上での指定例**:
```
with short text labels (3 words max each), no more than 5 labels total
```

---

## 背景指定

背景は原則 **white background** を使います。

**使い分け**:
- `white background` — デフォルト。最も視線をキャラ・構図に集中させる
- `minimal background` — 背景に1〜2の薄い文脈要素（地面の線・水面のライン等）を加える場合。過度な描き込みは禁止
- `simple gradient background` — 特別なケースのみ。スタイルガイドで許可されている場合に限る

**禁止**:
- 詳細な室内・屋外描写
- テクスチャや模様の背景
- 複数の背景要素の混在

---

## 色指定

色はモノクロを優先し、アクセントカラーを1色だけ使う設計を基本とします。

### モノクロ優先の指定
```
monochrome, black ink on white, no fill colors
```

### アクセントカラーの使い方
```
monochrome with single accent color [色名]
```

**アクセントカラーの役割**: 論点の核心を示す要素・キャラクターの視線の先・最重要ラベルに限定して使います。

**色が担う意味を明確にする**:
- 赤系: 警告・問題・ボトルネック
- 青系: 安定・情報・検索
- 緑系: 解決・成長・OK状態
- オレンジ系: 発見・変化・エネルギー

アクセントカラーが2色以上になる場合は、構図を2枚に分割することを検討してください。

---

## 1枚1概念の守らせ方（プロンプト分割テクニック）

1枚のプロンプトに複数の概念が混入している場合は分割します。

**分割の判断基準**:
- プロンプト内に `and` `also` `as well as` が2回以上ある
- 登場するキャラクターや要素が3つ以上ある
- 伝えたいことが2文以上になる

**分割方法**:

1. メインの動作・概念を1つ特定する
2. サブ概念・補足要素は別の shot に分ける
3. 分割後、各プロンプトが単独で意味をなすか確認する

**分割前**:
```
a tengu character explaining the difference between RAG and fine-tuning, showing a flowchart on one side and a training loop on the other
```

**分割後**:
```
# shot A
a tengu character pointing at a simple diagram of RAG architecture on a whiteboard
# shot B
a tengu character drawing a circular training loop diagram with an arrow
```

---

## 修正プロンプトの書き方

生成結果が期待と異なる場合は、「維持したい要素」と「変えたい要素」を明確に分けて修正プロンプトを書きます。

**フォーマット**:
```
Keep: [維持したい要素をカンマ区切りで]
Change: [変えたい要素と変更後の状態]
```

**記入例**:
```
Keep: hand-drawn style, white background, tengu character, pointing gesture
Change: the diagram on the whiteboard — replace the complex flowchart with a single simple arrow from input to output
```

**修正プロンプトで陥りやすい失敗**:
- 変えたくない要素を書かずに変更だけ指示する → スタイルや構図が崩れる
- 「もっとシンプルに」「もっとかわいく」という曖昧な指示 → 具体的な視覚属性で書く
- 一度に複数の要素を変更しようとする → 1要素ずつ修正する

---

## 複数枚生成時の一貫性の保ち方

同一記事の複数枚を生成する際は、以下の3つで一貫性を維持します。

### 1. Seedの固定

同じキャラクターの外見を複数枚で統一するために、生成ツールが Seed 機能をサポートしている場合は最初に生成したイメージの Seed 値を記録・固定します。

```
seed: [最初の生成で使用したSeed値]
```

### 2. キャラ記述の固定

記事内で同じキャラクターが複数回登場する場合、キャラクター記述の文言を変えないでください。

**共通キャラ記述テンプレートの例**:
```
[まめ天狗] small tengu character, simple round face, minimal features, black ink style
[子狸] small tanuki character, round body, curious wide eyes, holding tool
[ラッコ] otter character, floating horizontally, calm closed expression, paw on notepad
```

shot list 内の「キャラ記述」セルにこのテンプレートからコピーし、記事内で変更しません。

### 3. 一貫性チェックリスト

複数枚生成後に以下を確認します。

- [ ] キャラクターの体格・顔の描き方が揃っているか
- [ ] 線の太さ・タッチが揃っているか
- [ ] 背景の処理（white/minimal）が統一されているか
- [ ] ラベルのフォントスタイルが揃っているか
- [ ] 色のトーン（モノクロ or アクセントカラー）が統一されているか
