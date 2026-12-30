---
title: "Prometheus"
aliases: []
tags:
  - wiki
  - 系統/監控
updated: 2026-12-31
---

> [!info] 一句話定義
> 開源監控工具，主動抓取 Exporter 的指標。

## 重點
- 圖表常搭配 Grafana，警報用 Alertmanager。
- CloudWatch 是 Agent 主動送出；Prometheus 是主動抓取。

## 出現在哪些文章
- [[01-overview|1. 整體流程]]：課程總結的監控環節
- [[07-monitoring-iam-billing|7. 監控、權限與費用]]：提到此概念
- [[rds-06-monitoring|6. 效能監控]]：用 postgres_exporter 監控 RDS

## 相關概念
- [[cloudwatch|Amazon CloudWatch]]
- [[aws-rds|Amazon RDS]]
