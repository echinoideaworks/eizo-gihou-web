# 映像技法ノート

映画からSNSショート動画まで、映像の技法を集めて整理していく静的サイトです。ビルド不要で、GitHub Pages でそのまま公開できます。

## 構成

```
index.html                 技法一覧（assets/techniques.js から自動で並ぶ）
techniques/<slug>.html     各技法のページ
assets/style.css           共通スタイル
assets/techniques.js       技法一覧のデータ
templates/technique-template.html  新しい技法ページのひな形
```

## 技法の追加手順

1. `templates/technique-template.html` を `techniques/<slug>.html` にコピーして中身を書く（slug は英小文字とハイフン。例: `match-cut`）。
2. `assets/techniques.js` の配列に1件追加する（slug / title / en / summary / category / media）。

## ローカルで見る

`index.html` をブラウザで直接開けば表示できます。

## GitHub Pages で公開する

リポジトリの Settings → Pages で、Source を「Deploy from a branch」、Branch を `main` / `(root)` にすると公開されます。

## デザインのルール

- 12カラムのグリッド（スマホでは6カラム）、8px単位の余白、アクセントカラーは赤1色。
- 技法ページは「左3カラム＝見出し（番号つき）／右7カラム＝本文」で統一する。
- 書体は Inter（欧文）とさわらびゴシック（和文、1ウェイトのみ）。和文の強弱は太さではなくサイズ・色・罫線でつける。

## 画像の扱い

- 他者の映画・SNS動画の画像ファイルはリポジトリに入れない。作品名・出典URL・該当時刻を記録する。
- 説明図は自作する（SVG や HTML/CSS）。
- やむを得ず載せる場合は引用の要件（主従関係、明瞭な区別、出典の明記、必然性）を守る。
