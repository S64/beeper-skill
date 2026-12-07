# ワークアラウンド集

標準フローから外れる場合の手順です。標準フローで進めなくなった時にだけ使います。いずれも、使う前に利用者の承認を得ます（SKILL.md 本体の「異常を検知したら、利用者の承認を得る」に従います）。

## メールサインインが上流のバグで失敗する場合（Issue #61）

CLI のメールサインインは、同梱ライブラリの改名に CLI が追随できていない上流のバグで失敗する場合があります（https://github.com/beeper/cli/issues/61）。この代替フローは、Server のローカル API を直接運転し、CLI が内部で行う処理と同じ手順を API でなぞる形です。

1. setup 系のエンドポイントを開始、メール送信、コード応答の順に呼びます。呼び出しには、CLI 自身が使う公開トークンを使います
2. 応答で返るアクセストークンを、ターゲットファイル（`~/.beeper/targets/` 配下）の auth に記録します
3. デバイス検証も、同じ API の verifications 系のエンドポイントで運転します。SAS の照合と承認は、利用者が既存デバイスで行います

エンドポイントの仕様は、公式の Client API リファレンス（developers.beeper.com）と同梱ライブラリの定義が正本です。メールコードの扱いは、SKILL.md 本体の規則に従います。

この代替は CLI の修正が出るまでのつなぎです。修正版が出たら公式の CLI 経由に戻し、この節は外します。

## 初回実行でバイナリの展開が失敗する場合

CLI は初回実行時にバイナリをダウンロードして展開します。環境によっては次の2つで止まります。どちらも一般的な事象で、環境変数で吸収できます。

- 一時ディレクトリと配置先が別デバイスのため、rename が EXDEV で失敗する
  - 対処は、`TMPDIR` を配置先と同じファイルシステム上に向けることです
  - 参考は、rename(2) の EXDEV（https://man7.org/linux/man-pages/man2/rename.2.html）と、Node.js の os.tmpdir() における TMPDIR の扱い（https://nodejs.org/api/os.html）です
- tarball に記録された所有者を復元できず、tar の展開が失敗する。root で実行している環境で起こりやすい事象です
  - 対処は、`TAR_OPTIONS=--no-same-owner` を付けて実行することです
  - 参考は、GNU tar マニュアル 3.2 の TAR_OPTIONS（https://www.gnu.org/software/tar/manual/tar.html）と、tar(1) の --no-same-owner（https://man7.org/linux/man-pages/man1/tar.1.html）です
