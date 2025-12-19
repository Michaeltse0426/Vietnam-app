# Michael & Jess 越南之旅 - PWA 應用程式

這是一個專為 Michael 和 Jess 越南旅遊設計的 Progressive Web App（漸進式網頁應用程式），可以直接安裝到手機主畫面，支援離線使用。

## 功能特色

### 🗺️ 行程規劃
完整的 8 天越南旅遊行程，包含河內和沙巴的景點、交通、住宿和旅遊提示。每個行程卡片都整合了當天的天氣預報，讓您提前做好準備。

### 🌤️ 天氣預報
使用免費的 Open-Meteo API 提供河內和沙巴的即時天氣預報，包含未來 8 天的溫度、天氣狀況和降雨機率。天氣資料會在每次開啟應用程式時自動更新。

### 📒 記帳功能
方便的旅遊記帳工具，支援越南盾（VND）自動轉換為港幣（HKD）。可以分類記錄膳食、交通、購物、門票等消費，所有資料儲存在手機本地，即使離線也能使用。

### ℹ️ 旅遊資訊
包含 Michael 的健康備忘、交通小貼士和應用程式安裝指南，確保旅途順利安全。

## 安裝方式

### iOS (iPhone/iPad)

1. 使用 **Safari 瀏覽器**開啟應用程式網址
2. 點擊底部的**分享按鈕** ⎋
3. 向下滑動，選擇「**加入主畫面**」
4. 點擊「**新增**」
5. 應用程式圖示會出現在主畫面上

### Android

1. 使用 **Chrome 瀏覽器**開啟應用程式網址
2. 點擊右上角的**選單** ⋮
3. 選擇「**安裝應用程式**」或「**加到主畫面**」
4. 點擊「**安裝**」
5. 應用程式圖示會出現在主畫面上

## 部署方式

### 方法一：使用網頁伺服器

1. 將整個 `vietnam-app` 資料夾上傳到您的網頁伺服器
2. 確保伺服器支援 **HTTPS**（PWA 的必要條件）
3. 使用手機瀏覽器訪問網址
4. 按照上述安裝方式將應用程式加入主畫面

### 方法二：使用 GitHub Pages（免費）

1. 在 GitHub 建立新的 repository
2. 上傳 `vietnam-app` 資料夾中的所有檔案
3. 在 repository 設定中啟用 GitHub Pages
4. 使用提供的 `https://your-username.github.io/repository-name/` 網址訪問
5. 按照上述安裝方式將應用程式加入主畫面

### 方法三：本地測試

```bash
cd vietnam-app
python3 -m http.server 8000
```

然後在瀏覽器中開啟 `http://localhost:8000`

## 檔案結構

```
vietnam-app/
├── index.html              # 主要應用程式檔案
├── manifest.webmanifest    # PWA 配置檔案
├── sw.js                   # Service Worker（離線支援）
├── icons/                  # 應用程式圖示
│   ├── icon-192.png       # 192x192 圖示
│   ├── icon-512.png       # 512x512 圖示
│   └── apple-touch-icon.png # iOS 專用圖示
└── README.md              # 本說明文件
```

## 技術規格

**前端技術：** 純 HTML、CSS、JavaScript（無需框架）

**PWA 功能：**
- Service Worker 支援離線使用
- Web App Manifest 支援安裝到主畫面
- 響應式設計，適配各種螢幕尺寸

**天氣 API：** Open-Meteo（免費，無需 API key）
- API 端點：`https://api.open-meteo.com/v1/forecast`
- 河內座標：21.0285°N, 105.8542°E
- 沙巴座標：22.3364°N, 103.8438°E

**資料儲存：**
- 行程資料：內嵌於 JavaScript
- 記帳資料：localStorage（本地儲存）
- 天氣資料：即時 API 獲取 + 記憶體快取

**匯率設定：** 1 VND = 0.00031 HKD（可在 `index.html` 中修改）

## 使用注意事項

### 天氣預報
天氣資料需要網路連線才能更新。建議在有網路的情況下開啟應用程式，讓天氣資料載入後，即使離線也能查看已載入的資料。

### 記帳資料
記帳資料儲存在瀏覽器的 localStorage 中，如果清除瀏覽器資料或重新安裝應用程式，記帳記錄會遺失。建議定期截圖備份重要的記帳資料。

### 離線使用
應用程式支援離線使用，但首次訪問時需要網路連線以載入資源。安裝後，即使沒有網路也能查看行程、使用記帳功能和查看已載入的天氣資料。

### 瀏覽器相容性
- **iOS：** 需要 Safari 11.1 或更新版本
- **Android：** 需要 Chrome 40 或更新版本
- **桌面：** 支援 Chrome、Edge、Firefox、Safari

## 自訂修改

### 修改行程資料
編輯 `index.html` 中的 `itineraryData` 陣列：

```javascript
const itineraryData = [
    {
        day: "Day 1 (12/25)",
        title: "行程標題",
        img: "圖片網址",
        desc: "行程描述",
        transport: "交通方式",
        tips: "旅遊提示",
        location: "hanoi", // 或 "sapa"
        date: "2024-12-25"
    },
    // ... 更多行程
];
```

### 修改匯率
編輯 `index.html` 中的 `exchangeRate` 變數：

```javascript
const exchangeRate = 0.00031; // 1 VND = 0.00031 HKD
```

### 修改預付金額
編輯 `index.html` 中的 `prepaidCost` 變數：

```javascript
const prepaidCost = 13312.88; // 預付金額（HKD）
```

### 修改配色
編輯 `index.html` 中的 CSS 變數：

```css
:root {
    --bg-paper: #F4F1EA;        /* 背景色 */
    --primary-green: #556B2F;   /* 主要綠色 */
    --accent-blue: #5F9EA0;     /* 強調藍色 */
    --text-brown: #4A3B2A;      /* 文字棕色 */
    --card-white: #FFFDF9;      /* 卡片白色 */
}
```

## 常見問題

**Q: 為什麼無法安裝到主畫面？**

A: 請確保使用正確的瀏覽器（iOS 用 Safari，Android 用 Chrome），並且網站使用 HTTPS 連線。本地測試時可能無法安裝，需要部署到支援 HTTPS 的伺服器。

**Q: 天氣資料不顯示怎麼辦？**

A: 請檢查網路連線是否正常。天氣資料需要從 API 獲取，如果網路不穩定可能會載入失敗。可以重新整理頁面再試一次。

**Q: 記帳資料會同步到其他裝置嗎？**

A: 不會。記帳資料儲存在本地裝置的瀏覽器中，不會自動同步到其他裝置。如需備份，請使用截圖或手動記錄。

**Q: 可以修改成其他旅遊地點嗎？**

A: 可以！只需要修改 `index.html` 中的行程資料和天氣 API 的座標參數即可。

## 技術支援

如有任何問題或建議，歡迎聯繫開發者。

## 授權

本專案僅供個人使用，未經許可請勿商業使用或二次分發。

---

**祝 Michael & Jess 越南之旅愉快！** 🌿✈️
