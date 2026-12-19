# 運用文書

この区分は、保守担当者が繰り返し実行する更新・公開手順を管理します。

## 文書一覧

- [依存関係更新](update-dependencies.md): cooldown、例外承認、固定 snapshot と隔離検証を説明します。
- [FFmpeg 安定版の更新](update-stable-ffmpeg.md): upstream リリースの確認、
  aoirint fork のパッチ移植、Docker matrix 更新、公開前検証を説明します。
- [FFmpeg master の更新](update-master-ffmpeg.md): Docker の安定版参照とは独立した
  fork のfast-forwardを説明します。
- [Docker イメージの公開](publish-images.md): `main` への push を契機とする
  Docker Hub・GHCR への公開と、GitHub Release の作成条件を説明します。
- [Docker コマンド例の書き方](write-docker-examples.md): README や利用文書の実行例の表記を説明します。

workflow、レジストリ、認証、リリース規則、更新対象ファイルが変わったときに
この区分を更新します。
