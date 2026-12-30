---
title: Wiki 維護紀錄
tags:
  - wiki
unlisted: true
---

由 AI 每次操作後追加一行，最新的在最上面。格式：`## [日期] 操作 | 對象`

## [2026-12-31] 收錄 | [[posts/aws-rds/index|Amazon RDS 課程筆記]]（10 篇）
- 來源：`Amazon RDS 課程筆記.md`（Claude Docs 匯出），依 `##` 章節拆成 10 篇，放在 `posts/aws-rds/`；檔名加 `rds-` 前綴，避免和 DevOps 系列同名
- 格式調整：`###` 升為 `##`；圖片移到 `attachments/aws-rds/`（10 張）；圖下方的文字說明收進可折疊的「圖的文字說明」
- 新增概念頁：aws-rds、rds-iam-auth、secrets-manager、parameter-group、database-insights、multi-az、read-replica、point-in-time-recovery
- 修改概念頁：postgresql、aws-iam、cloudwatch、prometheus、aws-vpc、aws-ec2（加入 RDS 文章與 Amazon RDS 連結）
- 更新 wiki/index

## [2026-12-30] 收錄 | [[posts/devops-aws/index|DevOps 與 AWS 課程筆記]]（13 篇）
- 來源：`DevOps 與 AWS 課程筆記.md`（Claude Docs 匯出），依 `##` 章節拆成 13 篇，放在 `posts/devops-aws/`
- 格式調整：`###` 升為 `##`；圖片移到 `attachments/devops-aws/`（28 張）；圖下方的文字說明收進可折疊的「圖的文字說明」
- 新增概念頁：aws-ec2、aws-iam、aws-s3、aws-vpc、cicd、cloudformation、cloudtrail、cloudwatch、devops、devsecops、docker、git、github-actions、iac、postgresql、prometheus、pull-request、trivy
- 修改概念頁：github-pages（加入 3. CI/CD 與 Docker）
- 更新 wiki/index

## [2026-12-14] 收錄 | `posts/test2.md`（草稿）
- frontmatter 格式正確，未修改文章
- 內文只有測試文字，沒有可抽出的概念：未新增／修改 wiki 頁，wiki/index 不變
- 維持 `draft: true`（不發佈）

## [2026-12-14] 收錄 | `posts/test.md`（草稿）
- 修正 frontmatter 格式（補 `---`、冒號後空格、標籤 `test post` → `test-post`），補 description
- 內文只有測試文字，沒有可抽出的概念：未新增／修改 wiki 頁，wiki/index 不變
- 維持 `draft: true`（不發佈）

## [2026-12-14] 收錄 | [[obsidian-quartz-blog-setup]]
- 新增概念頁：obsidian、quartz、github-pages、llm-wiki
- 建立 wiki/index
