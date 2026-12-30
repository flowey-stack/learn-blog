---
title: "10. PostgreSQL 維運"
date: 2026-12-28
tags:
  - 方法/devops
  - 系統/資料庫
description: PostgreSQL 維運八步驟：搭建、CRUD 與交易、索引與效能、權限、備份與還原。
draft: false
---

課程分成八步，從架設、日常操作做到備份和還原；正式環境的權限和備份，要一開始就設好。

![Diagram: PostgreSQL 維運八步驟 (PostgreSQL 維運八步驟)](../../attachments/devops-aws/chart-9a2c4a2cba536376.png)

> [!note]- 圖的文字說明
> + AP（在 EC2）
> + RDB 資料庫
> + 1 搭建與連線管理
> + 2 重新啟動（？）
> + 3 建表、CRUD
> + 4 資料太多怎麼辦
> + 5 權限管理
> + 6 備份
> + 7 查詢效能優化
> + 8 資料庫還原
> + .env、depends\_on · .dockerignore
> + Docker volume · 參數 -v，保留資料
> + SQL 語法 · BEGIN 交易再確認
> + 索引 Index · 建立 → 看效能 → 維護
> + GRANT · RDS 可用 IAM Auth
> + dump · Point In Time
> + EXPLAIN ANALYZE · 先找出耗效能的查詢
> + 用戶再次訪問（？） · IP 可能改變
> + AP（在 EC2） → RDB 資料庫
> + RDB 資料庫 → 1 搭建與連線管理
> + 1 搭建與連線管理 → 2 重新啟動（？）
> + 2 重新啟動（？） → 3 建表、CRUD
> + 3 建表、CRUD → 4 資料太多怎麼辦
> + 4 資料太多怎麼辦 → 5 權限管理
> + 5 權限管理 → 6 備份
> + 6 備份 → 7 查詢效能優化
> + 7 查詢效能優化 → 8 資料庫還原
> + 1 搭建與連線管理 ┄ .env、depends\_on
> + 2 重新啟動（？） ┄ Docker volume
> + 3 建表、CRUD ┄ SQL 語法
> + 4 資料太多怎麼辦 ┄ 索引 Index
> + 5 權限管理 ┄ GRANT
> + 6 備份 ┄ dump
> + 7 查詢效能優化 ┄ EXPLAIN ANALYZE
> + 8 資料庫還原 ┄ 用戶再次訪問（？）

## 搭建與保留資料

```yaml
services:
  app:
    build: .
    depends_on:
      db:
        condition: service_healthy   # 等資料庫就緒才啟動
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}   # 值寫在 .env
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
volumes:
  db-data:
```

