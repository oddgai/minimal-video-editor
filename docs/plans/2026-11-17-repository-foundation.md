# リポジトリ開発基盤整備 実装計画

**目的:** 人間とAIが同じ手順と品質基準を使い、変更の理由と動作を理解したうえで安全に開発できるようにする。

**対象:** Issue #3（リポジトリの整備）。

## 構成

| 役割 | 置き場所 |
| --- | --- |
| 常に守る最低限のルール | `AGENTS.md` |
| 作業の進め方の土台 | [pstack](https://github.com/cursor/plugins/tree/main/pstack)（`.claude/settings.json`で有効化） |
| リポジトリ固有の手順 | `.agents/skills/`（Claude Code用に`.claude/skills`からリンク） |
| ツールのバージョンと検証タスク | `mise.toml`、`mise.lock` |
| コミット時の検査 | `.pre-commit-config.yaml` |
| Pull Requestの検証 | `.github/workflows/ci.yml` |

## 判断

- pstackはリポジトリに複製せず、プラグインとして参照する。複製すると更新への追従とライセンス表示を自分たちで保守することになるため。
- 検査ツールはすべてmiseで導入し、pre-commitはローカルフックとして呼び出す。ローカルとCIで同じバージョンと設定を使うため。構成は[mise + pre-commitの記事](https://i9wa4.github.io/blog/2026-01-06-mise-pre-commit.html)を参考にした。
- 検査はgitleaks、pinact、zizmor、ghalint、actionlintに絞る。記事にあるStyLua、shfmt、rumdlなどは対象のファイルがないか、セキュリティに関係しないため入れない。
- gitleaksのコミット時フックはステージした変更だけを見る。CIでは何もステージされていないので、`mise run lint`で履歴全体も検査する。
- CIを`lint`と`test`に分ける。`GITHUB_TOKEN`は`lint`だけに渡し、Pull Requestのコードを実行する`test`には渡さない。

## 採らない範囲

- 新しい言語・パッケージマネージャー、独自CIサービス、重いE2E基盤は追加しない。
- リリースビルド・署名・公証、FFmpegバイナリの同梱は別Issueで扱う。
