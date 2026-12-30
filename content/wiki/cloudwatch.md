---
title: "Amazon CloudWatch"
aliases: [CloudWatch]
tags:
  - wiki
  - 系統/aws
  - 系統/監控
updated: 2026-12-31
---

> [!info] 一句話定義
> AWS 的監控服務，收集 Metric 與 Log，用 Alarm 發警報、用 Dashboard 畫圖表。

## 重點
- CPU、網路流量預設就有；記憶體、硬碟使用率要裝 Agent。
- Log 不會自動變成 Metric，要另外設定 Metric filter。
- Alarm 寄 Email 時中間經過 SNS。

## 出現在哪些文章
- [[07-monitoring-iam-billing|7. 監控、權限與費用]]：提到此概念
- [[08-assume-role|8. Assume Role 與應變時間]]：用 Alarm 縮短偵測時間（MTTD）
- [[rds-06-monitoring|6. 效能監控]]：監控 RDS

## 相關概念
- [[prometheus|Prometheus]]
- [[cloudtrail|AWS CloudTrail]]
- [[aws-ec2|Amazon EC2]]
- [[aws-rds|Amazon RDS]]
