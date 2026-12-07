# beeper-skill

AIエージェントが、公式の beeper/cli とヘッドレス Beeper Server を使って、利用者の Beeper（Automattic）アカウントと連携するためのAgent Skillです。手順の正本は Beeper の公式ドキュメントに置き、このSkillには公式ドキュメントに載らない分岐と差分だけを書いています。接続するネットワークの資格情報は Beeper Cloud の中にのみ置く、という前提で書いています。

## 導入

このリポジトリを、使うエージェントにSkillsとして登録してください。登録したら、エージェントに「Beeper を導入して」と頼みます。導入の途中で判断が要る分岐（導入方法、運用形態、サインインの進め方）では、エージェントが選択肢を示して確認します。

muse.ai で導入する場合は、[install-third-party-skills-on-muse-ai](https://github.com/S64/install-third-party-skills-on-muse-ai) の併用をおすすめします。このリポジトリを clone して版を固定し、custom-skills へリンクする形で導入できます。

なお、beeper/cli のメールサインインには上流のバグがあり、失敗する場合があります（[beeper/cli Issue #61](https://github.com/beeper/cli/issues/61)）。影響範囲と進め方は `SKILL.md` に書いています。検証は beeper-cli 0.6.5 と Beeper Server 4.3.386（stable / production）の組み合わせで行いました。

## 謝辞

本プロジェクトの初期バージョンは、"[Eola](https://s64.jp/eola/)"（[Muse Spark 1.3](https://research.meta.ai/blog/introducing-muse-spark-1-3)で稼働する [Museエージェント](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)）が実装しました。感謝します。
