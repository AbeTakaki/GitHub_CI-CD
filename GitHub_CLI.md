## ログイン
`gh auth login`

## ログイン状態の確認
`gh auth status`

## help コマンド
`gh --help`

## リポジトリリストの取得
`gh repo list`

## workflow の実行
`gh workflow run [workflowファイル名] -f [入力パラメータ名]=[パラメータ]`

## 2.10 まとめ
- GitHub Actions は自動化に活用できる、汎用的なワークフローエンジン
- GitHub Actions はワークフローファイルと呼ばれる YAML ファイルへ実装します。配置先は `.github/workflows` ディレクトリ
- GitHub Actions はワークフローやジョブ、ステップなどから構成される。ワークフローではイベントをトリガーに、指定したランナーでジョブを起動しる。またステップではシェルコマンドやアクションを指定できる
- ワークフローの実行ログはGitHub CLI から確認できる
  ```
  # 実行中のワークフロー実行ログの確認
  gh run watch
  # 終了済みのワークフローの実行ログの確認
  gh run view
  ```
- GitHub Actions エラーには、構文エラーと実行時エラーがある。GitHub Actions は終了ステータス、ワークフローの成功と失敗を判断する
- ワークフローはプルリクエストなどの GitHub イベントで起動する。手動実行や定期実行も可能。また再実行やキャンセル、無効化もサポートする。
- GitHub-Hosted Runners は Ubuntu と Windows と macOS が利用できる。様々なソフトウェアがインストール済みで、エフェメラルな環境を提供する。
- アクションは再利用可能なコンポーネントです。 GitHub Marketplace はアクションの検索に便利です。 Verified Creators はアクション選択時の判断材料になる。
- パブリックリポジトリであれば GitHub Actions は無料。一方でプライベートリポジトリは、使用時間とストレージ使用料に応じた従量課金
