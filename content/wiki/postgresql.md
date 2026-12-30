---
title: "PostgreSQL"
aliases: []
tags:
  - wiki
  - 系統/資料庫
updated: 2026-12-30
---

> [!info] 一句話定義
> 開源關聯式資料庫。

## 重點
- 維運八步：搭建與連線、重新啟動、建表與 CRUD、資料變多（索引）、權限、備份、查詢效能、還原。
- 刪改資料前先 `BEGIN`，確認後 `COMMIT`，否則 `ROLLBACK`。
- `EXPLAIN ANALYZE` 找出耗效能的查詢；備份有 dump 與 Point In Time 兩種。

## 出現在哪些文章
- [[10-postgresql|10. PostgreSQL 維運]]：維運八步驟

## 相關概念
- [[docker|Docker]]
- [[aws-iam|AWS IAM]]
