# 小豬撲滿 SmartSaver MVP（Firebase 雲端版）🐷

一個可愛、溫馨、已整合 **Firebase Firestore** 雲端同步的存錢規劃與開銷督促網頁應用。

## 核心功能
- **Firebase 雲端同步**：已內建你的 `firebaseConfig`，開啟後會自動連線 Firestore（集合：`smartsaver` / 文件：`my_wallet`），並保留 `localStorage` 離線備援。
- **平均開銷基準計算**：自動統計總開銷、平均單筆支出與中位數。
- **目標導向策略推薦**：依據現有資產、存錢目標與預計月數，給予溫柔的策略建議。
- **分級日常督促（Nudge）**：依 80% / 100% 預算使用率顯示不同提醒，超支時自動抓出佔比最高的類別。

## 啟用 Firestore 步驟
1. 到 [Firebase Console](https://console.firebase.google.com/) 打開你的專案。
2. 左側選擇 **Build → Firestore Database** → 點擊 **Create database**（測試階段可先選 Test mode）。
3. 接著直接用瀏覽器打開 `index.html`（或部署到 GitHub Pages / Firebase Hosting），右上角出現 **「☁️ 已連線 Firebase 雲端」** 就代表成功了！
