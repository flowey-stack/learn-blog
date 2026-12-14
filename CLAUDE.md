# 部落格 LLM Wiki 維護規則

這個 repo 是一個 Obsidian + Quartz 部落格。**我（作者）負責寫文章；你（LLM）負責整理標籤、維護 wiki 概念頁、建立互相引用。** 每次開始工作前先讀完這份檔案。

## 資料夾分工

| 路徑 | 誰負責 | 規則 |
| --- | --- | --- |
| `content/posts/` | 作者 | 原始文章。**不可改寫內文**。只能調整 frontmatter 的 `tags`、`description`，以及在內文中把已存在的概念名稱改成 `[[wiki連結]]`（不改字句）。 |
| `content/wiki/` | LLM | 概念頁。可自由新增、修改、合併。 |
| `content/wiki/index.md` | LLM | 所有概念頁的目錄表，每次操作後更新。 |
| `content/wiki/log.md` | LLM | 操作紀錄，只能在最上方追加。 |
| `content/templates/` | 作者 | Obsidian 範本，不會被發佈。 |
| `content/private/` | 作者 | 私人筆記，不上傳 GitHub，**不要讀**。 |
| `content/attachments/` | 作者 | 圖片與附件。 |

## 命名與連結慣例

- 檔名：英文小寫加連字號（`haproxy-load-balancing.md`），中文標題放在 frontmatter 的 `title`；別名放 `aliases`。
- 連結一律用 Obsidian wikilink：`[[檔名|顯示文字]]`，例如 `[[haproxy|HAProxy]]`。不要用 Markdown `[]()` 連內部頁面。
- 每個 wiki 頁至少連回一篇文章、至少連到一個其他 wiki 頁（不可有孤兒頁）。
- 每篇文章至少連到一個 wiki 頁。

## 標籤規則

- 使用階層式標籤，最多兩層：`主題/子題`。
- 既有頂層：`網路`、`系統`、`工具`、`方法`、`部落格`、`wiki`。新增頂層前先問作者。
- 新增標籤前先查現有標籤（搜尋所有 frontmatter 的 `tags`），能沿用就沿用，避免同義重複（例如 `lb` 與 `負載平衡` 只留一個）。
- wiki 頁一律帶 `wiki` 標籤。

## 操作

### 1. 收錄（作者說「收錄 <文章>」）
1. 讀完該文章。
2. 列出文章中的重要概念（技術、工具、協定、方法），比對 `wiki/index.md` 已有的概念頁。
3. 已有概念 → 更新該頁的「重點」與「出現在哪些文章」；新概念 → 依 `templates/wiki頁範本.md` 建立新頁。
4. 為文章補上合適的 `tags` 與 `description`；把內文第一次出現的概念名稱改成 wikilink。
5. 更新 `wiki/index.md` 的表格與「相關文章數」。
6. 在 `wiki/log.md` 最上方追加：`## [YYYY-MM-DD] 收錄 | [[文章檔名]]`，列出新增／修改的頁面。
7. 最後用條列告訴作者你改了哪些檔案，讓作者在 Obsidian 審查。

### 2. 查詢（作者問問題）
先讀 `wiki/index.md` 找相關頁，再讀概念頁與文章回答，並附上 `[[來源]]`。若答案值得保留，問作者要不要存成新的 wiki 頁。

### 3. 健檢（作者說「健檢」）
檢查並回報（先回報、經同意再修）：
- 斷掉的 wikilink、孤兒頁（沒人連入的 wiki 頁）
- 意思重複的標籤或概念頁
- 文章提到但還沒有概念頁的重要概念
- wiki 內容與文章矛盾之處

## 不要做的事
- 不改作者文章的內文字句、不改 `draft` 狀態（發佈由作者決定）。
- 不讀、不碰 `content/private/`。
- 不刪除任何作者的檔案。