- **`.env`** 要同時寫進 `.gitignore` 和 `.dockerignore`，避免密碼進到 [[git|Git]] 或 Image。
- **`depends_on`** 只寫服務名稱時，只保證啟動順序，要搭配 `healthcheck` 才會等資料庫就緒。
- **`docker compose down -v` 會連 volume 一起刪掉**，和 `docker run -v` 的意思不同。
- **掛載路徑看版本**：17 版以前是 `/var/lib/postgresql/data`，18 版起改成 `/var/lib/postgresql`（[官方說明](https://hub.docker.com/_/postgres/)）。

## 建表、CRUD 與交易

![Diagram: 刪除資料前先開交易，確認後才生效 (CRUD 與交易)](../../attachments/devops-aws/chart-265eb8db6be3b427.png)

> [!note]- 圖的文字說明
> + PostgreSQL
> + Database
> + 表
> + 1 建表
> + 2 插入資料
> + 3 查詢資料
> + 4 更新資料
> + 5 刪除資料
> + CREATE TABLE
> + INSERT
> + SELECT
> + UPDATE
> + DELETE
> + 先 BEGIN，再執行 DELETE
> + COMMIT · 確認，正式生效
> + ROLLBACK · 取消，恢復原狀
> + PostgreSQL → Database
> + Database → 表
> + 先 BEGIN，再執行 DELETE → COMMIT
> + 先 BEGIN，再執行 DELETE → ROLLBACK
> + DELETE — 先 BEGIN，再執行 DELETE
> + 1 建表 ┄ CREATE TABLE
> + 2 插入資料 ┄ INSERT
> + 3 查詢資料 ┄ SELECT
> + 4 更新資料 ┄ UPDATE
> + 5 刪除資料 ┄ DELETE
> + 表 → 1 建表, 2 插入資料, 3 查詢資料, 4 更新資料, 5 刪除資料

CRUD 對應 `INSERT`、`SELECT`、`UPDATE`、`DELETE`；建表是事前準備，不算在內。

```sql
CREATE TABLE users (
  id    INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name  TEXT NOT NULL,
  email TEXT
);

INSERT INTO users (name, email) VALUES ('小明', 'ming@example.com');
SELECT * FROM users WHERE name = '小明';
UPDATE users SET email = 'new@example.com' WHERE id = 1;

BEGIN;
DELETE FROM users WHERE id = 1;
SELECT * FROM users;   -- 先檢查結果
ROLLBACK;              -- 取消；確定要刪就改成 COMMIT;
```

- 沒有先寫 `BEGIN`，每一句執行完就生效，不能再 `ROLLBACK`。
- 交易不只用在刪除，`INSERT` 和 `UPDATE` 也適用。
- `UPDATE` 和 `DELETE` 漏寫 `WHERE`，會影響整張表。

## 索引與查詢效能

![Diagram: 資料變多後，要處理效能和備份 (資料變多後的效能與備份)](../../attachments/devops-aws/chart-d565b6d90b1b4dfd.png)

> [!note]- 圖的文字說明
> + 資料多
> + 索引 · 改善效能
> + 查詢很慢
> + 找出 SQL 語法
> + EXPLAIN ANALYZE
> + 備份
> + dump 匯出
> + 重建（？） · 另一台主機
> + 資料多 → 索引
> + 資料多 → 備份
> + 索引 → 查詢很慢
> + 查詢很慢 → 找出 SQL 語法
> + 找出 SQL 語法 → EXPLAIN ANALYZE
> + 備份 → dump 匯出
> + dump 匯出 → 重建（？）

白板先寫索引；實務上先用 `EXPLAIN ANALYZE` 找出原因，加完索引再測一次。備份也不必等資料變多，一開始就要定期做。

```sql
-- 找出執行最久的查詢
SELECT pid, now() - query_start AS duration, query
FROM pg_stat_activity
WHERE state = 'active'
ORDER BY duration DESC;

SELECT pg_cancel_backend(12345);   -- 停掉該查詢，換成實際的 pid

EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'new@example.com';
CREATE INDEX idx_users_email ON users (email);
```

- `Seq Scan` 是整張表掃描，`Index Scan` 是有用到索引。資料很少時，不用索引反而可能比較快。
- 索引會拖慢寫入並占空間，只加在常查詢的欄位，沒人用的要刪掉。
- `EXPLAIN ANALYZE` 會真的執行該指令，分析 `UPDATE` 或 `DELETE` 時要放在 `BEGIN` 和 `ROLLBACK` 之間。

## 權限管理

```sql
CREATE ROLE app_user LOGIN;
GRANT SELECT, INSERT, UPDATE ON users TO app_user;
```

- 在 `psql` 用 `\password app_user` 設定密碼。
- 只給需要的權限，例如不給 `DELETE` 就不會誤刪。
- RDS IAM Auth 用 [[aws-iam|IAM]] 身分取得 15 分鐘內有效的 token 登入，代替固定密碼。

## 備份與還原

| 方式 | 能回到什麼時候 | 適合 |
| --- | --- | --- |
| dump | 只有備份當下 | 小型資料庫、搬家 |
| Point In Time | 保留期間內的任意時間點 | 誤刪資料、正式環境 |

```bash
pg_dump -U postgres mydb > mydb.sql       # 匯出
createdb -U postgres mydb_new             # 先建空的資料庫
psql -U postgres -d mydb_new -f mydb.sql  # 匯入
```

- `pg_dump` 一次只備份一個資料庫，不含使用者帳號；帳號用 `pg_dumpall --globals-only` 匯出。
- Point In Time 靠完整備份加上持續保存的異動紀錄（WAL），只有 dump 檔做不到。
- RDS 做時間點還原時會建立新的資料庫，連線位址不同，要更新應用程式的設定。
- 備份要實際還原測試過，才能確定可用。
