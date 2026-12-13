# 以後怎麼更新手冊網站

這份文件寫給你自己看的（不會出現在網站上），記錄新增／修改手冊、拍截圖、部署的完整流程。

網站現況：
- 這個資料夾（`/Users/andy/BeeCount-Website`）是你 fork 出來的 `asdfgh282812/BeeCount-Website`，`origin` 指向你的 fork，`upstream` 指向原作者 `TNT-Likely/BeeCount-Website`。平常只 push `origin`，不要 push `upstream`。
- 正式網址：https://tallycheck-manual.pages.dev（Cloudflare Pages，專案名稱 `tallycheck-manual`）。
- 部署方式是 `wrangler pages deploy` **直接上傳 build 產物**，不是 git push 自動部署。改完文件一定要手動重新 build + deploy，只 `git push` 網站不會更新。
- 網站只有繁體中文一種語言（台灣用語）。原本上游的英文站、捐贈頁、行銷首頁、RAG 文件索引都已移除。

## 一、資料夾結構

手冊內容全部在 `docs/`，仿 Moze 手冊的任務導向編排，App 與 Web 的操作寫在同一頁，用 `📱 App`、`💻 Web` 標示差異：

| 資料夾 | 章節 | 內容 |
|---|---|---|
| `docs/intro.md` | 歡迎使用 | 手冊怎麼讀（路徑固定，見下方） |
| `preface/` | 前言 | 安裝與登入、教學指引、功能說明與新功能 |
| `prepare/` | 準備 | 帳本、帳戶、資產總覽、分類、標籤、專案、預算、多幣種 |
| `record/` | 記帳 | 記第一筆、欄位、轉帳、週期、分期、拆帳退款、借還款、範本、附件、搜尋、AI、自動記帳、快速入口 |
| `credit-card/` | 信用卡 | 設定、繳款、帳單與提醒、紅利回饋、刷卡建議 |
| `invest/` | 投資 | 股票持股、定期定額、股利與已實現損益 |
| `analysis/` | 分析 | 統計報表、日曆、比較報表（僅 Web）、年度回顧 |
| `farm/` | 農場 | 記帳連動、種植、季節天氣、商店市場、社交與設定（不公開數值與詳細算法） |
| `reconciliation/` | 對帳 | 對帳模式、餘額調整 |
| `sync/` | 同步與帳號 | 雲同步、授權金鑰、Web 版、共享帳本、裝置與安全、其他備份 |
| `more/` | 其他設定 | 外觀、匯入匯出、通知、資料清理、MCP |
| `faq.md`、`changelog.md` | 常見問題、更新紀錄 | 路徑固定 |
| `src/pages/privacy.md` | 隱私權政策 | 路徑 `/privacy` 固定 |

**四個路徑不能改名**：`/docs/intro`、`/docs/faq`、`/docs/changelog`、`/privacy`。App 的「使用說明」WebView 會用內嵌模式（`?embed=1&theme=…&primary=…`）開啟它們。內嵌邏輯在 `docusaurus.config.ts` 的 `beeEmbedPlugin` 與 `src/css/custom.css`，不要刪。

側邊欄是依資料夾自動產生的（`sidebars.ts`）：
- 章節名稱與順序在各資料夾的 `_category_.json`。
- 頁面順序與側邊欄短標題在各頁 frontmatter 的 `sidebar_position`、`sidebar_label`。

## 二、改文字、新增一頁

每頁 frontmatter：

```markdown
---
sidebar_position: 3
sidebar_label: 轉帳
title: 轉帳
description: 一句話摘要
---
```

內文從 `##` 開始（H1 由 `title` 產生）。建議結構：開頭情境 → 平台標示 → 為什麼這樣設計 → 怎麼操作 → 注意事項 → 相關頁面。整頁屬於進階功能時，在 `title` 與 `sidebar_label` 都加 🔖；只有部分操作屬於進階時，在對應的小節標題或操作名稱加 🔖。既有小節補標時，用 `{#原本的錨點}` 保留原連結，避免加上符號後自動產生的錨點改變。

新增一頁：在對應章節資料夾新增 `.md`，設好 `sidebar_position` 即可，不用改 `sidebars.ts`。頁面之間用相對連結，例如 `[帳戶](../prepare/account.md)`；連到小節用 `#錨點`。連結或錨點錯了，`pnpm build` 會報錯並指出是哪一頁。

寫作約定：全部繁體中文與台灣用語（設定、預設、資料、軟體、點選、登入、伺服器、匯入／匯出、儲存…），不要出現簡體字；範例資料一律虛構；不寫伺服器架設、管理員後台、私有網域與帳密。

**手冊的資料來源**：App 的 `docs/changes/` 與 `lib/l10n/app_zh_TW.arb`（畫面實際用詞）、Cloud 的 `docs/` 與 `frontend/`。畫面文字以原始碼為準，不要憑印象寫按鈕名稱。

## 三、截圖

圖檔放 `static/img/<章節>/<頁面>-<序號>.png`，Markdown 這樣引用：

```markdown
![「我的 → 授權金鑰」頁，顯示到期日](/img/sync/license-2.png)
```

**圖片檔不存在時 `pnpm build` 會直接失敗**（`docusaurus.config.ts` 已設為嚴格模式），所以引用了圖就一定要有檔案。

### 截圖工具

可重複使用的截圖工具存在 `/Users/andy/BeeCount-manual-tools/`（不在這個 repo 裡，因為裡面有示範用的帳密）：

- `demo/`：乾淨的示範環境（http://localhost:8081，全新 SQLite、虛構資料，不碰你平常用的 8080）。`README.md` 有啟動、停止、重置、帳密位置；`reset.sh` 一鍵重灌；`seed.py` 是種子腳本。
- `webshots/`：用 Chrome 無頭模式（puppeteer-core）批次拍 Web 畫面的腳本，`lib.mjs` 是共用登入。重拍某一批就重跑對應的 `.mjs`。
- `sim/`：iOS 模擬器「TallyCheck Manual」的操作說明。App 登入帳好嗎 Cloud 只剩 SSO，示範站沒有 SSO，所以用 `sso_shim.py`（8082 埠代理）加 `login_deeplink.sh` 的深連結繞過；說明在 `sim/README.md`。
- `shots400/`：4.0 各章的拍攝清單，每張圖的檔名、平台、操作路徑與畫面要求。

### 4.0 重拍進度

4.0 的介面與品牌已改版，所有引用截圖都要重新拍攝，檔名沿用。完整清單在 `/Users/andy/BeeCount-manual-tools/shots400/`，分成 preface、prepare-more、record、finance、sync、farm 六組。新增畫面的圖檔尚未完成前，嚴格建置會失敗，不能先部署缺圖版本。

### 假 AI 服務商（拍 AI 畫面用）

`/Users/andy/BeeCount-manual-tools/mockai/server.py` 是只在本機 127.0.0.1:8090 監聽的 OpenAI 相容假服務商：`cd mockai && python3 server.py`。App 的「我的 → 智慧記帳 → AI 服務管理 → 服務商管理」新增一個 OpenAI 體系服務商，Base URL 填 `http://localhost:8090/v1`、API Key 隨便填、三個模型隨便填，再到「能力綁定」三項都選它即可（Web 的 ⌘K 記帳走 Cloud，同樣會打到這個服務商）。查帳的回答數字取自 App 傳來的真實查詢結果，記帳／語音／圖片辨識則是依輸入文字回固定的帳單 JSON；`mock.log` 記每個請求。拍完請把能力綁定改回原本的服務商並刪掉這個服務商。拍照／相簿測試用的虛構收據在 `mockai/media/receipt.jpg`（`xcrun simctl addmedia <udid> receipt.jpg`）。

