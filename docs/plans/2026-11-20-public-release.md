# 公開リリース実装計画

## 成果物

- `.github/workflows/release.yml`: タグ/手動起動、macOS 2種（Apple Silicon / Intel）のビルド、チェックサム、ドラフトRelease。
- `docs/releasing.md`: 日本語でバージョン更新、タグ、Secrets、公開確認、依存条件を説明。
- `README.md`: 英語のDownloadと要件を案内。
- 必要なら`.gitignore`等: リリース生成時の不要ファイルを防ぐ。

## 手順

1. ワークフローのトリガーと権限を定義する。PRからRelease権限を与えず、タグ時のみ `contents: write` にする。
2. macOS ARM64/Intelを各ネイティブrunnerでビルドし、検証用artifactを保存する。
3. タグビルドではバージョン一致、ライセンスファイル、Apple Secretsを検査してから成果物を作る。
4. 成果物のSHA-256一覧を作り、タグを検証したうえでドラフトReleaseを作る。
5. 日本語リリース手順と英語READMEのダウンロード案内を追加する。
6. actionlint、YAML/JSON妥当性、差分確認を行う。ローカルビルド可能な範囲も実施する。

## 未解決の公開前条件

- アプリの利用条件を決めて `LICENSE` を追加する。
- Apple Developer証明書とnotarization認証情報をGitHub Secretsに設定する。
- FFmpeg/ffprobeの配布要件を満たすライセンス通知を用意する（現状は別途導入で同梱しない）。
