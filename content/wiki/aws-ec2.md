---
title: "Amazon EC2"
aliases: [EC2]
tags:
  - wiki
  - 系統/aws
updated: 2026-12-31
---

> [!info] 一句話定義
> AWS 的雲端虛擬主機，用 AMI 建立 Instance。

## 重點
- 要決定：AMI、規格（如 `t3.small`）、租賃（On-Demand、Reserved、Spot）、User data、網卡、外部 IP、登入、硬碟、Tag。
- Security Group 只檢查 IP 和 port，通過後才由作業系統驗證 Key pair。
- 臨時 IP 在停止再啟動後會變；Instance store 在主機停止後資料消失。

## 出現在哪些文章
- [[05-vpc|5. VPC 網路]]：提到此概念
- [[06-ec2|6. EC2 主機]]：提到此概念
- [[rds-02-create|2. 建立]]：連 RDS 的應用程式主機
- [[rds-04-secrets-manager|4. 帳號密碼的存放方式]]：連 RDS 的應用程式主機

## 相關概念
- [[aws-vpc|Amazon VPC]]
- [[aws-iam|AWS IAM]]
- [[cloudwatch|Amazon CloudWatch]]
- [[aws-rds|Amazon RDS]]
