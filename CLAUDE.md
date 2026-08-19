# zaiko-scanner 向け Claude Code 設定

## 本番環境
- フロントエンド（`index.html`/`scan.html`/`admin.html`/`products.html`/`domains.html`）: GitHub Pages配信（`main`ブランチのルート）
- バックエンド: GAS Web App + スプレッドシート（`マスタ`シート=JAN/URL、`許可ドメイン`シート=登録可能ドメイン一覧）
- 公開URL: https://toshin-unyu.github.io/zaiko-scanner/
- JAN/QRコードをスマホカメラで読み取り、登録済み商品ページへ遷移する構成

## リポジトリはPublicである必要がある
- Toshin-unyu OrganizationのGitHubプランでは、Private repoに対してGitHub Pagesを有効化できない（422エラー）
- このリポジトリをPrivate化しない。ソースコードに秘密情報（APIキー・スクリプトID等）を含めない

## GASデプロイ時の注意
- `cd gas && clasp push --force` はHEADの更新のみ。Web App（`doGet`経由でアクセスされるURL）は固定バージョンデプロイを指している場合があり、`clasp push`だけでは反映されないことがある
- デプロイ後は`clasp deployments`で既存デプロイIDを確認し、必要なら`clasp deploy --deploymentId <既存デプロイID>`で更新する
- `gws script +push`を使う場合は`.claspignore`を無視するため、`clasp push --force`を優先するか、対象ディレクトリを絞って実行する
