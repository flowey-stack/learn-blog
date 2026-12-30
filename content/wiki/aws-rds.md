---
title: "Amazon RDS"
aliases: [RDS]
tags:
  - wiki
  - 系統/aws
  - 系統/資料庫
updated: 2026-12-31
---

> [!info] 一句話定義
> AWS 代管的關聯式資料庫：AWS 負責主機、安裝、修補和備份，你負責資料、權限和查詢效能。

## 重點
- 一般 RDS 不能登入主機，只能連資料庫；改設定用 Parameter group。
- 建立前先準備 VPC、DB subnet group（至少兩個 AZ）、Security Group；Public access 設為 No。
- 停止的 RDS 滿 7 天會自動啟動；刪除前先建立最終快照。

## 出現在哪些文章
- [[rds-01-overview|1. 整體架構]]：RDS 是什麼、課程主題
- [[rds-02-create|2. 建立]]：建立前的準備順序
- [[rds-03-iam-authentication|3. 連線與 IAM Authentication]]：提到此概念
- [[rds-04-secrets-manager|4. 帳號密碼的存放方式]]：提到此概念
- [[rds-05-permissions-sql|5. 權限與資料操作]]：提到此概念
- [[rds-06-monitoring|6. 效能監控]]：提到此概念
- [[rds-08-backup-restore|8. 備份還原]]：提到此概念
- [[rds-09-class-notes|9. 課堂交代事項]]：提到此概念

## 相關概念
- [[postgresql|PostgreSQL]]
- [[secrets-manager|AWS Secrets Manager]]
- [[rds-iam-auth|RDS IAM Authentication]]
- [[multi-az|RDS Multi-AZ]]
- [[read-replica|RDS 唯讀副本]]
- [[point-in-time-recovery|Point In Time 還原]]
