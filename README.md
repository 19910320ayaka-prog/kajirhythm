# 家事リズム

週1、隔週、月1、指定日数ごとの家事を忘れないためのPWAです。

## スマホで使う流れ

1. GitHubで新しいリポジトリを作ります。
2. このフォルダの中身をすべてアップロードします。
3. GitHubの `Settings` → `Pages` を開きます。
4. `Build and deployment` の `Source` を `Deploy from a branch` にします。
5. `Branch` を `main` / `/root` にして保存します。
6. 表示されたURLをスマホで開き、ブラウザのメニューからホーム画面に追加します。

## ファイル

- `index.html`: アプリ本体
- `manifest.webmanifest`: ホーム画面追加用の設定
- `service-worker.js`: オフライン起動用
- `icon.svg`: アプリアイコン
- `.nojekyll`: GitHub Pagesでそのまま配信するための空ファイル
