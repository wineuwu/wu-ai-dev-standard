# dev-standards

個人開發規範，套用在所有專案。不放任何專案的網址、帳號、憑證、環境變數值或內部路徑。

| 檔案 | 用途 |
|---|---|
| `engineering-style.md` | 實作風格：跟隨 repo 慣例、Table-driven UI、pure function 優先與測試先行 |
| `code-review-checklist.md` | review 環節逐條對照用 |
| `frameworks/<框架>.md` | 框架專屬寫法與 review 加查項；`/sdd` 依 repo 的 package.json 按需載入，目前有 `vue-nuxt.md` |
| `sdd/workflow.md` | 流程：大綱 → 提案 → 實作 → 歸檔 |
| `sdd/impl-loop.md` | 實作迴圈細則：誰做、誰審、審什麼、修幾輪、何時停下來等使用者（依則的類型而不同） |
| `sdd/templates/` | 規格、任務、PR 描述範本 |
| `review-log.md` | 各則歸檔時累積的通用問題紀錄：哪類錯、哪道檢查抓到；不帶專案背景 |
| `SKILL.md` | `/sdd` 指令本體；把 repo 連結到 `~/.claude/skills/sdd` 即生效 |
| `skills/explain-diff-html/` | `/explain-diff-html` 指令：把 diff、分支或 PR 寫成單一 HTML 解說頁（背景、直覺、code 導覽、測驗），開啟後會問看完要不要刪；與 `/sdd` 無關，各自連結 |

## 安裝

clone 到任何位置都可以，路徑由 skill 機制在執行時自動帶入。

```
git clone <這個 repo 的網址>
mkdir -p ~/.claude/skills
ln -s "$(pwd)/dev-standards" ~/.claude/skills/sdd
ln -s "$(pwd)/dev-standards/skills/explain-diff-html" ~/.claude/skills/explain-diff-html
```

之後在任何 repo 打 `/sdd` 就會載入。要讓所有對話都套用實作風格，在全域 CLAUDE.md 加一行 `@<clone 位置>/engineering-style.md`。
