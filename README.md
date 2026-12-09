# 旅費帳（自用 Android PWA，純靜態單一專案，無後端）
## 本機測試
python -m http.server 8000  → 電腦開 http://localhost:8000
## 部署（需 HTTPS，整個資料夾上傳即可）
- Cloudflare Pages / Netlify：Drag & drop 本資料夾
- GitHub Pages：推到 repo，Settings → Pages 選 main / root
## 安裝到 Android
Chrome 開網址 → 右上選單「安裝應用程式」→ 從桌面圖示開啟即為全螢幕
## 首次設定
App「設定」頁貼上 Gemini API Key。更新程式後把 sw.js 的 V 版本號加 1，並重開 App 兩次。
