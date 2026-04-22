---
name: jjk-review-web
description: >
  呪術廻戦（Jujutsu Kaisen）アニメシーンのソースファイル（mov.json / plot.md /
  topics.md / Q&A.md / image/）から dual light/dark mode の HTML レビューページ
  （index.html）を生成・再生成するスキル。
  「呪術廻戦のレビューページを作って」「index.htmlを生成/更新して」「JJKのHTMLを
  作って」「レビューサイトを更新して」などの依頼、またはカレントディレクトリに
  mov.json + plot.md が存在するときは必ずこのスキルを使うこと。シーンディレクトリの
  パスを指定するだけで動作する。新規エピソードにも同じデザインで展開できる。
---

# jjk-review-web スキル

シーンディレクトリのソースファイルを読み込み、デュアルライト/ダークモードの
HTML レビューページ（`index.html`）を生成する。

デザインは `references/template.html` として同梱済み。このテンプレートから
**データ配列のみを差し替えて** 出力するため、CSS / JavaScript / レイアウトは
一切変更しない。

---

## デザインシステム概要

| 項目 | 仕様 |
|------|------|
| Tech | React 18.3.1 + Babel standalone（CDN、ビルド不要） |
| Fonts | Noto Sans JP（本文）/ Noto Serif JP（見出し・引用）/ DM Serif Display（大数字・タイトル） |
| Dark bg | `#0f0f11` / accent: purple `#a78bfa`, pink `#f472b6`, green `#34d399` |
| Light bg | `#f4f4f7` / accent: purple `#7c3aed`, pink `#db2777`, green `#059669` |
| Canvas | ドットグリッド（白点 dark / グレー点 light、マウス近傍で accent 色グロー） |
| Logo | `.hero-logo`（透過20% → ホバー50%、max-width:540px） |
| Theme 保存 | `localStorage` キー `blog-theme`、デフォルト `dark` |

---

## ページセクション構成

| # | id | 内容 |
|---|----|------|
| — | — | **Hero**: ロゴ + eyebrow tag + DM Serif タイトル + サブタイトル + 説明文 |
| 01 | `#characters` | **登場人物**: char-grid カード（名前・読み・タグ・説明） |
| 02 | `#timeline` | **物語の展開**: timeline（時間・シーン名・説明） |
| 03 | `#techniques` | **術式・呪具**: grade-bar + technique-grid（アイコン・名称・使用者・説明） |
| 04 | `#maps` | **相関図・マインドマップ**: story.png / relationship.png（ライトボックス付き） |
| 05 | `#gallery` | **名シーン集**: scene_01〜scene_10.jpg（ライトボックス付き） |
| 06 | — | **名台詞**: quote-card × 4（台詞・話者） |
| 07 | `#topics` | **注目トピック**: アコーディオン（引用文・本文） |
| 08 | `#qa` | **よくある問い**: アコーディオン（Q/A ペア） |
| 09 | — | **次章への伏線**: foreshadow-card（ラベル・タイトル・本文） |

---

## 生成手順

### Step 1: テンプレートを読み込む

```
Read: <このスキルのディレクトリ>/references/template.html
```

テンプレートには ep003 bpart のデータが埋め込まれている。
このファイルの構造（CSS・JavaScript・JSX コンポーネント）はそのまま使う。

### Step 2: ソースファイルを読み込む

対象シーンディレクトリ（例: `bpart/`）の以下を Read で読み込む。

| ファイル | 抽出する情報 |
|---------|-------------|
| `mov.json` | 話者名一覧（speakers 配列用）、最初・最後の start_time（TC レンジ確認用） |
| `plot.md` | エピソードタイトル・サブタイトル・登場人物（名前/読み/役割/説明）・タイムライン8シーン・テーマ |
| `topics.md` | 5 トピック（タイトル・セリフ引用・寸評本文） |
| `Q&A.md` | 全 Q&A ペア（質問・回答） |

### Step 3: データ配列を差し替える

テンプレートの以下 **6 つのデータ定数のみ** を新エピソードの内容で上書きする。
CSS・JavaScript・JSX コンポーネント定義（DotCanvas / CollapsibleTopic / CollapsibleQA / App）は **一切変更しない**。

#### `characters` 配列
```js
const characters = [
  { name: '（日本語名）', reading: '（読み仮名）', tag: '（役割タグ）', desc: '（2〜3文の説明）' },
  // 主要登場人物を3〜5名
];
```

