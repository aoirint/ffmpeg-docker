# 長いコマンドの実行例

POSIX 互換シェルでコマンドを複数行にするときは、次のルールに従う。

- コマンド名と、サブコマンドがある場合はその名前から書き始める。
- 続く行は半角スペース2つで字下げし、最後の行を除いて行末にバックスラッシュを付ける。
- オプションとその値は同じ行に置く。
- 同じ意味の公式な長いオプション名があれば、その名前を使う。
- コマンド名、サブコマンド名、オプション名はクォートしない。固定値はシングルクォート、
  シェルで展開する値はダブルクォートで囲む。

## Docker

- イメージを別の行に置き、その後にコンテナへ渡す引数を書く。
- カレントディレクトリ全体を読み書き可能な `/work` にマウントするときは、
  `--volume './:/work:rw'` を使う。
- 他のマウントでは、マウント元、マウント先、アクセスモードを明示する。
- 公開済みの外部イメージは完全修飾名を使い、配布元のレジストリで確認した
  ダイジェストに固定する。このリポジトリでまだ公開していないイメージのダイジェストは捏造しない。

`input.txt` を置いた作業用ディレクトリで、
[BusyBox の Docker 公式イメージ](https://hub.docker.com/_/busybox)を使って
`output.txt` にコピーする：

```sh
docker run \
  --rm \
  --volume './:/work:rw' \
  --workdir '/work' \
  'docker.io/library/busybox:1.37.0-glibc@sha256:555de78fa64c3a15fd442992286d06d568b3a7d704fb8c9bf628b435d529d2a2' \
  cp \
  'input.txt' \
  'output.txt'
```

## FFmpeg

- 入力と出力のオプションの順序を保持する。
- 出力先のパスは別の行に置く。

[FFmpeg の `libopus` エンコーダー](https://ffmpeg.org/ffmpeg-codecs.html#libopus)を使い、
`input.mp4` の音声を Opus に変換して Ogg ファイルに保存する：

```sh
ffmpeg \
  -i 'input.mp4' \
  -vn \
  -codec:a 'libopus' \
  'output.ogg'
```
