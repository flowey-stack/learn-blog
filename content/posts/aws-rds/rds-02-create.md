---
title: "2. 建立"
date: 2026-12-30
tags:
  - 系統/aws
  - 系統/資料庫
  - 網路/vpc
description: 建立 RDS 前的準備順序：VPC、DB subnet group、Security Group、Parameter group，以及網路架構。
draft: false
---

先準備網路和安全設定，再建立資料庫，順序反了常會連不上。

白板只寫到「先後順序（？）」，下面的步驟是依一般做法補充：

1. **[[aws-vpc|VPC]] 與私有子網路**：至少跨兩個可用區（AZ）。
2. **DB subnet group**：把這些子網路組成一組，讓 [[aws-rds|RDS]] 知道可以放在哪裡。
3. **Security Group**：只允許應用程式的 Security Group 連 port 5432。
4. **[[parameter-group|Parameter group]]**：需要自訂參數時先建立，預設的那組不能修改。
5. **建立 RDS**：選引擎版本、規格、儲存空間、是否 [[multi-az|Multi-AZ]]、備份保留天數。
6. **連線測試**：從應用程式所在的 [[aws-ec2|EC2]] 連線。
7. **建立應用程式專用帳號**：不要讓程式用主帳號。

- **Public access 設為 No**：資料庫不要直接對外。
- **主帳號密碼**可以交給 [[secrets-manager|Secrets Manager]] 管理，不用自己保存。

## 網路架構

![Diagram: RDS 放在 subnet group 裡，由 Security group 保護 (單元 1 的網路架構 · 四個 subnet)](../../attachments/aws-rds/chart-28bf4542f4ddf976.png)

> [!note]- 圖的文字說明
> + VPC
>   + DB subnet group
>     + Subnet
>     + Subnet
>       + RDS
>       + Security group
>   + Subnet
>   + Subnet
>     + EC2（AP）
> + Secrets Manager
> + EC2（AP） → Security group
> + Secrets Manager → RDS
> + Secrets Manager → EC2（AP）

- **DB subnet group**：圈起至少兩個不同 AZ 的 subnet，RDS 從裡面挑一個來放，所以圖中有一格是空的。
- **Security group**：資料庫的防火牆，只讓 EC2 的 Security group 連 port 5432。
- **公有與私有**：EC2 所在的公有 subnet，路由表有 `0.0.0.0/0` 通往 Internet Gateway；RDS 所在的私有 subnet 沒有這條路，外面連不進來。
- **Secrets Manager**：保管資料庫的帳密，EC2 向它取得後再連 RDS。
