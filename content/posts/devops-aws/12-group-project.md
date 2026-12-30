---
title: "12. 團體專題檢查清單"
date: 2026-12-28
tags:
  - 方法/devops
  - 方法/專題
description: 分組透過 CI/CD 佈署應用到 AWS 或 GCP 並監控、壓力測試的檢查清單。
draft: false
---

題目：分組找一款應用，透過 [[cicd|CI/CD]] 佈署到 AWS 或 GCP，並進行監控和壓力測試。

![Diagram: 專題從需求分析做到測試和監控 (團體專題流程)](../../attachments/devops-aws/chart-c83117e6bb6d493e.png)

> [!note]- 圖的文字說明
> + 需求分析、架構制定
> + 功能 3～4 個
> + 開發環境
> + 代碼儲存與 CI/CD
> + AWS／GCP
>   + 測試環境
>   + 生產環境
> + 測試 · 含壓力測試
> + 監控製作
> + AIOps
> + 內部行為蒐集與監管
> + 需求分析、架構制定 → 功能 3～4 個
> + 功能 3～4 個 → 開發環境
> + 開發環境 → 代碼儲存與 CI/CD
> + 代碼儲存與 CI/CD → 測試環境
> + 代碼儲存與 CI/CD → 生產環境
> + AWS／GCP (in line with 測試環境) → 測試
> + AWS／GCP (in line with 生產環境) → 監控製作
> + AIOps → 內部行為蒐集與監管

- [ ] 選定應用，完成需求分析和架構圖
- [ ] 功能控制在 3～4 個
- [ ] 建立 GitHub 儲存庫，設好 `.gitignore` 和分支規則
- [ ] 寫好 Dockerfile，確認組員都能在自己電腦啟動
- [ ] 設定 [[github-actions|GitHub Actions]]：測試、封裝、儲存、佈署
- [ ] 設定預算通知，所有資源加上專案 Tag
- [ ] 先佈署到測試環境，通過後再上生產環境
- [ ] 製作 Dashboard 和 Alarm
- [ ] 在測試環境做壓力測試
- [ ] 向老師確認 AIOps 和內部行為監管是否必做
- [ ] 結束後關閉或刪除雲端資源
