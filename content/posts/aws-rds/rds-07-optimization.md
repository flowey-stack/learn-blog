---
title: "7. 優化"
date: 2026-12-30
tags:
  - 系統/aws
  - 系統/資料庫
description: 索引與 Parameter group 的用法，以及 PostgreSQL 為什麼不用 Option group。
draft: false
---

[[postgresql|PostgreSQL]] 的優化重點是索引和 [[parameter-group|Parameter group]]；Option group 是給其他引擎用的。

| 項目 | 用途 | PostgreSQL 能用嗎 |
| --- | --- | --- |
| Index | 加快查詢 | 能 |
| Parameter group | 調整資料庫參數 | 能 |
| Option group | 開啟引擎的附加功能 | 不使用，改用擴充功能（extension） |

AWS 文件寫明 [PostgreSQL 不使用 option group](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithOptionGroups.md)，它適用於 MySQL、MariaDB、Oracle 和 SQL Server 等引擎。

## 索引

```sql
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'a@example.com';
CREATE INDEX CONCURRENTLY idx_users_email ON users (email);
```

`CONCURRENTLY` 建立時不會擋住寫入，適合正式環境，但不能放在 `BEGIN` 交易裡。

## Parameter group

- **預設的那組不能改**：要先建立自訂的，再套用到資料庫。
- **動態參數**：修改後不用重開機，例如 `log_min_duration_statement`，可記錄超過指定毫秒的慢查詢。
- **靜態參數**：修改後要重開機才生效，例如 `max_connections`（[AWS 文件](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.Parameters.html)）。
