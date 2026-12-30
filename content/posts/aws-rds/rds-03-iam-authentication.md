---
title: "3. 連線與 IAM Authentication"
date: 2026-12-30
tags:
  - 系統/aws
  - 系統/資料庫
description: 用 IAM 身分換取 15 分鐘 token 登入 RDS 的設定步驟，以及 Role、Policy 與 rds_iam 的關係。
draft: false
---

[[rds-iam-auth|IAM Authentication]] 用 [[aws-iam|IAM]] 身分換取 15 分鐘內有效的 token 來登入，程式裡不用放資料庫密碼（[AWS 文件](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.md)）。

![Diagram: IAM 登入用短效 token 代替固定密碼 (密碼登入與 IAM 登入的差別)](../../attachments/aws-rds/chart-5c3ca20913255434.png)

> [!note]- 圖的文字說明
> + 密碼登入 · IAM 登入
> + 應用程式 (密碼登入)
> + 帳號＋密碼 · 要自己保管 (密碼登入)
> + 人員或應用程式 (IAM 登入)
> + IAM 身分 · rds-db:connect 權限 (IAM 登入)
> + 登入 token · 15 分鐘內有效 (IAM 登入)
> + RDS 資料庫
> + 應用程式 → 帳號＋密碼
> + 帳號＋密碼 → RDS 資料庫
> + 人員或應用程式 → IAM 身分
> + IAM 身分 → 登入 token
> + 登入 token → RDS 資料庫

## 設定步驟

1. 在 [[aws-rds|RDS]] 啟用 IAM database authentication。
2. 在資料庫建立帳號，並給予 `rds_iam` 角色：

```sql
CREATE USER app_user;
GRANT rds_iam TO app_user;
```

3. 讓 [[aws-ec2|EC2]] 的 IAM Role 有權用這個帳號登入：

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "rds-db:connect",
    "Resource": "arn:aws:rds-db:區域:帳號ID:dbuser:資料庫資源ID/app_user"
  }]
}
```

4. 產生 token 並用 SSL 連線：

```bash
export PGPASSWORD="$(aws rds generate-db-auth-token \
  --hostname 你的RDS位址 --port 5432 \
  --region ap-northeast-1 --username app_user)"

psql "host=你的RDS位址 port=5432 dbname=mydb user=app_user sslmode=verify-full sslrootcert=global-bundle.pem"
```

- **token 過期不會中斷已建立的連線**，只影響新的登入。
- **`rds-db:connect` 不是 `rds:`**：前綴不同，寫錯就無法登入。
- **資源 ID 是 `db-` 開頭的那串**，不是資料庫名稱。
- **`global-bundle.pem`** 是 AWS 提供的憑證檔，要先下載。

連不上時依序檢查：Security Group 有沒有開 5432 → 是否在同一個 [[aws-vpc|VPC]] 或有路由 → 帳號與 token → SSL 設定。

## Role、Policy 與 rds\_iam

EC2 使用 Role，Role 上附加的 Policy 寫明它可以做什麼。Policy 是權限清單，本身不會執行動作。

![Diagram: AWS 和資料庫兩邊都要設定，EC2 才能登入 (EC2、Role、Policy 與 rds\_iam 的關係)](../../attachments/aws-rds/chart-cbbfe223511696c7.png)

> [!note]- 圖的文字說明
> *The text below describes the image above and may be incomplete or inexact.*
>
> + AWS 端 · 附加
>   + EC2
>   + Role · 身分
>   + Policy · 允許 rds-db:connect
>   + Token · 代替密碼，15 分鐘
> + 資料庫端 cxcxc\_app
>   + cxcxc\_app\_iam · 資料庫使用者
>   + rds\_iam · 可用 IAM 登入
>   + 資料表 · 權限由 GRANT 決定
> + EC2 → Role: 使用
> + EC2 → Token: 產生
> + Token → cxcxc\_app\_iam: 登入
> + rds\_iam → cxcxc\_app\_iam: 授予
> + cxcxc\_app\_iam → 資料表
> + Role — Policy

|  | IAM Role | `rds_iam` |
| --- | --- | --- |
| 在哪裡 | AWS | [[postgresql\|PostgreSQL]] 裡面 |
| 給誰 | EC2 | 資料庫使用者 |
| 作用 | 允許 EC2 去連線 | 讓這個使用者改用 IAM 登入 |

- **名稱要一致**：Policy 的 `Resource` 結尾，要和資料庫使用者的名稱相同。
- **一個使用者只用一種登入方式**（[AWS 文件](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/database-authentication.html)）：所以白板分成用密碼的 `cxcxc_app` 和用 IAM 的 `cxcxc_app_iam`。
- **不要把 `rds_iam` 給主帳號**：給了之後，主帳號就不能再用密碼登入。
- **`rds_iam` 不含資料表權限**：能動哪些資料，要另外用 `GRANT` 設定。
