---
title: "Point In Time 還原"
aliases: [PITR, 時間點還原]
tags:
  - wiki
  - 系統/aws
  - 系統/資料庫
updated: 2026-12-31
---

> [!info] 一句話定義
> 用每日備份加異動紀錄，把資料庫還原到保留期間內的任意時間點。

## 重點
- 保留期間最長 35 天，設為 0 就是關閉自動備份；最近可還原的時間通常在 5 分鐘以內。
- 還原會建立新的資料庫，連線位址不同；用自訂域名指向資料庫，還原後切換域名即可。
- 還原後要確認 Security Group、Parameter group 與資料完整性。

## 出現在哪些文章
- [[rds-08-backup-restore|8. 備份還原]]：時間點還原

## 相關概念
- [[multi-az|RDS Multi-AZ]]
- [[read-replica|RDS 唯讀副本]]
- [[postgresql|PostgreSQL]]
