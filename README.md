# ProxyIndicatorR　<sub><sup>[👏 Web拍手を送る](https://script.google.com/macros/s/AKfycbwu87NOfI1D063CgzvcfWmPQ9T2pOKdOXh_JVX5nop_zGRQxTA-IVnkT5i3uCxl1rCQSg/exec?app=UHJveHlJbmRpY2F0b3JS)</sup></sub>

Windows の通知領域で手動プロキシの状態を確認し、アイコンの左クリックで ON／OFF を切り替えられます。自動検出、セットアップスクリプト、保存済みサーバー、除外一覧は保持します。

**v0.4.0　｜　Windows x64**

| 配布形式 | 使い方 | ファイルの確認 |
| --- | --- | --- |
| **[インストーラー版 EXE（約2.3 MB）](https://github.com/mezon-web/ProxyIndicatorR-Releases/releases/download/v0.4.0/ProxyIndicatorR-v0.4.0-Setup.exe)** | スタートメニューに登録し、自動起動を選べます。 | [SHA-256](https://github.com/mezon-web/ProxyIndicatorR-Releases/releases/download/v0.4.0/ProxyIndicatorR-v0.4.0-Setup.exe.sha256) |
| **[ポータブル版 ZIP（約282 KB）](https://github.com/mezon-web/ProxyIndicatorR-Releases/releases/download/v0.4.0/ProxyIndicatorR-v0.4.0.zip)** | 展開して起動します。自動起動の設定はありません。 | [SHA-256](https://github.com/mezon-web/ProxyIndicatorR-Releases/releases/download/v0.4.0/ProxyIndicatorR-v0.4.0.zip.sha256) |

<sup>[使い方](GUIDE.md)　｜　[更新内容](https://github.com/mezon-web/ProxyIndicatorR-Releases/releases/tag/v0.4.0)　｜　[変更履歴](CHANGELOG.md)　｜　[リリース一覧](https://github.com/mezon-web/ProxyIndicatorR-Releases/releases)</sup>

どちらも [.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) が必要です。インストーラー版は未導入の場合にセットアップで導入を選べます。ポータブル版は先に導入してください。

## 画面イメージ

画面右下の「PX」にポインターを合わせると、手動プロキシの状態が表示されます。左クリックでONとOFFを切り替えられます。

| ON（緑・下線が1本） | OFF（オレンジ・下線が左右に分かれる） |
| :---: | :---: |
| ![通知領域に緑のPXアイコンと「手動プロキシ ON」を表示した例](images/tray-on.png) | ![通知領域にオレンジのPXアイコンと「手動プロキシ OFF」を表示した例](images/tray-off.png) |

実際のアイコンと状態表示を使って、Windowsの通知領域を再現した図です。

## 起動・更新する

旧版や別の配布形式が起動中の場合は、先に通知領域のアイコンを右クリックして「終了」を選んでください。

- **インストーラー版**は `ProxyIndicatorR-v0.4.0-Setup.exe` を実行します。「サインイン時に自動起動」は初回はオフです。通知領域のアイコンを右クリックして後から変更できます。
- **インストーラー版を更新**する場合、アンインストールは不要です。新版のセットアップで「更新」を選び、「現在の設定を引き継いで更新」または「設定を変更して更新」を選んでください。
- **ポータブル版**は ZIP を展開し、`ProxyIndicatorR-v0.4.0` フォルダーの `ProxyIndicatorR.exe` を起動します。

セットアップで「デスクトップにショートカットを作成する」を選ぶと、現在のユーザーのデスクトップから起動できます。初回はオフです。旧版から追加する場合は「設定を変更して更新」を選んでください。

本体を更新せずに設定を変えたり、アプリを修復・削除したりする場合は、[セットアップをもう一度実行](GUIDE.md#メンテナンス)してください。

どちらも EXE と同じフォルダーの `使い方.html` をオフラインで読めます。

## 操作する

- 緑の「PX」に一本の下線があれば手動プロキシ ON、橙の「PX」に左右に分かれた下線があれば OFF です。ポインターを重ねても状態を確認できます。
- 左クリックで、現在のユーザーの既定／LAN 接続を切り替えます。Windows の設定画面から変更した状態もアイコンに反映されます。
- 初回は Windows の「設定」→「ネットワークとインターネット」→「プロキシ」で手動サーバーのアドレスとポートを設定してください。
- どちらの版でも、右クリックで「ヘルプ」を選ぶとオフラインで使い方を読めます。「このアプリについて」では実行中のバージョンを確認できます。どちらの画面も右上の「×」または Esc キーで閉じられます。
- 右クリック →「終了」で常駐を終了します。手動設定の最後の状態は保持されます。旧 Python 版を使っている場合は、先に終了してください。

## ダウンロードを確認する

ダウンロードしたファイルに対応する `.sha256` を取得し、PowerShell で該当するコマンドを実行して値を比較してください。

```powershell
Get-FileHash .\ProxyIndicatorR-v0.4.0-Setup.exe -Algorithm SHA256
Get-FileHash .\ProxyIndicatorR-v0.4.0.zip -Algorithm SHA256
```

## クレジット

開発・発行　Mezon-R　｜　© 2026 Mezon-R

---

**[Mezon-R 総合カタログ](https://github.com/mezon-web)**　ほかのゲームやWindowsアプリを画像付きで紹介しています。
