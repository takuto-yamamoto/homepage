# 山本卓立 — Yamamoto Takuto

夜の机を three.js で組み立てた、個人ポートフォリオサイトです。

## ファイル構成

```
index.html        サイト本体（HTML・CSS・JavaScript をこの1ファイルにまとめています）
favicon.svg       ブラウザのタブに出るアイコン
assets/bgm.mp3    BGM（Velvet Crossing）。SOUND ON でループ再生されます
assets/og.jpg     SNS でリンクを共有したときに出る画像（1200×630）
.nojekyll         GitHub Pages にそのまま配信させるための空ファイル
```

three.js と GSAP は CDN（jsDelivr / cdnjs）から読み込むので、ビルドは要りません。

## 公開について

GitHub Pages で公開中です：https://takuto-yamamoto.github.io/homepage/

`main` ブランチへ push すると、1〜2分で自動的に反映されます（Settings → Pages は「Deploy from a branch」/ `main` / `/ (root)` に設定済み）。

ローカルで確認するときは、このフォルダで次を実行してブラウザで開いてください（`file://` で直接開くと BGM の読み込みなどが制限されます）。

```
python3 -m http.server 8000
```

## 共有用のURL

`index.html` の `og:url`・`og:image`・`twitter:image` は `https://takuto-yamamoto.github.io/homepage/` に合わせてあります。リポジトリ名やURLを変えたときは、ここも書き換えてください。

## 内容を更新するとき

- プロジェクト一覧：`index.html` の中の `<ul class="pl" id="plist">` の `<li>`（静的HTML。JS側の `const PROJECTS` は使っていません）
- 趣味：`const HOB = [` の部分
- それ以外の文章：HTML の中で、日本語は `<span class="ja">`、英語は `<span class="en">` に書いてあります

## BGM について

`assets/bgm.mp3`（Velvet Crossing）は自作曲です。公開リポジトリに置くと誰でもダウンロードできる状態になる点だけ留意してください。
