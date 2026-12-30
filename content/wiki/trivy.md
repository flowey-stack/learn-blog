---
title: "Trivy"
aliases: []
tags:
  - wiki
  - 工具/trivy
updated: 2026-12-30
---

> [!info] 一句話定義
> 在 Image 存進倉庫之前做靜態掃描，比對檔案、套件和已知漏洞。

## 重點
- `trivy image --severity HIGH,CRITICAL --ignore-unfixed` 只看高等級、有修補版本的漏洞；`trivy config` 檢查 Dockerfile。
- 暫時不修的項目寫進 `.trivyignore`，註明原因和到期日；暫不檢測不等於修好。
- 2026 年 3 月曾遭供應鏈攻擊，需避開受影響的版本。

## 出現在哪些文章
- [[09-iac-devsecops|9. IaC 與 DevSecOps]]：提到此概念

## 相關概念
- [[devsecops|DevSecOps]]
- [[docker|Docker]]
