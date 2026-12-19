# FFmpeg master の更新

## 目的

aoirint/FFmpeg の `master` を upstream `master` へfast-forwardします。
ffmpeg-docker のイメージは安定版タグを使用するため、この操作では
Docker workflowの参照versionを変更しません。

## 前提

- Git
- フォークの公開に必要な `aoirint/FFmpeg` への書き込み権限

## 手順

1. [FFmpeg フォーク](../domain/ffmpeg-sources.md#対象)のローカルクローンを用意します。
   クローン内で `git remote -v` を実行し、`origin` が `aoirint/FFmpeg`、
   `upstream` が `FFmpeg/FFmpeg` を指すように設定します。
2. フォークで `origin/master` と `upstream/master` を fetch します。
3. `git merge-base --is-ancestor origin/master upstream/master` で、フォークを
   fast-forward で更新できることを確認します。
4. upstream の ``master`` をフォークの ``master`` に push し、リモートの SHA を読み戻します。
5. upstream とフォークの両方から同じ SHA を取得できることを確認します。
6. ffmpeg-docker の workflow matrix に master の SHA を追加していないことを
   確認します。

## 失敗時の扱い

fork固有コミットによってfast-forwardできない場合は `master` を強制更新しません。
差分の所有者と移行方法をレビューしてから、mergeまたはrebase方針を決定します。

## 更新契機

aoirint/FFmpeg の `master` を新しいupstream `master` へ進めるときに実行します。
Docker イメージの FFmpeg revision は、安定版更新の手順でのみ変更します。
