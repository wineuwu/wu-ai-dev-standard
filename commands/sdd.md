---
description: 載入 SDD 工作紀律（大綱 → 提案 → 實作迴圈 → 歸檔）
---

請讀下列三份檔案並照著做，使用者會用「大綱」「提案」「實作」「歸檔」四個詞告訴你現在做哪一階段：

- @/Users/winnie/dev-standards/sdd/workflow.md
- @/Users/winnie/dev-standards/sdd/impl-loop.md
- @/Users/winnie/dev-standards/code-review-checklist.md

實作風格規則在 @/Users/winnie/dev-standards/engineering-style.md。

框架附錄按需載入：用 `git rev-parse --show-toplevel` 找到 repo 後看 package.json 的 dependencies，有 `vue` 或 `nuxt` 就再讀 /Users/winnie/dev-standards/frameworks/vue-nuxt.md；沒有對應附錄的框架就不讀、不猜。派實作與 review agent 時，附錄路徑一併貼進 prompt。
