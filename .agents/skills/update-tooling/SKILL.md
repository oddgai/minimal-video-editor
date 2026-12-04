---
name: update-tooling
description: mise.tomlのツール、GitHub Actions、pre-commitフック、依存関係を追加・更新する手順と、lintの失敗への対処。mise.toml・mise.lock・.github/workflows/・.pre-commit-config.yamlを編集するとき、またはmise run lintが失敗したときに使う。
---

# ツールとCIを更新する

## miseのツール

1. `mise.toml`のバージョンを書き換える。
2. `mise lock`を実行し、`mise.lock`を同じコミットに含める。手で編集しない。CIは`mise install --locked`で導入するので、lockにないツールは失敗する。
3. `mise run ci`を実行する。

出所検証（attestation・cosign）が失敗しても、`MISE_GITHUB_ATTESTATIONS=false`などで無効にしない。Homebrew版miseが2026.12.2より古い場合は、`brew upgrade mise`で直る。

## GitHub Actions

- Actionの追加は`uses: owner/repo@vX`と書いてから`pinact run`でSHAに固定する。更新は`pinact run --update`を使う。
- workflowは`permissions: {}`とし、ジョブごとに必要な権限だけを与える。ジョブには`timeout-minutes`、checkoutには`persist-credentials: false`を付ける。
- `GITHUB_TOKEN`は`lint`ジョブだけに渡す。PRのコードや依存関係のスクリプトを実行する`test`ジョブには渡さない。

## lintの失敗

| 検査 | 対処 |
| --- | --- |
| pinact | `pinact run`で直し、差分のSHAとバージョンを確認する |
| zizmor、ghalint、actionlint | 指摘された設定を直す。除外する場合は対象を1件に絞り、理由をコメントに書く |
| gitleaks | 本物の秘密情報なら、まず失効させる。履歴から消すだけでは足りない。誤検出なら`.gitleaksignore`にfingerprintを足す |

zizmorは`GITHUB_TOKEN`がないと、SHAとバージョンコメントの一致などオンラインの検査を省く。Actionを変更したら、`GITHUB_TOKEN=$(gh auth token) mise run lint`でCIと同じ検査をする。

## 依存関係

npmパッケージはpnpm、RustのcrateはCargoで更新し、`pnpm-lock.yaml`または`src-tauri/Cargo.lock`を同じコミットに含める。
