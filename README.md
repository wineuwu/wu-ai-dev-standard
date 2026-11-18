# dev-standards

個人開發規範，套用在所有專案。不放任何專案的網址、帳號、憑證、環境變數值或內部路徑。

| 檔案 | 用途 |
|---|---|
| `engineering-style.md` | 實作風格：跟隨 repo 慣例、Table-driven UI、pure function 優先與測試先行 |
| `code-review-checklist.md` | review 環節逐條對照用 |
| `frameworks/<框架>.md` | 框架專屬寫法與 review 加查項；`/sdd` 依 repo 的 package.json 按需載入，目前有 `vue-nuxt.md` |
| `sdd/workflow.md` | 流程：實作大綱 → 逐則任務 → 實作迴圈（實作 / 守門 / review / 修正）→ 歸檔 |
| `sdd/impl-loop.md` | 實作迴圈細則：誰做、誰審、審什麼、修幾輪 |
| `sdd/templates/` | 規格、任務、issue 範本 |
| `SKILL.md` | `/sdd` 指令本體；把 repo 連結到 `~/.claude/skills/sdd` 即生效 |

## 安裝

clone 到任何位置都可以，路徑由 skill 機制在執行時自動帶入。

```
git clone https://gitea.housefun.com.tw/G8451/dev-standards.git
mkdir -p ~/.claude/skills
ln -s "$(pwd)/dev-standards" ~/.claude/skills/sdd
```

之後在任何 repo 打 `/sdd` 就會載入。要讓所有對話都套用實作風格，在全域 CLAUDE.md 加一行 `@<clone 位置>/engineering-style.md`。
