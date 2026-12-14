---
title: 用 Obsidian + Quartz 架設我的學習部落格
date: 2026-12-14
tags:
  - 部落格
  - 工具/obsidian
  - 工具/quartz
  - 工具/github
description: 我怎麼用 Obsidian 寫文章、用 Quartz 轉成網站、再用 GitHub Pages 免費上線。
---

> [!abstract] 摘要
> 我只負責寫 Markdown 文章；推上 GitHub 之後，網站會自動更新。

## 為什麼這樣組合

- 用 [[obsidian|Obsidian]] 在本機寫作，所有文章都是普通的 Markdown 檔，不被平台綁住。
- 用 [[quartz|Quartz]] 把文章轉成網站，原生支援 `[[雙向連結]]`、標籤、關係圖、全文搜尋。
- 用 [[github-pages|GitHub Pages]] 免費託管，`git push` 就自動部署。
- 用 [[llm-wiki|LLM Wiki]] 的方式，讓 AI 幫我整理概念頁、補標籤和互相引用。

## 流程

1. 在 `posts/` 用「文章範本」新增文章，先標 `draft: true`。
2. 在 Obsidian 裡重讀、修改。
3. 請 AI 依 `CLAUDE.md` 的規則做「收錄」：整理標籤、更新 wiki 概念頁。
4. 檢查 AI 的改動，沒問題就把 `draft` 改成 `false`。
5. `git push`，一兩分鐘後網站就更新了。

## 心得 / 下一步

之後網工班的實作（例如負載平衡實驗）都會寫在這裡。
