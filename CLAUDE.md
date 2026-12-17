# 我的書房 — 個人書單 web app

## 係咩
自己用嘅書單 app，用 iPhone 嘅 Safari「加至主畫面」嚟用。目前成個 app 係一個 `index.html`（HTML + CSS + JS 寫埋一齊，唔使 build）。

## 功能
- 三個清單：待讀（再分想讀／想買）、閱讀中（有頁數進度）、完讀（五星評分＋短評）
- 書架設計：書脊直排企喺木書架上，亦可以轉做封面向外擺
- 封面相：自己揀相簿、截圖或者影相，會縮到 300×450 JPEG 再存
- 完讀頁有統計：今年讀完幾多本、頁數、平均評分
- 備份：將成個書單複製成 JSON，之後可以貼返入嚟匯入

## 設計方向
- 想要 iOS 感，唔要 Android／學生功課感
- 圖書館風格：深綠牆（#1E3A32）、胡桃木書架、黃銅色重點（#D9B45A）、米色紙張彈出視窗
- 字體：標題同書脊用 Noto Serif TC，內文用系統字體（-apple-system / PingFang TC）
- 介面文字用廣東話

## 資料
- 每本書：id, title, author, status (want|buy|reading|done), pages, page, rating, review, source, added, started, finished, cover
- 原本喺 Claude 網頁版度，資料存喺 Claude 帳戶（db capability）；喺本機打開會自動改用 localStorage（key：`mylib-books-v1`）

## 之後可能做
- 由 Threads 加書：用 iPhone「捷徑」App 經分享選單打開個 app，並帶埋貼文文字
- 打書名自動搵書同封面（Google Books API；喺自己 host 嘅版本先做到）
- 自己 host（例如 GitHub Pages / Vercel），再加雲端同步（例如 Supabase）
