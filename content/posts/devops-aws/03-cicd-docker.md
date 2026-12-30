---
title: "3. CI/CD 與 Docker"
date: 2026-12-27
tags:
  - 方法/devops
  - 方法/cicd
  - 工具/docker
  - 工具/github
description: GitHub Actions 自動測試封裝成 Image、Docker 名詞與指令，以及 GitHub Pages 與 Docker 上線方式比較。
draft: false
---

程式推上 GitHub 後，[[github-actions|GitHub Actions]] 自動測試、封裝成 Image、存到 Docker Hub，再佈署到主機。

![Diagram: 推上 GitHub 就自動產生 Image，再由伺服器執行 (GitHub Actions 與 Docker 佈署流程)](../../attachments/devops-aws/chart-daae36a1f97ca37c.png)

> [!note]- 圖的文字說明
> + 專案 · 開發者寫的內容
> + Dockerfile · 打包步驟說明
> + GitHub
> + Action 自動執行
> + Test · 測試
> + Build · 建置、封裝
> + md → html · 轉成網頁
> + Image · 用 Docker 產生
> + Docker Hub · 存放 Image
> + 使用者
> + 伺服器
>   + Image
>   + Container · 執行中的程式
> + 專案 → GitHub
> + Dockerfile → GitHub
> + GitHub → Action 自動執行
> + Action 自動執行 → Test
> + Action 自動執行 → Build
> + Build → md → html
> + Build → Image · 用 Docker 產生
> + Image · 用 Docker 產生 → Docker Hub
> + Docker Hub → Image (伺服器): 拉取
> + Image (伺服器) → Container
> + 使用者 → Container: 透過 port 連線

白板把 Test 和 Build 畫成兩個分支；實務上通常測試通過才會 Build。伺服器也不會自己拉取新的 Image，要另外下指令或設定自動佈署。

![Diagram: 初始化先準備四件事，後面才能自動化 (專案初始化到映像倉庫)](../../attachments/devops-aws/chart-0b43428b40640aca.png)

> [!note]- 圖的文字說明
> + 專案初始化
>   + 可追蹤 · .git（git init）
>   + 可自動化 · .github
>   + 可打包成容器 · Dockerfile
>   + 避免敏感資料 · .gitignore .dockerignore
> + 樹狀 commit 管理、協作 · branch 開發，審查後 merge
> + 遠端儲存庫
> + 自動化
>   + 測試
>   + 編譯
>   + 儲存
>   + 佈署
> + 容器映像倉庫
> + 專案初始化 → 樹狀 commit 管理、協作
> + 樹狀 commit 管理、協作 → 遠端儲存庫
> + 遠端儲存庫 → 自動化
> + 測試 → 編譯
> + 編譯 → 儲存
> + 儲存 → 佈署
> + 儲存 → 容器映像倉庫: 需身分認證

白板只畫出自動化的各個分支，「測試 → 編譯 → 儲存 → 佈署」是依一般做法排列。

## 名詞對照

| 名詞 | 是什麼 | 做菜比喻 |
| --- | --- | --- |
| Dockerfile | 打包步驟的文字檔 | 食譜 |
| [[docker\|Docker]] | 打包並執行的工具 | 廚房 |
| Image（映像檔） | 打包好的成品 | 調理包 |
| Container（容器） | 執行中的 Image | 加熱上桌的那份 |
| Docker Hub | 存放 Image 的倉庫 | 成品倉庫 |
| Docker Compose | 一次管理多個容器的設定檔 | 整桌菜的菜單 |

## Dockerfile 指令

| 指令 | 用途 |
| --- | --- |
| `FROM` | 選基底映像，例如 Node.js、nginx |
| `COPY` | 放入自己的程式 |
| `RUN` | 打包時執行，例如安裝套件 |
| `CMD` | 容器啟動時執行 |

## 容器操作

| 指令 | 用途 |
| --- | --- |
| `docker run -p 8080:80` | 啟動容器，把主機 8080 對應到容器 80 |
| `docker run -v` | 資料存在容器外，刪除容器也不會消失 |
| `docker logs 容器名` | 看執行紀錄 |
| `docker exec -it 容器名 bash` | 進入容器 |
| `docker stop`、`start`、`rm` | 關閉、啟動、刪除 |
| `docker compose up -d` | 啟動設定檔裡的所有容器 |
| `docker compose down` | 停止並移除這些容器 |

![Diagram: 從 Dockerfile 到容器的完整生命週期 (Docker 打包與容器管理)](../../attachments/devops-aws/chart-11597cbb67cba3c2.png)

> [!note]- 圖的文字說明
> + 程式
> + 基底映像 · 例如 Node.js
> + 編排檔 · Dockerfile
> + 映像檔
> + 容器映像倉庫
> + 運行容器 · docker run
> + 資料、port 映射 · -v、-p
> + 檢測
> + 看 log、進入容器 · docker logs、exec
> + 關／開／刪
> + 容器管理指令 · stop、start、rm
> + 多組件編排檔 · docker compose，一次管理多個容器
> + 程式 → 編排檔
> + 基底映像 → 編排檔
> + 編排檔 → 映像檔
> + 映像檔 → 容器映像倉庫: 推入
> + 映像檔 → 運行容器
> + 運行容器 → 檢測
> + 檢測 → 關／開／刪
> + 關／開／刪 → 多組件編排檔
> + 運行容器 ┄ 資料、port 映射
> + 檢測 ┄ 看 log、進入容器
> + 關／開／刪 ┄ 容器管理指令

Docker Compose 不是最後一步，而是另一種管理方式：把多個容器的設定寫在同一個檔案，一次啟動或關閉。

## 注意事項

- 密碼和 token 放在 GitHub 的 **Secrets**，不要放在 variable。
- nginx 不會把 md 轉成 html，要先轉檔再 `COPY` 進 Image。
- 靜態網站可以直接放 [[github-pages|GitHub Pages]]；需要後端或資料庫時，才需要自己的伺服器。

## 白板圖：Pages 與 Docker 比較

![Diagram: 同一份 md 網站的兩種上線方式 (GitHub Pages 與 Docker 上線方式比較)](../../attachments/devops-aws/chart-d8dd69bb424fee0c.png)

> [!note]- 圖的文字說明
> + 方式一：Pages · 方式二：Docker
> + md 文件 (方式一：Pages)
> + Build · md → html (方式一：Pages)
> + 資料夾 · 轉好的網頁檔案 (方式一：Pages)
> + Pages · 代管網頁的服務 (方式一：Pages)
> + md ＋ Dockerfile (方式二：Docker)
> + Build · FROM nginx、COPY (方式二：Docker)
> + Image · 網頁＋nginx (方式二：Docker)
> + Docker Hub · 存放 Image (方式二：Docker)
> + Server · 啟動成容器 (方式二：Docker)
> + 使用者用瀏覽器連線
> + md 文件 → Build · md → html
> + Build · md → html → 資料夾
> + 資料夾 → Pages
> + md ＋ Dockerfile → Build · FROM nginx、COPY
> + Build · FROM nginx、COPY → Image
> + Image → Docker Hub
> + Docker Hub → Server
> + 使用者用瀏覽器連線 → Pages
> + 使用者用瀏覽器連線 → Server

白板的 Docker 路線省略了一步：md 要先轉成 html，才能 `COPY` 進 nginx。
