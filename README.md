# Models

The machine-learning models that koshizuow's public projects download when they build their packages, each with
where it comes from, how it was converted, its licence and its checksums. The files themselves are release
assets, not in git.

| Release | Files | Used by | From | Licence |
|---|---|---|---|---|
| [`rmvpe-ncnn-v1`](https://github.com/koshizuow/models/releases/tag/rmvpe-ncnn-v1) | `rmvpe.ncnn.param`, `rmvpe.ncnn.bin` (181 MB) | [Kotone](https://github.com/koshizuow/kotone-pitch-editor) | RMVPE, the RVC project's weights, converted to ncnn | MIT ([rmvpe-ncnn/](rmvpe-ncnn/)) |
| [`yorishiro-tracking-v1`](https://github.com/koshizuow/models/releases/tag/yorishiro-tracking-v1) | `yorishiro-tracking-v1.tar.gz` (20 MB) | [Yorishiro](https://github.com/koshizuow/yorishiro) | MediaPipe's face and hand models, ICT-FaceKit fit data, Yorishiro's eye model | Apache-2.0, MIT ([yorishiro-tracking/](yorishiro-tracking/)) |

## Rules

- A release's tag is never moved or deleted, and its files are never replaced: a project pins a tag and the files'
  SHA-256, and an old version of it has to keep building. A changed model is a new release (`rmvpe-ncnn-v2`).
- Each release carries its files, `SHA256SUMS` and the model's licence text. Its folder here says where the model
  comes from, how it was converted and checked.
- A project that ships a model in its packages ships its licence text with it.

## Downloading

    curl -sSfLO https://github.com/koshizuow/models/releases/download/rmvpe-ncnn-v1/rmvpe.ncnn.bin
    sha256sum -c --ignore-missing SHA256SUMS

The repository's own files (these notes, scripts) are under the Apache License 2.0 ([LICENSE](LICENSE)); each model
is under its own licence, named in its folder.
