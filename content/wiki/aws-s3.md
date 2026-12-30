---
title: "Amazon S3"
aliases: [S3]
tags:
  - wiki
  - 系統/aws
updated: 2026-12-30
---

> [!info] 一句話定義
> AWS 的物件儲存服務，把檔案（Object）放在 Bucket 裡。

## 重點
- 儲存等級：Standard（常用）、Standard-IA（不常用但要馬上取出）、One Zone-IA（遺失可重做）。
- Versioning 保留舊版本，誤刪或覆蓋時可以救回。
- 瀏覽器單檔上限 160 GB；單一 Object 上限 50 TB（2025 年 12 月起）。
- 私有子網路的主機可經 VPC Endpoint 存取 S3，不經外網。

## 出現在哪些文章
- [[04-s3|4. S3 儲存]]：提到此概念
- [[05-vpc|5. VPC 網路]]：提到此概念
- [[08-assume-role|8. Assume Role 與應變時間]]：提到此概念

## 相關概念
- [[aws-vpc|Amazon VPC]]
- [[aws-iam|AWS IAM]]
