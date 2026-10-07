# 實作風格

> 給 AI 與自己在寫 code 前讀的規則。流程面見 `sdd/workflow.md`，review 逐條對照用 `code-review-checklist.md`。
> 標記：【既有】＝從實際 code 歸納出來的習慣；【目標】＝新定的規則，新 code 遵守，舊 code 不回頭改。

## 總綱：三條主軸

1. **跟隨 repo 慣例**【既有】：API 放哪、檔名大小寫、分號、`$` 前綴、SSR 資料在哪抓，一律照該 repo 既有做法與其 AGENTS.md／README；不帶自己的一套進去。兩種寫法並存時跟「較新、數量較多」的那種。
2. **Table-driven UI**【既有】：表單、欄位、分類、分派邏輯先寫成資料結構（array／map），再用迴圈長畫面或查表分派；不用一串 if／switch 描述畫面。
3. **Pure function 優先、測試先行**【目標】：資料轉換類邏輯（mapping、篩選、格式化、組網址、組查詢參數、設定表的 transform）寫成無副作用的 pure function 放 utils／composable；先寫 vitest 測試再寫實作。store 與元件只做串接，不先寫測試。

三條的關係：設定表是 pure function 的輸入，pure function 才測得動；跟隨 repo 慣例決定「檔案放哪、怎麼叫」，不決定「邏輯怎麼寫」。

---

## Architecture Rules

### 分層與資料流

- **Rule**：UI（page／component）→ store action 或 composable → API 封裝層 → utils（pure）。資料往下流，事件往上傳；utils 不碰 reactive，不 import store。
- **Example**：元件呼叫 `store.fetchList()`，store 內呼叫 repo 的 API 封裝取資料，再用 `toListItems(res)` 這類 pure function 整形後寫進 state。
- **Anti-pattern**：store 裡開 Dialog、拼 HTML 字串、`router.push`；store 自己判斷環境切 API base。這些是既有 code 裡出現過的，新 code 不做。

### 誰持有 state

- **Rule**：Web 版與 M 版共用的狀態與流程放 store；只有單一元件用的狀態放元件內 `ref`。
- **Example**：搜尋條件、列表資料、分頁狀態在 store；下拉面板開關在元件。
- **Anti-pattern**：Web 與 M 版各自一支元件，`<script>` 幾乎相同，只差模板。重複的 watcher 與分派邏輯要搬進 store 或共用 composable。

### SSR 首屏資料

- **Rule**：照該 repo 的慣例（有的在 middleware 抓，有的在入口頁 `useAsyncData`）。同一個 repo 內只用一種。
- **Anti-pattern**：入口頁抓一次、子元件再抓一次；父子各掛一個 watch 對同一個條件打同一支 API。

### 錯誤處理

- **Rule**：API 失敗時把 loading／pending 狀態一併收掉，state 設回安全值；錯誤要讓使用者看得到（頁內訊息或既有的提示機制），不只 `console.error`。
- **Anti-pattern**：`try { api() } catch {}` 沒 `await`，catch 永遠接不到；失敗時 `isLoading` 卡住一直轉。

---

## Component Rules

- **大小**：頁面級元件允許較長，但 `<script>` 超過約兩百行、或同時含「型別定義＋多個 store 代理＋分派函式＋大段設定表＋API 觸發＋導頁」時，先把設定表與 pure function 抽到同層的 `.ts`，再考慮拆子元件。
- **Props**：用 `defineProps<{...}>()` 泛型寫法，攤平傳值；需要預設值才用 `withDefaults`。父層先解析好資料再傳明確的 props，子元件不自己去讀 store。
- **Emits**：用 `defineEmits<{ (e: 'xxx', payload): void }>()` 簽章寫法。表單類子元件統一 emit `update:selected`，payload 帶 `{ val, key }`，父層用 key 查表分派。回呼不用 function prop 傳，用 emit。
- **Smart／Dumb**：頁面與列表容器是 smart（接 store、抓資料）；卡片、按鈕、選項是 dumb（只吃 props、只 emit）。共用元件只走 props／emit，不綁任何頻道的 store。
- **樣式**：全用 Tailwind utility 與專案 token；`<style scoped>` 空殼不留；第三方 widget 需要全域樣式時另開檔並註明原因。
- **區塊順序**：`<script setup>` 在前，`<template>` 在後。
- **模板**：一個元素只扛一件事；不連寫多組 `v-if` 讓 `v-else` 配對要用猜的；裝飾差異（第一個／最後一個、分隔符）用 Tailwind variant，不在模板算 index。

