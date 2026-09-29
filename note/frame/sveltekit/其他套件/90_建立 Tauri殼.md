
一、 初始化輕量專案

npm create tauri-app@latest nexus-shell -- --template vanilla-ts
cd nexus-shell
npm install


(選擇 Vanilla TS 即可，因為這個殼本身不需要複雜的前端框架，純粹用來載入遠端網頁)


二、 基礎設定：src-tauri/tauri.conf.json

```js
{
  "$schema": "https://schema.tauri.app/config/2",
  "productName": "公司內部管理系統",
  "version": "1.0.0",
  "identifier": "com.yourcompany.nexus.shell",
  "build": {
    "beforeDevCommand": "",
    "beforeBuildCommand": "",
    "devUrl": "http://192.168.1.100:5173",
    "frontendDist": "../src"
  },
  "app": {
    "windows": [
      {
        "title": "公司內部管理系統",
        "url": "https://app.yourcompany.com",
        "width": 1280,
        "height": 800,
        "resizable": true,
        "fullscreen": false,
        "center": true
      }
    ],
    "security": {
      "csp": "default-src 'self' https://app.yourcompany.com; connect-src 'self' https://app.yourcompany.com ws: wss:"
    }
  }
}

```


圖示設定 (Icon)
準備一張高解析度的 Logo PNG 圖片（如 logo.png），放在專案根目錄，執行：
npx tauri icon ./logo.png

三、 Server 失效時的離線備援機制
1. 建立本地離線頁面 (src/offline.html)
在前端目錄 src/ 下建立 offline.html：

```html
<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>連線失敗 - 公司內部管理系統</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: #f8fafc;
      color: #1e293b;
      display: flex;
      align-items: center;
      justify-content: center;
      height: 100vh;
    }
    .card {
      background: white;
      padding: 2.5rem;
      border-radius: 16px;
      box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.05);
      text-align: center;
      max-width: 400px;
      width: 90%;
    }
    .icon { font-size: 48px; margin-bottom: 1rem; }
    h2 { font-size: 1.25rem; font-weight: 600; margin-bottom: 0.5rem; color: #0f172a; }
    p { font-size: 0.9rem; color: #64748b; line-height: 1.5; margin-bottom: 1.5rem; }
    button {
      background-color: #2563eb;
      color: white;
      border: none;
      padding: 0.75rem 1.5rem;
      border-radius: 8px;
      font-size: 0.9rem;
      font-weight: 500;
      cursor: pointer;
      transition: background-color 0.2s;
    }
    button:hover { background-color: #1d4ed8; }
  </style>
</head>
<body>
  <div class="card">
    <div class="icon">🌐</div>
    <h2>無法連線至伺服器</h2>
    <p>請檢查您的網路連線或公司內網狀態。若問題持續發生，請聯絡系統管理員。</p>
    <button onclick="retryConnection()">重新連線</button>
  </div>

  <script>
    function retryConnection() {
      // 嘗試重新載入 Server 網址
      window.location.href = "https://app.yourcompany.com";
    }
  </script>
</body>
</html>
```

2. 在 Rust 底層接管連線錯誤監控 (src-tauri/src/lib.rs)
修改 src-tauri/src/lib.rs，加入頁面載入失敗事件的監聽：
```rs
// src-tauri/src/lib.rs

use tauri::webview::PageLoadEvent;

#[tauri::command]
fn greet(name: &str) -> String {
    format!("Hello, {}! You've been greeted from Rust!", name)
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_opener::init())
        .invoke_handler(tauri::generate_handler![greet])
        // 加入頁面載入監聽器
        .on_page_load(|webview, payload| {
            // 當監聽到頁面載入完成 (Finished) 時
            if let PageLoadEvent::Finished = payload.event() {
                let url = payload.url().to_string();
                
                // 當載入失敗時，Chromium/WebView2 會轉導至包含錯誤代碼的 URL
                // 例如 "chrome-error://chromewebdata/" 或包含 "net::ERR_"
                if url.contains("chrome-error") || url.contains("net::ERR_") {
                    println!("⚠️ 偵測到伺服器連線失敗，自動切換至離線提示頁面");
                    
                    // 利用 JS 將視窗內容重導向至本地的 offline.html
                    let _ = webview.eval("window.location.href = 'offline.html'");
                }
            }
        })
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

使用 GitHub Actions 自動打包
建立
nexus-shell/
└── .github/
    └── workflows/
        └── build.yml

```build.yml
name: "Build Tauri App (.exe)"

on:
  push:
    tags:
      - 'v*' # 當建立像是 v1.0.0 的版本標籤時自動觸發編譯
  workflow_dispatch: # 支援在 GitHub 網頁畫面上點擊按鈕手動觸發

