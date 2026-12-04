---
name: change-media-pipeline
description: FFmpeg呼び出し、書き出し、プレビュー配信、チャプター検出、音ズレ補正を変更するときの制約と検証方法。src-tauri/src/のexport.rs・media.rs・preview.rs・detection*.rsまたはsrc/player.tsを編集する前に使う。
---

# メディア処理を変更する

## 先に読むADR

| 変更する箇所 | ADR | 対応するテスト |
| --- | --- | --- |
| `src-tauri/src/export.rs`、`media.rs` | `docs/adr/0002-*.md` | `src-tauri/tests/media_integration.rs` |
| `src-tauri/src/preview.rs` | `docs/adr/0003-*.md` | `src-tauri/tests/preview_stream.rs` |
| `src-tauri/src/detection*.rs` | `docs/adr/0004-*.md` | `src-tauri/tests/detection_integration.rs` |
| `src/player.ts` | `docs/adr/0005-*.md` | `tests/player.test.ts`、`tests/e2e/player.spec.ts` |
| FFmpegの探索・同梱 | `docs/adr/0006-*.md` | — |

ADRの決定を変える場合は、既存のADRを書き換えず、`docs/adr/README.md`に従って新しいADRを足す。

## 守ること

- 動画全体をJavaScriptのメモリに読み込まない。波形・サムネイル・プロキシを常時生成しない。
- 出力は一時ファイルに書き、成功時だけ公開する。キャンセル時は子プロセスと一時ファイルを回収する。
- 検出を速くする変更では、全走査と同じ境界を返すことをテストで示す。

## FFmpegのバージョン差を確かめる

CIはUbuntu 24.04のFFmpeg 6.1、Homebrewは最新版を使う。ffprobeの出力項目はバージョンによって省略されるので、必須とみなさない。FFmpegの引数かffprobeの解析を変えたら、6.1でも実行する。

```sh
mise install conda:ffmpeg@6.1.1
bin="$(mise where conda:ffmpeg@6.1.1)/bin"
MVE_FFMPEG="$bin/ffmpeg" MVE_FFPROBE="$bin/ffprobe" cargo test --manifest-path src-tauri/Cargo.toml
```