### 截圖前的注意

- 4.0 使用獨立模擬器「TallyCheck Manual」，UDID 在 `sim/udid400.txt`，App 備份為 `sim/Runner400.app`，截圖工具為 `sim/snap400.sh [章節/檔名.png]`。舊版模擬器與腳本只供歷史參考。
- 示範 Cloud 在 8081，SSO 代理在 8082；不要使用日常環境的 8080。登入前確認代理與示範服務都在執行。
- 新圖不加紅框、圈選或編號。圖片下方需要說明時使用 `*圖中：…*`。

- 手機直式圖在網站上由 `custom.css` 限制高度（最高 620px）並置中加框，原圖直接放 1206x2622 即可，不用自己縮。
- 模擬器操作座標：用 control 工具的完整截圖時，座標 × 0.437 = 裝置點；用小圖估座標很容易偏，點不到時先拍完整截圖再算。輸入中文要走剪貼簿，見 `sim/README.md` 的「補充」。
- 2026-10-10 國慶日會自動套紅色節日主題，已在「我的 → 外觀 → 節日」關掉「節日當天換上節日主題」；之後節日（例如聖誕節）再拍時留意畫面是否變色。

- 一律用示範環境，不要拍你真實的帳本、信用卡與帳密。
- 示範資料的日期是 2026-10-18 灌入的；需要特定日期的畫面（年度回顧提醒卡、節日主題）要模擬日期或等到那天。
- 分類名稱以示範站實際為準（例如「飲食」而不是「餐飲」），文字範例與圖片不一致時以圖片為準修改文字。

## 四、本機預覽、Build、部署

```bash
cd /Users/andy/BeeCount-Website
pnpm start                      # 本機預覽，即時重新載入
pnpm build                      # 建置，連結、錨點、圖片有問題會在這裡失敗
wrangler pages deploy build --project-name tallycheck-manual --branch main
```

- `pnpm build` 約 20 秒。
- 部署完正式網址有時要等 30 秒到 1～2 分鐘才全部生效；急著確認可以用部署時印出的專屬網址（`https://xxxxxxxx.tallycheck-manual.pages.dev`）。
- 畫面和程式碼對不上時，先用 Cmd+Shift+R 強制重新整理排除快取。

## 五、Commit + push（只推自己的 fork）

```bash
git add -A
git commit -m "docs: 說明這次改了什麼"
git push origin main
```

**只推 `origin`，不要推 `upstream`**。

## 六、還沒處理、需要你決定的事

1. **主要使用說明入口已改用新手冊**：App 的 `lib/utils/website_urls.dart` 以 `manualBaseUrl` 組成 `docs()`／`docsEmbed()`，不加 `/en`，`help_center_page.dart` 也已放行手冊網域；Web 的 `AboutDialog.tsx` 使用新手冊的說明與更新紀錄連結。App 的官網與部分 FAQ、更新紀錄、雲同步輔助方法仍使用上游 `baseUrl`；後續若調整這些入口，須逐一確認呼叫位置，不能再把「所有使用說明都仍指向上游」當成現況。
2. **隱私權政策需要你確認**：聯絡方式、帳號刪除方式、AI 金鑰是否加密儲存，以及營運者身分的措辭。目前聯絡窗口寫成「請聯絡提供你帳號的服務營運者」。
3. **想要 git push 自動部署**：到 Cloudflare Dashboard 把 `tallycheck-manual` 改成 Git 整合（需要在網頁上做一次 GitHub App 授權）。

## 快速對照表

| 我想做的事 | 指令／位置 |
|---|---|
| 改文字 | 直接編輯 `docs/<章節>/*.md` |
| 新增一頁 | 在章節資料夾新增 `.md` 並設 `sidebar_position` |
| 加截圖 | 放進 `static/img/<章節>/`，Markdown 用 `![說明](/img/<章節>/檔名.png)` |
| 重拍 Web 截圖 | `/Users/andy/BeeCount-manual-tools/webshots/` 跑對應 `.mjs` |
| 本機預覽 | `pnpm start` |
| 正式部署 | `pnpm build` 然後 `wrangler pages deploy build --project-name tallycheck-manual --branch main` |
| 推送到自己的 fork | `git add -A && git commit -m "..." && git push origin main` |


## 舊版標註工具

`annot/` 保留作為歷史工具；4.0 截圖不再執行 `annotate.py` 或 `apply_captions.py`，避免把舊版紅框和編號加回新版圖片。

### 本次截圖驗收補記

- 4.1.0 的 App AI 記帳卡片已依實際交易／帳本幣別顯示金額（`lib/widgets/ai/bill_card_widget.dart`），不再固定為 `¥`。既有截圖若仍顯示舊符號，屬歷史畫面，後續重拍須以當前版本為準。2026-10-25 本次只更新文字，未重拍圖片。

### 2026-10-27：AI 對話保存與進階記帳截圖

- 已在本機示範環境更新 AI 對話頁、Web 版頁與 4.1.0 更新紀錄，補充最近 20 個對話串、切換／刪除、跨裝置同步及草稿限制。
- App：重拍 `record/ai-chat-2.png`；新增 `ai-chat-history.png`、`ai-chat-delete.png`、`ai-chat-restored.png`。
- Web：重拍 `record/ai-chat-web-1.png`、`sync/web-5.png`；新增 `record/ai-chat-web-history.png`、`ai-chat-web-delete.png`、`ai-advanced-web-split.png`、`ai-advanced-web-recurring.png`。
- 新圖以虛構帳務與示範對話拍攝，透過目前 App／Web 介面呈現；用來說明操作，並非 AI 辨識準確率測試。腳本在本機 `BeeCount-manual-tools/sim/capture410-*.py` 與 `webshots/chat410*.mjs`。
- 本次不部署、不 commit。

### 2026-10-29：裝置內建 AI 的說明與圖片

- 更新 AI 記帳、聊天、自動記帳、快速入口、首次登入引導、FAQ、導覽、更新紀錄與隱私權政策，區分本機辨識、第三方 AI 與一般 Cloud 同步。
- 共 10 張新版圖片：替換 `record/ai-4.png`、`preface/install-login-6.png`；新增本機策略選單、僅本機、本機優先、未支援狀態、本機聊天、本機優先引導，以及 Web 管理頁與展開的策略選單。
- App 圖片由正式 Flutter 元件與隔離示範狀態渲染，沒有 OS 狀態列，不是裝置端截圖或模型準確率驗證。來源在 `sim/ondevice410/capture_test.dart`；重拍時暫放 App 的 `test/` 下執行，完成後移除臨時檔。
- Web 圖片在瀏覽器直接呈現正式 `SettingsAiPage` 與示範 profile，未接觸正式帳號。暫存入口來源在 `webshots/ondevice410/`，原產品目錄的臨時入口已清除。
- 使用虛構資料與無效示範金鑰；本次不部署、不 commit。完整驗證及範圍見 App repo `docs/changes/2026-10-29-on-device-ai-manual.md`。

