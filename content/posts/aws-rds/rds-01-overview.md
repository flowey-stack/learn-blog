---
title: "1. 整體架構"
date: 2026-12-30
tags:
  - 系統/aws
  - 系統/資料庫
description: RDS 是什麼、課程的七大主題與六個總整理主題，以及和自己架設的差異。
draft: false
---

[[aws-rds|RDS]] 是 AWS 代管的關聯式資料庫：AWS 負責主機、安裝、修補和備份，你負責資料、權限和查詢效能。

![Diagram: RDS 從建立到備份還原的七個主題 (RDS 七大主題)](../../attachments/aws-rds/chart-34c94583cf29de4f.png)

> [!note]- 圖的文字說明
> + RDS
> + 建立
> + 連線
> + 權限
> + 資料操作
> + 效能監控
> + 優化
> + 備份還原
> + 先後順序（？）
> + IAM Authentication
> + 雲端上的權限
> + SQL 語句變化
> + 普羅米修斯 · 內建工具（？）
> + Index、Option group · Parameter group
> + 高可用、讀寫分離 · Point In Time
> + 建立 ┄ 先後順序（？）
> + 連線 ┄ IAM Authentication
> + 權限 ┄ 雲端上的權限
> + 資料操作 ┄ SQL 語句變化
> + 效能監控 ┄ 普羅米修斯
> + 優化 ┄ Index、Option group
> + 備份還原 ┄ 高可用、讀寫分離
> + RDS → 建立, 連線, 權限, 資料操作, 效能監控, 優化, 備份還原

上圖是課程開始時的主題，下圖是老師最後的總整理，每個主題都附上重點。

![Diagram: RDS 課程分成六個主題 (課程總整理 · 六個主題)](../../attachments/aws-rds/chart-087c1dff0df69e86.png)

> [!note]- 圖的文字說明
> + RDS (highlighted)
> + 搭建 · 選擇資料庫引擎
> + 連線 · 網路結構：VPC、subnet、subnet group
> + 帳密／權限 · Secrets Manager，或 Role＋rds\_iam
> + 系統監控 · CloudWatch、Database Insights
> + 資料庫優化 · 索引、讀寫分離
> + 備份與還原 · 快照、Point in time → 還原 → 域名切換
> + RDS — 搭建, 連線, 帳密／權限, 系統監控, 資料庫優化, 備份與還原

| 工作 | 自己架在 [[aws-ec2\|EC2]] 或 Docker | 用 RDS |
| --- | --- | --- |
| 安裝與修補 | 自己做 | AWS 處理，可設定維護時段 |
| 備份 | 自己排程 | 自動備份，可回到指定時間點 |
| 登入主機 | 可以 | 一般 RDS 不行，只能連資料庫 |
| 改設定 | 改 `postgresql.conf` | 用 [[parameter-group\|Parameter group]] |

以下範例以 RDS for [[postgresql|PostgreSQL]] 為準，指令沒有實際執行過，名稱和位址請換成自己的。
