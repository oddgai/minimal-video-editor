# リリース手順

## 配布物

- macOS Apple Silicon: aarch64-apple-darwinのDMG
- macOS Intel: x86_64-apple-darwinのDMG
- Windows x64: NSISインストーラー（.exe）

FFmpeg/ffprobeは同梱しません。利用者には別途インストールしてPATHへ追加するよう案内してください。Windowsのネイティブ動作は未検証の部分があるため、公開前にWindows実機でインストール、動画読込、編集、書き出しを確認してください。

## 公開前に必要な設定

### アプリのライセンス

リポジトリにLICENSEがない状態では、タグ起点のReleaseワークフローは停止します。アプリの利用条件とライセンスを決定し、内容を確認したLICENSEを追加してから公開してください。自動的にライセンスを選んだり、他の依存ライセンスをアプリのライセンスとして扱ったりしないでください。

### Apple署名とnotarization

GitHubリポジトリの **Settings → Secrets and variables → Actions** に以下を登録します。

| Secret | 内容 |
| --- | --- |
| APPLE_ID | Apple Developerアカウントのメールアドレス |
| APPLE_PASSWORD | notarization用アプリ用パスワード |
| APPLE_TEAM_ID | Apple Developer Team ID |
| APPLE_CERTIFICATE | Developer ID Application証明書を含む.p12をBase64化した値 |
| APPLE_CERTIFICATE_PASSWORD | .p12を書き出す際に設定したパスワード |
| KEYCHAIN_PASSWORD | CI上で一時キーチェーンを作るための任意の強いパスワード |

証明書はmacOSのキーチェーンから.p12として書き出し、openssl base64 -A -in certificate.p12でBase64値を作れます。秘密情報や証明書ファイルをチャット、Issue、リポジトリに貼らず、GitHub Secretsにだけ登録してください。Apple Developerの契約とDeveloper ID証明書が必要です。

## リリース手順

1. package.json、src-tauri/Cargo.toml、src-tauri/tauri.conf.jsonのバージョンを同じ値に更新する。
2. pnpm install --frozen-lockfile、pnpm check、pnpm build、pnpm test、cargo test --manifest-path src-tauri/Cargo.tomlを実行する。
3. macOSとWindowsで手動確認する。特に各OSのインストール、FFmpeg/ffprobe検出、プレビュー、編集、キャンセルを含む書き出しを確認する。
4. 変更をmainに反映する。Releaseワークフローはmainに含まれていないタグのコミットを拒否する。
5. vX.Y.Z形式のタグを作成してpushする。例: git tag v0.1.0 && git push origin v0.1.0。
6. ActionsのRelease buildsワークフローで3つのOS/CPU成果物がすべて成功したことを確認する。
7. GitHub Releasesに作成されたドラフトを開き、生成された説明、3つのインストーラー、SHA256SUMSを確認する。
8. ライセンス、インストール手順、FFmpeg/ffprobeが別途必要な点を確認し、問題がなければドラフトを公開する。

タグは3つのバージョン値と完全一致する必要があります。タグビルドはライセンスファイルとすべてのApple Secretsがない場合に失敗します。タグを作る前にバージョンと公開前条件を必ず確認してください。

## 手動ビルド

Actionsの **Release builds → Run workflow** は3種類のインストーラーを検証用artifactとして7日間保存します。手動ビルドは署名認証情報を受け取らず、Releaseを作成せず、macOSパッケージにも署名/notarizationを行いません。これらのartifactを一般利用者向けに公開しないでください。

## 利用者への案内

- macOS: DMGを開いてアプリをApplicationsへ移動する。署名とnotarization済みのリリースを使う。
- Windows: NSISインストーラーを実行する。Windows署名は設定していないため、SmartScreenの警告が表示される場合がある。
- 両OS: FFmpegとffprobeを個別に導入する。Windowsでは両方を含むbinディレクトリをPATHへ追加する。
- 不具合を報告する場合、OS、CPU、アプリのバージョン、FFmpeg/ffprobeのバージョン、再現手順を記載してもらう。
