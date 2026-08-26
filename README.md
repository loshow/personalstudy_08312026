# 🍾 極品酒藏 — AI 侍酒師 (AI Sommelier)

> **找酒，從您的故事開始。**  
> 「極品酒藏 - AI 侍酒師」是一套專為實體精品酒藏、高端門市或觸控 Kiosk 螢幕打造的互動式 AI 虛擬侍酒師系統。透過奢華質感的 UI 設計與流暢的情境導引問答，協助顧客快速找到最符合需求的珍釀，並連結實體門市專員與行動裝置體驗。

---

## 🌟 核心特色亮點 (Key Features & Highlights)

- 🎯 **情境導向智慧推薦 (Context-Driven Recommendation)**
  - 支援「商務送禮 / 尊榮公關」、「個人品味 / 深夜獨飲」、「餐酒搭配 / 聚會饗宴」與「特定酒種」等多重情境。
  - 深入分析收禮者的飲酒習慣（懂酒專家、香甜輕盈、大氣安全）或搭配菜系（紅肉牛排、日式海鮮），精準媒合最佳酒款。

- 📱 **手機掃描同步「30秒匯報講稿」 (QR Code Pitch Script)**
  - 推薦結果動態生成 QR Code，顧客或門市銷售人員只需以手機掃描，即可將專業品飲筆記與 30 秒推介講稿帶走，商務送禮不踩雷。

- 📍 **實體門市展櫃精確定位 (In-Store Location Guidance)**
  - 自動標示推薦酒款於門市的精確位置（例如：`A3 尊榮展示櫃 - 第 2 層`），大幅提升賓客選購與專員取酒效率。

- 🛎️ **一鍵呼叫專員服務 (One-Touch Sommelier Assistance)**
  - 整合線上虛擬推薦與實體專員服務，提供「呼叫資深侍酒師」即時通知按鈕，創造線上與實體無縫對接的尊榮服務。

- 💎 **極致奢華玻璃擬物 UI (Luxury Glassmorphic Design)**
  - 以深霧黑（#121212）搭配經典皇家金（#D4AF37），輔以高質感玻璃擬物卡片（Glassmorphism & Blur Filter）與細緻過場動畫，專為大螢幕觸控與高品質品牌形象優化。

---

## 📐 技術架構與規格 (Technical Architecture & Specifications)

### 1. 前端架構 (Frontend Architecture)
- **架構模式**：單一檔案應用程式 (Single-File SPA Architecture)
- **核心技術**：原生 `HTML5` + `CSS3` + `Vanilla JavaScript (ES6+)`
- **零依賴性 (Zero Dependencies)**：不依賴任何外部前端框架（React / Vue / Angular）或大型第三方套件，實現零延遲載入與高穩定性。

### 2. 狀態管理與動態渲染 (State Management & Rendering)
- **狀態驅動 (State-Driven Logic)**：使用輕量級 JavaScript 原生 `state` 物件控管多階段選單狀態（Step 1 ~ Step 4）。
- **動畫重置機制 (DOM Reflow Animation)**：透過原生 JavaScript 觸發瀏覽器重繪 (`void content.offsetWidth`)，確保步驟切換時 `.fade-in` 漸變動畫流暢呈現。

### 3. 設計系統與 UI 規範 (Design System & Styling)
- **CSS 變數 (Custom Properties)**：統一管理全域主題色彩（皇家金 `--primary-gold`、深霧黑 `--bg-dark`、質感灰 `--text-gray`）。
- **響應式與觸控優化 (Kiosk & Touch-Friendly Layout)**：採用 `CSS Grid` (`grid-2`, `grid-3`) 與 `Flexbox` 佈局，按鈕與文字大小針對大型直立式觸控螢幕進行最適化處理。
- **玻璃質感視覺 (Glassmorphic Effect)**：使用 `backdrop-filter: blur(8px)` 與半透明金屬邊框，打造奢華現代感。

### 4. 外部 API 整合 (External API Integration)
- **QR Code 動態生成 API**：整合 [QRServer API](https://api.qrserver.com/)，根據推薦酒款即時將專業講稿字串編碼生成 180x180 行動裝置可掃描之 QR Code。

---

## 🚀 快速開始 (Quick Start)

1. **複製本專案 (Clone Repository)**
   ```bash
   git clone https://github.com/loshow/personalstudy_08312026.git
   ```
2. **開啟應用程式 (Run Application)**
   直接以瀏覽器開啟 `AI侍酒師.html` 即可體驗完整功能。

---

## 📄 授權條款 (License)
本專案採用 MIT 授權條款。
