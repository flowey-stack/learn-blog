---
title: "AWS IAM"
aliases: [IAM]
tags:
  - wiki
  - 系統/aws
updated: 2026-12-31
---

> [!info] 一句話定義
> 決定 AWS 裡誰能做什麼的權限服務。

## 重點
- IAM 使用者給人員，每人各自的帳號，只給需要的權限。
- IAM Role 給主機或服務，用臨時憑證，不用把金鑰寫進程式。
- Assume Role 讓人或服務暫時取得某個角色的權限；Role 要設「誰能用」與「能做什麼」兩種規則。

## 出現在哪些文章
- [[07-monitoring-iam-billing|7. 監控、權限與費用]]：提到此概念
- [[08-assume-role|8. Assume Role 與應變時間]]：Assume Role 臨時權限
- [[10-postgresql|10. PostgreSQL 維運]]：提到此概念
- [[11-human-ai-agent|11. 人與 AI Agent 協作]]：提到此概念
- [[rds-03-iam-authentication|3. 連線與 IAM Authentication]]：RDS 的 IAM 權限與登入
- [[rds-04-secrets-manager|4. 帳號密碼的存放方式]]：RDS 的 IAM 權限與登入
- [[rds-05-permissions-sql|5. 權限與資料操作]]：RDS 的 IAM 權限與登入

## 相關概念
- [[cloudtrail|AWS CloudTrail]]
- [[aws-ec2|Amazon EC2]]
- [[aws-rds|Amazon RDS]]
