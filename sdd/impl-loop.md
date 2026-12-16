# 實作迴圈

> 每條任務跑一輪。角色分工：實作 agent 做、review agent 審、同一個做的修、主 agent 親自跑守門。
> 兩支 agent 都不帶 session 的記憶與 hook，所以「實作 code 模式」「review 前提」要原文貼進 prompt。

## 一輪的步驟

1. **實作說明**：派實作 agent 之前，主 agent 在該則資料夾的 `實作說明.md` 加一節，標題寫這條任務。內容四件事：程式怎麼寫（動哪些檔、各自負責什麼、函式誰呼叫誰）、版怎麼切（拆成哪些元件、手機與桌機怎麼分；動到畫面才寫）、資料怎麼設計（從哪來、長什麼樣子、放哪一層、從 API 到畫面經過哪些轉換）、為什麼這樣決定（每個決定寫：先看了什麼、考慮過哪些做法與取捨、這個做法的弱點）。寫完停下來，使用者回「繼續」才往下。這份檔是給使用者看的工作檔，不進 repo、不進 PR。
2. **實作**：派實作 agent（model `opus`）。prompt 內容：該則 `規格.md` 全文、`任務.md` 這一條、`實作說明.md` 這一節原文、repo 的 AGENTS.md／README 路徑、`engineering-style.md` 路徑、repo 有框架附錄時加 `frameworks/<框架>.md` 路徑、下方「實作 code 模式」全文。要求回報改了哪些檔、跑了哪些守門指令、測試結果。
3. **守門**：主 agent 自己跑一次守門指令，不採信實作 agent 的回報。全綠才派 review；有紅的退回同一個實作 agent 修。repo 缺哪些指令（如沒有 typecheck）在回報裡照實列，不默默略過。
4. **review**：派 review agent（model `opus`）。只讀 code 不跑指令。prompt 內容：該則 `規格.md` 全文、`code-review-checklist.md` 全文、`engineering-style.md` 路徑、repo 有框架附錄時加附錄路徑、主 agent 跑的 `git log --oneline <base>..HEAD` 結果、下方「review 前提」全文。
5. **修正**：有必修項目時，用 SendMessage 讓**同一個**實作 agent 修（延續 context），opus 再審一次。最多一輪，還不過就停下來給使用者決定。
6. **E2E 驗收**（任務標「介面邏輯」才做）：守門全綠後派 E2E 驗收員（model `opus`），與 review 並行。prompt 內容：該則 `規格.md` 全文、`任務.md` 這一條與驗收條件、使用者給的 dev server 網址、下方「E2E 驗收員」全文。有失敗項目時與 review 必修一起退回同一個實作 agent 修，修完重跑失敗的那幾條。
7. **回報**：給使用者改了哪些檔、review 結論、守門指令結果、E2E 每條驗收條件的通過／失敗。等使用者核對後才勾 `任務.md`，勾完再看一眼確認真的改到了。

切版任務另派「切版比對員」（model `opus`）：用無頭瀏覽器實測量數值對設計稿（手機與桌機），與 code review 分開跑。

有畫面差異的任務：派實作 agent 前，主 agent 先拍改動前的截圖；改完用同寬度、同情境再拍一張。兩張存在該則資料夾的 `screenshots/`，產 PR 描述時成對附上。全新畫面沒有改動前可拍，只拍改動後。

## E2E 驗收員（貼進 agent 的 prompt）

- 用 Playwright 把 `任務.md` 這一條的驗收條件逐條走一遍，一條驗收條件一個 test；只驗規格寫的，不自己加情境。
- Playwright 裝在 scratchpad，不進 repo、不改 repo 的 package.json。
- dev server 由使用者開，prompt 裡給的網址直接用；不自己起 server、不改 port、不改產品 code 來配合測試。
- 腳本放 `<工作目錄>/<短名稱>/e2e/`，跟著該則資料夾歸檔；跑完關掉自己開的瀏覽器。
- 回報每條驗收條件的通過／失敗、失敗那條的實際畫面與截圖路徑；失敗不自己修 code，交回主 agent。

## 實作 code 模式（貼進實作 agent 的 prompt）

寫每一段 code 前照 `engineering-style.md` 的順序：先找再寫（repo 既有、框架內建、已安裝套件）→ 先寫設定表 → 邏輯寫成 pure function → 測試先行 → 串接狀態層與元件 → 收尾（失敗路徑、取消請求）。測試先行的空值 case 照規格「API 可能缺值的欄位」逐欄寫；pure function 測試跑綠才接進狀態層或元件，狀態層與元件不先寫測試。

實作標準（違反列必修）。寫法規則全在 `engineering-style.md` 與框架附錄，這裡只列流程專屬的：

- 只動該則任務的檔。要動共用檔（共用狀態層、全站 CSS、其他頻道 layout）先停下來說明為什麼非動不可、會影響哪些頁。改了共用元件或 export 的契約（props、emit、回傳欄位、參數）時，grep 全部呼叫端一併改，並在回報列出。
- 照實作說明的檔案切法、元件切法、資料設計做；做不到或發現說明有錯，停下來回報，不自己換做法。說明可行但有更好的做法時，也停下來提出，寫明兩種做法的差別，由使用者討論後決定。
- 示例網址、文案、欄位名照規格，不自己編。
- 規格的範例與規則條文不一致時，照規則條文做，不照範例；回報時指出哪句範例要改。
- 讀既有 code 時以程式邏輯、呼叫端與型別為準，註解只當線索；不一致時相信 code 並回報。
- 一件事一筆 commit，`type(scope): 標題` ＋ body 寫原因；純結構改動（搬檔、改名、刪註解）與行為改動分開兩筆；不夾帶任務外的修正。

## review 前提（貼進 review agent 的 prompt）

- 先讀整份規格當對照。問題只列在這次的 diff（`git diff` 加新增檔）內，不審既有檔；但 diff 新增或改動的 props、emit、export 契約，以及寫入共用狀態的非同步回應，要追到 diff 外的呼叫端、接收端與該 repo 的導航取消機制，漏改的呼叫端與沒接上的接收端列必修。
- 以 code 為準、註解只當線索。
- 照 `code-review-checklist.md` 逐節查，輸出格式照該檔開頭。
- 事實錯、違反 `engineering-style.md`、框架附錄、本檔實作標準是必修；可讀性是建議；不稱讚、不總結。
- 每條必修多標一欄「可機械化」：lint／測試／架構限制／否。標的是這類錯能不能靠工具在提交前擋下，不是這次怎麼修。

## 守門指令

照 repo 的 package.json scripts：lint、lint:css、test、typecheck 有哪個跑哪個。主 agent 與實作 agent 回報時都附指令與結果，失敗就照實說，不說「大致通過」。
