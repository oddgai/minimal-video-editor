# アプリ公開の設計

## 目的

macOSの利用者がGitHub Releasesからインストーラーを取得できるようにする。FFmpeg/ffprobeは今回同梱せず、別途インストールが必要なことを公開前後の案内で明記する。

## 目標と対象外

- macOS Apple Silicon / Intel向けDMGを作る。
- `v*` タグから検証後のドラフトReleaseを作成し、成果物とSHA-256チェックサムを付ける。
- `workflow_dispatch` は成果物確認用にし、Releaseを作らない。
- FFmpeg同梱、アプリ自動更新、Windows向け配布、App Store配布は対象外。

## アプローチ

1. 手動手順だけにする: 最も単純だが、再現性と複数CPU向けビルドに弱い。
2. タグ起点のGitHub Actionsで2種のDMGを作る（採用）: 再現でき、CPUごとのネイティブビルドを自動化できる。Apple署名情報とアプリライセンスが用意できるまでは公開Releaseを作れないようにする。
3. Tauri updaterや別の配布サービスを使う: 更新機能や複雑な配布運用を今回先取りするため対象外。

## 方式

- `macos-15` で `aarch64-apple-darwin`、`macos-15-intel` で `x86_64-apple-darwin` のDMGを作成する。
- リリースタグは `package.json`、`src-tauri/Cargo.toml`、`src-tauri/tauri.conf.json` のバージョンと一致させる。
- macOS公開ビルドはDeveloper ID署名とApple notarizationを必須にし、必要なSecretsが欠けていたら失敗させる。手動ビルドはアドホック署名のみとし、notarizationは行わない。
- タグからドラフトReleaseを作り、チェックサムを添付する。公開前に人が説明とファイルを確認する。
- アプリのライセンスは選定が必要。承認済みの `LICENSE` がない場合、リリースを止める。依存ライセンス一覧の生成も別途必要。

## 制約

- FFmpeg/ffprobeは配布物に含めない。利用者がインストールしてPATHに追加する。
- Apple署名/notarizationに必要な認証情報はGitHub Actions Secretsへ登録する。チャットやリポジトリに秘密情報を置かない。