### 2026-11-04：分期付款編輯（4.1.4）

- 更新 `record/installment.md`：新增「修改這一期與之後各期」「編輯整個計畫」，調整計畫表格與單筆交易的編輯說明（五選一），移除「建立後不能改」提示；更新紀錄新增 4.1.4。
- 圖片：重拍 `record/installment-3.png`（計畫卡新增「編輯」按鈕）；新增 `installment-5.png`（「這一期要怎麼修改？」範圍選單）、`installment-6.png`（編輯表單頂部的範圍提示列）。以 iOS 模擬器（iPhone 18 Pro）截圖，示範分期為臨時寫入的虛構資料，拍完已清除。
- 其餘分期截圖畫面未變，沿用。完整說明見 App repo `docs/changes/2026-11-04-installment-edit.md`。

### 2026-11-05：稱號、支持者禮包與農友互助（4.2.0）

- 補入 17 張示範圖片：`more/badges-*` 共 7 張（App 我的頁首、稱號清單、詳情、農場類別，以及 Web 清單、詳情、頭像選單）；`farm/supporter-gift-*` 共 4 張（App／Web 領取前後）；`farm/help-app-*` 共 5 張（拜訪、照顧、選飼料、數量、休耕活力）；`farm/harvest-app-stored.png` 1 張。
- 圖片分別放入 `more/badges.md`、`farm/bookkeeping.md`、`farm/social.md`、`farm/gameplay.md`，附繁體中文替代文字與圖說。社交頁的拜訪與照顧圖改用新版圖片，舊圖檔保留。
- 全部使用虛構資料。App 圖片由目前正式 Flutter 頁面、選單及農場素材渲染，沒有 OS 狀態列，**不是實機或模擬器截圖，也不是正式服務連線驗證**。Web 在本機瀏覽器呈現正式 React 頁面、AppHeader 與頭像選單，API 回應採隔離示範資料，未使用真實帳號或日常環境。
- App 拍攝來源與紀錄在 `/Users/andy/BeeCount-manual-tools/sim/manual420/`（`capture_test.dart`、`harvest_capture_test.dart`、`manifest.json`）；Web 在 `/Users/andy/BeeCount-manual-tools/webshots/manual420/`。圖片尺寸與 SHA-256 記於 manifest；重拍須暫放對應產品目錄，完成後清除臨時入口。
- 頁首以最終排列為準：頭像在左、問候語與徽章在右，沒有中途加入的目前帳本標籤。補圖完成時未部署、未 commit。
- 2026-11-05 已依使用者要求建置並部署到正式站 `https://tallycheck-manual.pages.dev`，部署網址為 `https://933e9cb1.tallycheck-manual.pages.dev`。正式站四個更新頁面與 17 張新增圖片已逐一核對，內容雜湊皆與本次 build 一致；驗證紀錄在 `webshots/manual420/deployment-qa.json`。本次未 commit、未 push。

### 2026-11-05：方案額度、好好幣商店與購買說明

- 新增 `sync/limits.md` 與 `farm/hh-shop.md`，整理七種名額的基本額度、單價、永久加購上限、共享帳本算法、既有超額保留與支持者到期後的限制。方案頁、帳本、專案、報表、存錢桶、範本、共享帳本、AI、附件及 FAQ 均補上對應說明。
- 數字以 Cloud `src/services/entitlements.py` 的 `KINDS`、App `entitlement_gate.dart` 與 Web `reportEntitlements.ts` 為準。舊變更文件中「報表沒有既有用量保留」已過時：migration 0107 與目前兩端程式都使用已記錄的報表數量保留既有用量；新增仍依實際方案上限。
- 補入 8 張虛構資料示範圖：`farm/hh-shop-*` 5 張（App 商店總覽、名額、確認，以及 Web 名額、確認），`sync/limits-app-*` 3 張（帳本、存錢桶與報表上限提示）。App 以正式 Flutter 元件渲染，不是實機截圖；Web 以正式 React 元件與 AppHeader 在本機隔離瀏覽器呈現，未連接實際帳號或執行扣款。
- 拍攝來源、數量與單價核對紀錄、圖片尺寸與 SHA-256 在 `/Users/andy/BeeCount-manual-tools/sim/limits420/`；Web 拍攝與手冊顯示檢查在 `webshots/limits420/`。產品目錄的臨時入口已清除。
- 已建置並部署到正式手冊，部署網址 `https://795ba387.tallycheck-manual.pages.dev`。19 個更新頁面與 8 張新圖片已從正式網址抓回核對，均與 build 內容一致；桌機 1280px、手機 390px 的新章節與方案頁顯示檢查通過。詳見 `webshots/limits420/manual-qa.json` 與 `deployment-qa.json`。本次未 commit、未 push。


### 2026-11-10：被偷通知的植物明細

- 僅更新 `farm/settings.md`、`farm/social.md` 與 `more/notifications.md` 的被偷通知相關說明：植物名稱與數量、兩小時內合併及同種加總、App 的農場社交入口，以及 Web 只能閱讀通知的差異。另修正相關段落的「一定有補償」與「直接跳轉」措辭。
- 替換 `farm/settings-5.png`；新增 `farm/stolen-app-single.png`、`stolen-app-detail.png`、`stolen-web-detail.png`。不重拍無關畫面、不回填歷史通知。
- 示例內文由目前 Cloud 的 `_stolen_notification_body` 產生，使用虛構作物與數量；App 以目前正式 Flutter 通知元件渲染（1206×2622，沒有 OS 狀態列），不是裝置實拍。Web 以目前正式通知元件在本機隔離瀏覽器開啟清單與詳情後截圖，未連接正式帳號。
- 重拍來源保存在本機 `BeeCount-manual-tools/sim/theft430/` 與 `webshots/theft430/`；產品目錄的臨時入口拍完即移除。本次不部署、不 commit。
- 驗證：完整嚴格建置通過（輸出至獨立目錄，避免與其他進行中的建置共用 `build`）；三頁在 390px／1280px 均無水平溢出，四張圖片載入、頁間錨點與 Web 通知開啟／閱讀／關閉操作通過。紀錄在 `webshots/theft430/manual-qa.json`、`qa.json` 與 `images.json`。

### 2026-11-10：共享帳本分帳與訪客連結截圖（4.3.0）

