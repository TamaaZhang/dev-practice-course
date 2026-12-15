# 從 AI 工具到效率系統：教學網站（初階）

GitHub Pages 靜態網站，放學員看的操作說明。網址：<https://tamaazhang.github.io/dev-practice-course/>

| 檔案 | 內容 |
|---|---|
| `index.html` | 首頁：課前準備、三個階段、補充 |
| `stage0.html` | 課前準備 |
| `stage1.html` | 階段一：建立 QS 單元 |
| `stage2.html` | 階段二：Sheet 版（準備、查詢、登入、新增修改刪除、自我練習） |
| `stage3.html` | 階段三：改接 QS |
| `stage4.html` | 補充：軟體開發不只有寫程式 |
| `adv0.html`～`adv4.html` | 進階：個人工作檯 |
| `adv5.html` | 進階結尾驗收：團體訂餐登記（題目包 `訂餐系統.zip` 由講師發） |

## 怎麼改

`stage*.html` 是產生出來的，**不要直接改**：

1. 改 `src/stage*.html`（每個 `<section>` 是一個步驟，`data-min` 是預計分鐘數）。共用的版面、樣式、程式在 `src/layout.html`（樣式參考 Google Codelabs：左右方向鍵換頁、切頁滑動）。
2. 執行 `node build.mjs`。
3. commit、push，大約 1 分鐘後網站更新。

這個 repo 是**公開**的：不要放密碼、通行碼、QS 安裝檔或授權。
