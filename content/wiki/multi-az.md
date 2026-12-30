---
title: "RDS Multi-AZ"
aliases: [Multi-AZ, 高可用]
tags:
  - wiki
  - 系統/aws
  - 系統/資料庫
updated: 2026-12-31
---

> [!info] 一句話定義
> 在另一個可用區放備用機，主機故障時自動切換。

## 重點
- 一台備用時是同步複製，備用機不能拿來查詢。
- Multi-AZ 叢集有兩台可讀備用，半同步。
- 誤刪資料也會同步過去，所以不能取代 Point In Time 還原。
- 會增加主機費用，練習時可先不開。

## 出現在哪些文章
- [[rds-02-create|2. 建立]]：提到此概念
- [[rds-08-backup-restore|8. 備份還原]]：高可用

## 相關概念
- [[read-replica|RDS 唯讀副本]]
- [[point-in-time-recovery|Point In Time 還原]]
- [[aws-rds|Amazon RDS]]
