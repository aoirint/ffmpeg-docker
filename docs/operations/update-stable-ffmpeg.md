# FFmpeg 安定版の更新

## 目的

新しい upstream FFmpeg 安定版と、それに `rtmp_strict_paths` パッチを適用した
aoirint 派生版を同じ ffmpeg-docker リリースで公開できる状態にします。

## 前提

- Git
- Docker と Make（イメージのビルド検証用）
- フォークの公開に必要な `aoirint/FFmpeg` への書き込み権限

## 手順

1. [FFmpeg フォーク](../domain/ffmpeg-sources.md#対象)のローカルクローンを用意します。
   クローン内で `git remote -v` を実行し、`origin` が `aoirint/FFmpeg`、
   `upstream` が `FFmpeg/FFmpeg` を指すように設定します。
2. `origin` と `upstream` を fetch し、新しい upstream の `n<version>` タグと
   対応する `release/<major>.<minor>` を確認します。
3. 対応する `release/<major>.<minor>-aoirint` を upstream release branch と
   同期し、`rtmp_strict_paths` と `rtmp_strict_stream_file` の既存パッチを移植します。
4. [ドメイン文書の検証点](../domain/ffmpeg-sources.md#更新時の検証点)に従い、
   application と stream path の不一致が有効時だけ I/O エラーになることを
   aoirint/FFmpeg 側で検証します。
5. `aoirint/FFmpeg` への書き込み権限が必要です。フォークの PR をレビュー・統合してから、
   `<version>-aoirint.<revision>` タグを作成し、対象ブランチとタグを公開します。
   Docker 側から参照できることを `git ls-remote` で確認します。
6. ffmpeg-docker の `Dockerfile` にある既定 `FFMPEG_VERSION` を
   確認した upstream tag の完全 commit SHA へ更新します。
7. `.github/workflows/main.yml` の `ubuntu` と `nvidia` を upstream の完全 SHA、
   `ubuntu-aoirint` を派生 tag の完全 SHA へ更新します。
8. Dockerfile と workflow に旧バージョンが残っていないことを検索し、
   `make build` と `make build-nvidia` を実行します。
9. 更新ブランチを ffmpeg-docker に push するには書き込み権限が必要です。
   PR に upstream タグ、fork タグ、パッチ検証、Docker 検証結果を記録します。
   マージ前に [Docker イメージの公開](publish-images.md) の手順で Docker Hub と GHCR の
   公開設定を確認します。

## 失敗時の扱い

- upstream の RTMP 実装変更でパッチの意味を確認できない場合は、fork タグと
  Docker 更新を公開せず、移植方法を先にレビューします。
- Docker ビルドが失敗した場合は、成功済みの既存タグを移動しません。
- 誤った fork タグを公開した場合は同名タグを上書きせず、修正コミットから
  revision を増やした新しい派生タグを作成します。

## 更新契機

新しい FFmpeg 安定版、安定版 point release、または派生パッチの修正が必要に
なったときに実行します。

## 依存関係と移行時の追加確認

APT snapshot、例外承認、静的 library 更新、隔離した RTMP / TLS 検証は
[依存関係更新](update-dependencies.md)に従います。
TLS の既定値が変わる版では、CA trust と hostname 検証を新旧で比較します。
本番接続で試験せず、fixture CA と internal network を使って確認してください。
