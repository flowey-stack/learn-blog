---
title: "Amazon VPC"
aliases: [VPC]
tags:
  - wiki
  - 系統/aws
  - 網路/vpc
updated: 2026-12-31
---

> [!info] 一句話定義
> AWS 裡專屬於你的網路；對外服務放公有子網路，資料庫等放私有子網路。

## 重點
- 外部流量順序：Internet Gateway → Route table → NACL → Subnet → Security Group → EC2。
- NAT Gateway 讓私有主機只能由內往外連線；VPC Endpoint 不經外網使用 S3 等服務。
- NACL 管整個 Subnet、可允許可拒絕；Security Group 管單一主機、只能允許、回應流量自動放行。

## 出現在哪些文章
- [[05-vpc|5. VPC 網路]]：提到此概念
- [[rds-02-create|2. 建立]]：RDS 的網路架構

## 相關概念
- [[aws-ec2|Amazon EC2]]
- [[aws-s3|Amazon S3]]
- [[aws-rds|Amazon RDS]]