- 新增 `docs/sync/split-ledger.md` 的 14 張圖片與繁體中文替代文字、圖說，涵蓋 App 成員與分帳開關、記帳、多人付款、交易詳情、債務關係、部分還款、群組統計、訪客連結，以及 Web 成員管理、建立連結密碼、訪客解鎖、暱稱與自訂密碼、明細、變更密碼。
- 示範帳本「週末旅行」、小晴／小宇／小安、`example.com` 帳號、`manual.example` 連結及密碼皆為虛構。共同聚餐 1,200 元，小晴付 800、小宇付 400、三人各分攤 400，未還款時小安應付小晴 400；部分還款畫面填 200，未送出。單一付款人的記帳畫面是切換多人付款前的狀態。
- App 圖片由目前正式 Flutter 頁面與元件配合隔離的記憶體示範資料渲染，1206 × 2622，沒有 OS 狀態列，**不是實機或模擬器截圖，也不代表正式服務連線驗證**。來源與拍攝紀錄在 `/Users/andy/BeeCount-manual-tools/sim/split430/`，拍攝流程 5 項全部通過。
- Web 圖片在本機瀏覽器操作正式 React 元件與訪客頁，API 回應使用隔離的虛構資料，未登入實際帳號、未寫入正式或日常服務。已走過解鎖、暱稱與自訂密碼、明細、詳情、統計、結算、變更密碼等畫面；瀏覽器錯誤及未預期 API 請求皆為零。來源與驗證在 `/Users/andy/BeeCount-manual-tools/webshots/split430/`，`manifest.json` 記錄 14 張引用圖片的尺寸與 SHA-256。
- 網站以一般嚴格建置檢查圖片與連結，再於 390px、1280px 核對所有圖片載入與版面；紀錄在 `manual-qa.json`。產品目錄的臨時拍攝入口用完清除。本次不部署、不 commit、不 push。

### 2026-11-11：發布 4.3.0 手冊與功能覆蓋檢查

- 依使用者要求一併發布目前待提交的手冊文字與圖片：分帳／訪客、智慧加減碼、行事曆活動、種子出售與倉庫分組、大頭菜走勢、買水、被偷通知、瀏覽器通知與拆帳明細費用等。
- 正常 `pnpm build` 通過；已部署正式站 `https://tallycheck-manual.pages.dev`，本次部署網址為 `https://be541de6.tallycheck-manual.pages.dev`。
- 已從正式站逐一下載 22 個異動頁面與 42 張新增／更新圖片，SHA-256 全部與本次 build 相符。驗證來源與紀錄：`/Users/andy/BeeCount-manual-tools/webshots/split430/verify-release.py`、`release-qa.json`、`release-build.log`、`release-deploy.log`。
- 對照 App `2c3dd197` 與 Cloud `44341f3d` 的近期功能，新增根目錄 `MANUAL_TODO.md`，區分尚無教學、只有更新紀錄、文字已寫但缺圖的項目。此清單不進網站；特別記下帳本章舊有的「刪除無法復原」說明需配合 Cloud 回收桶修正。
- 本次提交與推送範圍為手冊專案，僅推送自己的 `origin/main`。App 與 Cloud 專案未修改、未提交、未部署。

### 2026-11-11：補齊待補清單八項與 16 張示範圖片

- 新增 `farm/wishes.md`，包含發布／預扣、單次完整供應補貼、到期退款、App／Web 入口、庫存空間及重新整理；商店、市場、農場總覽、社交、Web 與更新紀錄已連入。
- 補寫帳本刪除與回收桶（修正一律無法復原的舊說明）、股票與股利跨幣別交割、排行榜目前佩戴徽章與新版獎勵級距、AI 獨立 400 字備註、不納入總額的淡灰帳戶金額；FAQ 與相關頁面也補上入口。`MANUAL_TODO.md` 八項標示完成，仍保留原始查證來源與範圍。
- 新增 16 張圖：回收桶／刪除 2、許願 App／Web 4、股票／股利 3、排行榜 1、AI 長備註 1、排除帳戶 1、買水 2、小看門狗 2。名稱、帳本、證券代號 DEMO、價格、交易與庫存皆為虛構；沒有操作正式帳務、實際刪除、購買或呼叫付費 AI。
- App：目前正式 Flutter 頁面與元件配合隔離示範資料渲染，1206×2622，並非實機或模擬器實拍。來源 `/Users/andy/BeeCount-manual-tools/sim/backlog430/capture_test.dart`，4 組拍攝流程全過；小看門狗使用正式場景、氣泡與控制項，示範費用／時間由隔離資料提供，未實際佈置。
- Web：本機瀏覽器操作目前正式 React 許願頁、排行榜、股票交易視窗、AI 草稿與帳戶列，API 回應隔離，未使用真實帳號。來源、`qa.json` 與圖片 `manifest.json` 在 `/Users/andy/BeeCount-manual-tools/webshots/backlog430/`，瀏覽器錯誤與未預期 API 請求皆為零。產品目錄的臨時拍攝檔案用完清除。
- 發布前嚴格建置通過；17 個更新頁面在 390px／1280px 均無水平溢出，16 張新圖載入與尺寸限制、章節連結皆通過，紀錄在 `webshots/backlog430/manual-qa.json`。
- 已部署正式手冊，本次部署網址 `https://7dd07699.tallycheck-manual.pages.dev`；正式站驗證程式與紀錄位於 `webshots/backlog430/verify-release.py`、`release-qa.json`。發布後再提交並推送自己的 `origin/main`；未處理其他專案同期進行的變更。

### 2026-11-11：補齊 4.3.0 更新說明並發布完整手冊

- 對照 App `4c73f863`、Cloud `24ac0965` 的變更紀錄與目前原始碼，將 4.3.0 更新說明整理為四個主題、25 項更新，涵蓋共享分帳、活動、投資、AI 備註、農場、通知、操作改善與安全修正；4.2.2 及更早版本紀錄完整保留。
- 同步修正稱號頁的 39 枚／七類徽章與新稱號慶祝、股利確認入帳日期、捷徑帳戶檢查與文字記帳限制；網站頁尾版本更新為 App 4.3.0。
- 完整 `pnpm build` 與差異檢查通過，更新紀錄的 25 個教學連結與錨點均已核對。使用 `wrangler pages deploy build --project-name tallycheck-manual --branch main --commit-dirty=true` 發布整份手冊，包含既有頁面、圖片與靜態資源。
- 正式網址 `https://tallycheck-manual.pages.dev`；本次部署網址 `https://1f6d5c0a.tallycheck-manual.pages.dev`。已從正式站讀回全部 80 個 HTML 頁面，SHA-256 全部與本次 build 一致；驗證紀錄位於 `/tmp/tallycheck-manual-release-1f6d5c0a.json`。
- 本次依使用者要求部署並 commit 手冊專案，未修改 App 或 Cloud 專案。


### 2026-11-11：分類與標籤搜尋（4.3.0）

- 更新 `prepare/category.md`、`prepare/tag.md`，補 App／Web 管理入口、部分名稱即時篩選、大小寫、清除、無結果、分類種類限制與子分類直接選取；分類管理搜尋時須先清除才能排序。`record/first-record.md` 與 `record/fields.md` 補記帳入口及連結，`changelog.md` 在 4.3.0 合併記錄功能與搜尋框外觀調整。
- 新增 `prepare/category-search.png`：沿用本次功能開發時以正式 Flutter `CategorySelector` 與虛構分類渲染的亮色預覽，780 × 480，沒有 OS 狀態列，並非實機或模擬器截圖。原圖為本機 `compact-search-light.png`；未重拍其他既有圖片。
- 內容依 App `docs/changes/2026-11-11-category-tag-search.md`、`BeeSearchField`、分類與標籤管理頁及 Web 共用元件核對。只更新手冊內容；未部署、未 commit、未 push。
- 驗證：完整 `pnpm build` 通過，五個使用者文件頁面的搜尋段落與連結已核對，新增圖片與建置產物一致；本機瀏覽器 390px 寬下無水平溢出，示意圖正常載入。


### 2026-11-11：發布搜尋與逐筆商家手冊

