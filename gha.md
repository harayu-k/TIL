# GHA

- secretsは完全一致した場合のみmaskされる。そのため、base64で暗号化したりするとsecretsの値をログに出せたり、外部に値を送信できたりする。送信先のでのデコードは必須。
- jsonをそのまま保存した場合は、secretsがそのままログに出力される
  - https://kangetsu121.work/2023/01/do-not-register-structured-secret/



[相次ぐGitHub Actions 侵害から学ぶ、初期アクセス手法と開発者が知っておきたい対策 \- GMO Flatt Security Blog](https://blog.flatt.tech/entry/2026-github-actions-security-part1)
