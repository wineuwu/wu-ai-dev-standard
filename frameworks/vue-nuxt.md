# Vue／Nuxt 專屬寫法

> `engineering-style.md` 的框架附錄，只在 repo 用 Vue 或 Nuxt 時載入。通用規則在主檔，這裡只放框架 API 名字與寫法。

## 元件

- **Props**：用 `defineProps<{...}>()` 泛型寫法；需要預設值才用 `withDefaults`。
- **Emits**：用 `defineEmits<{ (e: 'xxx', payload): void }>()` 簽章寫法。
- **樣式**：全用 Tailwind utility 與專案 token；`<style scoped>` 空殼不留。裝飾差異（第一個／最後一個、分隔符）用 Tailwind variant。
- **區塊順序**：`<script setup>` 在前，`<template>` 在後。
- **模板**：不連寫多組 `v-if` 讓 `v-else` 配對要用猜的。
- **Nuxt 元件檔名**：用資料夾當前綴。
- **大型頁面元件**：設定表與 pure function 抽到同層的 `.ts`。

## Composable

- 放哪：Nuxt 放 `composables/` 自動 import；Vite SPA 放專案既有的 compose 目錄。
- 生命週期清理寫在 composable 內（`onUnmounted` 解除 observer）。
- 回傳攤開的 ref 與方法組成的物件。
- 先找再寫時，框架內建要查 `useCookie`、`useHead`、`useRoute`、device 判斷。

## Store（Pinia）

- 一律 setup store：`defineStore('xxxStore', () => { ... return { ... } })`；store 名＝檔名＝`xxxStore`。
- 常數與型別跟著 store 匯出（如 `CATEGORY_INFO`、分類型別）。
- 元件取值用 `storeToRefs` 解構，不逐個 `computed(() => store.x)`。
- 需要雙向綁定 store 欄位時用 `computed({ get, set })` 代理，set 走 store 的 setter 或 action。
- store 的 action 變多時，依職責拆成同目錄下的 composables（如 `useListApiActions`、`useListUrlActions`），store 本體只組合。
- 反模式：store 裡 `router.push`。

## Nuxt

- 優先框架內建：`useHead`、`NuxtLink`、`definePageMeta`、`useRoute`、auto-import 能做的不手刻，不直接操作 DOM。
- 不留全域副作用：layout 與頁面不宣告 `body` 這類全域樣式；頻道專屬 body 樣式用 `useHead` bodyAttrs。
- SSR 首屏資料：有的 repo 在 middleware 抓，有的在入口頁 `useAsyncData`；同一 repo 只用一種。
- 從 `runtimeConfig` 取出的 URL 也 UPPER_SNAKE。
- API 呼叫位置的一種既有封裝是 store 內 `$fetch`。
- SSR 不該有的 client-only 計算。

## 樣式

- Tailwind token 產生器：設計稿尺寸批次產 utility 放 `tailwind.config`，不逐處寫 arbitrary 值。
- 樣式只用 repo 斷點前綴與 token；同組 utility 重複三次以上才抽。

## 反覆出現的錯

- `watch` 包在 `onMounted` 裡（不需要）。
- Web／M 版兩份幾乎相同的 `<script>`。
- 父子各掛一個 watch 對同一條件打同一支 API。

## 不一致處與統一方向

| 主題 | 較早做法 | 較新做法 | 處理 |
|---|---|---|---|
| 取 store | 逐個 `computed` | `storeToRefs` | 統一為 `storeToRefs` |
| props 預設 | options 物件 | `withDefaults` | 統一為 `withDefaults` |
| SFC 順序 | template 在前 | script 在前 | 統一為 script 在前 |
| `$` 前綴 | 各 repo 不同 | 各 repo 不同 | 不統一，跟 repo |

## review 加查

- `v-html` 有沒有接未轉義的使用者輸入。
- `<style scoped>` 空殼。
- `v-if`／`v-else` 配對一眼看得出。
- 多餘的 watch／computed；`watch` 包在 `onMounted` 裡。
- 元件取 store 有沒有用 `storeToRefs`；store 內有沒有 `router.push`。
- 同組 Tailwind utility 重複三次以上才抽；斷點只用 repo 前綴。
- 同一斷點前綴下 `hidden` 之後的其他 utility（`m:hidden m:h-[40px]`）是死 class，刪。