- 依使用者要求，一併發布本專案目前全部待提交內容：分類／標籤搜尋、較小淡色搜尋框示意圖、記帳教學入口，以及拆帳明細各自商家的操作、清空、舊資料與同步說明；4.3.0 更新紀錄同步更新。
- 完整建置輸出至 `/tmp/tallycheck-manual-search-release-20261111`，避免與其他建置共用產物。已使用 Wrangler 將整份網站部署到正式專案 `tallycheck-manual` 的既有 `main`，共上傳／沿用 1,211 個資源。
- 正式網址 `https://tallycheck-manual.pages.dev`；本次部署網址 `https://0da67b27.tallycheck-manual.pages.dev`。正式站全部 80 個 HTML 頁面及新增搜尋框圖片的 SHA-256 均與本次建置一致（81／81）；瀏覽器也已確認搜尋操作段落與新圖片正常載入。
- 驗證腳本與紀錄：`/tmp/verify_tallycheck_search_release.py`、`/tmp/tallycheck-manual-search-release-0da67b27.json`；建置與部署紀錄為 `/tmp/tallycheck-manual-search-release-build.log`、`/tmp/tallycheck-manual-search-release-deploy.log`。
- 本次於既有 `main` 提交手冊專案全部修改，未建立分支、未 push；未提交或部署 App／Cloud 專案。

### 2026-11-11：農場單次放大鏡

- 補入田地玩法的放大鏡操作與使用條件，商店、季節天氣及4.3.0更新紀錄連到同一小節。依App當前文案說明只能看自己的作物、購買取得、成功消耗一把、關窗即清除預估結果，以及缺水先補水、未來條件仍可能改變收成時間。
- 沿用農場手冊不公開價格、進度門檻數值與計算細節的寫法，不另加含數值的產品截圖。完整實作來源為App repo `docs/changes/2026-11-11-farm-magnifier.md`。
- 完整建置至獨立目錄 `/tmp/tallycheck-manual-magnifier-20261111` 通過；本機瀏覽器確認更新紀錄可連到放大鏡教學，390px寬度無水平溢出、既有圖片沒有載入錯誤。未部署、未commit、未push。

### 2026-11-11：發布放大鏡說明與更新紀錄

- 依使用者明確指示，將上述已驗證的完整建置發布到Cloudflare Pages專案 `tallycheck-manual` 的既有正式分支 `main`；本次上傳87個新資源、沿用1,124個資源。
- 正式網址 `https://tallycheck-manual.pages.dev`；本次部署網址 `https://ff3f07e5.tallycheck-manual.pages.dev`。正式站全部80個HTML頁面讀回的SHA-256均與此次建置相符，瀏覽器也已確認放大鏡小節、頁面錨點、無水平溢出及既有圖片載入正常。
- 部署紀錄 `/tmp/tallycheck-manual-magnifier-20261111-deploy.log`；正式站驗證紀錄 `/tmp/tallycheck-manual-magnifier-ff3f07e5-verify.json`。本次只發布手冊網站，未部署App或Cloud服務，未建立Git分支、未commit、未push。

### 2026-11-11：補齊並發布放大鏡操作圖片

- 依使用者指正，補上 `magnifier-shop.png`、`magnifier-use.png`、`magnifier-result.png` 三張780×1688的操作圖片，分別說明商店購買、自己的田地使用按鈕，以及成功查看後的預估收成時間。田地玩法列出三張圖，商店章節共用購買圖。
- 圖片沿用App正式Flutter頁面／元件與隔離虛構資料的渲染結果，來源為App repo `docs/changes/screenshots/2026-11-11-farm-magnifier/` 的 `shop-light.png`、`plot-before-light.png`、`plot-estimate.png`，重拍入口為 `FARM_CAPTURE_PREVIEWS=1 flutter test test/farm/farm_ui_test.dart --plain-name '放大鏡'`。不是裝置擷取，未包含系統狀態列；圖說已標示來源。依本次截圖要求保留真實介面內容，不遮蔽或改寫畫面數字，正文維持原本概述。
- 圖片來源與SHA-256記於 `/Users/andy/BeeCount-manual-tools/sim/farm-magnifier430/manifest.json`；本機390px與1280px的三張圖片均正常載入、無水平溢出，手機版預覽記於同目錄的 `manual-mobile.png`。
- 完整建置至 `/tmp/tallycheck-manual-magnifier-images-20261111` 通過；已部署到正式專案 `tallycheck-manual` 既有 `main`，版本網址 `https://23afcb40.tallycheck-manual.pages.dev`。正式站80個HTML頁面及三張原始圖、三張建置引用圖的SHA-256全部相符（86／86），瀏覽器確認正式教學的三張圖片都能載入。
- 建置與部署紀錄為 `/tmp/tallycheck-manual-magnifier-images-20261111-build.log`、`/tmp/tallycheck-manual-magnifier-images-20261111-deploy.log`；正式站驗證記錄為上述拍攝目錄的 `release-qa.json`。未修改App產品程式，未建立分支、未commit、未push。

### 2026-11-14：4.3.1 更新紀錄與三項功能截圖

- 新增 `changelog.md` 的 4.3.1；更新 `record/split-refund.md`（替整組拆帳命名）、`analysis/calendar.md`（選中日期的交易排序）、`record/activities.md`（折疊首頁行程）、`credit-card/payment.md`（群組繳款記住付款帳戶）；頁尾改為對應 App 4.3.1。
- 新增 8 張圖：`analysis/calendar-sort-1/2.png`、`record/split-refund-name-1/2.png`、`record/activities-collapse-1/2.png`（App，由正式 Flutter 元件配虛構資料渲染，非實機截圖，來源 `BeeCount-manual-tools/sim/manual431/capture_test.dart`，重拍須暫放 App `test/` 下執行後移除）、`analysis/calendar-sort-web-1/2.png`（Web，示範環境 8081 實拍，腳本 `webshots/sort431/capture.mjs`）。
- 示範資料庫 `demo.db` 已用 `alembic upgrade head` 原地升級（舊版 schema 讓 ledger API 回 500），升級前備份在 scratchpad。本次未部署、未 commit。

### 2026-11-26：同步 4.3.5 功能手冊文字與 14 張示範截圖

- 對照 App（`33571c2f`～`ca76da0f`）與 Cloud（`08340552`～`cc61c41e`）提交、`docs/changes/` 與 `app_zh_TW.arb` 更新手冊文字與連結：
  - AI 記帳／AI 聊天／安裝與登入／方案／隱私／FAQ／Web 版／好好幣商店：補內建官方免費 AI（每日 80% 保護熔斷、隔日 08:00 恢復）、支持者旗艦分級、點數用完自動改用免費 AI 與用完提示、升級強制體驗頁（含熔斷「明日再體驗」與連續失敗「稍後再說」）、思考模式／深度思考、即時串流與 180 秒逾時／停止生成／重試／背景生成、AI 對話頁快速切換文字服務商、AI 在線／離線狀態圖示與吉祥物「好好」頭像，以及語音 16kHz 單聲道 WAV。同步將 App「共享 AI 點數／內建免費 AI 服務」卡片入口更新為「我的 → 智慧記帳 → AI 服務管理」。
  - 首頁日曆與行事曆活動：補「首頁智慧卡片」（信用卡繳款、本期報表、當天行程、當天的專案、近期常用專案、優先順序、左右切換與折疊）。
  - 多幣種與匯率：補外幣帳戶「設定期初均價」操作、計算規則、修改與清除。
  - 帳戶與外觀（記帳偏好）：補「選擇帳戶時顯示主帳戶」設定與展開／收合行為。
  - 信用卡紅利回饋：補帳戶頁自然月回饋分月列示、明細頁分月區塊與隱藏未生效／已結束規則。
  - 農場每日帳務挑戰：補 App 最高優先權疊層、Android 返回鍵與 iOS 短暫覆蓋不中斷規則。
  - 更新 `docs/changelog.md` 的 4.3.5 分類與教學連結，以及 `docusaurus.config.ts` 頁尾版本為 App 4.3.5。
