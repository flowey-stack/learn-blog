---
title: "5. 權限與資料操作"
date: 2026-12-30
tags:
  - 系統/aws
  - 系統/資料庫
description: IAM 與資料庫 GRANT 兩層權限，以及 RDS 上和自己架設時的 SQL 差異。
draft: false
---

一般的 `SELECT`、`INSERT`、`UPDATE`、`DELETE` 和自己架的 [[postgresql|PostgreSQL]] 一樣，差別在管理類的操作。

## 兩層權限

| 層級 | 管什麼 | 例子 |
| --- | --- | --- |
| [[aws-iam\|IAM]] | 能不能操作 [[aws-rds\|RDS]] 這個服務 | 建立、刪除、還原資料庫 |
| 資料庫的 `GRANT` | 登入後能碰哪些資料 | 讀寫 `users` 表 |

```sql
GRANT SELECT, INSERT, UPDATE ON users TO app_user;
```

IAM 登入只代替密碼，登入後能做什麼，還是由 `GRANT` 決定。

## 雲端上的 SQL 差異

| 項目 | 自己架 | RDS |
| --- | --- | --- |
| 最高權限 | `superuser` | 主帳號是 `rds_superuser`，不是真正的 `superuser` |
| 匯入主機上的檔案 | `COPY ... FROM '檔案'` | 不能讀主機檔案，改用 `psql` 的 `\copy` 或從 S3 匯入 |
| 安裝擴充功能 | 可自行安裝 | 只能用 AWS 支援的清單 |
| 改系統設定 | `ALTER SYSTEM` | 改 [[parameter-group\|Parameter group]] |

```sql
SHOW rds.extensions;              -- 查看支援的擴充功能
CREATE EXTENSION pg_stat_statements;
```
