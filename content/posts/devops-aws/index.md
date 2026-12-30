---
title: DevOps 與 AWS 課程筆記
date: 2026-12-27
tags:
  - 方法/devops
description: 網工班 DevOps 與 AWS 課程筆記（2026-12-27、12-28），依主題分成 13 篇。
---

原始筆記依主題拆成下列分頁，建議依序閱讀。

| # | 分頁 | 內容 |
| --- | --- | --- |
| 1 | [[01-overview\|整體流程]] | DevOps 從開發、測試、封裝、佈署到監控的整體流程，以及農產品比喻與白板架構圖。 |
| 2 | [[02-git-collaboration\|Git 多人協作]] | Git 多人協作的步驟：初始化、排除敏感資料、分支開發、先拉再推、PR 審查合併。 |
| 3 | [[03-cicd-docker\|CI/CD 與 Docker]] | GitHub Actions 自動測試封裝成 Image、Docker 名詞與指令，以及 GitHub Pages 與 Docker 上線方式比較。 |
| 4 | [[04-s3\|S3 儲存]] | S3 的 Bucket 設定、儲存等級與上傳限制。 |
| 5 | [[05-vpc\|VPC 網路]] | VPC 的公有與私有子網路、流量進入順序、對外連線方式、兩種防火牆與 Router 轉送封包。 |
| 6 | [[06-ec2\|EC2 主機]] | 建立 EC2 要決定的事：AMI、規格、租賃、User data、網卡、IP、登入、硬碟與 Tag。 |
| 7 | [[07-monitoring-iam-billing\|監控、權限與費用]] | CloudWatch、CloudTrail、IAM、Budgets 各自回答的問題，以及 CloudWatch 與 Prometheus 比較。 |
| 8 | [[08-assume-role\|Assume Role 與應變時間]] | Assume Role 臨時權限，以及 MTTD、RTO、RPO 與事後追查。 |
| 9 | [[09-iac-devsecops\|IaC 與 DevSecOps]] | 用 CloudFormation 寫 IaC、設定檔的變更與補救、DevSecOps 各階段檢查，以及用 Trivy 檢查 Image。 |
| 10 | [[10-postgresql\|PostgreSQL 維運]] | PostgreSQL 維運八步驟：搭建、CRUD 與交易、索引與效能、權限、備份與還原。 |
| 11 | [[11-human-ai-agent\|人與 AI Agent 協作]] | 人搭配 AI Agent 經 GitHub 審查與自動檢測後上線，以及用 Issue 看板與指令檔分工。 |
| 12 | [[12-group-project\|團體專題檢查清單]] | 分組透過 CI/CD 佈署應用到 AWS 或 GCP 並監控、壓力測試的檢查清單。 |
| 13 | [[13-whiteboard-uncertain\|待確認的白板字跡]] | 依上下文推測、尚待對照筆記或詢問老師的白板字跡。 |

概念整理見 [[wiki/index|Wiki 總覽]]。
