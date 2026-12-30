---
title: "11. 人與 AI Agent 協作"
date: 2026-12-28
tags:
  - 方法/devops
  - 方法/ai-協作
description: 人搭配 AI Agent 經 GitHub 審查與自動檢測後上線，以及用 Issue 看板與指令檔分工。
draft: false
---

每個人搭配自己的 Agent 工作，成果集中到 GitHub，經過審查和自動檢測後才上線。

![Diagram: 人和 Agent 的成果都經 GitHub 檢測後上線 (人與 Agent 協作的 DevSecOps 流程)](../../attachments/devops-aws/chart-068081d48af8f0c7.png)

> [!note]- 圖的文字說明
> + 人員 A＋Agent
> + 人員 B＋Agent
> + GitHub · 程式與設定檔
> + Issue 追蹤 · 流程動態
> + 主管（？）
> + 測試 → 封裝
> + Image
> + 資安檢測
> + Docker Hub
> + CloudFormation · IaC 設定檔
> + AWS
>   + 伺服器
> + CloudTrail · 誰做了什麼操作
> + AWS Config · 資源設定怎麼變
> + 人員 A＋Agent → GitHub
> + 人員 B＋Agent → GitHub
> + GitHub → Issue 追蹤
> + Issue 追蹤 → 主管（？）
> + GitHub → 測試 → 封裝
> + 測試 → 封裝 → Image
> + Image → 資安檢測
> + 資安檢測 → Docker Hub
> + CloudFormation → GitHub
> + CloudFormation → AWS
> + Docker Hub → AWS
> + AWS → CloudTrail
> + AWS → AWS Config

- **Agent 的產出也要走分支和 [[pull-request|PR]]**，由人審查後才合併。
- **資安檢測沒過就要停下來**：白板只畫了成功的路，實務上發現高風險漏洞就不存進 Docker Hub。
- **程式和環境的修改都有紀錄**：[[cloudformation|CloudFormation]] 設定檔也放在 GitHub。

| 服務 | 回答的問題 | 啟用與費用 |
| --- | --- | --- |
| [[cloudtrail\|CloudTrail]] | 誰、何時、做了什麼操作 | 近 90 天的管理操作預設可查；保存更久要另外設定 |
| AWS Config | 資源設定前後差在哪、是否合規 | 要自己啟用，依記錄數量收費 |

出事時先用 Config 找出什麼被改了，再用 CloudTrail 查是誰改的。

## 專題分工與指令檔

![Diagram: 專題拆成 Issue，做法寫成 Agent 的指令 (專題分工與 Agent 協作)](../../attachments/devops-aws/chart-06363f3491fbeccf.png)

> [!note]- 圖的文字說明
> + 專題
> + 分工
> + 管理 · 看報告
> + 組員
> + GitHub repo 的 Issue 看板
>   + 待辦
>   + 進行中
>   + 完成
> + Issue 模板（？）
> + 交談（？）
> + 指令化
> + CLAUDE.md（？）
> + AWS Config
> + 集中化（？）
> + 可視化
> + AI Agent（？）
> + 專題 → 分工
> + 分工 → 管理
> + 分工 → 組員
> + 組員 → GitHub repo 的 Issue 看板
> + 待辦 → 進行中
> + 進行中 → 完成
> + Issue 模板（？） → GitHub repo 的 Issue 看板
> + GitHub repo 的 Issue 看板 → 交談（？）
> + 交談（？） → 指令化
> + 指令化 → CLAUDE.md（？）
> + 專題 → AWS Config
> + AWS Config → 集中化（？）
> + 集中化（？） → 可視化
> + 集中化（？） → AI Agent（？）

看板白板畫了三欄，只有第一欄寫了 issue；「待辦、進行中、完成」是補充的常見名稱。

1. 把專題拆成小工作，每件開一張 Issue，指派一個人。
2. Issue 放上看板，管理的人看看板就知道進度。
3. 用 Issue 模板統一寫法，其中「完成條件」最重要，Agent 靠它判斷做到哪裡才算完成。
4. 在 PR 說明寫 `Closes #12`，合併到主線後，12 號 Issue 會自動關閉。

模板存成 `.github/ISSUE_TEMPLATE/task.md`：

```text
---
name: 工作項目
about: 專題分工用
---
## 目標
## 要做的事
- [ ] 
## 完成條件
## 不能動的部分
```

反覆交代 Agent 的事，寫成固定的指令檔（例如 `CLAUDE.md`）：

```text
- 每次只處理一張 Issue，開新分支，不直接改 main
- 完成後把步驟和結果記錄在該 Issue
- 不要把密碼或金鑰寫進程式或紀錄
- 刪除 AWS 資源前先詢問
```

指令檔是指引，不是強制限制。真正不能做的事，要用 [[aws-iam|IAM]] 權限和 GitHub 的分支保護擋住。
