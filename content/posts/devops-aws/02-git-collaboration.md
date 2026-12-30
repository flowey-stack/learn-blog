---
title: "2. Git 多人協作"
date: 2026-12-27
tags:
  - 方法/devops
  - 工具/git
description: Git 多人協作的步驟：初始化、排除敏感資料、分支開發、先拉再推、PR 審查合併。
draft: false
---

每個人在自己的分支開發，通過審查後才合併到主線。

1. **初始化專案**：`git init`，並關聯遠端儲存庫。同仁第一次加入時用 `git clone`。
2. **排除敏感資料**：先設好 `.gitignore` 和 `.dockerignore`。已經 commit 的密碼，事後補設也不會從歷史紀錄消失。
3. **開分支開發**：不直接修改主線。
4. **存成版本**：`git add` 選檔案，`git commit` 存成一個版本。
5. **先拉再推**：`git pull` 取得最新內容並處理衝突，再 `git push`。
6. **發 [[pull-request|PR]]**：審查通過後合併（merge）到主線。

![Diagram: 兩邊的修改都經過遠端儲存區，再自動處理 (Git 多人協作與自動化流程)](../../attachments/devops-aws/chart-340b6f97344eb2fb.png)

> [!note]- 圖的文字說明
> *The text below describes the image above and may be incomplete or inexact.*
>
> + 專案建立者 · 同仁
> + 專案初始化 · git init，關聯遠端
> + 功能開發
> + 相關檔案追加 · git add
> + 功能鎖定 · git commit
> + 複製拉取 · git clone
> + 開發
> + 追加 · git add
> + 鎖定 · git commit
> + 審查 · Pull request
> + 遠端儲存區 · 例如 GitHub
> + 自動化處理（CI/CD）
>   + 測試
>   + 封裝
>   + 儲存
>   + 發佈
> + 專案初始化 → 功能開發
> + 功能開發 → 相關檔案追加
> + 相關檔案追加 → 功能鎖定
> + 功能鎖定 → 遠端儲存區: 推入 · git push
> + 複製拉取 → 開發
> + 開發 → 追加
> + 追加 → 鎖定
> + 鎖定 → 審查: 推回 git push
> + 審查 → 遠端儲存區
> + 遠端儲存區 → 複製拉取
> + 遠端儲存區 → 功能開發: 偵測拉回 · git pull
> + 遠端儲存區 → 自動化處理（CI/CD）
> + 測試 → 封裝
> + 封裝 → 儲存
> + 儲存 → 發佈
> + 專案初始化 ↔ 遠端儲存區

圖照白板畫，審查放在進入遠端之前。實務上是先推到遠端的另一條分支，審查通過後才合併到主線。