- 補入 14 張 4.3.5 示範圖片（皆以 App 最新 4.3.5 正式 Flutter 頁面與元件配合隔離記憶體 Drift DB 與虛構資料渲染，1206px 寬／無 OS 狀態列，**非實機或模擬器實拍**；來源腳本為 `/Users/andy/BeeCount-manual-tools/sim/manual435/capture_test.dart`，暫放 App `test/` 執行完已刪除，App repo 維持乾淨）：
  - `record/ai-free-tier.png`、`record/ai-provider-thinking.png`、`record/ai-chat-thinking.png`、`record/ai-chat-provider-switch.png`、`preface/ai-onboarding.png`
  - `analysis/home-smart-cards-1.png`、`analysis/home-smart-cards-2.png`、`analysis/home-smart-cards-collapsed.png`
  - `prepare/currency-fx-opening-1.png`、`prepare/currency-fx-opening-2.png`、`prepare/account-picker-groups-1.png`
  - `more/appearance-entry-groups.png`、`credit-card/rewards-month-rows.png`、`credit-card/rewards-month-sections.png`
- 已於 2026-11-26 建置並部署至 Cloudflare Pages 專案 `tallycheck-manual` 的 `main`，正式網址 `https://tallycheck-manual.pages.dev`，本次部署網址 `https://991c437f.tallycheck-manual.pages.dev`；已提交本機 commit，未 push。

### 2026-11-29：同步 4.4.0（通知記帳、報表包含／排除、農場與稱號）

- 對照 App `docs/changes/` 的 `2026-11-28-notification-entry-*`（P1～P14、activation、ios-shortcut-template、transfer-pairing-counts-fixed-rules、top-and-dot）、`report-filter-include-exclude`，以及 `app_zh_TW.arb` 的 `whatsNew440*` 與 `notification*` 用詞。
- 新增頁面：`record/notification-entry.md`（設定、草稿、一鍵存、轉帳合併、連結既有記錄、常見問題）、`record/notification-rules.md`（帶入規則、標記通知文字、共用 AI、大家的經驗、隱私）；農場／稱號新增 `farm/handbook.md`、`workers.md`、`merchant.md`、`cooperation.md`、`christmas.md`，並更新 `more/badges.md`、`farm/overview.md` 等。修改：`analysis/statistics.md`、`record/auto.md`（iPhone 的截圖自動記帳設定頁在 4.4.0 已移除，改寫為手動建立捷徑）、`record/ai.md`、`more/notifications.md`、`intro.md`、`faq.md`、`sync/web.md`、`changelog.md`（4.4.0）、`docusaurus.config.ts` 頁尾改 4.4.0。
- **合併成多類別、拆回單筆**已補（`record/split-refund.md#merge-split`、`search-batch.md`、`changelog.md`、`faq.md`）：App 圖 6 張 `record/merge-1`～`6`，由 Flutter 測試用記憶體資料庫與正式詳情卡、挑選頁渲染（腳本 `BeeCount-manual-tools/sim/manual440/capture_merge_test.dart`，暫放 App `test/` 執行後刪除）；搜尋頁批次操作列的圖在測試環境拍不出來，只有文字；**Web 沒有截圖**（需重建 Cloud 前端），Web 步驟依 Cloud 變更文件撰寫，尚未在畫面上核對。
- 通知記帳圖片共 17 張（`static/img/record/notif-entry-*.png`）：用 App 正式 Flutter 頁面／元件配合虛構資料渲染，1206px 寬，沒有 OS 狀態列，**不是實機或模擬器實拍**；啟用彈窗三張是示意動畫的三個階段。來源腳本 `/Users/andy/BeeCount-manual-tools/sim/manual440/capture_notif_test.dart`（暫放 App `test/zz_manual440_notif_capture_test.dart` 執行後刪除）。
  - 該腳本依賴三個暫存副本，因為測試環境對「沒指定字型的 TextStyle」會退回只畫方塊的字型：把 `lib/widgets/biz/notification_activation_demo.dart`、`notification_activation_dialog.dart`、`lib/pages/automation/ios_notification_entry_page.dart` 複製成 `test/zz_manual440_demo.dart`、`zz_manual440_dialog.dart`、`zz_manual440_ios.dart`，把相對 import 改成 `package:beecount/…`、demo 的 import 指向副本，並把每個 `TextStyle(` 換成 `TextStyle(fontFamily: 'CaptureTC', `（`DefaultTextStyle(` 要還原）。拍完一併刪除。
  - 長按選字選單（設為關鍵字／設為帳戶／略過）在 Flutter 測試環境字型會變方塊（改 Android 平台、改 cupertinoOverrideTheme 都無效），所以 `notif-entry-mark-2.png` 改用 iPhone 模擬器實拍：把虛構通知寫進 App 偏好設定檔的原生佇列（`~/Library/Developer/CoreSimulator/Devices/<udid>/data/Containers/Data/Application/<id>/Library/Preferences/com.andy.beecount.dev.plist` 的 `beecount_notification_entry_queue`，先 terminate App、改完再 launch），草稿出現後長按 → 標記通知文字 → 清除預先標記 → 長按文字再拖曳圓點。拍完已刪除該草稿，並備份過原偏好檔於 /tmp。
  - 智慧記帳頁的「通知記帳」列只在 iOS／Android 才會顯示（程式用 `Platform.isIOS`），測試環境拍不出來，頁面只寫入口路徑、沒放這張圖。
  - 記帳頁帶入草稿資料的畫面沒有拍，沿用既有記帳頁說明。
