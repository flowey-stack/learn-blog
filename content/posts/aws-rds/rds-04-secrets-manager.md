---
title: "4. 帳號密碼的存放方式"
date: 2026-12-30
tags:
  - 系統/aws
  - 系統/資料庫
description: 把資料庫帳密集中放在 Secrets Manager，和 IAM Authentication 的比較與注意事項。
draft: false
---

資料庫帳密集中放在 [[secrets-manager|Secrets Manager]]，程式需要時才去取，不寫在程式碼或設定檔裡。

![Diagram: 搬上 AWS 後，程式不再自己存密碼 (密碼存放方式的前後對照)](../../attachments/aws-rds/chart-149487b138eebf5b.png)

> [!note]- 圖的文字說明
> + 原本的做法
> + 應用程式 · 自己存帳號密碼
> + 防火牆
> + 資料庫
> + 搬上 AWS 後
> + 應用程式 · 不存密碼
> + Secrets Manager (highlighted) · 1 先取得帳號密碼
> + Security group · 2 帶著密碼去連線
> + RDS
> + 應用程式 · 自己存帳號密碼 → 防火牆
> + 防火牆 → 資料庫
> + 應用程式 · 不存密碼 → Secrets Manager
> + Secrets Manager → Security group
> + Security group → RDS

每台主機各存一份帳密時，資料庫一換密碼，每台都要改，漏改的那台就連不上。

![Diagram: 集中存放後，換密碼只要改一個地方 (分散存放與集中存放)](../../attachments/aws-rds/chart-d3bc6e6702ba84d2.png)

> [!note]- 圖的文字說明
> + 分散存放：每台各存一份 · 集中存放：只存一個地方
> + 資料庫
> + Secrets Manager (highlighted) · 存帳密
> + RDS
> + 主機 1＋帳密
> + 主機 2＋帳密
> + 主機 3＋帳密
> + 主機 1
> + 主機 2
> + 主機 3
> + 主機 1＋帳密 → 資料庫
> + 主機 2＋帳密 → 資料庫
> + 主機 3＋帳密 → 資料庫
> + 主機 1 → Secrets Manager: 1 取帳密
> + 主機 3 → RDS: 2 連線
> + Secrets Manager → RDS: 換密碼時同步

1. 程式用 [[aws-ec2|EC2]] 的 [[aws-iam|IAM]] Role 證明身分，Role 要有 `secretsmanager:GetSecretValue` 權限。
2. Secrets Manager 回傳帳號和密碼。
3. 程式拿著帳密直接連 [[aws-rds|RDS]]，連線流量不會經過 Secrets Manager。

```python
import json, boto3

client = boto3.client("secretsmanager", region_name="ap-northeast-1")
secret = json.loads(client.get_secret_value(SecretId="myapp/db")["SecretString"])
# 用 secret["username"]、secret["password"] 連線
```

## 和 IAM Authentication 比較

|  | Secrets Manager | [[rds-iam-auth\|IAM Authentication]] |
| --- | --- | --- |
| 資料庫密碼 | 有，由 Secrets Manager 保管 | 沒有，改用 15 分鐘的 token |
| 程式要做的事 | 先取密碼再連線 | 每次新連線前產生 token |

## 注意事項

- **自動更換密碼**：主帳號密碼交給 RDS 管理時，預設每 7 天更換一次，週期可以改（[AWS 文件](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html)）。自己建立的帳密要另外開啟。
- **程式要能重新取密碼**：只在啟動時讀一次的話，換密碼後新的連線會失敗。
- **應用程式不要用主帳號**：另建權限較小的帳號，存成另一個 secret。
- **控制誰能讀**：能讀這份帳密的人就能登入資料庫，只開放給需要的主機。
- **私有 subnet 的主機**要取帳密，需要 NAT Gateway 或 VPC Endpoint。
- **會收費**：存在 Secrets Manager 的帳密要計費。
