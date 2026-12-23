# 2026 梅內（南美絕戀 ver.）作品集互動檔案館

純靜態、免打包工具（Zero-Build）的 GitHub Pages 互動檔案館網站。完整保留「盛夏餘燼」與「布宜諾斯艾利斯雨夜」雙主題、思源宋體（Noto Serif TC）、六大分頁、讀者回音留言板（Google 試算表／Apps Script）、環境音景與按需載入架構。

- **線上網址**：`https://chokmah19.github.io/neymessi_2026_archive/`
- **GitHub 儲存庫**：`Chokmah19/neymessi_2026_archive`

---

## 專案目錄結構

```text
neymessi_2026_archive/
├── index.html                  # 輕量主殼（約 250 KB：UI、雙主題樣式、六大分頁、留言板、音景、按需載入）
├── README.md                   # 本說明與上架 SOP
├── assets/                     # 抽離的靜態圖片（避免重複 base64 膨脹）
│   ├── quote-bg.jpg
│   ├── cinema-bg.jpg
│   ├── plate-1.jpg
│   └── plate-2.jpg
└── data/
    ├── catalog.json            # 輕量總目錄（18 篇作品 metadata、章節索引、命運路線、金句、暗號展品、配樂）
    └── stories/                # 17 篇獨立正文與側邊批註 JSON（點開才載入並快取；Over the Love 維持全文鎖定）
        ├── young-and-beautiful.json
        ├── advent.json
        ├── am-i-even-real.json
        ├── assassin.json
        ├── nm-00-first-love.json
        ├── ...
        ├── little-wife.json
        ├── little-wife-extras.json
        └── electric-sheep.json
```

---

## SOP 一：這次首次切換「拆檔架構」上架步驟（GitHub 網頁版，免裝 Git）

> 重點：GitHub 網頁版的「Upload files」支援直接拖曳**整個資料夾**，會自動保留 `assets/` 與 `data/stories/` 的子目錄結構。

1. **先在電腦解壓縮**：下載 `neymessi_2026_archive.zip` 並解壓縮，打開資料夾會看到 4 個項目：`index.html`、`README.md`、`assets` 資料夾、`data` 資料夾。
2. **打開 GitHub 儲存庫**：前往 `https://github.com/Chokmah19/neymessi_2026_archive`。
3. **進入上傳畫面**：點右上角 **`Add file`** → 選擇 **`Upload files`**。
4. **一次全選拖進去**：把解壓縮後的 **`index.html`、`README.md`、`assets` 資料夾、`data` 資料夾** 四個項目一起全選，直接拖進 GitHub 網頁的虛線框（不要拖外層的 `neymessi_2026_archive` 本身，否則網址會多一層資料夾）。
   - 上傳條跑完後，確認下方清單有出現 `index.html`、`README.md`、`assets/quote-bg.jpg`、`data/catalog.json`、`data/stories/assassin.json` 等路徑。
5. **送出 Commit**：在頁面最下方 `Commit changes` 填入簡短說明（例如 `Refactor to split static archive structure`），保持預設 `Commit directly to the main branch`，按綠色 **`Commit changes`**。
6. **等待部署並驗收（約 1–2 分鐘）**：
   - 點儲存庫上方的 **`Actions`** 分頁，等 `pages build and deployment` 變成綠色勾勾。
   - 用**無痕視窗**開啟 `https://chokmah19.github.io/neymessi_2026_archive/` 驗收（避開瀏覽器舊快取）：
     - 首頁統計顯示 **18 篇（15 完結＋3 連載）**，17 篇正文與《Over the Love》鎖定狀態皆正常。
     - 點開任一篇作品（如《Assassin》或《小妻子》）能正常載入正文、章節跳轉、推薦歌單與留言板。
     - 搜尋列輸入篇名／章節名，或開啟「連同正文一起搜」能正常命中並跳轉。

---

## SOP 二：以後上架新完結作品的三步流程

架構拆完之後，以後新增一篇完結作品**完全不需要動 `index.html`**，只要更新 `data/` 裡的兩個檔案：

### Step 1：準備一篇故事 JSON（放到 `data/stories/<作品id>.json`）
- 檔名一律用全小寫英文與連字號（例如 `amor-fati.json`），避免空白與中文檔名。
- JSON 格式範本（保留原檔粗體 `<strong>`、斜體 `<em>` 與空行 `{ "blank": true }`）：
  ```json
  {
    "id": "amor-fati",
    "paragraphs": [
      { "plain": "Summary", "html": "<strong>Summary</strong>" },
      { "plain": "這裡放原文 Summary", "html": "這裡放原文 Summary" },
      { "plain": "", "html": "", "blank": true },
      { "plain": "Chapter0. 標題", "html": "<strong>Chapter0. 標題</strong>" },
      { "plain": "", "html": "", "blank": true },
      { "plain": "第一段正文內容……", "html": "第一段正文內容……" }
    ],
    "marginalia": []
  }
  ```
