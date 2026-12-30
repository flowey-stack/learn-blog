---
title: "DevSecOps"
aliases: []
tags:
  - wiki
  - 方法/devsecops
updated: 2026-12-30
---

> [!info] 一句話定義
> 在 DevOps 流程的每一步加入安全檢查。

## 重點
- 寫程式：有沒有密碼或金鑰；封裝：套件和 Image 有沒有已知漏洞；建立環境：port 或權限是否開太大；上線後：有沒有異常流量或操作。
- 資安檢測沒過就要停下來，不存進 Docker Hub。

## 出現在哪些文章
- [[09-iac-devsecops|9. IaC 與 DevSecOps]]：提到此概念
- [[11-human-ai-agent|11. 人與 AI Agent 協作]]：人與 Agent 協作的檢測流程

## 相關概念
- [[trivy|Trivy]]
- [[iac|IaC（Infrastructure as Code）]]
- [[devops|DevOps]]
