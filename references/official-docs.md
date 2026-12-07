# 公式ドキュメント対応表

作業を始める前に、該当する公式セクションを読むこと。手順の正本は常に公式ドキュメントであり、SKILL.md 本体には、環境ごとの分岐と差分、連携の前提とするセキュリティ要件、基本操作の種類と前提だけを書く。

参照時点: 2026-12-07（beeper/cli のドキュメント、Server stable 4.3.386）。版を上げる時は、この対応表も含めて公式と照合し直す。

| 作業 | 公式セクション | 何が書いてあるか |
|---|---|---|
| CLI の導入・全体像 | github.com/beeper/cli の README | CLI の位置づけ、導入方法、コマンド体系の入口 |
| セットアップ、Server の導入 | 同 repo `packages/cli/docs/setup.md` | Server の install、systemd / launchd での常駐化、サインインまでの流れ |
| サインイン・認証 | 同 `packages/cli/docs/auth.md` | メールコード認証の手順（対話・非対話の両形式） |
| ターゲットの管理 | 同 `packages/cli/docs/targets.md` | start / stop / status など、Server プロファイルの操作 |
| Bearer token での接続、設定 | 同 repo README の Bearer token の節（設定まわりは `packages/cli/docs/config.md`） | `BEEPER_ACCESS_TOKEN` による非対話接続、リモートターゲットの登録、環境変数と設定の置き場 |
| アカウントの追加・確認 | 同 `packages/cli/docs/accounts.md` | `accounts add` の方式（QR、cookie、webview など。入力項目はブリッジ側の定義に依存）、`accounts list`、`bridges list` |
| 更新 | 同 `packages/cli/docs/update.md` | CLI と Server の手動更新の手順 |
| メッセージの書き出し | 同 `packages/cli/docs/export.md` | チャット履歴の export 形式と再開方法 |
| Desktop API / MCP の仕様 | developers.beeper.com | Client API と MCP ツールのリファレンス（Server も同じ API を話す）。Beeper Desktop が導入された環境では、連携はこちらの MCP が本線になる |
| 接続方式の違い | help.beeper.com の On-Device / Beeper Cloud 解説 | どのネットワークが Cloud 専用か、資格情報がどこに保存されるか |
| 資格情報の保管 | beeper.com の Privacy Policy（Automattic） | Beeper Cloud 接続で資格情報が同社サーバーに保存される旨 |
| 既読の扱い | developers.beeper.com の Client API リファレンス（chats の read エンドポイント）と、help.beeper.com の Incognito Mode ガイド | 既読化は専用の操作であること、既読がデバイス間と相手側のアプリへどう同期するか |
| 履歴の取り込み範囲 | help.beeper.com の Chat Network History Import ガイドと、各ネットワークの Getting Started ガイドの履歴に関する FAQ | ネットワークごとに、過去の履歴をどこまで取り込むか（取り込まない場合もある） |
| リカバリーキー | help.beeper.com のリカバリーキーに関する案内 | バックアップの方法と、全デバイスを失った場合に履歴を復旧できなくなる旨 |
