---
title: Amazon RDS 課程筆記
date: 2026-12-30
tags:
  - 系統/aws
  - 系統/資料庫
description: 網工班 Amazon RDS 課程筆記（2026-12-30），依主題分成 10 篇。
---

原始筆記依主題拆成下列分頁，建議依序閱讀。

| # | 分頁 | 內容 |
| --- | --- | --- |
| 1 | [[rds-01-overview\|整體架構]] | RDS 是什麼、課程的七大主題與六個總整理主題，以及和自己架設的差異。 |
| 2 | [[rds-02-create\|建立]] | 建立 RDS 前的準備順序：VPC、DB subnet group、Security Group、Parameter group，以及網路架構。 |
| 3 | [[rds-03-iam-authentication\|連線與 IAM Authentication]] | 用 IAM 身分換取 15 分鐘 token 登入 RDS 的設定步驟，以及 Role、Policy 與 rds_iam 的關係。 |
| 4 | [[rds-04-secrets-manager\|帳號密碼的存放方式]] | 把資料庫帳密集中放在 Secrets Manager，和 IAM Authentication 的比較與注意事項。 |
| 5 | [[rds-05-permissions-sql\|權限與資料操作]] | IAM 與資料庫 GRANT 兩層權限，以及 RDS 上和自己架設時的 SQL 差異。 |
| 6 | [[rds-06-monitoring\|效能監控]] | CloudWatch、Database Insights、Enhanced Monitoring 與 Prometheus，以及從業務情況看監控指標。 |
| 7 | [[rds-07-optimization\|優化]] | 索引與 Parameter group 的用法，以及 PostgreSQL 為什麼不用 Option group。 |
| 8 | [[rds-08-backup-restore\|備份還原]] | Multi-AZ、唯讀副本與 Point In Time 還原的差別，讀寫分離、域名切換與避免多花錢。 |
| 9 | [[rds-09-class-notes\|課堂交代事項]] | 白板左上角老師交代的兩點事項。 |
| 10 | [[rds-10-whiteboard-uncertain\|待確認的白板字跡]] | 依上下文推測、尚待確認的白板字跡。 |

相關系列：[[posts/devops-aws/index|DevOps 與 AWS 課程筆記]]。概念整理見 [[wiki/index|Wiki 總覽]]。
