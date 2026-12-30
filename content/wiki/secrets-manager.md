---
title: "AWS Secrets Manager"
aliases: [Secrets Manager]
tags:
  - wiki
  - 系統/aws
updated: 2026-12-31
---

> [!info] 一句話定義
> 集中保管資料庫帳密，程式需要時才去取，不寫在程式碼或設定檔裡。

## 重點
- 程式用 EC2 的 IAM Role 證明身分，Role 要有 `secretsmanager:GetSecretValue` 權限。
- 連線流量不會經過 Secrets Manager，程式拿到帳密後直接連 RDS。
- RDS 管理的主帳號密碼預設每 7 天自動更換；程式要能重新取密碼。
- 私有 subnet 的主機要取帳密，需要 NAT Gateway 或 VPC Endpoint；存放的帳密會收費。

## 出現在哪些文章
- [[rds-02-create|2. 建立]]：提到此概念
- [[rds-04-secrets-manager|4. 帳號密碼的存放方式]]：帳密存放方式

## 相關概念
- [[rds-iam-auth|RDS IAM Authentication]]
- [[aws-rds|Amazon RDS]]
- [[aws-iam|AWS IAM]]
