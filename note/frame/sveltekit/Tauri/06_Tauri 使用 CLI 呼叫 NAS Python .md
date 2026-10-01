# Tauri 使用 CLI 呼叫 NAS Python 指南：發揮強大 Python 膠水功能

在 Nexus Shell 架構中，除了透過 SvelteKit Node Server 處理網頁業務邏輯外，**Tauri 原生外殼 (Rust)** 本身也具備直接呼叫本機或 NAS 網路磁碟機上 Python 腳本的絕佳能力。

透過前端（Client）發起命令，帶入簡單的控制參數，Tauri 可以直接觸發 Python CLI 執行數據處理、自動化營運或精密製表，充分發揮 Python 作為**「最佳系統膠水語言 (Glue Language)」**的強大威力！

---

## 核心架構運作圖

┌────────────────────────────────────────────────────────────────────────┐
│  Tauri 前端 UI (Client / Svelte)                                        │
│  - 觸發按鈕，組合 CLI 參數 (例如：--date 2026-10-01 --dept finance)    │
│  - 呼叫 @tauri-apps/plugin-shell API                                   │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │  Tauri 原生 IPC (Rust 管道)
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│  Tauri Rust Core (Shell Plugin)                                        │
│  - 安全權限審核 (Capabilities / Sidecar / Scope)                      │
│  - 背景啟動 NAS/本機 Python 譯碼器                                      │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │  CLI Process (stdout / stderr)
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│  NAS / 本機 Python CLI 腳本 (Python 膠水層)                            │
│  - 接收 CLI 參數                                                       │
│  - 膠水功能：串接 Pandas、OpenPyXL 產出 Excel、讀寫 NAS 檔案           │
│  - 將執行結果格式化為標準 JSON 印出至 stdout                            │
└────────────────────────────────────────────────────────────────────────┘


1. Rust 權限配置 (capabilities/default.json)
Tauri 2.0 採用嚴格的安全防護機制，若要允許前端使用 Shell 執行系統命令，必須先在 Capabilities 設定檔中開啟權限：

``` capabilities/default.json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "default",
  "description": "允許執行 Python 腳本的 Shell 權限配置",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "shell:default",
    {
      "identifier": "shell:allow-execute",
      "allow": [
        {
          "name": "run-nas-python",
          "cmd": "python",
          "args": [
            { "validator": ".*" }
          ]
        }
      ]
    }
  ]
}
```


2. 前端 Client 發起 CLI 命令 (Client - Svelte)
在 Svelte 前端，使用 @tauri-apps/plugin-shell 提供的 Command API 組合命令列參數並發起呼叫：

```
import { Command } from '@tauri-apps/plugin-shell';

// 當使用者點擊「執行自動化製表」時觸發
async function runPythonAutomation() {
  const scriptPath = '\\\\192.168.8.135\\tools\\scripts\\excel_generator.py';
  const targetDate = '2026-10-01';
  const department = 'finance';

  // 1. 組合 CLI 簡單參數
  const args = [
    scriptPath,
    '--date', targetDate,
    '--dept', department
  ];

  console.log('🚀 開始發起 CLI 命令...');

  // 2. 建立 Command 實例 (對應 capabilities 設定的 cmd)
  const command = Command.create('run-nas-python', args);

  // 3. 監聽即時日誌 (stdout)
  command.on('close', data => {
    console.log(`Python 進程執行結束，離開代碼：${data.code}`);
  });

  command.stderr.on('data', line => {
    console.error(`[Python Err]: ${line}`);
  });

  // 4. 正式執行並等待最終輸出結果
  const output = await command.execute();

  if (output.code === 0) {
    // 解析 Python 印出的標準 JSON 成果
    const result = JSON.parse(output.stdout);
    alert(`執行成功！產出檔案：${result.file_path}`);
  } else {
    alert(`執行失敗：${output.stderr}`);
  }
}
```


🎯 架構優勢總結
極致解耦：前端僅需關注 UI 與參數組合，Python 僅關注數據處理與自動化，溝通完全靠標準 CLI 參數與 JSON stdout。

0 依賴部署：同仁電腦無需預先設置複雜環境，直接透過 Tauri 存取 NAS 上的共用 Python 腳本。

無縫彈性：未來若要擴充參數，只需在 Python 中新增 argparse 欄位並於前端傳參即可，維持架構簡潔乾淨！