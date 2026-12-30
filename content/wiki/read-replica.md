---
title: "RDS 唯讀副本"
aliases: [Read Replica, 讀寫分離]
tags:
  - wiki
  - 系統/aws
  - 系統/資料庫
updated: 2026-12-31
---

> [!info] 一句話定義
> 非同步複製的副本，用來分擔讀取（讀寫分離）。

## 重點
- 寫入連主資料庫，查詢連唯讀副本，兩者連線位址不同，要在應用程式裡分開設定。
- 非同步可能有延遲，需要立即看到結果的查詢仍要連主資料庫。
- 不能救回誤刪的資料。

## 出現在哪些文章
- [[rds-06-monitoring|6. 效能監控]]：大量訪問時的處理方式
- [[rds-08-backup-restore|8. 備份還原]]：讀寫分離

## 相關概念
- [[multi-az|RDS Multi-AZ]]
- [[point-in-time-recovery|Point In Time 還原]]
- [[aws-rds|Amazon RDS]]
