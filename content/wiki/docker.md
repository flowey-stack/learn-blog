---
title: "Docker"
aliases: []
tags:
  - wiki
  - 工具/docker
updated: 2026-12-30
---

> [!info] 一句話定義
> 把程式打包成 Image 並以 Container 執行的工具。

## 重點
- Dockerfile 是打包步驟，Image 是打包好的成品，Container 是執行中的 Image，Docker Hub 存放 Image。
- `docker run -p` 對應 port，`-v` 讓資料存在容器外。
- Docker Compose 用一個設定檔一次管理多個容器；`docker compose down -v` 會連 volume 一起刪掉。

## 出現在哪些文章
- [[03-cicd-docker|3. CI/CD 與 Docker]]：提到此概念
- [[10-postgresql|10. PostgreSQL 維運]]：用 Compose 架設 PostgreSQL

## 相關概念
- [[cicd|CI/CD]]
- [[trivy|Trivy]]
