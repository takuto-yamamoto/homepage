# 山本卓立 — Yamamoto Takuto

夜の机を three.js で組み立てた、個人ポートフォリオサイトです。

## ファイル構成

```
index.html        サイト本体（HTML・CSS・JavaScript をこの1ファイルにまとめています）
favicon.svg       ブラウザのタブに出るアイコン
assets/bgm.mp3    BGM（Velvet Crossing）。SOUND ON でループ再生されます
assets/og.png     SNS でリンクを共有したときに出る画像
.nojekyll         GitHub Pages にそのまま配信させるための空ファイル
```

three.js と GSAP は CDN（jsDelivr / cdnjs）から読み込むので、ビルドは要りません。

## GitHub Pages で公開する手順

1. GitHub で新しいリポジトリを作ります。
   - `ユーザー名.github.io` という名前にすると、`https://ユーザー名.github.io/` で公開されます。
   - 別の名前（例：`portfolio`）にすると、`https://ユーザー名.github.io/portfolio/` で公開されます。
2. このフォルダの中身を、リポジトリの一番上の階層にアップロードします（`index.html` がトップに来るようにします）。
   - ブラウザから：リポジトリの「Add file」→「Upload files」に、フォルダの中身をドラッグします。`.nojekyll` は隠しファイルなので、見えない場合は無くても動きます。
3. リポジトリの「Settings」→「Pages」を開きます。
4. 「Build and deployment」の Source を「Deploy from a branch」にして、Branch を `main`、フォルダを `/ (root)` にして「Save」を押します。
5. 1〜2分待つと、同じ画面の上部に公開URLが表示されます。

## 公開後に1か所だけ直すところ

`index.html` の `<meta property="og:image" content="assets/og.png">` は、SNS で正しく表示させるには完全なURLが必要です。公開URLが決まったら、次のように書き換えてください。

```html
<meta property="og:image" content="https://ユーザー名.github.io/assets/og.png">
```

## 内容を更新するとき

- プロジェクト一覧：`index.html` の中の `const PROJECTS = [` の部分
- 趣味：`const HOB = [` の部分
- それ以外の文章：HTML の中で、日本語は `<span class="ja">`、英語は `<span class="en">` に書いてあります

## BGM について

`assets/bgm.mp3`（Velvet Crossing）は自作曲です。公開リポジトリに置くと誰でもダウンロードできる状態になる点だけ留意してください。