jobs:
  build-tauri:
    permissions:
      contents: write
    runs-on: windows-latest # 使用微軟雲端的 Windows 最新環境

    steps:
      - name: 1. 簽出程式碼 (Checkout)
        uses: actions/checkout@v4

      - name: 2. 安裝 Node.js 環境
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: 3. 安裝 Rust 工具鏈
        uses: dtolnay/rust-toolchain@stable
        with:
          targets: x86_64-pc-windows-msvc

      - name: 4. 快取 Rust 編譯結果 (加速未來打包速度)
        uses: swatinem/rust-cache@v2
        with:
          workspaces: './src-tauri -> target'

      - name: 5. 安裝前端專案依賴套件
        run: npm ci

      - name: 6. 執行 Tauri 打包作業
        uses: tauri-apps/tauri-action@v0
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tagName: v__VERSION__ # 自動使用 tauri.conf.json 裡的版號
          releaseName: "nexus-shell v__VERSION__"
          releaseBody: "公司內部管理系統 原生外殼自動編譯版本"
          releaseDraft: true
          prerelease: false

```


github desktop 發布

第一步：push

第二步：在 GitHub 網頁觸發雲端自動編譯
[GitHub 網頁] ➔ 點選頂部「Actions」➔ 左側點選「Build Tauri App (.exe)」
               ➔ 點擊右側「Run workflow」➔ 按下綠色按鈕觸發！

第三步：下載
GitHub 網頁 > nexus-shell 專案首頁 >Code 分頁 > 右側 Releases(點進去)
點擊 Assets 展開 > nexus-shell_1.0.0_x64-setup.exe (點擊下載)

## 更新
若有新的 nexus-shell_1.0.1_x64-setup.exe  直接執行即可，他將會更新，不必移除舊版


## 使用Tauri 外殼 進行調試

使用 vite 來開發 sveltekit 他會開啟一個 vete server 這個也是要保持開啟，再開另一個終端機執行 npx tauri dev
此時 Tauri 會自動彈出你的 nexus-shell 原生視窗。
它會主動讀取 tauri.conf.json 裡的 devUrl，並把 [http://192.168.1.100:5173](http://192.168.1.100:5173) 載入到這個外殼視窗中。
完全不需要開 Chrome，直接讓 nexus-shell 當你的專屬開發預覽器即可！



## 前端 Svelte 發起 cli
```
import { Command } from '@tauri-apps/plugin-shell';

async function runPythonScript() {
  // 呼叫 NAS 上的 python.exe 執行特定腳本
  const command = Command.create('run-python', [
    '\\\\192.168.1.200\\scripts\\my_script.py',
    '--param1', 'hello'
  ]);

  const output = await command.execute();
  console.log('Python 輸出結果：', output.stdout);
}
```

. 安全權限配置 (Tauri v2)
因為 Tauri 預設會阻斷隨意執行 CLI 指令，我們需要在權限設定檔中，將「執行 Python」納入白名單授權：

在 src-tauri/capabilities/default.json 裡面加入：

```
{
  "permissions": [
    "core:default",
    {
      "identifier": "shell:allow-execute",
      "allow": [
        {
          "name": "python-engine",
          "cmd": "\\\\192.168.1.200\\python_env\\scripts\\python.exe",
          "args": true
        }
      ]
    }
  ]
}
```



## 本地使用 dev
需要 Rust 程式 cargo
https://rustup.rs/
下載並執行 rustup-init.exe。

### 驗證安裝完成
重開命令視窗 (重新讀取環境變數)

輸入
rustup --version

將得到
rustup 1.29.1 (d95a37b6a 2026-08-13)
info: This is the version for the rustup toolchain manager, not the rustc compiler.
info: the currently active `rustc` version is `rustc 1.98.1 (48a229cea 2026-09-01)`

這代表 Rust 與 Cargo 已經 100% 成功安裝到你的電腦中！


## Visual Studio C++ Build Tools
解決步驟 (安裝 Visual Studio C++ Build Tools)
https://aka.ms/vs/17/release/vs_buildtools.exe


雙擊執行剛才下載的 vs_buildtools.exe。

開啟安裝介面後，在 「工作負載 (Workloads)」 頁面中：

勾選左上角的 「使用 C++ 的桌面開發」 (Desktop development with C++)。

右側的詳細細項會自動勾選必要元件（包含 MSVC 編譯工具與 Windows SDK），直接點擊右下角 「安裝」 即可。

安裝完成後，請完全關閉目前的 CMD / 終端機視窗。