- **iPhone 捷徑段落（`notification-entry.md` 的「iPhone：用捷徑自動化接收通知」）為模擬器實拍**：`record/notif-entry-ios-shortcut-1`～`8`。用現有開機的模擬器「iPhone 18 Pro（iOS 27.0，UDID C8264793…）」，不另開新機。流程：`python3 tool/build_ios_notification_shortcut.py --team None --out <暫存路徑>` 產生模擬器版簽署檔 → 複製到 `~/Library/Developer/CoreSimulator/Devices/<udid>/data/Containers/Shared/AppGroup/<group.com.apple.FileProvider.LocalStorage>/File Provider Storage/`（「檔案 → 我的 iPhone」）→ 在檔案 App 點開 → 捷徑 App 跳出「加入捷徑」。**`shortcuts://import-shortcut?url=` 只收 iCloud 連結，本機網址會顯示「提供的捷徑 URL 無效」**。
  - 拍到：加入捷徑畫面、編輯畫面（觸發器、LINE 保護、存成待確認動作與三欄位）、「自動化操作」開關、第一次執行的「允許」提示、自動化清單（只裁出自己那一列，因為清單裡有使用者其他的自動化）、App 的通知設定頁（以帳好嗎自己為例）。
  - **沒拍到**：系統「通知」頁的「通知傳送方式：立即傳送／排定摘要」。這台模擬器的設定首頁沒有「通知」列、該選項也不會出現在 App 的通知頁，且無法輸入中文搜尋，所以第 6 步只有文字與「設定 → 通知 → App」示意圖；文字寫「只有開了排定的通知摘要才會出現」是推論，有真機時請核對。
  - 允許提示在模擬器顯示英文（「Allow … to run actions from "TallyCheck"?」），圖說已註明中文字樣；若有繁中真機畫面可替換。圖中左上角「◄ 檔案」是系統的返回提示，無法移除。
  - 拍攝時暫時把狀態列固定為 9:41（已還原）；模擬器上留下匯入的「帳好嗎 通知記帳」捷徑，並已開啟其自動化（不影響使用者原有的自動化）。
- 農場／稱號 21 張圖與頁面由另一個分身整理，來源為 App `docs/changes/screenshots/` 與自行渲染，圖上的好幣價格是 App 真實畫面，正文不寫數值。
- 本次一併發現並已在 App 修正（未 commit）：`lib/pages/farm/farm_workers_page.dart` 傳給語系函式的參數順序與產生的簽名（依字母排序）不一致，造成農工「最近的工作」四種紀錄文字亂序（plant／tribute／debt_paid／feed）、阿牛特質顯示成「每 8 小時、最多 3 隻」（實際是每 3 小時、8 隻）、雇用確認視窗的雇用費／日薪／天數錯位。已改成照簽名順序傳，並新增回歸測試 `test/farm/farm_worker_log_text_test.dart` 與 `farm_workers_page_test.dart` 的「說明文字的數字不錯位」。以後新增多參數的語系字串，呼叫端要照產生的簽名（字母序）傳。`preface/tour.md` 尚未列新增的農場導覽。
- 驗證：`pnpm build` 通過；新頁 14 張圖片在 1024px 寬都載入、無水平溢出。尚未部署、未 commit。
- 已於 2026-11-29 建置並部署至 `tallycheck-manual` 的 `main`，部署網址 `https://3e833cc0.tallycheck-manual.pages.dev`；正式站 7 個主要頁面與 27 張通知記帳圖片的 SHA-256 皆與本次建置一致；已提交本機 commit，未 push。
- 已於 2026-11-29 再次建置並部署（變異作物可被偷、拜訪可見範圍、合併／拆回單筆、選字圖片、商人頁描述），部署網址 `https://082e0860.tallycheck-manual.pages.dev`；正式站 8 個頁面與 7 張新圖 SHA-256 與建置一致；已提交本機 commit，未 push。

### 2026-12-03：同步 4.4.1 功能手冊與 12 張示範圖片

- 對照 App（`b17bec51`～`e12742f5`）與 Cloud（`1e135634`～`0369a8d9`）提交、`docs/changes/` 與 `app_zh_TW.arb` 更新手冊文字、連結、更新紀錄與頁尾版本（App 4.4.1）：
  - 統計報表、資產總覽與股票持股：補 App 報表頂部「收支報表／資產／投資」分段切換、資產與投資圖形化分析與互動趨勢圖，以及月度帳單海報改版與「隱藏金額／隱藏收入」。
  - 年度回顧與 Web 版：補 App／Web 年度分享海報「隱藏金額」。
  - AI 聊天與 AI 記帳：補訂閱／股票交易／股票定期定額／分期付款文字記帳、缺漏互動補充視窗（App 結果卡編輯撤銷、Web 草稿確認新增）、移除「AI 不能記股票」舊限制，並補入查詢自己的信用卡結帳日／帳單／回饋與銀行存款利息。
  - 農場與帳本：補多收作物中途鏟除（未達 5%、10 好幣、不退種子、保留土上設施）、農工「照顧的動物」依動物種類分組全選、每日索討排除大頭菜，以及切換帳本清單顯示共享帳本圖示與成員數。
- 補入 12 張 4.4.1 示範圖片（以 App 最新 4.4.1 正式 Flutter 頁面與元件配合隔離記憶體 DB 與虛構資料渲染，無 OS 狀態列，**非實機或模擬器實拍**；來源腳本 `/Users/andy/BeeCount-manual-tools/sim/manual441/capture_test.dart`，暫放 App `test/` 執行完已刪除，App repo 維持乾淨）：
  - `analysis/report-assets-1.png`、`analysis/report-assets-2.png`、`analysis/report-investments-1.png`、`analysis/report-investments-2.png`
  - `analysis/monthly-poster-441.png`、`analysis/monthly-poster-hidden.png`、`analysis/annual-poster-hidden.png`
  - `record/ai-clarification-sheet.png`、`record/ai-action-cards.png`
  - `farm/uproot-plot.png`、`farm/workers-animals-group.png`、`prepare/ledger-picker-shared.png`
- 重拍備忘：`PortfolioTrendChart` 軸標籤與 `AnnualReportPoster`／`StoryText` 內部分 `TextStyle` 未指定字型，在 Flutter 測試環境會退回方塊字，拍攝時須暫時加上 `fontFamily: 'CaptureTC'` 並在拍完立即 `git checkout` 還原。
- 已於 2026-12-03 建置並部署至 Cloudflare Pages 專案 `tallycheck-manual` 的 `main`，正式網址 `https://tallycheck-manual.pages.dev`，本次部署網址 `https://afaabe1f.tallycheck-manual.pages.dev`；12 個更新頁面與 12 張新圖的 SHA-256 皆與本次 build 完全一致（24/24），已提交並推送至 `origin/main`。

### 2026-12-07：同步 4.4.3（農場週稅單、欠稅處罰、動物遞增定價）

- 對照 App（`690e899c`、`feaee187`、`1bc84cb5`、`5b3524be`）與 Cloud（`tax.py`、`tax_v1.json`）、App `docs/changes/2026-12-06-weekly-tax.md`、`2026-12-06-livestock-yield-nerf.md` 與 `app_zh_TW.arb` 的 `farmTax*`、`whatsNew443*` 更新手冊：
  - 新頁 `farm/tax.md`（週稅單：課稅方式、免稅、新手免稅、欠稅與處罰、Web 唯讀）；`bookkeeping.md`、`market.md`、`livestock.md`、`social.md`、`overview.md`、`faq.md`、`preface/tour.md`、`changelog.md`（4.4.3）同步補入口與說明。
  - 數字（免稅額 2,000、級距 5/12/20/30/40%、大頭菜 15%、排行榜獎金 20%、欠稅賣價二折、良心值鎖 50）取自 Cloud `tax_v1.json` 與 App 稅單頁實際顯示；營運者可調，頁面已註明以稅單頁為準。
  - 幫忙放飼料獎勵已改為市價（不再 ×1.1）；手冊原本就寫「依當次作物行情」，只補一句「不再額外加成」。
