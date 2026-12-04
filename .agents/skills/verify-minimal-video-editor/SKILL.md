---
name: verify-minimal-video-editor
description: Minimal Video Editor（Tauriデスクトップアプリ）を実際に操作して動作を確かめる手順。UI・プレーヤー・書き出しの変更を検証するとき、E2Eテストを追加・修正するとき、CIのE2E失敗を調べるときに使う。
---

# 動作を検証する

## 準備

`mise run setup`を一度実行する。FFmpegとffprobeが必要で、E2Eは`libx264`も使う。

確認: `ffmpeg -hide_banner -encoders | grep libx264`が1行以上を返し、ポート1420が空いている。`pnpm dev`が起動中の場合、Playwrightはそれを再利用するので、別のworktreeのサーバーでないことを確かめる。

## 操作する

| 確かめたいこと | 方法 |
| --- | --- |
| 画面操作、ショートカット、書き出し要求の内容 | `pnpm test:ui tests/e2e/editor.spec.ts -g "<テスト名の一部>"` |
| 音ズレ補正中のプレビュー | `pnpm test:ui tests/e2e/player.spec.ts` |
| 書き出したファイルの中身、キャンセル、上書き防止 | `cargo test --manifest-path src-tauri/Cargo.toml --test media_integration` |
| チャプター検出 | `cargo test --manifest-path src-tauri/Cargo.toml --test detection_integration` |
| macOSの実WebViewでの再生 | 下のネイティブ再生プローブ |

E2EはIPC境界を`tests/e2e/native-mock.ts`で置き換える。実際のファイル出力はE2Eでは証明できないので、Rust統合テストで確かめる。

### ネイティブ再生プローブ

`src/player.ts`か`src-tauri/src/preview.rs`を変えたら、macOSで実行する。ウィンドウが数秒開く。素材は合成し、実動画を使わない。

```sh
dir=$(mktemp -d)
ffmpeg -v error -f lavfi -i testsrc2=size=320x180:rate=24 -f lavfi -i anullsrc=r=48000:cl=stereo \
  -t 20 -c:v libx264 -g 48 -pix_fmt yuv420p -c:a aac "$dir/probe.mp4"
pnpm build
MVE_PLAYBACK_FILE="$dir/probe.mp4" MVE_PROBE_OFFSET=0.25 \
  cargo run --manifest-path src-tauri/Cargo.toml --features tauri/custom-protocol --example playback_probe
rm -r "$dir"
```

変更前のコミットでも同じ条件で実行し、終了コードと`PLAYBACK_REPORT`の値を比べる。シークを変えた場合は、`-t 200`の素材と`MVE_PROBE_MODE=seek`でも実行する。

## 証拠

- E2E: `playwright-report/`（`pnpm exec playwright show-report`で開く）。失敗時のトレースは`test-results/`に残る。
- CIのE2E失敗: `gh run download <run-id>`で同じ2つを取得する。
- PRには、実行したコマンドと結果、実行しなかった検証を書く。Windowsの対話操作とmacOSの実WebViewはCIで検証していない。

## テストを足す

- 状態変換は`tests/*.test.ts`、FFmpegを通る処理は`src-tauri/tests/`、画面操作の連携は`tests/e2e/`に置く。
- 素材はテスト内でFFmpegから生成し、短く固定長にする。
- 複数段階の操作は`test.step`で区切り、操作と期待結果を日本語か英語の文で書く。
