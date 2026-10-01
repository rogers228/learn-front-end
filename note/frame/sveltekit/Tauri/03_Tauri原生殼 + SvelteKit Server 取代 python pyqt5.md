# Tauri原生殼 + SvelteKit Server 取代 python pyqt5

對於長期使用 Python PyQt5 開發企業內部桌面系統的開發者來說，隨著系統功能擴充，往往會面臨表單程式碼動輒上千行、UI 樣式老舊且維護困難，以及每台客戶端電腦更新覆蓋極度痛苦的瓶頸。「**Tauri 原生殼 + SvelteKit Server**」這套混合架構，正是徹底擺脫這些歷史包袱的現代化升級方案。

---

### 一、 傳統 PyQt5 開發的核心痛點

1. **程式碼膨脹與維護地獄**：指令式 UI (Imperative UI) 搭配 Signals & Slots 機制，導致單一表單檔案輕鬆突破上千行，邏輯與 UI 深度耦合。
2. **UI 樣式老舊且調校困難**：Qt 預設介面帶有濃厚的古早表單感，自訂現代化樣式 (QSS) 繁瑣且耗時。
3. **部署與自動更新痛苦**：每次修復 Bug 都必須重新打包 `.exe`，並逐一至每台使用者電腦覆蓋安裝，極易遭遇檔案鎖定與版本不一致問題。
4. **缺少統一架構規範**：缺少強力的路由與專案結構規範，大型專案極易走向失控。

---

### 二、 架構運作模式與 Server 選型

本架構將權責明確拆分為「前端原生桌面殼」與「後端應用伺服器」：

* **使用者端 (`.exe`)**：採用 **Tauri** 打包極輕量（約 5~10MB）的原生殼，內部透過系統內建的 WebView2 載入公司內網伺服器網址。
* **內部伺服器 (Server Side)**：SvelteKit 運行於公司內網主機，官方適配器請選用 **`@sveltejs/adapter-node`**。它能將 SvelteKit 編譯為標準的 Node.js 服務，完美支援 SSR、API Routes、WebSocket 與 ORM 資料庫連接。

---

### 三、 架構六大核心優勢

#### 1. 零負擔自動更新 (Auto-Update)
由於 `.exe` 僅作為原生殼指向內部 Server，當系統功能變更或修復 Bug 時，**只需在伺服器端更新 SvelteKit 部署，全公司 30+ 位使用者重新開啟軟體即刻生效**，完全不需重新發布與安裝 `.exe`。

#### 2. 現代化高質感 UI
採用 **Svelte 5 + Tailwind CSS**（可搭配 Bits UI 或 Shadcn-Svelte），以聲明式 UI (Declarative UI) 與雙向綁定機制，幾行程式碼即可打造出媲美現代 SaaS 產品的響應式精美介面，程式碼量直接比 PyQt5 減少 70%。

#### 3. 結構清晰的檔案路由框架
SvelteKit 提供標準的 **「檔案路由 (File-based Routing)」** 規範，將介面 (`+page.svelte`) 與伺服器邏輯 (`+page.server.ts`) 嚴格分離，專案再龐大也能維持條理分明。

#### 4. 保有本機資源與硬體存取能力
不同於傳統純網頁的沙盒限制，透過 Tauri 注入的 IPC 安全通道，遠端網頁依然能呼叫使用者電腦本機的 Rust 底層 API，輕鬆進行本機檔案讀寫、COM Port 串口設備連線與靜默列印。

#### 5. 端到端 TypeScript 型別安全
從 Server 端的數據加載到前端頁面的渲染，全鏈路享有 **TypeScript** 型別推導與自動補全，重構欄位時能於編譯階段（Compile-time）即時捕捉錯誤。

#### 6. 現代化 ORM 資料庫管理
伺服器端可無縫整合 **Drizzle ORM** 或 **Prisma**，告別手寫 SQL 與資料庫同步噩夢，以強型別物件的方式優雅存取 PostgreSQL、MSSQL 或 SQLite。

---

### 四、 總結

「Tauri 原生殼 + SvelteKit Server (`adapter-node`)」成功融合了 **Web 開發生態極致的維護效率** 與 **桌面軟體的原生硬體操控能力**。這不僅是技術堆疊的升級，更是讓企業內部工具開發重獲新生、告別千行 PyQt5 程式碼地獄的最佳解答。