# 我的書房 — 個人書單 web app

## 係咩
自己用嘅書單 app，用 iPhone 嘅 Safari「加至主畫面」嚟用。目前成個 app 係一個 `index.html`（HTML + CSS + JS 寫埋一齊，唔使 build）。

## 功能
- 三個清單：待讀（再分想讀／想買）、閱讀中（有頁數進度）、完讀（五星評分＋短評）
- 書架設計：書脊直排企喺木書架上，亦可以轉做封面向外擺
- 打書名會有建議（先搵 Google Books，冇封面或者失敗就搵 Open Library），揀咗會自動填作者、頁數同封面；冇揀都會喺加書之後自動搵封面
- 已經移除「自己影相做封面」，封面只用自動搵到嘅網址（coverUrl），確保 localStorage 唔會爆；舊資料入面嘅 cover 會喺載入時自動刪走
- 字數上限：書名、作者 200 字，短評 1000 字；儲存失敗（空間滿）會喺頂部顯示提示
- Claude 連結版本連唔到外面網站，自動搵書同封面只喺 GitHub Pages 或本機版本用到；出錯會顯示真正原因（例如 429）
- Google Books API key：`index.html` script 頂部 `GB_KEY` 係全網站預設 key（喺 Google Cloud 限制咗只限 Books API 同 https://lemmonie.github.io/*）；「備份同設定」亦可以填自己嘅 key（存喺 localStorage `mylib-gbkey`），避免共用免費額度被限制
- 完讀頁有統計：今年讀完幾多本、頁數、平均評分
- 加書時預設放入而家睇緊嘅書單（閱讀中→讀緊；完讀→讀完，加完即刻彈出評分）
- 唔可以重複加同一本書（書名正規化後相同，作者相同或者其中一個冇填）；匯入備份都會跳過重複
- 每本書可以「修改」書名、作者、頁數；揀過另一本建議，封面跟住換
- 自動封面只接受書名吻合嘅結果，避免配錯封面
- 設定：語言（廣東話／書面語／English，存喺 localStorage `mylib-lang`）、外觀主題同背景音樂（即將推出）、複製／匯入備份（唔會顯示原始資料）、進階 API key

- 主畫面 icon：`apple-touch-icon.png`（180）、`icon-192.png`、`icon-512.png`；`manifest.json` 設定全螢幕（standalone），頁面有處理 iPhone 瀏海同底部安全區

## 設計方向
- 想要 iOS 感，唔要 Android／學生功課感
- 宏偉奇幻圖書館風格：夜晚拱形大廳、哥德式長窗月光、燭光、拱頂鍍金雕花書櫃、皮革燙金書脊；金色（#E6C373）、酒紅按鈕（#5E1F2A）、羊皮紙彈出視窗
- 字體：標題同書脊用 Noto Serif TC，拉丁字同數字用 Cinzel，內文用系統字體（-apple-system / PingFang TC）
- 介面文字預設廣東話；所有字串喺 script 嘅 `I18N` 入面（yue / zh / en），加字要三種語言都加

## 資料
- 每本書：id, title, author, status (want|buy|reading|done), pages, page, rating, review, source, added, started, finished, coverUrl（自動封面，只接受 books.google.com / googleusercontent / covers.openlibrary.org 嘅 https 網址）
- 原本喺 Claude 網頁版度，資料存喺 Claude 帳戶（db capability）；喺本機打開會自動改用 localStorage（key：`mylib-books-v1`）

## 之後可能做
- 背景音樂、多款 UI 主題（設定頁已預留位置）
- 由 Threads 加書：用 iPhone「捷徑」App 經分享選單打開個 app，並帶埋貼文文字
- 自己 host（例如 GitHub Pages / Vercel），再加雲端同步（例如 Supabase）
