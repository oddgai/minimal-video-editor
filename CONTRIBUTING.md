# 開発ガイド

## 準備

1. FFmpeg（`libx264`を含むビルド）を入れる。macOSではXcode Command Line Tools、WindowsではMSVC C++ビルドツールとWebView2も必要です。Linuxで必要なパッケージは[CIの設定](.github/workflows/ci.yml)を参照してください。
2. [mise](https://mise.jdx.dev/) 2026.12.2以降を入れ、`mise.toml`の内容を確認してから次を実行します。

```sh
mise trust
mise install
mise run setup
```

`mise run setup`は依存関係、Playwrightのブラウザー、Gitフックを導入します。アプリは`pnpm desktop`で起動します。

## 検証

| コマンド | 内容 |
| --- | --- |
| `mise run lint` | gitleaks、actionlint、ghalint、pinact、zizmorによる検査 |
| `mise run test` | 型検査、ビルド、単体・統合・E2Eテスト |
| `mise run ci` | 上の両方。GitHub Actionsも同じタスクを実行します |

コミット時には、変更したファイルに関係する`lint`の検査だけが走ります。

## 開発の進め方

ルールは[AGENTS.md](AGENTS.md)、具体的な手順は[`.agents/skills/`](.agents/skills/)にあります。人が読む手順書としても使えます。

進め方の土台には[pstack](https://github.com/cursor/plugins/tree/main/pstack)を使います。Claude Codeでは`.claude/settings.json`により導入を案内され、`/pstack:poteto-mode`で始められます。Cursorでは`/add-plugin pstack`で導入します。
