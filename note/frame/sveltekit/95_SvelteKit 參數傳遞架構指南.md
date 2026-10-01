# SvelteKit 參數傳遞架構指南：以路由為始 (Route-First)

在 Nexus Shell 體系中，Tauri 僅作為輕量化的原生外殼，專用視窗（WebView2）直接載入 NAS 上的 SvelteKit Node Server。在**「一切以路由為始 (Route-First)」**的設計思維下，前端（Client）與 SvelteKit Server 之間的資料傳遞完全遵循現代 Web 標準機制，主要分為 **簡單參數 (GET / Route Query)** 與 **複雜參數 (POST / JSON Actions)** 兩大情景。

---

## 核心架構運作圖

┌────────────────────────────────────────────────────────────────────────┐
│  Tauri 原生 Shell 視窗 (Client/WebView2)                               │
│  - 僅作為外殼容器                                                       │
│  - 載入網址：[http://192.168.8.135:5178/modules/excel-gen](http://192.168.8.135:5178/modules/excel-gen)                │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │  Web 標準 HTTP 請求
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│  SvelteKit Node.js Server (NAS / 伺服器端)                              │
│                                                                        │
│  ├─ 1. 路由解析 (src/routes/modules/[moduleId]/+page.server.js)        │
│  ├─ 2. 接收 Request 參數 (URL Query 或 POST JSON Body)                 │
│  └─ 3. 執行業務邏輯 / 觸發 Python CLI / 傳回數據                      │
└────────────────────────────────────────────────────────────────────────┘

模式一：簡單參數傳遞 (GET / Route Query)
當傳遞的參數屬於狀態標籤、分頁 ID、日期區間或部門代號時，應直接透過 URL 路由與 Query String 傳遞。這種方式具備高可預測性，且非常適合切換分頁或另開獨立視窗。

1. 前端觸發 (Client - Svelte)
使用 SvelteKit 的 goto() 或標準 <a> 連結切換路由並附帶 Query 參數：

```js
import { goto } from '$app/navigation';

function openModule() {
  const moduleId = 'excel-gen';
  const dept = 'finance';
  const period = '2026-10';

  // 導向路由：/modules/excel-gen?dept=finance&period=2026-10
  goto(`/modules/${moduleId}?dept=${dept}&period=${period}`);
}
```

2. 伺服器端接收 (Server - +page.server.js)
在 SvelteKit 的伺服器端加載器（Loader）中直接讀取動態路由與 URL 參數：
```js
// src/routes/modules/[moduleId]/+page.server.js

export async function load({ params, url, request }) {
  // 1. 取得動態路由參數
  const moduleId = params.moduleId; // "excel-gen"

  // 2. 取得 URL Query 參數
  const dept = url.searchParams.get('dept') || 'general';
  const period = url.searchParams.get('period');

  // 3. 獲取連線者的固定 IP（用於 Server 端自動權限判斷）
  const clientIp = request.headers.get('x-forwarded-for') || '127.0.0.1';

  console.log(`[Server GET] IP: ${clientIp} | 模組: ${moduleId} | 部門: ${dept}`);

  return {
    moduleId,
    dept,
    period,
    clientIp
  };
}
```



模式二：複雜參數傳遞 (POST / JSON Actions)
當需要提交大量表單欄位、動態設定陣列、多階層 JSON 結構（例如：準備交給 Python 執行的複雜製表規則）時，應採用 SvelteKit API Route (+server.js) 發送 HTTP POST 請求。

1. 前端發送 JSON (Client)
將複雜物件結構序列化為 JSON 後發送至伺服器 API 端點：

```js
// 複雜設定物件
const complexPayload = {
  taskName: '月結數據自動清洗',
  filters: {
    categories: ['A', 'B', 'C'],
    amountRange: { min: 1000, max: 500000 },
    includeArchived: false
  },
  columnsMapping: [
    { source: 'Cust_ID', target: '客戶編號' },
    { source: 'Txn_Amt', target: '交易金額' }
  ]
};

async function submitTask() {
  const response = await fetch('/api/run-python-task', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(complexPayload)
  });

  const result = await response.json();
  if (result.success) {
    alert(`任務已成功啟動！任務 ID: ${result.taskId}`);
  }
}
```

2. 伺服器端解析並執行 (Server - +server.js)
建立對應的 API 路由端點接收 POST JSON，並可在背景呼叫 Python 腳本：

```js
// src/routes/api/run-python-task/+server.js
import { json } from '@sveltejs/kit';
import { exec } from 'child_process';

export async function POST({ request }) {
  try {
    // 1. 解析傳入的複雜 JSON Body
    const body = await request.json();
    const { taskName, filters, columnsMapping } = body;

    // 2. 獲取 Client 固定 IP
    const clientIp = request.headers.get('x-forwarded-for') || '127.0.0.1';

    console.log(`[Server POST] 收到來自 ${clientIp} 的任務：${taskName}`);
    console.log('欄位對應總數：', columnsMapping.length);

    // 3. 處理業務邏輯或呼叫 NAS 本地 Python 腳本
    // const jsonString = JSON.stringify(body);
    // exec(`python3 /path/to/script.py '${jsonString}'`);

    return json({
      success: true,
      taskId: `TASK-${Date.now()}`,
      clientIp,
      message: '伺服器已成功接收複雜參數，交由背景處理'
    });

  } catch (error) {
    return json({ success: false, error: 'JSON 解析或執行失敗' }, { status: 400 });
  }
}
```


參數類型  傳遞機制                  路由 / 端點範例                                 最佳適用情景
簡單參數  URL Route & Query (GET)   /modules/excel-gen?dept=fin&period=2026       分頁切換、模組開啟、狀態標籤、分頁號、日期篩選
複雜參數  JSON Request Body (POST)  /api/run-python-task                          批次寫入、多階層設定檔、動態欄位對應、大量表單提交