---

## Composable Rules

- **什麼抽 `useXxx`**：跨元件重複的「有副作用或有生命週期」的行為：捲動、無限捲動、Intersection Observer、播放器控制、視窗事件。
- **什麼不抽成 `use`**：純資料轉換（組地區資料、組分享文字、格式化）寫成 `getXxx`／`toXxx` 的 pure function 放 utils；`use` 開頭保留給真的用到 Vue reactivity 或生命週期的函式。
- **命名**：檔名與主要匯出同名；`use` 檔只匯出 `use` 函式，別在 `useXxx.ts` 裡匯出 `getXxx`／`setXxx`。
- **回傳**：攤開的 ref 與方法組成的物件；生命週期清理（`onUnmounted` 解除 observer）寫在 composable 內。
- **放哪**：照 repo 慣例（Nuxt 放 `composables/` 自動 import；Vite SPA 放專案既有的 compose 目錄）。
- **先找再寫**：寫任何 observer、捲動、cookie、分享、格式化之前，先 grep 專案 `composables/`、`utils/`、框架內建（`useCookie`、`useHead` 等）。既有的就用，行為不合就改既有的，不另寫一份。

---

## Store Rules

- 一律 setup store：`defineStore('xxxStore', () => { ... return { ... } })`；store 名＝檔名＝`xxxStore`。
- 常數與型別跟著 store 匯出（如 `CATEGORY_INFO`、分類型別），頁面從 store 檔 import。
- 元件取值用 `storeToRefs` 解構，不逐個 `computed(() => store.x)`。
- 需要雙向綁定 store 欄位時用 `computed({ get, set })` 代理，set 走 store 的 setter 或 action，不在元件直接賦值 state。
- store 之間可以直接呼叫，但方向固定（列表 store 用搜尋 store，不反向）。
- store 不做 UI（Dialog、HTML、alert）、不導頁、不讀 DOM event；這些留在元件，store 只回傳結果讓元件決定。
- store 的 action 變多時，依職責拆成同目錄下的 composables（如 `useListApiActions`、`useListUrlActions`），store 本體只組合。

---

## API Rules

- **呼叫位置**：照 repo 既有封裝（設定物件＋`request()`、`service/*.js` 函式、store 內 `$fetch`）。同一 repo 有多個 API 目錄並存時，新 code 放最新的那個，並在 PR 說明。
- **參數組裝**：寫成 pure function（如 `toApiParams(cond)`），用普通迴圈過濾 null，不用鏈式一行。
- **Response mapping**：寫成 pure function（`toXxx(res)`），store 只呼叫；不在 store 裡散落 `res.data.xxx` 解構。
- **取消請求**：換頁、換條件、離開頁面時用 `AbortController` 取消前一個請求；controller 放 store 或該頁的 composable。
- **錯誤**：見 Architecture 的錯誤處理；API 封裝層只負責丟出，顯示給使用者的是元件。
- **JSDoc**：service 函式附參數說明（JS 專案）；TS 專案用型別即可。

---

## Naming Rules

