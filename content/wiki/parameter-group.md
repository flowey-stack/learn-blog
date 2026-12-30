---
title: "RDS Parameter group"
aliases: [Parameter group]
tags:
  - wiki
  - 系統/aws
  - 系統/資料庫
updated: 2026-12-31
---

> [!info] 一句話定義
> RDS 調整資料庫參數的方式，取代自己架設時改 `postgresql.conf` 或 `ALTER SYSTEM`。

## 重點
- 預設的那組不能改，要先建立自訂的再套用。
- 動態參數改完不用重開機（如 `log_min_duration_statement`）；靜態參數要重開機才生效（如 `max_connections`）。
- Option group 是給 MySQL、MariaDB、Oracle、SQL Server 等引擎用的，PostgreSQL 不使用。

## 出現在哪些文章
- [[rds-01-overview|1. 整體架構]]：提到此概念
- [[rds-02-create|2. 建立]]：提到此概念
- [[rds-05-permissions-sql|5. 權限與資料操作]]：提到此概念
- [[rds-07-optimization|7. 優化]]：優化：Parameter group
- [[rds-08-backup-restore|8. 備份還原]]：提到此概念

## 相關概念
- [[aws-rds|Amazon RDS]]
- [[postgresql|PostgreSQL]]
