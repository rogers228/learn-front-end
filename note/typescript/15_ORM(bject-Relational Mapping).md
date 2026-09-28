# ORM(bject-Relational Mapping)

1. ORM (Object-Relational Mapping)
角色：概念 / 技術範式 (Concept)

說明：它不是某個具體的套件，而是一種程式設計思想。

核心目的：為了解決「程式語言（如 TypeScript 的物件/陣列）」與「關聯式資料庫（如 SQL 的表格/資料列）」之間的轉換障礙。讓你在寫程式時，不用拼貼 SQL 字串，而是用物件的方式來操作資料。

2. Drizzle ORM
角色：執行期的核心套件 (Runtime Library)

說明：這是你真正會在 SvelteKit 程式碼裡面 import 進來使用的套件（例如 npm i drizzle-orm）。

核心目的：處理網站執行時 (Runtime) 的資料 CRUD（增刪查改）。

它做些什麼？

你在 SvelteKit 撰寫 db.select().from(users)... 時，Drizzle ORM 會在背景幫你轉成高效率的 SQL，發送給 Cloudflare D1 執行，並把回傳結果自動轉成帶有完全型別（TypeScript Type）的物件。

特點：極度輕量、零額外開銷 (Zero Overhead)，打包進 Cloudflare Workers 時體積非常小、啟動速度極快。

3. Drizzle-Kit
角色：開發期的 CLI 命令與開發工具箱 (Development CLI Tool)

說明：這是專為開發階段設計的命令行工具（通常安裝在 devDependencies，例如 npm i -D drizzle-kit），不會打包進正式上線的網站程式碼中。

核心目的：處理資料庫結構的維護、自動比對與 Migration（自動生成與執行 SQL 變更檔）。

它做些什麼？

drizzle-kit generate：比對你的 schema.ts 程式碼與之前的紀錄，自動幫你寫出 .sql Migration 檔案。

drizzle-kit migrate / push：把產生的 .sql 變更直接同步套用到本地（Local）或雲端（Cloudflare D1）資料庫。

drizzle-kit studio：在本地電腦開啟一個網頁版的資料庫 GUI 管理介面，讓你像用 Excel 一樣用瀏覽器直接查看或修改 D1 資料庫裡的資料（完全不用安裝外掛或第三方 GUI 軟體！）。



# 工作流

【開發階段】開發者修改 schema.ts (定義資料表結構)
       ↓
【Drizzle-Kit 登場 (CLI Tool)】
  - 執行 `drizzle-kit generate` → 自動產出 0001_add_user_age.sql
  - 執行 `drizzle-kit studio`   → 打開瀏覽器 UI 檢查資料庫內容
       ↓
【執行階段 / 上線執行】
  - 使用者造訪 SvelteKit 網站
  - 【Drizzle ORM 登場 (Runtime Engine)】在 +page.server.ts 中執行 `db.select()` 讀寫 D1 資料庫