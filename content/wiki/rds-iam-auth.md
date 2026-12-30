---
title: "RDS IAM Authentication"
aliases: [IAM Authentication, IAM database authentication]
tags:
  - wiki
  - 系統/aws
  - 系統/資料庫
updated: 2026-12-31
---

> [!info] 一句話定義
> 用 IAM 身分換取 15 分鐘內有效的 token 登入 RDS，程式裡不用放資料庫密碼。

## 重點
- 資料庫使用者要給 `rds_iam` 角色；EC2 的 Role 要有 `rds-db:connect` 權限（前綴不是 `rds:`）。
- Policy 的 Resource 用 `db-` 開頭的資源 ID，結尾要和資料庫使用者名稱一致。
- 一個使用者只用一種登入方式；不要把 `rds_iam` 給主帳號。
- `rds_iam` 不含資料表權限，能動哪些資料仍由 `GRANT` 決定。
- token 過期不會中斷已建立的連線，只影響新的登入。

## 出現在哪些文章
- [[rds-03-iam-authentication|3. 連線與 IAM Authentication]]：設定步驟與 Role、Policy、rds_iam 的關係
- [[rds-04-secrets-manager|4. 帳號密碼的存放方式]]：提到此概念

## 相關概念
- [[aws-iam|AWS IAM]]
- [[aws-rds|Amazon RDS]]
- [[secrets-manager|AWS Secrets Manager]]
