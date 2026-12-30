---
title: "Git"
aliases: []
tags:
  - wiki
  - 工具/git
updated: 2026-12-30
---

> [!info] 一句話定義
> 版本控制工具，用分支與 commit 管理多人協作的程式碼。

## 重點
- 流程：`git init`／`git clone` → 開分支 → `git add` → `git commit` → `git pull` → `git push` → 發 PR。
- 先設好 `.gitignore`；已經 commit 的密碼，事後補設也不會從歷史紀錄消失。
- IaC 設定檔也放進 Git 管理。

## 出現在哪些文章
- [[02-git-collaboration|2. Git 多人協作]]：多人協作流程
- [[09-iac-devsecops|9. IaC 與 DevSecOps]]：提到此概念
- [[10-postgresql|10. PostgreSQL 維運]]：提到此概念

## 相關概念
- [[pull-request|Pull Request（PR）]]
- [[github-actions|GitHub Actions]]