- **檔名**：跟 repo（kebab-case 或 PascalCase 擇一）；Nuxt 元件用資料夾當前綴。
- **函式動詞**：`get*` 純查詢／取值、`fetch*` 打 API 並同步 state、`set*` 寫 state、`update*` 局部更新、`handle*` 事件處理、`to*` 轉換（`toApiParams`、`toIso8601Start`）、`check*`／`is*` 判斷與型別守衛、`reset*`、`open*`／`close*`。
- **Boolean**：`is*`、`has*`；不用 `show*` 當狀態名（`isShowXxx` 可以）。
- **常數**：模組層級 UPPER_SNAKE；從 runtimeConfig 取出的 URL 也 UPPER_SNAKE。
- **型別**：PascalCase。
- **縮寫**：沿用既有的 `Cond`、`Txt`、`Val`、`Id`／`Ids`，不新增縮寫。
- **語言**：識別字全英文；註解、UI 字串、commit 繁中。
- **註解**：只寫「為什麼」，不寫標籤式 `// city`、不複述 code 在做什麼。不寫會隨 code 一起過期的內容（行號、數字、欄位清單、步驟順序），這種改一次 code 就要改一次註解，遲早對不上。一條註解一句話，超過兩行就表示該改的是 code 的命名或拆分，不是加註解。元件開頭不放描述段；密度照 repo 既有元件。
- **註解不能讓 AI 讀錯**：AI 會把註解當事實讀，所以註解只能描述 code 現在真的在做的事，不能寫「之後要改成」「原本是」「暫時先這樣」這類與現況不符的話；要留待辦就寫進任務檔，不寫在 code 裡。不留註解掉的 code（AI 可能當成可恢復的實作）。不在註解裡寫另一種做法或範例 code。不寫像指令的句子（「這裡請改用 X」），會被當成要執行的要求。
- **AI 讀 code 時，註解不是唯一來源**：判斷 code 在做什麼，以實際的程式邏輯、呼叫端與型別為準，註解只當線索；註解與 code 不一致時相信 code，並把不一致列成問題回報。不因為註解寫了「已處理」「不會發生」就跳過檢查。
- **拼字**：提交前對變數名跑一次拼字檢查（`reset` 不是 `rest`、`observer` 不是 `obsever`、`pending` 不是 `pendding`）。

---

## Shared Abstraction Rules

值得抽的：

- **設定表**：表單欄位、表格欄位（含 `transform`）、分類資訊、分派 map。
- **pure function utils**：地區資料、參數組裝、格式化、網址組裝。
- **有副作用的共用行為**：composable（捲動、observer、播放器）。
- **Tailwind token 產生器**：設計稿尺寸批次產 utility 放 `tailwind.config`，不逐處寫 arbitrary 值。

不值得抽的：

- 只有一個呼叫點、只回傳一個函式的 composable。
- 框架已內建的（cookie、head、route）。
- 兩處長得像但業務意義不同的 if 分支。

抽之前的順序：需要存在嗎 → repo 已有嗎 → 框架內建能做嗎 → 已安裝套件能做嗎 → 能一行嗎 → 才自己寫。

---

## Clean Code 重點

反覆出現、review 時必看的：

- 既有工具沒回頭找（cookie、無限捲動、分享文字都曾各寫兩份且行為不一致）。
- Web／M 版兩份幾乎相同的 script。
- store 混 UI 與導頁。
- API 失敗時 loading 沒收。
- 定義了常數，訊息文字裡還寫死同一個數字。
- 一串同型 if 分派，應改查表。
- `watch` 包在 `onMounted` 裡（不需要）。
- 三元算 boolean（`res ? false : true`）、一行內三元接 `??`。
- 註解掉的死碼留在檔內。
- 同步函式被 `await`、`try` 內的 promise 沒 `await`。

完整清單與排序見 `code-review-checklist.md`。

---

## 不一致處與統一方向

| 主題 | 較早做法 | 較新做法 | 處理 |
|---|---|---|---|
| 分派 | if 串 | 查表設定 | 統一為查表（主軸 2） |
| 取 store | 逐個 `computed` | `storeToRefs` | 統一為 `storeToRefs` |
| props 預設 | options 物件 | `withDefaults` | 統一為 `withDefaults` |
| 子元件依賴 | 直接讀 store | 父層傳明確 props | 統一為傳 props |
| 註解 | 標籤式 | 寫為什麼 | 統一為寫為什麼 |
| SFC 順序 | template 在前 | script 在前 | 統一為 script 在前 |
| 錯誤回饋 | 只 `console.error` | 頁內訊息 | 統一為讓使用者看得到 |
| commit | 一筆多事、無前綴 | `type(scope): 一件事` + body | 統一為後者 |
| cookie、無限捲動 | 自寫一份 | 框架內建／既有 composable | 新 code 先找既有 |
| API 層位置 | 各 repo 不同 | 各 repo 不同 | 不統一，跟 repo |
| SSR 首屏在哪抓 | 各 repo 不同 | 各 repo 不同 | 不統一，跟 repo |
| 分號、`$` 前綴、檔名大小寫 | 各 repo 不同 | 各 repo 不同 | 不統一，跟 repo |
| 測試 | 幾乎沒有 | 關鍵邏輯有回歸測試 | 新 code 照主軸 3 |
