---
title: "GitHub Actions"
aliases: []
tags:
  - wiki
  - 工具/github
  - 方法/cicd
updated: 2026-12-30
---

> [!info] 一句話定義
> GitHub 內建的自動化服務，程式推上 GitHub 後自動測試、封裝與佈署。

## 重點
- 密碼和 token 放在 GitHub 的 Secrets，不要放在 variable。
- 引用其他 Action 時用完整的 commit SHA 指定版本，不要只寫標籤。

## 出現在哪些文章
- [[03-cicd-docker|3. CI/CD 與 Docker]]：自動測試、封裝成 Image
- [[09-iac-devsecops|9. IaC 與 DevSecOps]]：提到此概念
- [[12-group-project|12. 團體專題檢查清單]]：提到此概念

## 相關概念
- [[cicd|CI/CD]]
- [[docker|Docker]]
- [[github-pages|GitHub Pages]]
