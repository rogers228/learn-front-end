# tailwind v4 有黑魔法

建立變數時建立變數與產生原子class

https://tailwindcss.com/docs/theme



## 過去
自己先寫 :root { --my-color: red; }
再自己寫 .bg-my-color { background-color: var(--my-color); }

## 變數即 API（Variables as APIs）：
Tailwind 團隊把變數命名視為一種語意化 API。當你寫下 --color-brand，等於是在對編譯器下指令：「請幫我生成涵蓋背景、文字、邊框、邊框顏色、陰影等 10+ 個相關的 Utility Classes！」


## Tailwind v4 的黑魔法是：「只要變數名稱開頭符合特定前綴，它就自動代表某種 Utility Class！

它是根據變數名稱的中間字眼來決定要幫你生成什麼 Class

--color-*

在@theme區塊中 `--color-`開頭者是tailwind 黑魔法 `命名即映射`

--color-*      顏色（背景/文字/邊框） --color-brand: oklch(...);       bg-*, text-*, border-*, ring-*  bg-brand text-brand
--font-*       字型家族              --font-title: 'Inter', sans-serif;     font-*  font-title
--text-*       字體大小與行高         --text-h1: 2rem;                       text-*  text-h1
--spacing-*    間距（內外邊距/寬高）   --spacing-card: 2rem;                  p-*, m-*, w-*, h-*, gap-*   p-card gap-card w-card
--radius-*     圓角弧度               --radius-box: 16px;                 rounded-*   rounded-box
--shadow-*      陰影效果              --shadow-pop: 0 10px 15px ...;      shadow-*    shadow-pop
--breakpoint-*  RWD 斷點              --breakpoint-3xl: 1920px;           3xl:* (響應式前綴)   3xl:flex-row
--ease-*        動畫貝茲曲線 (Ease)   --ease-bounce: cubic-bezier(...);    ease-*  transition ease-bounce
--animate-*      Keyframe 動畫        --animate-fade-in: fadeIn 0.3s;     animate-*

# @theme 與 @theme inline

@theme 與 @theme inline 都是 Tailwind v4 的專用指令，
不是原生CSS


## @theme（定義/重寫 靜態 Theme Tokens）

```tailwind
@theme {
  --color-brand: #3b82f6; /* 寫死色碼 */
}
```
編譯結果
```css
/* 1. 自動在 :root 生成硬編碼變數 */
:root {
  --color-brand: #3b82f6;
}

/* 2. 生成對應的 Utility Class */

/* 背景色：bg-brand */
.bg-brand {
  background-color: var(--color-brand);
}

/* 文字顏色：text-brand */
.text-brand {
  color: var(--color-brand);
}

/* 邊框顏色：border-brand */
.border-brand {
  border-color: var(--color-brand);
}

/* 焦點外框：outline-brand */
.outline-brand {
  outline-color: var(--color-brand);
}

/* 陰影光暈：ring-brand */
.ring-brand {
  --tw-ring-color: var(--color-brand);
}

/* 帶有透明度的修飾符 (例如 bg-brand/50) */
.bg-brand\/50 {
  background-color: color-mix(in oklab, var(--color-brand) 50%, transparent);
}
```

## @theme inline（引用/對接 既有的 CSS 變數）

```tailwind
@theme inline {
  --color-card-bg: var(--card-bg); /* 指向外部既有的變數 */
}
```
編譯結果

```css
/* ⚠️ 留意：:root 完全不會產生 --color-card-bg 的宣告！ */

/* 只生成對應的 Utility Class，直接指向外部變數 */
.bg-card-bg {
  background-color: var(--card-bg);
}
```

# 實例對比與差異

原始css變數
```
/* layout.css - 原生 CSS */
:root {
  --card-bg: #ffffff; /* 系統預設值 */
}
```

## 如果使用了 @theme
```
@theme {
  --color-card-bg: var(--card-bg);
}
```
編譯
```css
:root { --color-card-bg: var(--card-bg); }
```
後果：產生冗餘的 CSS，且若有複雜的變數覆蓋邏輯，可能會發生變數作用域（Specificity）衝突。


## 如果使用了 @theme inline
他是引用變數，代表你需要在原生 css 準備好變數
```
@theme inline {
  --color-card-bg: var(--card-bg);
}
```

```css
/* 1. 亮色模式的變數實體 */
:root {
  --card-bg: oklch(1 0 0); /* 例如：純白卡片背景 */
}

/* 2. 暗色模式的變數實體 */
.dark {
  --card-bg: oklch(0.205 0 0); /* 例如：深灰卡片背景 */
}
```


編後
```css
:root {
  --color-card-bg: var(--card-bg);
}

/* 當你在 HTML 寫 class="bg-card-bg" 時： */
.bg-card-bg {
  background-color: var(--color-card-bg);
  /* 實質上就是 background-color: var(--card-bg); */
}

/* 當你在 HTML 寫 class="text-card-bg" 時： */
.text-card-bg {
  color: var(--color-card-bg);
}

/* 當你在 HTML 寫 class="border-card-bg" 時： */
.border-card-bg {
  border-color: var(--color-card-bg);
}

/* 當你在 HTML 寫 class="bg-card-bg/50" (透明度修飾符) 時： */
.bg-card-bg\/50 {
  background-color: color-mix(in oklab, var(--color-card-bg) 50%, transparent);
}

```


# 兩層變數 --card-bg 與 --color-card-bg

第一層 --card-bg（設計系統的語意資料庫）：
這是原生的 CSS 變數，它完全不關心你用不用 Tailwind。它的唯一任務是負責「儲存顏色實體數值」，並在 :root 與 .dark 之間進行主題切換。


第二層 --color-card-bg（Tailwind v4 的命名映射橋樑）：
這是專門給 Tailwind 引擎看的「暗號」。Tailwind 看到 --color- 這個前綴，才會啟動 JIT 引擎去產生 bg-card-bg、text-card-bg、border-card-bg 等數十種 Utility Classes。