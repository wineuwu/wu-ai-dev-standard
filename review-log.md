# Review Log

> 各則歸檔時附加，寫法見 `sdd/workflow.md` 階段四。一行一項，不帶專案背景。

| 錯誤類型 | 任務類型 | 框架 | 誰抓到 | 可機械化 |
|---|---|---|---|---|
| 層級專用的 class 寫在不屬於該層級的小元件；照抄既有檔案的寫法，沒有對規範 | 切版 | Vue／Nuxt | review agent | 是（lint） |
| 同一段事件處理與註解在相鄰兩支元件各寫一份 | 切版 | Vue／Nuxt | review agent | 否 |
| 註解描述的行為與函式實際行為相反 | 新功能 | Vue／Nuxt | review agent | 否 |
| 註解寫的理由與事實不符（說某欄位帶函式，實際沒有） | 新功能 | Vue／Nuxt | review agent | 否 |
| 只有同檔內部用到的函式多加了 export | 新功能 | Vue／Nuxt | review agent | 否 |
| 註解的結論少了成立的前提 | 新功能 | Vue／Nuxt | review agent | 否 |
