# Monorepo 多相關單一倉庫

Monorepo（Monolithic Repository，單一程式碼倉庫） 是一種軟體專案管理策略：把多個相關聯但可獨立運作的專案（Apps）以及它們共用的程式碼庫（Packages），全部放進同一個

Monorepo 是「藍圖理念」：把網站、桌面後台、雲端 API 與共用 UI 元件放在同一個家，保持清晰邊界又能隨時共享積木。

邊界極度乾淨（獨立資料夾 + 獨立設定）：
每個專案（例如「全球公開網站」、「公司內部桌面後台」、「雲端 API Server」）都有自己獨立的資料夾、svelte.config.js 與依賴清單，互不干擾、各自獨立編譯部署。

# pnpm workspace
pnpm workspace 不是獨立的 npm 套件，而是 pnpm 這個 CLI 套件管理工具內建的工作區功能，靠 pnpm-workspace.yaml 設定檔運作。

pnpm workspace 是「水電管線」：打通各房間之間的依賴連結，讓 @company/ui 能零配置直接接進各個專案使用。

pnpm workspace 是什麼工具？
定位： pnpm 的內建功能，負責依賴管理與本機專案連結。
形式： 你在終端機直接打 pnpm 指令，它讀取專案根目錄的 pnpm-workspace.yaml 來辨識哪些子資料夾屬於同一個工作區。
核心能力：
透過 workspace:* 協定，讓專案之間直接引用本機的共用資料夾（例如 @company/ui），不用先發布到 npm。
使用硬連結與符號連結管理 node_modules，減少重複安裝與磁碟占用。

pnpm workspace： 專注在 JS/TS 套件與依賴連結，它不會去管 Python 的虛擬環境或 pip 套件。

安裝 pnpm 使用 npm
npm install -g pnpm

更新本機全域 pnpm
pnpm self-update


# Turborepo
Turborepo 是一個建置系統（Build System），以 turbo（CLI 指令）操作，在 npm 上有 turbo 套件（通常裝為 devDependencies 或全域安裝），並搭配 turbo.json 設定任務管線與快取。

Turborepo 是「中控面板」：一顆按鈕同時控制所有房間的開關（dev / build），並且聰明地只對有變動的地方重新施工。

2. Turborepo 是什麼工具？
定位： 專為 JS/TS 程式碼庫設計的高效能建置與任務排程系統，由 Vercel 維護。
形式： 透過 turbo CLI 執行（例如 turbo run dev、turbo run build），在 npm 生態系中以 turbo 套件形式提供（可裝在專案的 devDependencies 或全域使用）。它不綁定單一套件管理器，pnpm、npm、yarn 或 bun 都能搭配使用。
核心能力：
任務依賴排程： 根據 turbo.json 的 dependsOn 設定，決定先跑哪個子專案的建置或檢查，並讓互不依賴的任務平行執行。
內容快取（Caching）： 根據檔案內容雜湊快取任務結果，沒改動的部分可直接跳過重跑，加快本機與 CI 執行速度

Turborepo： 專注在「任務排程、執行與快取」，它只要能透過命令列呼叫任何語言的指令（例如 python、pytest、go、cargo），就能把它們納入同一個工作流一起調度與快取。

Turborepo 以前用bat將命令收攏及排序，turbo 就是比bat更好的工具

```
company-monorepo/
├── package.json                  # 根目錄指令：turbo dev / turbo build
├── pnpm-workspace.yaml           # 宣告 apps/* 與 packages/*
├── turbo.json                    # 定義各專案編譯與熱重載依賴管線
│
├── apps/                         # 【獨立應用層】每個功能面向完全獨立
│   ├── web-public/               # 應用 1：面向全球的 SvelteKit SSR 網站
│   ├── api-server/               # 應用 2：Cloudflare Workers API (Hono + Better Auth)
│   │
│   ├── desktop-cms/              # 桌面應用 A：網站內容管理後台 (SvelteKit SPA + pywebview)
│   │   ├── ui/                   # SvelteKit 前端 (編譯輸出至 dist/ui)
│   │   └── main.py               # 該應用的 Python 啟動入口
│   │
│   └── desktop-warehouse/        # 桌面應用 B：倉庫/進銷存工具 (SvelteKit SPA + pywebview)
│       ├── ui/                   # SvelteKit 前端 (編譯輸出至 dist/ui)
│       └── main.py               # 該應用的 Python 啟動入口
│
└── packages/                     # 【共用積木層】跨所有應用復用的核心模組
    ├── ui/                       # 共用 Svelte Web 組件庫 ("@company/ui")
    │   └── src/
    │       ├── ImageUploader.svelte    # 圖片上傳器
    │       ├── FileUploader.svelte     # 檔案上傳器
    │       └── ArticleEditor.svelte    # 文章編輯器
    │
    ├── shared/                   # 共用 TypeScript 型別、Zod 驗證、API Client ("@company/shared")
    │   └── src/
    │       ├── types.ts
    │       └── api-client.ts     # 統一處理 Bearer Token 與錯誤攔截的 fetch 封裝
    │
    └── py-core/                  # 【Python 共用核心庫】所有桌面應用共用的 Python 邏輯！
        ├── auth_keyring.py       # 統一的 OS Keyring Token 存取邏輯
        ├── webview_shell.py      # 統一的 pywebview 視窗建立、DEV_URL 熱重載、WebView2 快取隔離
        └── excel_helper.py       # 共用的 Excel / CSV 報表讀寫工具
```
