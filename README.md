# 網工班學習歷程｜部落格

用 **Obsidian** 寫文章 → 請 **AI** 依 [`CLAUDE.md`](CLAUDE.md) 整理成 LLM Wiki → 推到 **GitHub** → **Quartz** 自動轉成網站 → **GitHub Pages** 上線。

## 流程圖

```mermaid
flowchart LR
    A["✍️ Obsidian 寫文章<br/>content/posts/<br/>draft: true"] --> B["👀 自己審稿"]
    B --> C["🤖 AI 收錄<br/>補標籤・更新 wiki 概念頁<br/>建立互相引用"]
    C --> D["👀 在 Obsidian 審查 AI 的改動"]
    D -->|需要修改| B
    D -->|OK，改成 draft: false| E["⬆️ git push 到 GitHub"]
    E --> F["⚙️ GitHub Actions<br/>Quartz 建置 HTML"]
    F --> G["🌐 GitHub Pages<br/>帳號.github.io/repo"]
```

## 資料夾結構

```
CKC102_learn_desk/          ← git repo 根目錄
├─ .github/workflows/deploy.yml   自動建置與部署（不用改）
├─ quartz.config.yaml       網站設定（標題、語言、字型）
├─ CLAUDE.md                給 AI 的 LLM Wiki 維護規則
└─ content/                 ← 用 Obsidian「開啟資料夾作為 vault」開這裡
   ├─ index.md              首頁
   ├─ posts/                ✍️ 你的文章（只有你寫）
   ├─ wiki/                 🤖 概念頁（AI 維護）＋ index、log
   ├─ attachments/          圖片附件（Obsidian 貼圖會自動放這）
   ├─ templates/            文章範本（不會發佈）
   └─ private/              私人筆記（不上傳、不發佈，需要時自己建立）
```

## 第一次設定（只做一次）

1. **安裝**：[Obsidian](https://obsidian.md)、[Git for Windows](https://git-scm.com/download/win)。
2. **開 vault**：Obsidian →「開啟資料夾作為 vault」→ 選 `content` 資料夾。
3. **放好部署檔**：把 `setup/deploy.yml` 移到 `.github/workflows/deploy.yml`（PowerShell：`mkdir .github\workflows; move setup\deploy.yml .github\workflows\`），再刪掉空的 `setup` 資料夾。
4. **建 GitHub repo**：在 GitHub 新增一個空的 public repo（例如 `learn-blog`），不要勾 README。
5. **推上去**：在 `CKC102_learn_desk` 資料夾開終端機（PowerShell）：
   ```powershell
   git init -b main
   git add .
   git commit -m "init blog"
   git remote add origin https://github.com/<你的帳號>/learn-blog.git
   git push -u origin main
   ```
6. **開 Pages**：repo → Settings → Pages → Source 選 **GitHub Actions**。
7. 到 Actions 分頁等綠勾，網站就在 `https://<你的帳號>.github.io/learn-blog/`。

## 日常寫作

| 步驟 | 做法 |
| --- | --- |
| 新文章 | Obsidian 在 `posts/` 新增檔案 → `Ctrl+P` →「插入範本」→ 文章範本。檔名用英文，例如 `haproxy-lab.md` |
| 審稿 | 在 Obsidian 預覽模式重讀 |
| 交給 AI | 對 Claude 說：「收錄 posts/haproxy-lab.md」 |
| 審查 AI 改動 | 看 AI 列出的檔案，或用 `git diff` |
| 發佈 | 把 `draft: true` 改成 `false`，然後 `git add . && git commit -m "新文章" && git push` |

> 💡 想在 Obsidian 裡直接 push：安裝社群外掛 **Git**（Vinzent03），設定 vault 上一層的 repo 即可。

## 常用 frontmatter

```yaml
title: 文章標題
date: 2026-12-14
tags: [網路/負載平衡, 工具/haproxy]
description: 一句話摘要（顯示在預覽與搜尋）
draft: true      # true = 不發佈
```

## 本機預覽（可選）

需要 Node.js 22.22 以上：
```powershell
git clone https://github.com/jackyzha0/quartz.git ..\quartz
cd ..\quartz
npm ci
npx quartz plugin install --config ..\CKC102_learn_desk\quartz.config.yaml
npx quartz build --serve -d ..\CKC102_learn_desk\content -c ..\CKC102_learn_desk\quartz.config.yaml
```
開 http://localhost:8080 。
