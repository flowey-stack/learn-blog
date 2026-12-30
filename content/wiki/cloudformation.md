---
title: "AWS CloudFormation"
aliases: [CloudFormation]
tags:
  - wiki
  - 系統/aws
  - 方法/iac
updated: 2026-12-30
---

> [!info] 一句話定義
> AWS 的 IaC 服務，讀取設定檔並建立對應的資源（Stack）。

## 重點
- 設定檔分 Parameters、Resources（必填）、Outputs。
- 變更前建立 Change Set 確認差異；`Replacement: True` 代表資源會被刪掉重建。
- 刪除 Stack 會連資源一起刪；Drift detection 可找出實際狀態和設定檔的差異。

## 出現在哪些文章
- [[09-iac-devsecops|9. IaC 與 DevSecOps]]：提到此概念
- [[11-human-ai-agent|11. 人與 AI Agent 協作]]：提到此概念

## 相關概念
- [[iac|IaC（Infrastructure as Code）]]
- [[aws-ec2|Amazon EC2]]
