---
title: "6. 效能監控"
date: 2026-12-30
tags:
  - 系統/aws
  - 系統/資料庫
  - 系統/監控
description: CloudWatch、Database Insights、Enhanced Monitoring 與 Prometheus，以及從業務情況看監控指標。
draft: false
---

白板列出兩條路：自己用普羅米修斯（[[prometheus|Prometheus]]）監控，或用另一種方式，框裡的字推測是 AWS 內建工具。

| 工具 | 看什麼 | 注意 |
| --- | --- | --- |
| CloudWatch 指標 | CPU、連線數、剩餘空間、讀寫延遲 | 預設就有 |
| [[database-insights\|CloudWatch Database Insights]] | 哪些 SQL 最耗資源、卡在哪裡 | 取代 Performance Insights |
| Enhanced Monitoring | 主機層級的程序與記憶體 | 要另外啟用，可能產生費用 |
| Prometheus | 可自訂指標，和其他系統放在一起看 | 要自己架設和維護 |

- **Performance Insights 已經停用**：AWS 公告它在 2026 年 7 月 31 日終止，使用者已移到 Database Insights。Standard 模式免費保留 7 天資料（[AWS 文件](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Database-Insights.html)）。舊講義的畫面可能不同。
- **Prometheus 不能裝在 [[aws-rds|RDS]] 主機上**：把 `postgres_exporter` 裝在 [[aws-ec2|EC2]] 或容器，再連到 RDS 收集指標。
- **監控帳號只給 `pg_monitor`**：

```sql
CREATE USER monitor_user;
GRANT pg_monitor TO monitor_user;
```

先注意四個指標：`CPUUtilization`、`DatabaseConnections`、`FreeStorageSpace`、`FreeableMemory`。

## 單元 6：從業務情況看監控

[[cloudwatch|CloudWatch]] 看得出有異常，Database Insights 找得出是哪一句 SQL。

![Diagram: 三種情況各有原因，找出後再加速 (單元 6 · 四種業務情況)](../../attachments/aws-rds/chart-0f74534e450cfd76.png)

> [!note]- 圖的文字說明
> + 業務情況
> + 1 大量訪問
> + 2 佔線不用
> + 3 資料搬移
> + 資料庫的壓力
> + 4 系統加速 (highlighted)
> + CPU、RAM 升高
> + 連線被佔滿
> + 硬碟讀寫升高
> + 針對原因改善
> + 1 大量訪問 → CPU、RAM 升高
> + 2 佔線不用 → 連線被佔滿
> + 3 資料搬移 → 硬碟讀寫升高
> + 硬碟讀寫升高 → 4 系統加速

白板用箭頭把四項串成一排，但前三項是不同的原因，不是一個接一個發生，所以圖中改成並列。

| 單元 6 | 總整理白板的說法 | 要看的指標 | 怎麼處理 |
| --- | --- | --- | --- |
| 大量訪問 | 大量讀寫 | `CPUUtilization`、`FreeableMemory` | 改善慢查詢、加索引、[[read-replica\|唯讀副本]] |
| 佔線不用 | 交易連線佔用 | `DatabaseConnections` | 連線池或 RDS Proxy、閒置逾時 |
| 資料搬移 | 硬碟讀寫 | `ReadIOPS`、`WriteIOPS`、`DiskQueueDepth` | 只查需要的資料、加索引、加大記憶體 |
| 系統加速 | 暫存使用率 | 快取命中率 | 讓常用資料留在記憶體 |

- **資料搬移**：查詢的資料太大，記憶體放不下，就要一直從硬碟讀寫，所以變慢。
- **加速前後的比較**：看 `ReadLatency` 和 `WriteLatency` 有沒有下降。

找出佔線不用的連線：

```sql
SELECT pid, usename, state, now() - state_change AS idle_time
FROM pg_stat_activity
WHERE state LIKE 'idle%'
ORDER BY idle_time DESC;
```

`idle in transaction` 最要注意：交易開了沒結束，可能還鎖著資料。

查看快取命中率，越接近 100 代表越多資料直接從記憶體讀到：

```sql
SELECT datname,
       round(100.0 * blks_hit / nullif(blks_hit + blks_read, 0), 2) AS hit_percent
FROM pg_stat_database
WHERE datname IS NOT NULL;
```
