---
title: "8. 備份還原"
date: 2026-12-30
tags:
  - 系統/aws
  - 系統/資料庫
description: Multi-AZ、唯讀副本與 Point In Time 還原的差別，讀寫分離、域名切換與避免多花錢。
draft: false
---

高可用防主機故障，[[read-replica|唯讀副本]]分擔查詢，時間點還原救回誤刪的資料，三者不能互相取代。

![Diagram: 三種做法解決三種不同的問題 (高可用、讀寫分離與時間點還原)](../../attachments/aws-rds/chart-260e09e6654c596a.png)

> [!note]- 圖的文字說明
> + 備份還原
> + 高可用 · 主機故障
> + 讀寫分離 · 查詢太多
> + 備份狀態 · 資料誤刪
> + Multi-AZ · 自動切換
> + 唯讀副本 · 分擔讀取
> + 即時性 · Point In Time
> + 備份還原 → 高可用
> + 備份還原 → 讀寫分離
> + 備份還原 → 備份狀態
> + 高可用 → Multi-AZ
> + 讀寫分離 → 唯讀副本
> + 備份狀態 → 即時性

圖中的「[[multi-az|Multi-AZ]]」和各種問題情境是補充說明，白板沒有寫。

| 做法 | 資料同步 | 能分擔查詢 | 能救回誤刪 |
| --- | --- | --- | --- |
| Multi-AZ（一台備用） | 同步 | 不能 | 不能，誤刪也會同步過去 |
| Multi-AZ 叢集（兩台可讀備用） | 半同步 | 能 | 不能 |
| 唯讀副本 | 非同步，可能有延遲 | 能 | 不能 |
| [[point-in-time-recovery\|Point In Time]] | 每日備份加異動紀錄 | 不能 | 能 |

Multi-AZ 只有一台備用時，[備用機不能拿來查詢](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)，這是很容易混淆的地方。

## 讀寫分離

寫入連主資料庫，查詢連唯讀副本，兩者的連線位址不同，要在應用程式裡分開設定。剛寫入的資料可能還沒同步到副本，需要立即看到結果的查詢仍要連主資料庫。

![Diagram: 寫入走主資料庫，讀取走唯讀副本 (AP、主資料庫與唯讀副本)](../../attachments/aws-rds/chart-bc1a7ab0a7c19ba8.png)

> [!note]- 圖的文字說明
> + AP
> + 主資料庫
> + 唯讀副本 (highlighted)
> + AP → 主資料庫: 寫入
> + 唯讀副本 → AP: 讀取
> + 主資料庫 → 唯讀副本: 複製

總整理白板在主、備之間寫「同步」，又從「備」拉出唯讀副本，容易混淆：同步複製的是 Multi-AZ 備用機，唯讀副本是非同步複製。

## Point In Time 還原

- 保留期間最長 35 天，設為 0 就是關閉自動備份。
- 最近可還原的時間，通常是 5 分鐘以內（[AWS 文件](https://docs.aws.amazon.com/prescriptive-guidance/latest/backup-recovery/rds.html)）。
- **還原會建立新的資料庫**，不會覆蓋原本的，連線位址也不同。

```bash
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier mydb \
  --target-db-instance-identifier mydb-restored \
  --restore-time 2026-12-30T02:30:00Z   # UTC，台灣時間要減 8 小時
```

還原後要做的事：

- [ ] 確認 Security Group 和 [[parameter-group|Parameter group]] 是否正確
- [ ] 檢查資料是否完整
- [ ] 更新應用程式的連線位址
- [ ] 確認沒問題後，再處理舊的資料庫

**域名切換**：還原後的資料庫位址不同。讓 AP 連自訂域名，還原後把域名改指向新的資料庫，程式就不用改。

## 避免多花錢

- 停止的 [[aws-rds|RDS]] 滿 7 天會自動啟動，長期不用要刪除。
- 刪除前先建立最終快照（final snapshot），才能救回資料。快照本身也會收費。
- Multi-AZ 和唯讀副本都會增加主機費用，練習時可先不開。
