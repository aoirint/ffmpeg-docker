# Long Command Examples

For multiline POSIX shell commands:

- Start with the command and any subcommand.
- Indent continuation lines by two spaces. End each line except the last with a backslash.
- Keep each option and its value on the same line.
- Use the official long option name when an equivalent exists.
- Leave command, subcommand, and option names unquoted. Use single quotes for literals
  and double quotes for shell expansions.

## Docker

- Put the image on its own line, followed by the arguments passed to the container.
- Use `--volume './:/work:rw'` to mount the entire current directory read-write at `/work`.
- For other mounts, specify the source, destination, and access mode explicitly.
- For published external images, use the fully qualified image name and pin it to a
  digest verified from the publisher's registry. Do not invent digests for images
  the current repository has not published yet.

From a scratch directory containing `input.txt`, use the
[BusyBox Docker Official Image](https://hub.docker.com/_/busybox) to copy
it to `output.txt`:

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

- Keep input and output options in their original order.
- Put the output path on its own line.

With [FFmpeg's `libopus` encoder](https://ffmpeg.org/ffmpeg-codecs.html#libopus),
extract audio from `input.mp4` as Opus in an Ogg file:

```sh
ffmpeg \
  -i 'input.mp4' \
  -vn \
  -codec:a 'libopus' \
  'output.ogg'
```
