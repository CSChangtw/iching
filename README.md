# 易經多爻交互占測系統 PWA

一個支援完全離線使用的易經六十四卦占測工具，以 PWA（Progressive Web App）打包，可安裝至手機主畫面。

## ✨ 功能特色

- 🔮 完整六十四卦資料庫，含卦辭與象傳
- ☯ 支援多爻發動，自動計算之卦
- 📱 PWA 可安裝至 iOS / Android / 桌面
- ✈️ **完全離線可用**（Service Worker 快取）
- 🚫 無須後端、無須帳號

---

## 🚀 部署至 GitHub Pages（三步驟）

### 步驟 1：建立 GitHub Repository

1. 登入 [github.com](https://github.com)
2. 點選右上角 **＋ → New repository**
3. Repository name：`iching-pwa`（或任意名稱）
4. 設為 **Public**
5. 點選 **Create repository**

### 步驟 2：上傳檔案

**方法 A：網頁拖曳上傳（最簡單）**

1. 進入剛建立的 repository
2. 點選 **uploading an existing file**
3. 將整個 `iching-pwa` 資料夾內所有檔案拖曳上傳
   ```
   index.html
   manifest.json
   sw.js
   icons/
     ├── icon-72.png
     ├── icon-96.png
     ├── icon-128.png
     ├── icon-144.png
     ├── icon-152.png
     ├── icon-192.png
     ├── icon-384.png
     ├── icon-512.png
     ├── apple-touch-icon.png
     └── favicon.ico
   ```
4. 點選 **Commit changes**

**方法 B：Git CLI**

```bash
cd iching-pwa
git init
git add .
git commit -m "Initial PWA commit"
git branch -M main
git remote add origin https://github.com/你的帳號/iching-pwa.git
git push -u origin main
```

### 步驟 3：啟用 GitHub Pages

1. 進入 repository → **Settings**
2. 左側選單 → **Pages**
3. Source 選 **Deploy from a branch**
4. Branch 選 **main**，資料夾選 **/ (root)**
5. 點選 **Save**
6. 約 1～2 分鐘後，網址會顯示：
   ```
   https://你的帳號.github.io/iching-pwa/
   ```

---

## 📲 安裝為 App

### Android（Chrome）
1. 用 Chrome 開啟網址
2. 點選畫面上的「**安裝**」橫幅，或瀏覽器選單 → **新增至主畫面**

### iOS（Safari）
1. 用 Safari 開啟網址
2. 點選下方分享按鈕 ☐↑
3. 選「**加入主畫面**」

### 桌面（Chrome / Edge）
1. 開啟網址
2. 網址列右側會出現安裝圖示 ⊕
3. 點選安裝

---

## 📁 檔案結構

```
iching-pwa/
├── index.html          # 主程式（含完整卦象資料庫）
├── manifest.json       # PWA 描述檔
├── sw.js               # Service Worker（離線快取）
└── icons/              # 各尺寸應用程式圖示
    ├── icon-72.png     ～ icon-512.png
    ├── apple-touch-icon.png  (iOS)
    └── favicon.ico
```

---

## 🛠 本機測試

需要透過 HTTP 伺服器（直接開 `index.html` 無法啟動 Service Worker）：

```bash
# Python 3
python3 -m http.server 8080

# Node.js (npx)
npx serve .
```

開啟 `http://localhost:8080`

---

*易經占測僅供參考，請以理性態度看待結果。*