- **上傳位置**：在 GitHub 點進 `data` → `stories` → 右上角 `Add file` → `Upload files` → 拖入新的 `<作品id>.json` → `Commit changes`。

### Step 2：在 `data/catalog.json` 登記該篇資料
- 在 `data/catalog.json` 的 `works` 陣列中新增一筆作品物件（`logline` 沿用原文 `Summary`、`tags` 保持零劇透、英文篇名不翻譯）：
  ```json
  {
    "id": "amor-fati",
    "title": "Amor fati",
    "folder": "已完結短篇",
    "date": "2026/12/31",
    "wordCount": 4200,
    "dialogueRatio": 15.0,
    "status": "已完結",
    "soundtrack": "搭配曲目名稱",
    "universe": "現實向",
    "tension": ["克制留白"],
    "ending": "OE",
    "style": ["低對話散文詩"],
    "tags": ["核心意象一", "核心意象二", "核心意象三"],
    "logline": "填入原文 Summary（零劇透）",
    "scores": { "angst": 70, "sweetness": 50, "restraint": 85, "fate": 90, "aftertaste": 88 },
    "analysis": "客觀精簡的檔案導讀（零劇透）。",
    "excerpts": ["「原文摘錄一」", "「原文摘錄二」"],
    "r18": false,
    "serial": false,
    "locked": false,
    "annotated": false,
    "chapters": [{ "id": "reader-ch-0", "label": "Chapter0. 標題" }],
    "chapterCount": 1,
    "hasFullText": true
  }
  ```
- 視需要同步在 `catalog.json` 補充：
  - `soundtrackYoutube["<作品id>"]`：YouTube 配樂按鈕
  - `fateRoute`：命運連讀路線
  - `museumExhibits`：暗號與物件館展品
- **上傳方式**：在 GitHub 點進 `data` → `Add file` → `Upload files` → 拖入更新後的 `catalog.json` 覆蓋 → `Commit changes`。

### Step 3：無痕視窗驗收
- 等 `Actions` 轉綠後，用無痕視窗打開網站，確認新篇卡片出現且點開能順利讀到全文。

> 小提醒：如果不想手動轉 JSON，寫完 Google Docs 後直接把篇名交給 AI，請它直接產出對應的 `data/stories/<id>.json` 與更新後的 `data/catalog.json`，再拖進 GitHub 覆蓋即可。

---

## SOP 三：如何快速更新舊作品（或鎖定／解鎖全文）

- **只改錯字或微調幾句（GitHub 網頁直接改）**：在 GitHub 點進 `data/stories/<id>.json` → 右上角鉛筆圖示 **Edit this file** → `Ctrl+F` 找到該句，將同段落的 `"plain"` 與 `"html"` 兩處一起改好 → 按 **Commit changes**。
- **連載新增整章或大修 Google Docs**：寫完後請 AI 直接從 Google Drive 同步產出更新後的單一 `data/stories/<id>.json`（若有新章節／字數變動一併更新 `data/catalog.json`），拖進 GitHub 覆蓋上傳即可，不會動到其他篇。
- **只改卡片資訊（不改正文）**：直接在 GitHub 線上編輯 `data/catalog.json` 對應篇目的欄位（如 `logline`、`tags`、`soundtrackYoutube`、連載改完結）並 Commit。
- **鎖定某篇全文（比照《Over the Love》）**：在 `data/catalog.json` 將該篇設為 `"locked": true, "hasFullText": false`，並刪除 `data/stories/<id>.json`。

---

## 本機預覽與常見排錯

### 本機預覽（請勿直接雙擊 `index.html`）
因為網站採用 `fetch("./data/...")` 按需載入，直接雙擊以 `file://` 開啟會被瀏覽器擋下。請使用任一方式：
- **終端機指令**：在專案資料夾執行 `python3 -m http.server 8000`，打開 `http://localhost:8000`
- **VS Code**：安裝 `Live Server` 擴充套件，於 `index.html` 按右鍵選 `Open with Live Server`

### 常見排錯檢查表
| 狀況 | 原因與解法 |
| --- | --- |
| 上傳後畫面還是舊的 | GitHub Pages 建置需 1–2 分鐘，或瀏覽器有舊快取；請先確認 `Actions` 變綠燈，再用**無痕視窗**或 `Ctrl+Shift+R` 強制重整。 |
| 首頁顯示「無法載入館藏目錄」 | 檢查是否把外層資料夾一起拖進去，導致路徑變成 `neymessi_2026_archive/data/catalog.json`。正確根目錄應直接看到 `index.html` 與 `data/` 並列。 |
| 圖片沒顯示或破圖 | 確認 `assets/` 資料夾內 4 張 `.jpg` 皆已上傳，且路徑為相對路徑 `./assets/...`。 |
| Notion 嵌入看不到更新 | Notion 偶爾會快取舊畫面，重新整理 Notion 頁面或重新貼上網址即可。 |
