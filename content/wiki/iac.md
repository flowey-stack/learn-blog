---
title: "IaC（Infrastructure as Code）"
aliases: [Infrastructure as Code, 基礎設施即程式碼]
tags:
  - wiki
  - 方法/iac
updated: 2026-12-30
---

> [!info] 一句話定義
> 把主機、網路和權限寫成設定檔，就能重建一樣的環境，也能一次刪除。

## 重點
- 只描述想要的結果，工具會安排建立順序。
- 建立後不要再手動改資源，否則會產生 Drift。
- 常見工具：CloudFormation（AWS）、Terraform（可跨雲端）。

## 出現在哪些文章
- [[09-iac-devsecops|9. IaC 與 DevSecOps]]：提到此概念

## 相關概念
- [[cloudformation|AWS CloudFormation]]
- [[devsecops|DevSecOps]]
- [[git|Git]]
