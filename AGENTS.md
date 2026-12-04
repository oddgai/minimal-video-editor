# 開発ルール

- 作業の進め方は[pstack](https://github.com/cursor/plugins/tree/main/pstack)に従い、このリポジトリ固有の手順は`.agents/skills/`を使う。
- 依存関係はpnpm、ツールのバージョンは`mise.toml`で管理する。
- 元動画と既存の出力を上書きしない。書き出しで再エンコードしない。
- 個人の動画、実ファイルパス、秘密情報をコード・テスト・ログに含めない。
- 文書は日本語、ルートの`README.md`は英語で書く。長期的な技術判断は`docs/adr/`に残す。
- 完了前に`mise run ci`を通す。実行できなかった検証はPRに書く。