#### `timeline` 配列
```js
const timeline = [
  { time: 'MM:SS〜MM:SS', scene: '（シーン名）', desc: '（2〜3文の内容説明）' },
  // 6〜10 シーン
];
```

#### `techniques` 配列
```js
const techniques = [
  { icon: '（絵文字）', name: '（術式名）', user: '（使用者）', desc: '（説明）' },
];
```

grade-bar のグレード表示（4級→特級）はエピソードに合わせて変更してよい。
変更する場合は JSX 内の grade-bar のデータを書き換える。

#### `topics` 配列
```js
const topics = [
  {
    title: '（トピックタイトル——サブタイトル）',
    quote: '「セリフ。」（話者名）\n「セリフ。」（話者名）',  // \n で複数行
    text: '（300〜400字の寸評本文）',
  },
  // 5 トピック
];
```

#### `qaData` 配列
```js
const qaData = [
  { q: '（質問文）', a: '（回答文）' },
  // Q&A.md の全ペア
];
```

#### `keyQuotes` 配列
```js
const keyQuotes = [
  { text: '（台詞テキスト、カギ括弧なし）', speaker: '（話者名）' },
  // 4 件
];
```

### Step 4: Hero・Nav・Footer をエピソードに合わせる

以下の 3 箇所はテキストとして書き換える（コンポーネント構造は変更しない）。

**Hero eyebrow タグ:**
```jsx
<span className="eyebrow-tag">呪術廻戦 第X話</span>
<span className="eyebrow-meta">Episode Review · Yパート</span>
```

**Hero タイトル・サブタイトル・説明文:**
```jsx
<h1 className="hero-title"><em>（タイトル前半）</em>（後半）</h1>
<p className="hero-subtitle">（エピソードの核心テーマ1行）</p>
<p className="hero-desc">（3〜4文のリード文）</p>
```

**Nav ロゴテキスト:**
```jsx
<div className="nav-logo">JJK 第X話 Yパート</div>
```

**Footer:**
```jsx
<div style={{...}}>呪術廻戦 第X話 Yパート「タイトル」レビュー</div>
<div>Source: mov.json（セリフ全文）+ plot.md + Q&A.md + topics.md</div>
```

**Foreshadow セクション:**（次話への伏線がある場合）
```jsx
<div className="foreshadow-label">⚠ （情報源）</div>
<div className="foreshadow-title">（伏線タイトル）</div>
<div className="foreshadow-text">（伏線の詳細）</div>
```

### Step 5: 出力

差し替え済みの HTML を `<対象ディレクトリ>/index.html` に **Write** で書き込む。
ファイル名は必ず `index.html`（`index_new.html` ではない）。

---

## 変更禁止リスト

以下はテンプレートからそのままコピーし、**一切変更しない**。

- `DotCanvas` コンポーネント全体（ドットグリッドアニメーション）
- `CollapsibleTopic` / `CollapsibleQA` コンポーネントの実装
- `App` コンポーネントの state・lightbox・theme toggle ロジック
- `<style>` ブロック全体（CSS 変数・各セクションのスタイル）
- CDN `<script>` タグ（React / ReactDOM / Babel）
- Google Fonts `<link>` タグ
- `galleryImages` の生成式（`Array.from({length:10}, ...)`）
- `mapImages` の定義（`story.png` / `relationship.png`）

---

## 画像パス規則

| 用途 | パス |
|------|------|
| ロゴ（ダーク） | `image/logoD.png` |
| ロゴ（ライト） | `image/logoL.png` |
| 名シーン集 | `image/scene_01.jpg` 〜 `image/scene_10.jpg` |
| 物語マップ | `story.png`（シーンルート直下） |
| 相関図 | `relationship.png`（シーンルート直下） |

画像の存在確認は不要（`loading="lazy"` のため）。パスはそのまま記述する。

---

## 新規エピソードへの展開

1. 新シーンディレクトリに `mov.json` / `plot.md` / `topics.md` / `Q&A.md` / `image/` を用意する
2. このスキルを起動し、そのディレクトリパスを伝える
3. Step 1〜5 を実行する

`story.png` / `relationship.png` が存在しない場合も、パスをそのまま記述する
（ブラウザは画像が存在しなければスキップするため問題なし）。
