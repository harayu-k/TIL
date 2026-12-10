# GHA

## secrets
- secretsは完全一致した場合のみmaskされる。そのため、base64で暗号化したりするとsecretsの値をログに出せたり、外部に値を送信できたりする。送信先のでのデコードは必須。
- jsonをそのまま保存した場合は、secretsがそのままログに出力される
  - https://kangetsu121.work/2023/01/do-not-register-structured-secret/

## environemt, ruleset
- rulesetを利用することで作成ブランチの制限 + 直接push禁止などすることができる
- environmentで特定のブランチだけsecretsを参照するように調整できる。**トークン発行前のゲートとして機能させることができる**
- 両方のruleを利用してcontents: write のリスクを軽減することが可能
  - prdのenvironmentは基本mainブランチでしか実行しないと思うのでbranch制限した方が良さそう
  - stgはrelase branch以外も使うことがあるので絞るのは難しそう 
- そもそもrepository, orgnization secretsはどのブランチからでも参照できてしまうため、参照権限を絞りたい場合はenvironment secretsを使う必要あり

>展開ブランチまたはタグルールは、ワークフロー実行の GITHUB_REF と照合されます。
[デプロイメントと環境 \- GitHubドキュメント](https://docs.github.com/ja/actions/reference/workflows-and-actions/deployments-and-environments#deployment-branches-and-tags)

- pwn request
  - pull_request_targetだとGITHUB_REFがdefault branchであるため、default branchに設定してある environmentの情報を参照できる。他にもOIDC roleのassumeやGITHUB_TOKENの権限取得な取得などができてしまう。
  - https://docs.github.com/ja/actions/reference/security/securely-using-pull_request_target

## 参考

- [相次ぐGitHub Actions 侵害から学ぶ、初期アクセス手法と開発者が知っておきたい対策 \- GMO Flatt Security Blog](https://blog.flatt.tech/entry/2026-github-actions-security-part1)
- [GitHub Actions 認証情報ごとのリスクから読み解く、権限昇格パターンとその対策 \- GMO Flatt Security Blog](https://blog.flatt.tech/entry/2026-github-actions-security-part2)
- [OIDC・Trusted Publishing でも残る、GitHub Actionsの認証情報の漏洩リスクと軽減策 \- GMO Flatt Security Blog](https://blog.flatt.tech/entry/2026-github-actions-security-part3)
- [GitHub Actionsの脆弱な構成の検知ツール、任せられる範囲と人が見極めるべきリスク \- GMO Flatt Security Blog](https://blog.flatt.tech/entry/2026-github-actions-security-part4)
- [https://github.com/harayu-k/TIL/edit/master/gha.md](https://speakerdeck.com/flatt_security/github-actionsqin-hai-xiang-ci-gushi-li-wozhen-rifan-ri-ci-naruxie-wei-nibei-eru)
