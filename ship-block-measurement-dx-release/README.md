# 船体ブロック精度測定アプリ

このフォルダは、GitHubにアップロードしやすい形に整理したReactアプリです。

## まずローカルで見る方法

一番簡単な確認方法は、以下のファイルをダブルクリックして開く方法です。

```text
local-preview/index.html
```

これで、npmやターミナルを使わずにブラウザでアプリを確認できます。

## GitHubにアップロードする方法

このフォルダの中身をそのままGitHubリポジトリへアップロードしてください。

アップロードする主なファイル・フォルダは以下です。

```text
index.html
package.json
vite.config.js
src/
docs/
local-preview/
README.md
.gitignore
```

`node_modules` は入れていません。GitHubには上げないでください。

## GitHub Pagesで公開する方法

GitHubのリポジトリ画面で、以下の設定にします。

1. Settings を開く
2. Pages を開く
3. Source を `Deploy from a branch` にする
4. Branch を `main` にする
5. Folder を `/docs` にする
6. Save を押す

少し待つと、GitHub PagesのURLからアプリを開けます。

## 開発用に起動する方法

Node.jsが入っているPCでは、フォルダ内で以下を実行します。

```bash
npm install
npm run dev
```

表示されたURLをブラウザで開いてください。

## ビルドし直す方法

```bash
npm run build
```

実行すると、公開用ファイルが `docs/` に作成されます。
