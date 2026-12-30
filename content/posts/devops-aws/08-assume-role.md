---
title: "8. Assume Role 與應變時間"
date: 2026-12-27
tags:
  - 方法/devops
  - 系統/aws
  - 系統/監控
description: Assume Role 臨時權限，以及 MTTD、RTO、RPO 與事後追查。
draft: false
---

Assume Role 讓人或服務暫時取得某個角色的權限，AWS 發出的憑證會過期，不用長期持有高權限帳號。

![Diagram: 派發權限後，用三個時間檢驗應對方案 (權限派發與應變演練)](../../attachments/devops-aws/chart-16d013fdbf2cbc4f.png)

> [!note]- 圖的文字說明
> + 老師（我）
> + 你們的環境 · AWS 帳號或應用（？）
> + 第一組人員
> + 第二組人員
> + Assume Role · 換取臨時權限
> + 進攻（？）
> + 權限
> + 應用的應對方案
> + 多久發現 · 觀察到異常
> + 多久復原 · 回到幾天前版本
> + 多久抓到 · 是誰做的
> + 派發權限
> + 老師（我） → 你們的環境
> + 你們的環境 → 第一組人員
> + 你們的環境 → 第二組人員
> + 第一組人員 → Assume Role
> + 第二組人員 → 進攻（？）
> + 權限 → Assume Role
> + 進攻（？） → 應用的應對方案
> + 應用的應對方案 → 多久發現, 多久復原, 多久抓到

| 問題 | 專有名詞 | 靠什麼做到 |
| --- | --- | --- |
| 多久發現異常 | MTTD（平均偵測時間） | CloudWatch Alarm |
| 多久恢復服務 | RTO（復原時間目標） | 自動化佈署、舊版 Image |
| 可接受遺失多久的資料 | RPO（復原點目標） | EBS Snapshot、[[aws-s3\|S3]] Versioning |
| 多久抓到是誰 | 事後追查 | [[cloudtrail\|CloudTrail]] |

- **Role 要設兩種規則**：誰可以使用這個 Role，以及這個 Role 能做什麼。
- **每個人用自己的帳號**：共用帳號時，CloudTrail 很難查出是誰做的。
- **只測試老師指定的環境**：壓力測試和模擬攻擊要先確認範圍與 AWS 規定。
