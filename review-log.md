# Review Log

> 各則歸檔時附加，寫法見 `sdd/workflow.md` 階段四。一行一項，不帶專案背景。
> 審別人 PR 抓到、作者接受的問題由 `/review-pr` 附加，「誰抓到」填「PR review」。

| 錯誤類型 | 任務類型 | 框架 | 誰抓到 | 可機械化 |
|---|---|---|---|---|
| 層級專用的 class 寫在不屬於該層級的小元件；照抄既有檔案的寫法，沒有對規範 | 切版 | Vue／Nuxt | review agent | 是（lint） |
| 同一段事件處理與註解在相鄰兩支元件各寫一份 | 切版 | Vue／Nuxt | review agent | 否 |
| 註解描述的行為與函式實際行為相反 | 新功能 | Vue／Nuxt | review agent | 否 |
| 註解寫的理由與事實不符（說某欄位帶函式，實際沒有） | 新功能 | Vue／Nuxt | review agent | 否 |
| 只有同檔內部用到的函式多加了 export | 新功能 | Vue／Nuxt | review agent | 否 |
| 註解的結論少了成立的前提 | 新功能 | Vue／Nuxt | review agent | 否 |
| 規格、實作說明與 code 對同一份清單的項目數寫得不一樣 | 新功能 | Vue／Nuxt | review agent | 否 |
| 函式對空輸入的處理說不出擋的是哪種情況，也沒寫呼叫端收到後怎麼辦 | 新功能 | Vue／Nuxt | review agent | 否 |
| 實作說明留著過期的數量與行數估計 | 新功能 | Vue／Nuxt | review agent | 否 |
| 設定表的欄位只有測試在讀，產品 code 用不到 | 新功能 | Vue／Nuxt | review agent | 否 |
| 同一個圖示在別處代表另一個功能，說明沒交代 | 新功能 | Vue／Nuxt | review agent | 否 |
| 修正時新寫的說明與 code 實際行為不符 | 新功能 | Vue／Nuxt | review agent | 否 |
| 因專案的刻度規則改了設計稿的尺寸，文件仍寫設計稿的值；實作時沒有先停下來問 | 切版 | Vue／Nuxt | review agent、E2E、切版比對 | 否 |
| 文件寫的測試涵蓋範圍比實際多 | 切版 | Vue／Nuxt | review agent | 否 |
| 按下樣式的文字顏色靠滑過樣式帶，沒有自己宣告 | 切版 | Vue／Nuxt | review agent | 否 |
| 說明用全稱語氣（「整個專案沒有」）說太滿，實際有反例 | 切版 | Vue／Nuxt | review agent | 否 |
| 事件接線沒有從子元件觸發的測試，接錯不會紅 | 切版 | Vue／Nuxt | review agent | 是（測試） |
| 圖示可見大小、字距與設計稿實際呈現不同，決定維持並列入差異表 | 切版 | Vue／Nuxt | 切版比對 | 否 |
| 兩支元件各有一份幾乎相同的開合邏輯（按鍵、換頁、裝置變更、事件掛卸） | 新功能 | Vue／Nuxt | review agent | 否 |
| 同類元素的內距與前一條任務不同、長文字會換行，說明沒寫 | 新功能 | Vue／Nuxt | review agent | 否 |
| 註解後半在複述 code | 新功能 | Vue／Nuxt | review agent | 否 |
| review agent 跑單支測試時，套件管理工具因已裝套件落後鎖定檔而自動安裝了一次 | 新功能 | Vue／Nuxt | review agent | 否 |
| 用鍵盤觸發按鈕後按鈕隨面板藏起，焦點沒有還給開合按鈕（規格沒定，不做） | 切版 | Vue／Nuxt | review agent | 否 |
| 可點高度照設計稿偏小（規格沒定可點範圍，不做） | 切版 | Vue／Nuxt | 實作 agent | 否 |
| 設計稿的按下樣式被自己後面的滑過樣式蓋掉，實際呈現與寫明的意圖不同 | 切版 | Vue／Nuxt | 切版比對 | 否 |
| 字比設計稿低約 1px，原因是字型順位不同 | 切版 | Vue／Nuxt | 切版比對 | 否 |
| 長文字在窄寬度貼到相鄰元素並出現橫向捲軸；規格沒定義長度上限 | 切版 | Vue／Nuxt | 走查 | 是（E2E） |
| 浮層沒有鋪滿畫面；兩份設計稿的排法不同，只照了其中一份 | 切版 | Vue／Nuxt | 使用者 | 是（E2E） |
| 鎖頁面捲動直接改元素樣式，沒用專案既有的寫法 | 切版 | Vue／Nuxt | review agent | 否 |
| 浮層鋪滿後，鍵盤 Tab 會走到被蓋住的內容（不處理，寫進 PR） | 切版 | Vue／Nuxt | review agent | 是（E2E） |
| 鎖捲動在舊版行動瀏覽器是否有效，沒有實機可驗 | 切版 | Vue／Nuxt | review agent | 否 |
| 連結指向另一個專案不存在的頁面；規格寫的網址沒有對那個專案的頁面檔核對 | 新功能 | Vue／Nuxt | PR 自動審查 | 否 |
| 組網址的函式在環境設定缺值時丟錯，整頁壞掉 | 新功能 | Vue／Nuxt | PR 自動審查 | 是（單元測試） |
| 長文字的斷行只驗了中文，沒有空白的長英文字串超出容器 | 切版 | Vue／Nuxt | PR review | 是（E2E） |