- 4 張實拍圖：`farm/tax-tour.png`、`tax-entry.png`、`tax-1.png`、`tax-delinquent.png`，用 iPhone 17 模擬器（iOS 27.2，UDID `51B1DFA6-9873-48F3-8BDF-8D2E5CB3A30A`）裝 App 4.4.3（`com.andy.beecount.dev`）、連示範 Cloud 拍成。
  - 示範 Cloud 的 `.venv`（指向已不存在的 Python 3.12）壞了，改用 `/opt/homebrew/bin/python3.12` 另建暫存 venv（`pip install -r requirements.txt`），`source demo/env.sh` 後 `alembic upgrade head`、`uvicorn server:app --port 8081`，並用該 venv 跑 `sim/sso_shim.py`；`demo/start.sh` 寫死舊 venv 路徑，要用需先修。
  - 新模擬器沒有登入過：App 伺服器位址欄用控制工具 `text` 會被擋，且長按貼上不穩；改成用鍵盤逐鍵點（英文鍵盤 → 123 頁面）輸入 `http://localhost:8082`，再按「使用 SSO 登入」並執行 `sim/login_deeplink.sh owner@example.com 51B1DFA6-9873-48F3-8BDF-8D2E5CB3A30A`。`simctl io screenshot` 在這台常拍到舊畫面，看畫面請用控制工具的 screenshot。
  - 示範帳號原本沒有雲端農場，App 建立流程失敗，直接 `POST /api/v1/game/farm`（帶 `X-Farm-Handbook: 1`、`X-Farm-Mutations: 1`）建立。
  - 欠稅畫面：用 sqlite 把 `demo.db` 的 `game_farms.state.tax.arrears` 改成 1200，伺服器讀取時扣掉餘額 500，剩 700 欠稅，進稅單頁即出現處罰卡。**這座示範農場目前仍欠稅 700**，要拍其他農場畫面前先把 `arrears` 改回 0（`delinquentSince` 一併刪掉）或 `reset.sh` 重灌。
  - 拍完已還原狀態列、停掉 8081／8082；模擬器 App 保留登入狀態。
- 注意：這台機器沒有 `pnpm`，建置用 `npx docusaurus build`（等同 `pnpm build`），已通過。
- 尚未部署、未 commit。

### 2026-12-07：補 4.4.3 信用卡 AI 自動對帳（漏掉的部分）

- 第一輪只做了農場；使用者指出少了「自動對帳」，對照 App 的 `999e66bb`、`docs/changes/2026-12-06-ai-statement-reconcile.md`、`app_zh_TW.arb` 的 `statementReconcile*`／`whatsNew443AiReconcile*`、`tour_registry.dart`（`cc.reconcile.v2` 新增 `recon.ai` 一步）與 Cloud `POST /api/v1/ai/parse-statement-page` 補寫。
  - 新頁 `reconciliation/ai.md`（入口、PDF 密碼與 10 頁上限、需雲端視覺 AI 與共享點數、背景處理與待處理中心、結果頁、比對規則、手動合併配對、Web、隱私）；`reconciliation/mode.md`、`credit-card/billing.md`、`record/ai.md`（能力綁定第 4 項「帳單 AI 對帳」）、`faq.md`（2 題）、`preface/tour.md`、`changelog.md`（4.4.3 新增「信用卡」小節）。
  - 日期容許 ±3 天、單次最多 10 頁、略過重複截圖、寬日期比對（分期與延後回饋）、一對多加總、繳款不參與比對，皆取自 App 變更文件；若程式調整，要回頭改這頁的規則表。
- 8 張實拍圖（iPhone 17 模擬器 `51B1DFA6-…`）：`reconciliation/ai-entry.png`、`ai-tour.png`、`ai-source.png`、`ai-progress.png`、`ai-ready.png`、`ai-result-1.png`、`ai-result-2.png`、`ai-matched.png`；`ai-tour.png` 同時用在 `preface/tour.md`。
  - 原本安裝的 Runner.app 早於 `999e66bb`，不含對帳功能；在 `/Users/andy/BeeCount-main/BeeCount-main` 重新 `flutter build ios --simulator --debug`（約 3 分鐘）後 `simctl install`。**不要同時跑兩個 flutter build**，會出現「Xcode build failed due to concurrent builds」。
  - 帳單來源：用暫存 venv（`pip install pillow`）畫兩頁虛構帳單 PNG（「示範銀行」，非任何真實銀行），`xcrun simctl addmedia` 加進相簿，再用「從相簿選取截圖」選取。
  - AI：`demo/configure410.py` 把示範帳號的 `ai_config` 設成指向 mock（`127.0.0.1:8090`，BYOK，不扣點）。mock `mockai/server.py` 新增 `statement()`：提示詞含「信用卡對帳單擷取助理」時，依「第 X / Y 頁」回固定 JSON（共 10 筆消費＋1 筆繳款）。要看進度視窗，把 `mockai/mode.json` 的 `delay` 設成 9。**拍完已用 `ai-config-before410.json` 還原 `ai_config`、停掉 8081／8082／8090。**
  - 場景：國泰世華 合併帳單 2026/11/06–12/05（App 8 筆 4,735），帳單 4,920；結果為已吻合 6、待處理 5（屈臣氏差 20、迷客夏記在上一期、全家與 Uber Eats 帳單有 App 沒有、日式拉麵 App 有帳單沒有）、其他 1（繳款）。示範帳號沒有國外交易，所以「少記手續費」「手續費不同」兩種情況沒有截圖。
  - 結果頁沒拍到「全部標為已確認」之後的畫面（按下去會真的改示範資料的確認狀態，沒有按）；合併配對視窗被浮動的蜜蜂按鈕擋住「尚差」，未採用。
- 尚未部署、未 commit。

### 2026-12-10：同步 4.4.4 專案分類子預算改版與已結束期間報表

- 對照 App `docs/changes/2026-12-10-project-category-budget-redesign.md`、`2026-12-10-project-category-budget-cute-icon.md`、`2026-12-10-report-unfinished-period-guard.md` 更新：
  - `prepare/project.md`「分類子預算」改成新流程（只列已設定的支出分類、新增分類、頂端分配摘要、額度必填、✕ 移除），並加 4.4.4 改版說明。
  - `analysis/statistics.md`：月度帳單選單改為最近 12 個已結束月份（沒有「本月」）；每月／每年報表進行中的那一期不顯示分享。
  - `analysis/annual.md`：年度帳單預設看去年、年份只列已結束的年度、不能提前看今年；Web 也只列已結束年度，沒有時顯示「資料還不夠生成報告」。
  - `changelog.md` 4.4.4 新增「專案與報表」小節。
- 重拍 `static/img/prepare/project-5.png`（iPhone 17 模擬器 `51B1DFA6-…`，示範專案「日本旅遊」，4 個子預算合計 60,000 / 60,000）。App 要用含新頁面的建置：`flutter build ios --simulator --debug --flavor Runner`（沙箱外跑），`simctl install` 後從「規劃 → 日本旅遊 → 右上齒輪」進入；頁面是卡片式彈出，轉場中截圖會是舊畫面，要等約 3 秒再截。
- 沒有 `pnpm`，建置用 `npx docusaurus build`，已通過。
- 注意：工作樹裡另有通知記帳（`record/notification-*.md`、`notif-entry-*.png`、`changelog.md` 的通知段落）的未 commit 修改，不是這一輪改的。
- 尚未部署、未 commit。
