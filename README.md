# mathgame
1. 專案簡介 (Project Overview)
專案名稱：數學異世界 3D - 分級訓練營版 (mathgame)

核心目標：透過 3D 互動遊戲與分級訓練機制，讓使用者在遊戲化情境中練習數學。

線上體驗連結：可附上您的 GitHub Pages 部署網址（目前頁面顯示已部署 4 次）。

2. 主要特色與功能 (Features)
分級訓練系統：依據難度或學習階段劃分訓練營關卡。

3D 視覺體驗：提供立體互動的學習場景。

PWA 離線支援：透過 manifest.json 與 Service Worker (sw.js) 實現資源快取，支援加入主畫面與離線遊玩。

3. 檔案結構說明 (Project Structure)
index.html：主程式入口網頁。

數學異世界3D_分級訓練營版index.html：完整版／備份版遊戲主頁面。

manifest.json：PWA 應用程式設定檔（圖示、名稱、顯示模式）。

sw.js：Service Worker 腳本，負責靜態資源快取與離線運行。

4. 使用技術 (Tech Stack)
前端架構：HTML (99.8%)、JavaScript (0.2%)

網頁技術：Progressive Web App (PWA)、Service Worker Caching

5. 如何執行與部署 (Getting Started)
線上遊玩：直接點擊 GitHub Pages 網址開啟。

本地端執行：下載專案後，使用本地伺服器（如 VS Code 的 Live Server）開啟 index.html（因包含 sw.js，建議透過 HTTP/HTTPS 協定執行以確保 Service Worker 正常運作）。
