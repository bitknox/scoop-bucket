# bitknox/scoop-bucket

Scoop manifests for [hum](https://humtui.dev), on Windows:

```sh
scoop bucket add extras
scoop bucket add hum https://github.com/bitknox/scoop-bucket
scoop install hum
```

This also installs mpv, yt-dlp and Deno, which hum plays YouTube Music through.
`bucket/hum.json` is written by hum's release workflow for each release.
