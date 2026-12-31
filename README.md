# dev-standards

個人開發規範，套用在所有專案。不放任何專案的網址、帳號、憑證、環境變數值或內部路徑。

| 檔案 | 用途 |
|---|---|
| `engineering-style.md` | 實作風格：跟隨 repo 慣例、Table-driven UI、pure function 優先與測試先行 |
| `code-review-checklist.md` | review 環節逐條對照用 |
| `frameworks/<框架>.md` | 框架專屬寫法與 review 加查項；`/sdd` 依 repo 的 package.json 按需載入，目前有 `vue-nuxt.md` |
| `sdd/workflow.md` | 流程：大綱 → 提案 → 實作 → 歸檔 |
| `sdd/impl-loop.md` | 實作迴圈細則：誰做、誰審、審什麼、修幾輪、何時停下來等使用者（依則的類型而不同）、哪些檢查可依規格省略、何時 commit、核對後要改怎麼走 |
| `sdd/templates/` | 規格、任務、PR 描述範本 |
| `review-log.md` | 各則歸檔時累積的通用問題紀錄：哪類錯、哪道檢查抓到；不帶專案背景。`/review-pr` 也會附加 |
| `SKILL.md` | `/sdd` 指令本體；把 repo 連結到 `~/.claude/skills/sdd` 即生效 |
| `skills/explain-diff-html/` | `/explain-diff-html` 指令：把 diff、分支或 PR 寫成單一 HTML 解說頁（背景、直覺、code 導覽、測驗），開啟後會問看完要不要刪；與 `/sdd` 無關，各自連結 |
| `skills/review-pr/` | `/review-pr` 指令：審別人開的 PR、擬留言草稿；檢查項目沿用 `code-review-checklist.md`，分級比實作迴圈的 review 寬 |

## 安裝

clone 到任何位置都可以，路徑由 skill 機制在執行時自動帶入。

Claude Code 把 `~/.claude/skills/` 底下每個資料夾當成一支指令，讀裡面的 `SKILL.md`。這個 repo 用 symlink（只記著實際位置的捷徑）接過去，不複製檔案：repo 根目錄是 `/sdd`，`skills/<名稱>/` 各是一支獨立指令，每支各連一條。

```
git clone <這個 repo 的網址>
mkdir -p ~/.claude/skills
ln -s "$(pwd)/dev-standards" ~/.claude/skills/sdd
ln -s "$(pwd)/dev-standards/skills/explain-diff-html" ~/.claude/skills/explain-diff-html
ln -s "$(pwd)/dev-standards/skills/review-pr" ~/.claude/skills/review-pr
```

之後在任何 repo 打 `/sdd`、`/explain-diff-html` 或 `/review-pr` 就會載入。要讓所有對話都套用實作風格，在全域 CLAUDE.md 加一行 `@<clone 位置>/engineering-style.md`。

- 確認有沒有接上：`ls -l ~/.claude/skills`，每條連結後面會列出它指到的位置。
- 改 repo 裡的檔案直接生效，不用重新連結。
- 連結在 repo 之外、不進版控，換電腦要重跑上面的 `ln -s`。

### 指令的來源

- `explain-diff-html`：改自 Geoffrey Litt 公開的 gist <https://gist.github.com/geoffreylitt/a29df1b5f9865506e8952488eac3d524>。四段結構與圖解規則照原文，Format 段另有自己的調整（輸出語言、存檔位置、看完詢問刪除）。

### 新增一支指令

1. 建 `skills/<名稱>/SKILL.md`。開頭 frontmatter（檔案最上方用 `---` 夾起來的設定）的 `name` 是指令名稱，`description` 寫什麼時候該用。
2. 在 repo 根目錄跑 `ln -s "$(pwd)/skills/<名稱>" ~/.claude/skills/<名稱>`。
3. 上方檔案表格補一列，安裝指令補一行。
