---
title: "AWS CloudTrail"
aliases: [CloudTrail]
tags:
  - wiki
  - 系統/aws
  - 系統/監控
updated: 2026-12-30
---

> [!info] 一句話定義
> 記錄誰、何時、對 AWS 做了什麼操作。

## 重點
- 近 90 天的管理操作預設可查；保存更久要另外設定。
- 共用帳號時很難查出是誰做的，每個人要用自己的帳號。
- 出事時先用 AWS Config 找出什麼被改了，再用 CloudTrail 查是誰改的。

## 出現在哪些文章
- [[07-monitoring-iam-billing|7. 監控、權限與費用]]：提到此概念
- [[08-assume-role|8. Assume Role 與應變時間]]：提到此概念
- [[11-human-ai-agent|11. 人與 AI Agent 協作]]：提到此概念

## 相關概念
- [[aws-iam|AWS IAM]]
- [[cloudwatch|Amazon CloudWatch]]
