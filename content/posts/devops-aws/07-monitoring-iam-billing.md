---
title: "7. 監控、權限與費用"
date: 2026-12-27
tags:
  - 方法/devops
  - 系統/aws
  - 系統/監控
description: CloudWatch、CloudTrail、IAM、Budgets 各自回答的問題，以及 CloudWatch 與 Prometheus 比較。
draft: false
---

[[cloudwatch|CloudWatch]] 看系統狀況，[[cloudtrail|CloudTrail]] 查操作行為，[[aws-iam|IAM]] 決定誰能做什麼。

![Diagram: 收集到的數據用來發警報和畫圖表 (CloudWatch 監控流程)](../../attachments/devops-aws/chart-728b00ad1a4f0961.png)

> [!note]- 圖的文字說明
> + 使用者
> + EC2
>   + App
>   + 系統資源（？）
>   + Log
>   + Agent 收集
> + Metric（指標） · 存放在 CloudWatch
> + Alarm · 超過門檻就觸發
> + Dashboard · 多個指標畫成圖表
> + Email 通知
> + 自動化處理
> + Event · 事件驅動架構
> + 使用者 → App
> + App → Log
> + 系統資源（？） → Agent 收集
> + Log → Agent 收集
> + Agent 收集 → Metric（指標）: 送出 Data
> + Metric（指標） → Alarm
> + Metric（指標） → Dashboard
> + Alarm → Email 通知
> + Alarm → 自動化處理
> + 自動化處理 → Event

Log 存在 CloudWatch Logs，不會自動變成 Metric，要另外設定 Metric filter。Alarm 寄 Email 時，中間會經過 SNS。

![Diagram: 主機上線後，帳號裡還要管五件事 (AWS 帳號內的管理工作)](../../attachments/devops-aws/chart-e78ec3bab3df9a28.png)

> [!note]- 圖的文字說明
> + AWS Account
>   + EC2 · 生產、測試
>   + IAM Role · 授予權限
>   + S3 · 存放資料
> + CloudWatch · 硬體
> + CloudWatch · 軟體
> + CloudTrail
> + 公司人員
> + 預算
> + 指標曲線 · → Dashboard
> + 文字紀錄 → Filter · → Dashboard
> + 行為紀錄 · 誰在何時做了什麼
> + 各自的帳號與權限 · 以 Email 區分
> + 依項目 Tag 統計
> + EC2 → IAM Role
> + IAM Role → S3
> + CloudWatch · 硬體 ┄ 指標曲線
> + CloudWatch · 軟體 ┄ 文字紀錄 → Filter
> + CloudTrail ┄ 行為紀錄
> + 公司人員 ┄ 各自的帳號與權限
> + 預算 ┄ 依項目 Tag 統計
> + AWS Account → CloudWatch · 硬體, CloudWatch · 軟體, CloudTrail, 公司人員, 預算

| 服務 | 回答的問題 | 重點 |
| --- | --- | --- |
| CloudWatch Metric | 系統現在忙不忙？ | CPU、網路流量預設就有；記憶體、硬碟使用率要裝 Agent |
| CloudWatch Logs | 為什麼出錯？ | 收集 App 的文字紀錄；用 Metric filter 轉成數字 |
| CloudWatch Alarm | 什麼時候要處理？ | 超過門檻就觸發，經 SNS 寄 Email 或啟動自動處理 |
| CloudTrail | 誰做了什麼？ | 記錄對 AWS 的操作 |
| VPC Flow Logs | 誰連了誰？ | 記錄允許或拒絕，不記錄內容 |
| IAM 使用者 | 人員有什麼權限？ | 每人各自的帳號，只給需要的權限 |
| IAM Role | 主機有什麼權限？ | 臨時憑證，不用把金鑰寫進程式 |
| Budgets | 花了多少錢？ | 預設只寄通知，不會自動停掉服務 |

## CloudWatch 和 Prometheus

| 功能 | CloudWatch | [[prometheus\|Prometheus]] |
| --- | --- | --- |
| 收集 | Agent 主動送出 | 主動抓取 Exporter |
| 圖表 | Dashboard | 常搭配 Grafana |
| 警報 | Alarm | Alertmanager |
