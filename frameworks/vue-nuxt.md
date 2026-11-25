# Vue／Nuxt 專屬寫法

> `engineering-style.md` 的框架附錄，只在 repo 用 Vue 或 Nuxt 時載入。通用規則在主檔，這裡只放框架 API 名字與寫法。

## 元件

- **Props**：用 `defineProps<{...}>()` 泛型寫法；需要預設值才用 `withDefaults`。承接整包物件、不想多餘屬性落到根元素的元件加 `defineOptions({ inheritAttrs: false })`。
- **Emits**：用 `defineEmits<{ (e: 'xxx', payload): void }>()` 簽章寫法。
- **樣式**：全用 Tailwind utility 與專案 token；`<style scoped>` 空殼不留；同組 utility 重複三次以上才抽。
- **模板**：不連寫多組 `v-if` 讓 `v-else` 配對要用猜的。

## Composable

- 放哪：Nuxt 放 `composables/` 自動 import；Vite SPA 放專案既有的 compose 目錄。
- 先找再寫時，框架內建要查 `useCookie`、`useHead`、`useRoute`、device 判斷。

## Store（Pinia）

- 一律 setup store：`defineStore('xxxStore', () => { ... return { ... } })`；store 名＝檔名＝`xxxStore`。
- 元件取值用 `storeToRefs` 解構，不逐個 `computed(() => store.x)`。
- 需要雙向綁定 store 欄位時用 `computed({ get, set })` 代理，set 走 store 的 setter 或 action。

## Nuxt

- 優先框架內建：`useHead`、`NuxtLink`、`definePageMeta`、`useRoute`、auto-import 能做的不手刻，不直接操作 DOM。
- 頻道專屬 body 樣式用 `useHead` bodyAttrs，layout 與頁面不宣告全域樣式。
- 頁面 middleware 在同頁只換 hash 或 query 時也會重跑；先比 `to.path` 與已載入的 id，相同就直接 return。
- SSR 首屏資料照 repo 慣例在 middleware 或入口頁 `useAsyncData` 抓；首屏請求依賴的狀態（登入 token、選項清單）要在同一條鏈裡先還原再打，不能假設 layout 已經先跑。

## review 加查

- `v-html` 有沒有接未轉義的使用者輸入。
- `<style scoped>` 空殼；`watch` 包在 `onMounted` 裡。
- `v-if`／`v-else` 配對一眼看得出。
- 元件取 store 有沒有用 `storeToRefs`。
- 同一斷點前綴下 `hidden` 之後的其他 utility（`m:hidden m:h-[40px]`）是死 class，刪。
