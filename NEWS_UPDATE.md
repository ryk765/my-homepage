# お知らせの更新手順

お知らせは `public/news.json` を編集すると更新できます。

## 1. お知らせを追加する

`public/news.json` に、配列の先頭へ次の形式で項目を追加します。

```json
{
  "id": "misc-002",
  "date": "2026.12.19",
  "category": "その他",
  "title": "お知らせのタイトル",
  "detail": "お知らせの本文",
  "image": "images/HP_image.png",
  "link": "https://example.com/"
}
```

各項目の意味は次のとおりです。

- `id`: お知らせごとに重複しない文字列
- `date`: 表示する日付
- `category`: 表示する分類
- `title`: お知らせのタイトル
- `detail`: お知らせの本文
- `image`: `public/images/` からの相対パス。画像が不要なら省略可
- `link`: リンク先。不要なら省略可

配列の先頭にある項目ほど上に表示されます。

## 2. 画像を追加する

画像を掲載する場合は、ファイルを `public/images/` に置きます。

```text
public/images/example.jpg
```

`news.json` の `image` は、次のように `public/` からの相対パスで指定します。

```json
"image": "images/example.jpg"
```

## 3. 内容を確認する

プロジェクトのルートで、依存関係をインストールします。

```bash
npm ci
```

JSON の形式を確認します。

```bash
node -e "JSON.parse(require('fs').readFileSync('public/news.json', 'utf8')); console.log('valid JSON')"
```

ローカルで確認します。

```bash
npm run dev
```

ブラウザで表示されたお知らせを確認してください。

## 4. 公開用ファイルを生成する

```bash
npm run build
```

このコマンドにより、`public/news.json` と `public/images/` の内容が `docs/` に反映されます。

## 5. GitHubへ反映する

変更をコミットして `master` ブランチへプッシュします。

```bash
git add public/news.json public/images docs

git commit -m "お知らせを更新"

git push origin master
```

画像だけを更新する場合も、ビルド後の `docs/` を含めてコミットしてください。

## 公開に関する補足

このサイトは `vite.config.js` の設定により、ビルド成果物を `docs/` に出力します。GitHub Pages が `master` ブランチの `/docs` を公開元として設定されていれば、プッシュ後にそのまま反映されます。

開発時と公開時の読み込み元は次のとおりです。

- 開発時: `public/news.json`
- GitHub Pages: ビルド後の `docs/news.json`
