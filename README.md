# jjk-review-web

呪術廻戦（Jujutsu Kaisen）アニメシーンのソースファイルから **dual light/dark mode HTML レビューページ** を生成する Claude Code スキル。

ep003 bpart「鉄骨娘」で確立したデザインシステムをベースに、任意のシーンディレクトリに対して同じデザインの `index.html` を生成する。

## デザインシステム

| モード | 特徴 |
|--------|------|
| Dark | `#0f0f11` 背景、white dot grid canvas（マウスグロー）、purple / pink アクセント |
| Light | `#f4f4f7` 背景、gray dot grid canvas、deep purple / rose アクセント |

- React 18 + Babel standalone（CDN、ビルド不要）
- Noto Sans/Serif JP + DM Serif Display
- テーマ切替は `localStorage` に永続化（キー: `blog-theme`）
- ヒーロー中央ロゴ（通常 opacity:0.2 → ホバー 0.5）
- ライトボックス（名シーン集・相関図）
- アコーディオン（注目トピック・Q&A）

## 必要なソースファイル

```
<scene>/
├── mov.json       タイムコード・話者データ
├── plot.md        登場人物・物語展開・テーマ
├── topics.md      注目トピック 5 件
├── Q&A.md         Q&A ナレッジベース
├── image/         logoD.png / logoL.png / scene_01〜10.jpg
├── story.png      物語構造図（drawio エクスポート）
└── relationship.png  キャラクター相関図（drawio エクスポート）
```

## インストール

```bash
cp -r jjk-review-web ~/.claude/skills/
```

## 使い方

Claude Code で以下のように依頼するとスキルが自動起動する：

```
bpart/ の HTML レビューページを作って
index.html を再生成して
ep004/ のウェブレビューを作成してください
```

## ファイル構成

```
jjk-review-web/
├── SKILL.md              スキル本体（生成手順・設計ルール）
├── README.md             このファイル
└── references/
    └── template.html     デザインテンプレート（ep003 bpart ベース）
```

## ライセンス

MIT
