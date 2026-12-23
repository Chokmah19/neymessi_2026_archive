# 2026 梅內（南美絕戀 ver.）作品集互動檔案館

純靜態、免打包工具（Zero-Build）的 GitHub Pages 單頁互動檔案館，完整保留「盛夏餘燼」與「布宜諾斯艾利斯雨夜」雙主題、思源宋體排版、六大分頁、讀者回音留言板（Google 試算表／Apps Script）、環境音景與按需載入架構。

## 專案目錄結構

```text
neymessi_2026_archive/
├── index.html                  # 輕量主殼（純 UI、雙主題樣式、六大分頁、留言板、音景、按需載入）
├── README.md                   # 本說明檔
├── assets/                     # 抽離的靜態背景與展板圖片（避免重複 base64 膨脹）
│   ├── quote-bg.jpg
│   ├── cinema-bg.jpg
│   ├── plate-1.jpg
│   └── plate-2.jpg
└── data/
    ├── catalog.json            # 輕量總目錄（19 篇作品 metadata、章節索引、命運路線、金句、暗號展品與配樂）
    └── stories/                # 各篇獨立正文與側邊批註 JSON（點開才載入並快取）
        ├── young-and-beautiful.json
        ├── ...
        ├── assassin.json
        └── memento-mori.json
```

## 本機預覽方式

因採用 `fetch("./data/...")` 按需載入，直接雙擊 `index.html`（`file://`）會受到瀏覽器安全限制。請使用任一方式在本機預覽：

- **Python 內建伺服器**：在專案資料夾執行 `python3 -m http.server 8000`，再開啟 `http://localhost:8000`
- **VS Code**：安裝 Live Server 擴充套件，於 `index.html` 按右鍵選 `Open with Live Server`
- **GitHub Pages**：直接將整個資料夾內容（`index.html`、`assets/`、`data/`、`README.md`）上傳至儲存庫根目錄即可生效（全站採用相對路徑 `./data/...`，支援 `/neymessi_2026_archive/` 子路徑與 Notion iframe 嵌入）。

## 以後上架新完結作品：三步超簡明流程

1. **新增一篇故事檔**：在 `data/stories/` 新增 `<作品英文id>.json`（例如 `amor-fati.json`），結構為：
   ```json
   {
     "id": "amor-fati",
     "paragraphs": [
       { "plain": "Summary", "html": "<strong>Summary</strong>" },
       { "plain": "原文段落...", "html": "原文段落..." },
       { "plain": "", "html": "", "blank": true }
     ],
     "marginalia": []
   }
   ```
2. **在 `data/catalog.json` 登記目錄**：於 `works` 陣列新增該篇物件（填寫 `id`、`title`、`folder`、`date`、`wordCount`、`chapters`、`tags`、`logline`、`analysis`、`excerpts`、`hasFullText: true`），並視需要於 `soundtrackYoutube`、`fateRoute`、`museumExhibits` 補上條目。
3. **上傳至 GitHub**：將新的 `data/stories/<id>.json` 與更新後的 `data/catalog.json` 推上儲存庫即可，`index.html` 完全不需改動。
