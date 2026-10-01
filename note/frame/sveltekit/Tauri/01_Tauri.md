# Tauri

Tauri 是一個「用 Rust 寫成的跨平台桌面應用程式構建器」。

它的設計哲學非常明確：「讓 Web 框架（如 SvelteKit）專心做 UI，把所有與作業系統（檔案、視窗、硬體、安全性）打交道的重活，全部交給底層極度快速且安全的 Rust。」



## 它與 Node.js / Electron 的本質區別：
Electron：內部包了一個 Node.js 執行環境 + 一個 Chromium 瀏覽器（所以體積破百 MB，像個臃腫的巨人）。

Tauri：內部沒有 Node.js，也沒有 Chromium！它是一個極小（幾 MB）的 Rust 原生程式，直接呼叫 Windows 系統內建的引擎（WebView2）。

Tauri是一個與作業系統溝通的引擎，打包為js api. 不再需要 node執行環境
開發時依然需要 npm install，建立cli工具