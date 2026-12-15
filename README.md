# DIGITAL PLAYGROUND

個人クリエイター向けポートフォリオサイト。ゲーム／Webアプリ／実験作品／制作記録を紹介します。
HTML / CSS / Vanilla JavaScript のみ。ビルド不要・サーバー不要・無料で **GitHub Pages** に公開できます。

> **現在入っている作品・記事は「サンプル」です。** `SAMPLE` バッジ付きで表示され、実在の作品ではありません。
> 自分の作品を追加したら、サンプルのデータとファイルは削除してください（→ [サンプルの削除](#サンプルを消す)）。

---

## 1. ローカルでの起動方法

作品データ（JSON）を `fetch` で読み込むため、`index.html` をダブルクリック（`file://`）で開くと作品が表示されません。**簡易サーバー経由**で開いてください。

**方法A：VS Code「Live Server」（おすすめ）**
1. VS Code でこのフォルダを開く
2. 拡張機能「Live Server」をインストール
3. `index.html` を右クリック → **Open with Live Server**

**方法B：Python がある場合**
```bash
cd digital-playground
python3 -m http.server 8000
# → http://localhost:8000/ を開く
```

## 2. 最初に設定すること（リンク情報）

`js/main.js` の先頭にある `SITE` に、自分のURLを入れます。**空のままなら、そのリンクは自動で非表示（CONTACTでは「準備中」）になる**ので、リンク切れにはなりません。

```js
var SITE = {
  name: 'DIGITAL PLAYGROUND',
  github: 'https://github.com/あなたのID',
  email: 'you@example.com',
  x: ''   // 不要なら空
};
```
`pages/about.html` の「使用技術」「プロフィール文」「制作方針」はひな形です。**実際に使った技術だけを残し**、自分の言葉に書き換えてください。

## 3. 作品の追加方法

作品を増やすときに HTML 一覧を編集する必要はありません。**① JSON に追記 → ② 詳細ページをコピー → ③ 画像を置く** の3ステップです。

### ① `data/works.json` に1件追加
```json
{
  "id": "my-game",
  "title": "MY GAME",
  "titleJa": "マイゲーム",
  "category": "games",
  "genre": "puzzle",
  "description": "一覧カードに出る短い説明。",
  "thumbnail": "assets/images/games/my-game.jpg",
  "status": "published",
  "technologies": ["JavaScript", "HTML", "CSS"],
  "createdAt": "2026-12-20",
  "playUrl": "https://example.com/my-game/",
  "githubUrl": "https://github.com/あなたのID/my-game",
  "detailUrl": "works/my-game.html",
  "featured": true
}
```

| キー | 説明 |
|---|---|
| `id` | 半角英数とハイフン。詳細ページのファイル名と揃える |
| `category` | `games` / `applications` / `experiments` |
| `genre` | games: `education` `simulation` `puzzle` `other`<br>applications: `learning` `qualification` `photo-travel` `devtool` `other`<br>experiments: `3d` `ai` `ui` `minigame` `other` |
| `status` | `published`（公開中）/ `wip`（制作中）/ `prototype`（試作品） |
| `createdAt` | `YYYY-MM-DD`。新着順の並べ替えに使用 |
| `featured` | `true` で HOME の FEATURED WORKS に表示（最大3件） |
| `playUrl` / `githubUrl` | 空文字 `""` なら、そのボタンは非表示 |

**詳細ページ用の任意項目**（書かない項目はページ上で自動的に非表示）

| キー | 内容 |
|---|---|
| `overview` | 作品概要（未指定なら `description`） |
| `purpose` | 制作目的 |
| `features` | 主な機能（文字列の配列） |
| `screenshots` | `["assets/images/games/a-1.png", {"src": "...", "caption": "説明"}]` |
| `highlights` | 制作上の工夫（配列） |
| `roadmap` | 今後の改善予定（配列） |
| `mainImage` | 詳細ページ専用のメイン画像（未指定なら `thumbnail`） |
| `sample` | `true` で SAMPLE バッジを表示。**実作品では削除** |

> ジャンルの表示名や種類を変えたい場合は `js/works.js` 先頭の `CONFIG` を編集します。

### ② 詳細ページをコピー
`works/_template.html` を `works/my-game.html` としてコピーし、`<body>` の2か所を書き換えます。
```html
<body data-page="work" data-category="games" data-work-id="my-game" data-root="../">
```
`data-work-id` は `works.json` の `id` と同じにします。中身はJSONから自動生成されます。

### ③ 画像を置く
`assets/images/games/my-game.jpg`（1200×675）を配置。完了です。一覧・HOME・詳細ページに自動反映されます。

## 4. ブログ記事の追加方法
1. `blog/_template.html` を `blog/記事ID.html` にコピーし、タイトル・日付・本文を書き換え
2. `data/posts.json` に追記
```json
{ "id": "my-post", "title": "記事タイトル", "date": "2026-12-20", "category": "制作記録",
  "thumbnail": "assets/images/blog/my-post.jpg", "summary": "概要", "url": "blog/my-post.html" }
```

## 5. 画像の差し替え方法
**同じファイル名で上書き**するか、JSON の `thumbnail` のパスを変更します。サイズ・配置先の一覧は
[`assets/images/IMAGE_SPEC.md`](assets/images/IMAGE_SPEC.md) を参照してください。
画像がない／パスが間違っている場合は「NO IMAGE」のプレースホルダーが表示され、レイアウトは崩れません。

HOME のメインビジュアルは `assets/images/hero/hero-main.webp`（1920×1080）と `hero-main-sm.webp`（960×540）を差し替えます。

## 6. GitHub Pages での公開手順
1. GitHub で新しいリポジトリを作成（例：`digital-playground`、**Public**）
2. このフォルダの中身をすべてリポジトリのルートに配置して push
   ```bash
   git init
   git add .
   git commit -m "first commit"
   git branch -M main
   git remote add origin https://github.com/あなたのID/digital-playground.git
   git push -u origin main
   ```
3. リポジトリの **Settings → Pages** を開く
4. **Source: Deploy from a branch** / **Branch: `main`** / **Folder: `/ (root)`** を選んで Save
5. 1〜数分後、`https://あなたのID.github.io/digital-playground/` で公開されます

- すべて相対パスなので、`https://〜.github.io/リポジトリ名/` のようなサブディレクトリ配信でもそのまま動きます。
- `.nojekyll` を同梱しています（`_template.html` のようなアンダースコア始まりのファイルを GitHub Pages が除外しないため。**消さないでください**）。
- 公開前チェック：APIキー・パスワード・住所・電話番号を入れていないこと／画像や音楽の権利を確認したこと。

## 7. ディレクトリ構成
```
digital-playground/
├── index.html                 HOME
├── pages/                     games / applications / experiments / blog / about / contact
├── works/                     作品詳細（_template.html をコピーして追加）
├── blog/                      ブログ記事（_template.html をコピーして追加）
├── css/   variables(色・余白) / common / home / gallery / detail
├── js/    main(設定・共通) / navigation(ヘッダー・フッター) / works(作品) / blog(記事)
├── data/  works.json / posts.json
└── assets/ images/(hero, games, applications, experiments, blog) / icons/
```
- 色は `css/variables.css` の CSS 変数だけで一元管理。
- ヘッダー／フッターは `js/navigation.js` が全ページに共通描画します（メニュー項目の変更は `NAV` 配列のみ）。

## 8. 設計書からの追加・補足事項
- `data/posts.json`・`js/blog.js`・`blog/` を追加（ブログ一覧とHOMEの制作記録をJSON管理にするため。記事本文は設計書どおり静的HTML）。
- `works.json` に任意項目（`overview` `purpose` `features` `screenshots` `highlights` `roadmap` `mainImage` `sample`）を追加。基本形式は設計書のままです。
- 設計書のサンプル作品 `world-history-quiz` は「サンプル」として `SAMPLE` バッジ付きで収録。実在する作品としては扱っていません。
- 一覧のキーワード検索・タグ・並べ替えは設計書どおり初期版では未実装（新着順固定）。

## 動作確認済み
Chrome で PC(1440px)／スマホ(390px) の全ページを確認。コンソールエラーなし、リンク・画像切れなし、横スクロールなし、
サブディレクトリ配信での動作、ジャンル絞り込み、ハンバーガーメニュー、画像欠損時のフォールバックを確認済みです。
「視差効果を減らす」設定（`prefers-reduced-motion`）に対応しています。
