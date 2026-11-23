# Code Review Checklist

> 實作迴圈的 review 環節用（流程見 `sdd/impl-loop.md`）。規則出處是 `engineering-style.md`，這裡只列「怎麼查」。
> 只審這次的 diff 與新增檔，不審既有檔；審之前先讀整份規格當對照。
> 本檔只列與框架無關的檢查；repo 有框架附錄（`frameworks/<框架>.md`）時，附錄末節「review 加查」一併查。
> 判斷 code 行為以程式邏輯、呼叫端與型別為準，註解只當線索；註解與 code 不一致時相信 code，並列成問題。
> 條目標「原則 N」的，規則本文在 `engineering-style.md`「四條通用原則」。

## 輸出格式

- 只回問題清單，每條：`檔案:行號` ＋ 哪裡錯 ＋ 建議改法 ＋ 必修／建議。
- 排序：事實錯 → 違規 → 可讀性。違反「實作標準」是必修，其餘可讀性是建議。
- 沒問題回「無問題」；另附一行「查證屬實不用動」列出確認過沒問題的疑點。
- 不稱讚、不總結。

## 檢查順序（按後果排）

### 1. 規格符合度

- 對整份規格查業務邏輯有無做錯、做反。
- 對任務那一條查每點有無做到、有無多做。
- 示例網址、文案、欄位名照規格，不自己編。
- 規格的範例與規則條文不一致時，查 code 是照哪一邊做的；照範例做的列必修，並在問題裡註明該句範例與規則衝突。

### 2. 資安

- `.env` 值、憑證、cookie 有沒有進 code 或 log。
- 原始 HTML 直出、未轉義的使用者輸入、網址參數直接拿來用。
- `target="_blank"` 缺 `rel="noopener"`。
- 外部 webhook、API base 寫死在元件內。

### 3. 專案規則與改動範圍

- 照該 repo 的 AGENTS.md／README（樣式規範、API 層位置、SSR 資料在哪抓）。
- 只動該則任務的檔；動到共用檔（共用 store、全站 CSS、其他頻道 layout）要有說明。
- 同一 repo 有多種並存寫法時，新 code 用的是較新那種。

### 4. 既有工具有沒有先找

- cookie、head、route、device 判斷：框架內建有沒有用。
- observer、捲動、分享、格式化、地區資料：專案的共用行為目錄、utils 有沒有同功能的。
- 同功能兩份且行為不一致：必修，合併成一份。

### 5. 分層與責任

- 狀態層裡有沒有 Dialog、HTML 字串、導頁、DOM event、環境判斷。
- utils 有沒有 import 狀態層或碰 reactive 狀態。
- 子元件有沒有直接讀狀態層；共用元件是否只走 props／事件。
- 兩個版型有沒有兩份幾乎相同的邏輯。
- 父子有沒有各自監聽同一條件打同一支 API。

### 6. 主軸三條

- **Table-driven**：一串同型 if／switch 分派，應改查表。
- **Pure function**：mapping、篩選、格式化、組參數有沒有抽成無副作用函式；函式內有沒有偷讀狀態層、cookie、`window`。
- **測試**：新增的 pure function 有沒有單元測試；測試有沒有先於實作（看 commit 順序或 PR 說明）。

### 7. 錯誤處理與非同步

- API 失敗時 loading／pending 有沒有收掉，state 有沒有設回安全值。
- 錯誤使用者看得到嗎，還是只 `console.error`。
- `try` 內的 promise 有沒有 `await`；同步函式有沒有被 `await`。
- 換條件、離開頁面時前一個請求有沒有取消。

### 8. 元件與模板

- 該拆沒拆（script 過長且混多種職責）、不該拆硬拆。
- 元件放在「誰會用」那一層；多頁會用的不寫死內容。
- 一個元素只扛一件事；條件分支的配對一眼看得出。
- 裝飾差異用樣式 variant，不在模板算 index。
- 樣式只用 repo 的 token；全域選擇器（`body`）。
- 自訂互動元素（原則 4）：`role="button"`、`tabindex` 的 div／span 查 Enter 與 Space 擋預設、元素被移除後焦點有落點、巢狀在原生 button 裡 Enter 不連動外層。
- 防護（原則 1）：每個 `.stop`、`.prevent`、`nextTick`、`setTimeout`、空 `catch` 問實作者擋的是什麼；答不出來列可疑。
- document／window 的 click 判斷用 `event.composedPath()`，不用 `contains(event.target)`；點到的元素可能在 handler 裡就被 `v-if` 移除。

### 9. 效能

- SSR 不該有的 client-only 計算。
- 多餘的監聽與衍生值。
- 重複請求；大圖沒 lazy；每次 render 重建物件或函式。

### 10. 可讀性與更簡解法

- 要拆三步才懂的鏈式一行，改普通迴圈或幾個有名字的步驟。
- 三元算 boolean、一行內三元接 `??`、巢狀三元。
- 常數定義了，訊息文字裡還寫死同一個數字。
- 註解掉的死碼；標籤式註解（`// city`）；複述 code 的註解；含行號、數字、欄位清單這類改 code 就會過期的註解；超過兩行的註解；中文寫成 unicode escape。
- 註解與 code 現況不符（「之後要改成」「原本是」「暫時」）、註解裡有另一種做法或範例 code、註解寫成指令句、註解帶出處或決策來源（設計稿、規格章節、定案、「來源有 X 但不做」）：必修，刪掉或改成只描述現況。
- 變數拼字（`rest`／`reset`、`obsever`）。
- 每段非一行的程式套階梯：需要存在嗎 → repo 已有嗎 → 框架內建能做嗎 → 已安裝套件能做嗎 → 能一行嗎。有更簡解法一句話給替代。
- 新增的東西（原則 2）：新 export 的每個欄位與參數、新 prop／emit／class，逐個找測試與註解以外的 caller；沒有的列建議刪除。
- 決定帶範圍（原則 3）：同一輪追加的範圍（新面板、新模式），對 diff 內每個「某條件成立時不做 X」的分支確認新範圍沒被誤傷。

### 11. 命名

- 動詞照 `get*`／`fetch*`／`set*`／`to*`／`handle*`／`check*` 的分工。
- boolean 用 `is*`／`has*`。
- 常數 UPPER_SNAKE、型別 PascalCase。
- `use` 檔只匯出 `use` 函式。

### 12. Commit

- 一件事一筆，`type(scope): 標題` ＋ body 寫原因。
- 標題內不用 `1. 2. 3.` 塞多件事。
