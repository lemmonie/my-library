# 我的書房 — 個人書單 web app

## 係咩
自己用嘅書單 app，用 iPhone 嘅 Safari「加至主畫面」嚟用。目前成個 app 係一個 `index.html`（HTML + CSS + JS 寫埋一齊，唔使 build）。

## 功能
- 三個清單：待讀（再分想讀／想買）、閱讀中（有頁數進度）、完讀（五星評分＋短評）
- 書架設計：書脊直排企喺木書架上，亦可以轉做封面向外擺
- 打書名會有建議（先搵 Google Books，冇封面或者失敗就搵 Open Library），揀咗會自動填作者、頁數同封面；冇揀都會喺加書之後自動搵封面
- 封面相：亦可以自己揀相簿、截圖或者影相，會縮到 300×450 JPEG 再存（優先過自動封面）
- Claude 連結版本連唔到外面網站，自動搵書同封面只喺 GitHub Pages 或本機版本用到；出錯會顯示真正原因（例如 429）
- Google Books API key：`index.html` script 頂部 `GB_KEY` 係全網站預設 key（喺 Google Cloud 限制咗只限 Books API 同 https://lemmonie.github.io/*）；「備份同設定」亦可以填自己嘅 key（存喺 localStorage `mylib-gbkey`），避免共用免費額度被限制
- 完讀頁有統計：今年讀完幾多本、頁數、平均評分
- 備份：將成個書單複製成 JSON，之後可以貼返入嚟匯入

## 設計方向
- 想要 iOS 感，唔要 Android／學生功課感
- 宏偉奇幻圖書館風格：夜晚拱形大廳、哥德式長窗月光、燭光、拱頂鍍金雕花書櫃、皮革燙金書脊；金色（#E6C373）、酒紅按鈕（#5E1F2A）、羊皮紙彈出視窗
- 字體：標題同書脊用 Noto Serif TC，拉丁字同數字用 Cinzel，內文用系統字體（-apple-system / PingFang TC）
- 介面文字用廣東話

## 資料
- 每本書：id, title, author, status (want|buy|reading|done), pages, page, rating, review, source, added, started, finished, cover（自己張相，data URL）, coverUrl（自動封面，只接受 books.google.com / googleusercontent / covers.openlibrary.org 嘅 https 網址）
- 原本喺 Claude 網頁版度，資料存喺 Claude 帳戶（db capability）；喺本機打開會自動改用 localStorage（key：`mylib-books-v1`）

## 之後可能做
- 由 Threads 加書：用 iPhone「捷徑」App 經分享選單打開個 app，並帶埋貼文文字
- 自己 host（例如 GitHub Pages / Vercel），再加雲端同步（例如 Supabase）
