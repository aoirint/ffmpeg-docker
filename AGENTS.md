# AGENTS.md

FFmpeg の Docker イメージを保守するリポジトリです。
`ubuntu-aoirint` 版は、
[aoirint/FFmpeg](https://github.com/aoirint/FFmpeg) と連動します。
エージェント指示、設計文書、リリース運用文書はフォーク側ではなく、このリポジトリで管理します。

## 作業時のルール

- 実装は `origin/main` から `.agents/worktrees/` に作った隔離 worktree で行います。
  既存の worktree と元のチェックアウトの未コミット変更は保持します。
- Dockerfile、ビルド依存関係、GitHub Actions、公開タグを変更するときは、
  通常版・NVIDIA 版・`ubuntu-aoirint` 版への影響を確認します。
- `ubuntu-aoirint` の参照バージョンを変えるときは、フォークのタグ、コミット、
  パッチの適用状態と照合します。
- Dockerfile、workflow、公開規則、フォーク連携を変更したら、
  [該当する文書](docs/README.md)も同じ変更で更新します。
- フォークのローカルクローンが必要な場合は、元のチェックアウト直下の
  `.agents/references/FFmpeg` を使います。作業用 worktree ごとにクローンを作りません。
- 秘密値を追跡ファイル、ログ、PR 本文へ書きません。

## 作業別の参照先

- イメージ構成やフォーク: [イメージバリアント](docs/architecture/image-variants.md)、
  [FFmpeg の参照元](docs/domain/ffmpeg-sources.md)
- 依存関係やビルドの変更: [ローカル検証](docs/operations/update-dependencies.md#ローカル検証)。
  変更に応じて検証を実行し、省略した検証と理由は PR に記載します。
- 公開・リリース: [Docker イメージの公開](docs/operations/publish-images.md)
- README・利用文書に載せる実行例: [Docker コマンド例の書き方](docs/operations/write-docker-examples.md)

## Agent Skills

該当するスキルを作業に合わせて使います。複数該当する場合は組み合わせます。

- APM と worktree: `apm-workflow`、`git-worktree-workflow`
- 実装・コンテナ・CI: `code-quality-check`、`docker-quality-check`、`github-actions-quality-check`
- セキュリティと供給元の確認: `security-check`
- 文書と変更履歴: `domain-architecture-docs-workflow`、`prose-quality-check`、`changelog-workflow`
- コミットと GitHub 上の作業: `commit-message-quality-check`、`github-workflow`

APM 管理ファイルを変更するときは、適格な CLI を使い、
[台帳を再構築する手順](.agents/skills/apm-workflow/references/cli-selection.md#12-complete-a-new-or-rebuilt-deployment-ledger)
に従います。旧 lockfile と所有が確認できた生成物を保管してから
`apm lock`、`apm install` を実行します。pin と展開差分をレビューし、
`apm install --frozen`、`apm audit --ci` で確認します。
第三者スキルは完全なコミット SHA に固定し、ロックファイルと
[第三者通知](THIRD_PARTY_NOTICES.md)を同じ変更で更新します。

## コミットと PR

- コミットメッセージと PR タイトルは Conventional Commits 形式にします。
- PR のタイトルと本文は日本語で書き、検証結果と省略事項を記載します。
- Markdown はリポジトリの [markdownlint 設定](.markdownlint-cli2.yaml)に従います。
- squash merge の件名は `<PRタイトル> (#<PR番号>)` にします。
