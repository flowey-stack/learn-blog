---
title: Wiki 總覽
tags:
  - wiki
---

> 這一區由 AI 依 `CLAUDE.md` 規則維護：從文章抽出概念，建立概念頁並互相連結。每次「收錄」新文章後會更新這張表。

## 工具與平台

| 概念 | 一句話 | 相關文章數 |
| --- | --- | --- |
| [[obsidian\|Obsidian]] | 本機 Markdown 筆記／寫作工具 | 1 |
| [[quartz\|Quartz]] | 把 Markdown 筆記轉成靜態網站 | 1 |
| [[github-pages\|GitHub Pages]] | GitHub 的免費靜態網站託管 | 2 |

## 方法

| 概念 | 一句話 | 相關文章數 |
| --- | --- | --- |
| [[llm-wiki\|LLM Wiki]] | 讓 LLM 持續維護一組互相連結的概念頁 | 1 |

## DevOps 方法

| 概念 | 一句話 | 相關文章數 |
| --- | --- | --- |
| [[devops\|DevOps]] | 把寫程式、測試、封裝、佈署、監控串成自動化流程，讓更新又快又不容易出錯。 | 1 |
| [[cicd\|CI/CD]] | 程式推上儲存庫後，自動執行測試、封裝、儲存、佈署。 | 2 |
| [[iac\|IaC（Infrastructure as Code）]] | 把主機、網路和權限寫成設定檔，就能重建一樣的環境，也能一次刪除。 | 1 |
| [[devsecops\|DevSecOps]] | 在 DevOps 流程的每一步加入安全檢查。 | 2 |

## 版本控制與自動化

| 概念 | 一句話 | 相關文章數 |
| --- | --- | --- |
| [[git\|Git]] | 版本控制工具，用分支與 commit 管理多人協作的程式碼。 | 3 |
| [[pull-request\|Pull Request（PR）]] | 把分支的修改提交審查，通過後才合併到主線。 | 3 |
| [[github-actions\|GitHub Actions]] | GitHub 內建的自動化服務，程式推上 GitHub 後自動測試、封裝與佈署。 | 3 |

## 容器與資安

| 概念 | 一句話 | 相關文章數 |
| --- | --- | --- |
| [[docker\|Docker]] | 把程式打包成 Image 並以 Container 執行的工具。 | 2 |
| [[trivy\|Trivy]] | 在 Image 存進倉庫之前做靜態掃描，比對檔案、套件和已知漏洞。 | 1 |

## AWS 服務

| 概念 | 一句話 | 相關文章數 |
| --- | --- | --- |
| [[aws-s3\|Amazon S3]] | AWS 的物件儲存服務，把檔案（Object）放在 Bucket 裡。 | 3 |
| [[aws-vpc\|Amazon VPC]] | AWS 裡專屬於你的網路；對外服務放公有子網路，資料庫等放私有子網路。 | 2 |
| [[aws-ec2\|Amazon EC2]] | AWS 的雲端虛擬主機，用 AMI 建立 Instance。 | 4 |
| [[aws-iam\|AWS IAM]] | 決定 AWS 裡誰能做什麼的權限服務。 | 7 |
| [[cloudwatch\|Amazon CloudWatch]] | AWS 的監控服務，收集 Metric 與 Log，用 Alarm 發警報、用 Dashboard 畫圖表。 | 3 |
| [[cloudtrail\|AWS CloudTrail]] | 記錄誰、何時、對 AWS 做了什麼操作。 | 3 |
| [[cloudformation\|AWS CloudFormation]] | AWS 的 IaC 服務，讀取設定檔並建立對應的資源（Stack）。 | 2 |

## 監控與資料庫

| 概念 | 一句話 | 相關文章數 |
| --- | --- | --- |
| [[prometheus\|Prometheus]] | 開源監控工具，主動抓取 Exporter 的指標。 | 3 |
| [[postgresql\|PostgreSQL]] | 開源關聯式資料庫。 | 5 |

## AWS 資料庫（RDS）

| 概念 | 一句話 | 相關文章數 |
| --- | --- | --- |
| [[aws-rds\|Amazon RDS]] | AWS 代管的關聯式資料庫：AWS 負責主機、安裝、修補和備份，你負責資料、權限和查詢效能。 | 8 |
| [[rds-iam-auth\|RDS IAM Authentication]] | 用 IAM 身分換取 15 分鐘內有效的 token 登入 RDS，程式裡不用放資料庫密碼。 | 2 |
| [[secrets-manager\|AWS Secrets Manager]] | 集中保管資料庫帳密，程式需要時才去取，不寫在程式碼或設定檔裡。 | 2 |
| [[parameter-group\|RDS Parameter group]] | RDS 調整資料庫參數的方式，取代自己架設時改 `postgresql.conf` 或 `ALTER SYSTEM`。 | 5 |
| [[database-insights\|CloudWatch Database Insights]] | 找出哪些 SQL 最耗資源、卡在哪裡的 RDS 監控工具。 | 1 |
| [[multi-az\|RDS Multi-AZ]] | 在另一個可用區放備用機，主機故障時自動切換。 | 2 |
| [[read-replica\|RDS 唯讀副本]] | 非同步複製的副本，用來分擔讀取（讀寫分離）。 | 2 |
| [[point-in-time-recovery\|Point In Time 還原]] | 用每日備份加異動紀錄，把資料庫還原到保留期間內的任意時間點。 | 1 |

維護紀錄見 [[wiki/log|Wiki 維護紀錄]]。
