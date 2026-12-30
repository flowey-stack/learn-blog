---
title: "5. VPC 網路"
date: 2026-12-27
tags:
  - 方法/devops
  - 系統/aws
  - 網路/vpc
description: VPC 的公有與私有子網路、流量進入順序、對外連線方式、兩種防火牆與 Router 轉送封包。
draft: false
---

[[aws-vpc|VPC]] 是 AWS 裡專屬於你的網路；對外服務放公有子網路，資料庫等放私有子網路。

![Diagram: 私有主機不直接對外，由 NAT 或 Endpoint 連出去 (VPC 架構與私有主機的連線方式)](../../attachments/devops-aws/chart-f96b889eb67a943c.png)

> [!note]- 圖的文字說明
> + 外部網路
> + Internet Gateway
> + VPC 10.0.0.0/16
>   + 公有子網路
>     + 網站主機
>     + NAT Gateway
>   + 私有子網路
>     + 後端／資料庫 (highlighted)
> + S3
> + 外部網路 → Internet Gateway
> + Internet Gateway → 網站主機
> + 網站主機 → 後端／資料庫
> + 後端／資料庫 → NAT Gateway
> + NAT Gateway → Internet Gateway
> + 後端／資料庫 → S3: 經 VPC Endpoint

外部流量進到主機的順序：Internet Gateway → Route table → NACL → Subnet → Security Group → [[aws-ec2|EC2]]。連不上主機時，也照這個順序檢查，最後確認有沒有公有 IP。

## 白板圖：大樓比喻

![Diagram: 流量進 VPC 就像訪客進大樓找房間 (VPC 流量與大樓比喻對照)](../../attachments/devops-aws/chart-0f72f291a2e206db.png)

> [!note]- 圖的文字說明
> + 大樓比喻 · AWS VPC
> + 訪客／使用者的連線
> + 大門 (大樓比喻)
> + 大樓 (大樓比喻)
> + 電梯／指引（？） (大樓比喻)
> + 門禁 (大樓比喻)
> + 樓層 (大樓比喻)
> + 保全 (大樓比喻)
> + 房間（？） (大樓比喻)
> + Internet gateway · 對外出入口 (AWS VPC)
> + Network（VPC） · 10.0.0.0/16 (AWS VPC)
> + Route table · 決定往哪裡走 (AWS VPC)
> + NACL · 子網路的防火牆 (AWS VPC)
> + Subnet · 切分出的子網路 (AWS VPC)
> + Security group · 主機的防火牆 (AWS VPC)
> + EC2 · 雲端主機 (AWS VPC)
> + 訪客／使用者的連線 → 大門
> + 大門 → 大樓
> + 大樓 → 電梯／指引（？）
> + 電梯／指引（？） → 門禁
> + 門禁 → 樓層
> + 樓層 → 保全
> + 保全 → 房間（？）
> + 訪客／使用者的連線 → Internet gateway
> + Internet gateway → Network（VPC）
> + Network（VPC） → Route table
> + Route table → NACL
> + NACL → Subnet
> + Subnet → Security group
> + Security group → EC2
> + 大門 ┄ Internet gateway
> + 大樓 ┄ Network（VPC）
> + 電梯／指引（？） ┄ Route table
> + 門禁 ┄ NACL
> + 樓層 ┄ Subnet
> + 保全 ┄ Security group
> + 房間（？） ┄ EC2

Route table 是規則表，不是實體關卡；它決定流量該往哪個 Subnet 走。

## 白板圖：對外連線方式

![Diagram: VPC 連到外部的四種方式 (VPC 對外連線的四種方式)](../../attachments/devops-aws/chart-8619a3e295ae8ac1.png)

> [!note]- 圖的文字說明
> *The text below describes the image above and may be incomplete or inexact.*
>
> + 外部請求
> + VPC Flow Logs · 流量紀錄
> + VPC
>   + NACL 防火牆
>   + 公有子網路 · Security group＋主機
>   + 私有子網路 · 主機不直接對外
> + NAT Gateway · 私網主機連到外網
> + VPC Endpoint · 以內網串接 S3 等 AWS 資源
> + VPC Peering · 和廠商的 VPC 內網串接
> + VPC Sharing · 同企業組織內共享 VPC
> + 外部請求 → NACL 防火牆: VPC Flow Logs
> + NACL 防火牆 → 公有子網路
> + 公有子網路 → 私有子網路
> + 私有子網路 → NAT Gateway, VPC Endpoint, VPC Peering, VPC Sharing

NAT Gateway 一般放在公有子網路，再經 Internet Gateway 出去。每個 Subnet 的進出都會經過 NACL，不是只有進入 VPC 那一次。

## 名詞與用途

| 名詞 | 用途 | 原理 |
| --- | --- | --- |
| Subnet | 把 VPC 切成小區 | 每個 Subnet 固定在一個可用區 |
| Route table | 決定流量往哪走 | 比對目的 IP，選最精確的規則 |
| Internet Gateway | VPC 的對外大門 | 公有 IP 和私有 IP 一對一轉換，雙向都能連 |
| NAT Gateway | 讓私有主機上網 | 只能由內往外發起連線 |
| VPC Endpoint | 不經外網使用 [[aws-s3\|S3]] 等服務 | Gateway 型加路由，Interface 型放一張網卡 |
| VPC Peering | 兩個 VPC 用私有 IP 互連 | 雙方都要加路由，網段不能重疊，不能轉接 |
| VPC Sharing | 多個帳號共用一個 VPC | 擁有者把 Subnet 分享給同組織的帳號 |

## 兩種防火牆

| 比較 | NACL | Security Group |
| --- | --- | --- |
| 管理範圍 | 整個 Subnet | 單一主機（網卡） |
| 規則 | 可允許、可拒絕 | 只能允許 |
| 回應流量 | 進、出要分開設定 | 自動放行 |

## Router 怎麼轉送封包

1. 收到封包，看目的 IP。
2. 查路由表，選範圍最小的符合規則；`0.0.0.0/0` 是最後的預設路線。
3. TTL 減 1，歸零就丟棄，避免無限繞圈。
4. 換上下一站的 MAC 位址，從對應的介面送出。

沒有 NAT 時，IP 全程不變，MAC 每經過一台 router 就換一次。
