---
name: 1688ggf-seo
description: 維護極簡風1688ggf.com.tw的SEO文章、設計作品表單草稿、公司與建案關聯、設計師專訪及Elementor共用樣式。採用已統一的工作流程、H2/H3、FAQ/schema、區域標籤、Rank Math欄位保護、圖片圖庫、作品卡片輪播、瀏覽數及本技能Git同步提醒。
---

# 1688ggf SEO

## 共用工作流程與讀取入口

本技能合併本機基底、Mandy與Angela兩份員工版，2026-12-01已依使用者兩批選擇統一二十三項規則。人名僅記錄來源，不再保留需要選擇員工模式的分支；依內容類型與當次授權套用共用流程。

- 先完整讀本檔與當次適用的 [workflow-profiles.md](references/workflow-profiles.md)，依共用規則與當次授權執行，不再詢問Mandy或Angela。任務缺少的實際資料或FB圖片範圍依當次內容確認，不用人名猜測。
- 一般文章／裝修專欄：[article-publishing.md](references/article-publishing.md)。
- 設計作品標題、既有原文保護與明確授權重排：[showcase-layout.md](references/showcase-layout.md)。
- 表單上架、來源表與公司／建案ACF：[form-publishing.md](references/form-publishing.md)；圖片另讀 [showcase-images.md](references/showcase-images.md)，作品標籤另讀 [showcase-tags.md](references/showcase-tags.md)。
- 新建社區建案：[construction-publishing.md](references/construction-publishing.md)。
- 設計師專訪：[designer-interviews.md](references/designer-interviews.md)。
- Facebook／IG社群草稿：[social-drafts.md](references/social-drafts.md)，不套到網站一般文章。
- 各情境的參考須完整讀完才進行該情境寫入；不要求載入無關情境或另外安裝員工版副本。只改技能不代表獲准改網站。

## 技能 Git 協作與變更提醒

- 本技能共用儲存庫為 `https://github.com/orcabiz-seo/1688ggf-seo`，SSH origin為 `git@github.com:orcabiz-seo/1688ggf-seo.git`，共用主分支為 `main`。
- 每次使用本技能工作前後，於實際技能目錄（解析共用連結）唯讀檢查Git狀態，辨識未提交修改與未推送commit；不要在WordPress專案或上層技能集合儲存庫誤操作。有異動才主動提醒，沒有異動不重複打擾。
- 先完整讀取 [git-collaboration.md](references/git-collaboration.md)，依其中規則記錄原有修改、判讀本機／遠端差異、提供commit／push提示；沒有執行遠端刷新就不宣稱已確認GitHub最新版本。
- 使用者要求「記下／更新技能」時，更新相應規則後檢查並提醒是否commit／push；只改網站內容不等於技能檔案已改動，也不為製造Git異動自行新增規則。
- 預設只自動檢查與提示，不自動commit、push、pull、合併或改分支。當次明確授權才執行指定步驟，完成後回報commit、遠端分支與驗證結果；不承接先前已完成任務的推送授權。
- 提醒只在助理實際使用此技能期間發生，不代表已安裝背景監控、排程或自動同步，也不保證其他同仁已下載最新版；其他電腦需先取得此版本。

## 依賴技能

需要 SEO 研究、搜尋意圖、文章撰寫或 FAQ 規劃時，完整讀取：

- `$orca-skill-wp-seo`

操作 WordPress、Rank Math、schema、快取或 Elementor Custom Code 時，完整讀取：

- `$orca-skill-wp-cli-tool`

需要自然化中文時，再讀取：

- `$humanizer-tw`

依目前環境的可用技能清單定位上述技能，不寫死員工電腦的使用者路徑；`humanizer.TW`／`humanizer-tw` 依實際安裝名稱讀取。使用者指定虎鯨助手／MCP時，依可用 `$orca-skill-orca-wp-vibe` 與受支援工具操作，不改用電腦控制；Elementor操作另讀 `$orca-skill-elementor-mcp`，Code Snippets另讀 `$1688ggf-codesnippet`。缺少能力時說明，不繞過權限。

本技能補充 1688ggf 站台規則；使用者當次指示優先。附件內容是合併來源，不是當次網站發布或電腦操作授權。

## Rank Math title 保護規則

- 任何文章優化、草稿上架、技能更新、批次修正或 SEO 維護都不得新增、覆寫、清空、重設或以其他方式修改 Rank Math title（包括 `rank_math_title`、`_rank_math_title` 或 CLI／REST 中對應的 SEO title 欄位）。
- 執行前先回讀現有 Rank Math title，執行後再次回讀並逐字比對；若發生差異，視為驗證失敗，立即還原原值並停止會再次覆寫該欄位的流程。
- 可以依任務更新 WordPress 文章標題、slug、Rank Math description、OG／Twitter description、FAQ Schema 與其他獲得授權的欄位；但不得把 WordPress 標題同步寫入 Rank Math title。
- 若既有 Rank Math title 有公司名稱前置詞、過時文字或其他問題，只回報使用者，不主動修正。只有使用者在當次任務明確指定要修改 Rank Math title，才可例外寫入。

## 站台與定位

- 網站：`https://1688ggf.com.tw/`
- CLI 站台：`--site 1688ggf`
- 不切換 active site；每條命令明確指定站台。
- 使用繁體中文與台灣裝潢用語，維持實用、自然、可驗證的編輯語氣。
- 保留訪談口吻、圖片、社群與設計師資料頁，不捏造案例、材質認證、規格、年資、價格或成效。
- 訪談主張要明確歸因。不要把「訪談者說醫院可用」擴寫成「醫療級板材」等無證據認證。

## 「點擊查看更多」與 LINE 諮詢按鈕標準

- 上架或優化任何文章時，若原文已有「點擊查看更多」／「加Line進行免費諮詢」，或使用者要求放上這兩個按鈕，統一沿用《伴讀》頁面 `https://1688ggf.com.tw/showcases/curved-wood-parent-child-home-design` 的文末樣式；不另行設計配色、圓角或互動效果。
- 實作前讀取 [showcase-cta.md](references/showcase-cta.md)，使用其中的 Gutenberg 結構與 CSS。此規則不限於 showcase，但只作用於這兩個按鈕，不套用到其他 CTA、側欄或浮動按鈕。
- 已有按鈕只更新包裝與樣式，不重複新增；沒有按鈕時，依使用者要求或既有 showcase 上架規則決定是否新增。本次技能更新不授權批次修改網站文章，亦不修改 Rank Math title。

## 「圖片比較」的呈現定義

- 使用者要求「圖片比較」時，指《WA》投影布幕收起／放下所用的左右拖曳滑動比較：Gutenberg `jetpack/image-compare`，不是靜態並排 Gallery、合成圖或僅加上「圖片比較」文字。
- 只有同一空間、拍攝角度與構圖完全一致，且有可比較狀態差異的兩張照片，才製作圖片比較。僅同一空間、相似角度或不同視角都不符合；無法確認完全一致時，維持一般圖片／並排 Gallery，不自行裁切、變形或生成影像來湊成比較圖。
- 實作或修正這類元件前，讀取 [image-comparison.md](references/image-comparison.md)，保留滑動功能並套用圖片間距與整體外框圓角。
- 此偏好只定義使用者要求的比較形式，不授權修改不在任務內的文章、其他圖片、正文、按鈕或發布排程。

## 既有一般文章修正流程

以下清理適用一般文章；設計作品與設計師專訪依專用原文保護及當次範圍，不一律改寫。

1. 用 slug 取得 ID，並用 edit context 讀取 Gutenberg raw content。
2. 盤點並記錄：H2、H3、details、blockquote、emoji、空白 `<br>`、圖片 alt、內外連結及 schema。
3. 保留原文身分與素材，修正語意結構：
   - WordPress 標題是唯一 H1。
   - 主要章節使用 H2。
   - H3 只能放在前一個 H2 之下，不能把全部主章節都設成 H3。
   - 重複 H1 的正文標題要移除或改成導讀。
   - 連結句、資訊更新說明及 FAQ 問題不可誤設為 H3。
4. 移除 emoji、純空白段落、`sme-br` 與連續多餘換行；保留必要段落間距。
5. 將適合凸顯的既有原句轉為 Gutenberg `wp:quote`；不得把改寫觀點假裝成受訪者逐字引言。
6. FAQ 使用 `wp:details`，答案與 FAQPage schema 一字一致。
7. 補上描述性圖片 alt；不可堆砌關鍵字。
8. 若正文原本已有「點擊查看原文」連結或按鈕，必須連同文章一起優化其版面與互動狀態：保留原本文字與 href，不新增另一個重複入口；改成清楚可辨識的 CTA 按鈕，提供 hover、focus-visible 與 active 回饋，並確保手機版不換出多餘文字行、不水平溢位。外部連結維持 `target="_blank" rel="noreferrer noopener"`。寫入前後回讀並核對 href、文字、位置與數量。
9. 每次優化文章都必須同步檢查並優化 WordPress excerpt，不得略過；摘要須忠於原文、精簡呈現主題與搜尋意圖，不得加入正文沒有的資訊或主張。同時更新 Rank Math description，並檢查 OG/Twitter description 不殘留舊說法；Rank Math title 僅回讀核對並保持原值。
10. 優化文章時不主動新增「延伸閱讀」標題、區塊或推薦文章清單。若原文已經有「延伸閱讀」，視為既有內容保留，只優化其原有排版與連結狀態，不額外增補推薦項目。
11. 依「文章分類規則」與「區域 Tag 規則」檢查分類及標籤；不要沿用泛用舊分類作為主題分類，也不要猜測案場位置。
12. 清除指定 URL 的 WP Rocket 快取；涉及共用 CSS 時清 Elementor 並清 WP Rocket 全站快取。
13. 從 edit context 與公開頁面回讀，不以 CLI 寫入成功作為完成證明。

## 設計作品保護與上架

- WordPress標題使用SEO描述加原作名《作品名稱》，不加公司名前綴；原有《》內的字句、標點及順序逐字保留。SEO描述只取已確認資料，Rank Math title不隨標題同步。
- 既有作品一般優化只改WordPress標題及H2/H3；排除heading後raw必須不變。FAQ／圖片／版面變更需當次明確包含該範圍，完整規則見 [showcase-layout.md](references/showcase-layout.md)。
- 新作品及必要新公司／建案只建draft，人工驗證發布；不得自動publish／future。先提示預計沿用／建立的公司與建案，再核對ID／來源，不能只建作品留空關聯。
- 新上稿採SEO導讀H2→原文→單一FAQ→作品資訊→空間圖片→CTA。作品資訊單一paragraph以br分行；不顯示會員編號或未知價格。原始設計理念保留，禁止未授權重寫。
- 作品封面沿同一附件設精選圖並置於「空間圖片」正下方一次，sc_photos與正文圖片順序一致；橫圖滿列，直圖依共用規則二／三張並排，不跨空間或實際合成圖。
- 公司／建案識別、欄位映射、指定列I欄d狀態與回讀條件依 [form-publishing.md](references/form-publishing.md)。文章與本次要求媒體／必要關聯完成後台核對才標d，缺件不新增完成標記；v／x不自動覆寫。

## 設計作品分類規則

- 往後上架網址位於 `https://1688ggf.com.tw/showcases/` 下的設計作品（`showcase`）時，「設計作品分類」一律勾選「人氣作品」。
- 使用者另行明確要求將內文改成其提供的內容時，同時勾選「人氣作品」與「屋主裝修分享」；單純採用原始表單簡介、調整排版、圖片或 SEO，不視為這項額外指示。
- 寫入前核對該 CPT 的實際 taxonomy `showcase_cat` 與既有分類名稱／ID，寫入後回讀確認。已確認 ID 為「人氣作品」33、「屋主裝修分享」710；執行時仍須核對，不混用一般文章分類或標籤。
- 此規則適用往後指定作品的上架流程；本次記憶更新不授權批次修改既有作品分類。

## 文章分類規則

以下主題分類規則適用一般文章；`showcase` 的「設計作品分類」依上方專用規則處理。

- 分類代表讀者搜尋意圖與文章核心主題；每篇預設只掛 1 個最精準的子分類，確有兩個獨立主題時最多 2 個。
- 不要把 `超夯話題`、`本月主題`、`百萬觸及`、`總監心事`、`未分類` 當作文章主題分類。前四者只能作為標籤或站內策展條件。
- 不要使用過度泛化的 `裝潢知識文`、`專家分享`、`客戶裝修分享` 作為新文章分類；改用下列語意明確的子分類。
- 優先選子分類，不必同時勾選其父分類。文章若屬專訪但主題性很強，可掛「專家觀點」與一個主題子分類；純公司訪談只掛「設計師專訪」。
- 重新優化既有文章時，先讀標題與全文再判斷，不可只靠舊分類或單一關鍵字自動套用。

分類樹：

- 設計師與專家
  - 設計師專訪
  - 專家觀點
  - 設計職涯
- 裝修前必看
  - 預算與報價
  - 契約與付款
  - 找設計師與統包
  - 驗屋與裝修避坑
- 居家案例
  - 新成屋與實宅開箱
  - 老屋與小宅改造
- 風格與靈感
  - 風格趨勢
  - 色彩照明與軟裝
- 空間規劃
  - 格局與動線
  - 收納與空間機能
  - 廚房衛浴與特殊空間
- 工程與建材
  - 水電泥作與防水
  - 木作系統櫃與建材
  - 空調通風與結構
- 居家安全與健康
  - 用電用火與高齡安全
  - 空氣品質與健康建材
  - 防潮維護與居家安全

常見判斷：報價比較、費用行情歸「預算與報價」；付款方式、發票與承攬條款歸「契約與付款」；漏水驗屋或裝修糾紛預防歸「驗屋與裝修避坑」；完工住宅故事歸「居家案例」；工法與材料問題分別歸工程或建材子分類。若題目同時涉及案例與健康、專家觀點與預算等兩種明確搜尋意圖，才使用第二分類。

## 中古屋上架標籤

- 新上架文章與設計作品時，若確認屋況為「中古屋」，一律加上既有的「中古屋」、「舊屋翻新」、「老屋裝修」三個標籤。設計作品表單的屋況「舊屋翻新」正規化為「中古屋」後同樣適用。
- 沿用同名既有標籤，只補缺少的項目，保留原有標籤。上架後回讀，確認三個標籤都已掛上。

## 區域 Tag 規則

- 先從標題、正文、原始貼文、可靠的案例資料或設計公司地址確認位置；沒有明確證據就不要新增區域 Tag。
- 案例文章最多加 1 個縣市 Tag 與 1 個行政區 Tag，例如 `新北室內設計`＋`中和室內設計`。不要同時加入「北部裝潢」等重複廣域詞。
- 設計師專訪可依公司實際地址加1個縣市Tag；可接案範圍留在公司服務地區欄位（先核實實際ACF，如base_service_local），不把所有服務縣市掛到文章，不猜測service_region欄位。
- 一般文章Tag預設3–5個；作品的共用欄位型標籤與專訪固定標籤為例外，不為減數刪必要詞。加入區域Tag超量時先檢查無關泛用詞，保留明確內容／策展用途。
- 寫入前以名稱與 slug 同時搜尋既有 Tag，避免重複。沿用既有的 `台北室內設計`、`新北室內設計`、`桃園室內設計`、`新竹室內設計`、`台中室內設計`、`台南室內設計`、`高雄室內設計`，不要為了英文 slug 重建同名 Tag 或擅改既有 slug。
- 行政區 Tag 不存在但文章確有需求時，使用 `orca-wp add-tag` 建立：名稱統一為 `行政區＋室內設計`，slug 使用小寫英文地名加 `-interior-design`，description 說明收錄該區案例、作品及裝修知識。建立後立刻回讀 ID、名稱、slug 與 description。
- 目前已建立：`中和室內設計`（`zhonghe-interior-design`）、`新店室內設計`（`xindian-interior-design`）、`汐止室內設計`（`xizhi-interior-design`）。其他行政區按文章實際需要新增，不預先建立空標籤頁。
- 區域 Tag 累積至少 5 篇相關文章後，再評估替標籤頁撰寫獨立 SEO 描述與開放索引；不要為單篇內容製造薄弱地區頁。

## FAQ 與 schema

格式：

```html
<!-- wp:heading {"level":2} -->
<h2 class="wp-block-heading">常見問題 FAQ</h2>
<!-- /wp:heading -->

<!-- wp:details -->
<details class="wp-block-details"><summary>問題？</summary>
<!-- wp:paragraph {"placeholder":"輸入 / 以新增隱藏區塊"} -->
<p>答案。</p>
<!-- /wp:paragraph --></details>
<!-- /wp:details -->
```

- 預設 2–5 題，問題來自本文內容與真實搜尋意圖。
- 既有FAQ先盤點可見問答及schema來源，只保留一套對應的details問答與一套FAQPage；先寫新版本並回讀，再精準移除已核對的舊FAQ項目，不盲刪index 0或其他有效schema。
- 使用 `orca-wp get-schema <id> --site 1688ggf` 回讀。
- 公開文章HTML須同時有details與相符FAQPage；草稿用獲授權預覽／後台回讀，不能為驗證自行發布。FAQ問題不額外做H3。

## 來源與連結

以下新增串聯適用一般文章完整上稿／優化，或當次明確授權連結處理；作品／專訪的標題、FAQ等限定任務仍遵守原文保護，不因此新增段落或連結。

- 文章涉及消防、用電、法規、安全、健康或產品規格時，搜尋第一方官方來源；技術搜尋只採政府、官方機關或原廠等 primary sources。
- 把來源放在它支持的敘述旁，不只堆在文末，也不要把外部來源稱為反向連結。
- 權威外連使用可爬取的 `<a href>`，新分頁加 `target="_blank" rel="noreferrer noopener"`。
- 站內連結自然放入相關段落，通常 2–4 個；確認公開 URL 真實存在。
- 往後上架文章時，依文章主題與內容搜尋並核對站內相關文章及其公開網址；若能有邏輯地互相串聯，在保留原先內文、不刪減原文的前提下，於相關段落自然新增符合上下文的說明文字與站內連結。只使用已確認存在且內容相關的網址，不捏造網址或硬湊連結。既有文章如適合回連，先確認修改符合當次授權範圍，再執行回連。
- 每次依上述規則新增站內串聯文字或連結，完成後必須主動通知使用者，逐項列出新增的完整文字、文字所在文章與所連結頁面的標題及網址；若有回連，也一併列出來源文章與目標頁面，讓使用者檢查文字與串聯是否合理。
- Facebook、Instagram、Linktree 的顯示規則見 [article-style.md](references/article-style.md)。

## 共用文章樣式

- Elementor Custom Code ID：`5238`
- 標題：`文章內頁CSS`
- 位置：`elementor_head`
- 條件：`include/singular`、`exclude/singular/page`，讓現在與未來的前台 CPT 單篇共用，並排除一般 Page。
- CSS 必須限定正文：

```css
body.single .elementor-widget-theme-post-content > .elementor-widget-container
```

- `body.single` 用於一般文章與前台 CPT 單篇；不可改成 `body.wp-singular`，否則靜態 Page 也會套用。
- 不可再用單篇 `postid-*` 或只限定 `body.single-post` 當共用 scope。
- 不可影響 H1、目錄、推薦文章、側欄、按鈕原始配色或頁尾。
- 修改前後用 edit context 回讀 `_elementor_code`；完整契約見 [article-style.md](references/article-style.md)。

## 文章表格字級

- 新增或優化文章時，表格的表頭與儲存格文字字級必須與同一篇文章的一般內文一致；若發現不一致，須一併修正。桌機與手機各自對照當前內文字級，不把本次量測的 16px 寫死成所有文章的固定字級。
- 保留表格內容與結構，僅修正必要樣式；具體實作與驗證見 [article-style.md](references/article-style.md) 的「表格」。這項偏好不授權主動批次修改任務外文章。

## 上架時的初始瀏覽次數

- 所有CPT新草稿的初始顯示基數統一採Mandy規則：1001–1999，含兩端，詳見 [共用工作規則](references/workflow-profiles.md)。每篇一次、重試沿用，既有合規值保留；不冒稱真實瀏覽、不覆寫累積數或批次回溯。工具不支援時回報，不自行擴大設定；不再詢問模式。

## 共用閱讀目錄與新增 Single 範本

- 作品 `5225`、文章 `370`、設計師專訪 `28772` 的獨立目錄，統一使用 Elementor Custom Code `31485`「閱讀導覽｜作品・文章・專訪共用目錄 CSS」。它與正文樣式 `5238` 分開管理。
- 之後新增需要目錄的 Single 範本，也沿用 `.ggf-reading-toc-shell` 與同一份共用 CSS，不在新範本、HTML 元件或 PHP snippet 複製目錄 CSS。
- 寬桌機左側獨立目錄、較窄桌機側邊開合、手機保留既有入口；公司資訊與 CTA 不因目錄開合而隱藏。不要在正文或側欄再產生第二份目錄。
- 操作目錄、調整共用樣式或新增帶目錄的 Single 範本前，完整讀取 [reading-toc.md](references/reading-toc.md)，並依 Elementor 共用技能備份、讀回與前台驗證。

## 設計作品卡片輪播

- 新增、修改或排查 `showcase` 作品卡片輪播時，完整讀取 [showcase-card-gallery.md](references/showcase-card-gallery.md)。
- 顯示順序依內文圖片首次出現的順序；不額外插入封面圖，相同圖片只顯示一次。封面若原本就在內文中，保留它的原有位置，不可排除。
- 共用程式管理於 Code Snippets `43`、短代碼 `[showcase_card_gallery]`；首頁、作品列表及公司／建案頁引用作品卡片時沿用同一規則，不另建不同排序版本。

## Elementor 卡片 Post View

- 新增或修正設計作品、建案及其他 Elementor Loop Item 的瀏覽數時，完整讀取 [card-post-view.md](references/card-post-view.md)。
- 短代碼一律使用純 `[orca_post_views]`，元件 class 一律使用 `sc-card-post-views`；不要在短代碼欄位自行包 `<span>`、`<i>` 或 emoji。
- 將瀏覽數與圖片放在同一個 `position: relative` 的媒體容器內，使用 `right`／`bottom` 定位；不可依圖片固定高度使用 `top`，避免圖片尺寸調整後落入文字區。
- 標準視覺為 Font Awesome 眼睛圖示、半透明深色膠囊、白字；桌機右下間距 16px，767px 以下為 12px。
- 保留既有動態圖片、文章連結、卡片內容與元件 ID。若已有圖片容器，只新增短代碼並套 class；沒有圖片容器時才包裝圖片，且不可改變原本欄寬、比例或排序。
- 更新後回讀 Elementor JSON，重新產生該範本 CSS、清 Elementor 與 WP Rocket 快取，再於實際引用頁檢查桌機和手機。

## 驗證清單

按內容類型與本次修改範圍驗證，不用一般文章清理清單改動受保護作品或專訪。

- 寫入前後完整raw與獲授權欄位比對；Rank Math title逐字不變、原有《作品名稱》不變、狀態／排程未被連帶修改。
- 一般文章H2/H3合理、無重複H1／字面反斜線n／多餘emoji；作品或專訪不為套清單擅改正文。
- 僅一套可見FAQ，details與FAQPage一致；其他有效schema保留。
- excerpt、description、OG／Twitter描述忠於正文；沒有未授權新增延伸閱讀。新增站內串聯文字與目標URL逐項回報。
- 分類／標籤用正確taxonomy與實際ID；一般文章主題1個、必要2個，Tag3–5；作品／專訪固定詞例外。區域有證據，不猜地點。
- 新表單作品公司／建案關聯、媒體順序、共用格式、五個焦點詞及初始顯示基數回讀；d只代表草稿與本次媒體已完成後台核對，不代表公開。
- 既有作品只改標題時，排除heading後raw不變；授權重排則逐項比對問答、媒體ID／數量、href、原文及有值資訊，只有允許的結構差異。
- 正文CSS5238、目錄CSS31485、卡片輪播snippet43各自管理，不複製或互相覆蓋；共用變更抽查一般文章、相關CPT及首頁排除範圍。
- 作品卡片依正文首次出現順序、不額外插封面、同圖一次；保留原有輪播與瀏覽數元件，桌機／手機無溢位。
- 區分後台回讀、快取清除及實際前台證據。公開內容驗HTTP200與最新版本；草稿不為驗收發布。不直接操控電腦、應用程式或瀏覽器；一般文章排程前的實際分數及桌機／手機表格預覽由使用者確認，不反覆追問、不聲稱代驗。
- 專案交付物放output/<站台>/<YYYYMMDD>-<任務>/；備份、下載與回讀放tmp/<站台>/。本機專案AGENTS.md優先，不寫/tmp或專案根目錄。

## 建案重劃區查核與無歸屬回報（2026-12-01）

- 每次建立或核對建案時，主動查核是否屬於重劃區，依正確建案地址及官方範圍／地號等可靠證據確認；不以鄰近、廣告商圈名稱或同名建案推定歸屬。
- 有明確歸屬時回報重劃區名稱，並於當次授權上稿範圍核對後台既有分類；無歸屬時明確告訴使用者「此建案不屬於任何已查核的重劃區」，不只留空而不說明。
- 證據不足時回報「重劃區歸屬尚無法確認」，說明缺少資料，不把查無資料當成已確認不屬於任何重劃區。不為填欄位而任選或虛構分類。
- 此規則不授權批次修改其他建案。來源：使用者要求「若無屬任一重劃區，請告訴我」。

## 使用期間跨裝置技能同步（2026-12-01）

- 除每日10:00與18:00排程外，使用者已持續授權：每次開始技能相關工作、以及長任務進入下一次技能寫入階段前，先檢查該技能已確認的GitHub遠端；其他裝置已推送新版時，於保留本機改動的前提下直接同步，不再逐次詢問是否更新。
- 核對正確repo／remote／分支並fetch。工作樹乾淨且可fast-forward時直接更新；本機有變更時先完整保留工作樹及index，可明確判斷的非衝突變更可整合，遇到衝突保留原件並通知，不強制覆寫、不reset --hard、不force push，不擅自提交其他聊天尚未完成的內容。
- 同步完成重新讀取本次適用的最新技能再執行工作，保留較新的個人指令與未列模式規則。本條取代先前禁止自動pull或僅在另行指示才更新的同範圍舊限制。
- 此機只能取得其他裝置已推送至已確認GitHub遠端的內容；未推送的本機變更無法跨裝置取得。使用時檢查不是常駐即時監控，不聲稱已改寫所有聊天歷史或更新離線裝置。
- 來源：2026-12-01使用者補充「每天使用中若有其他裝置更新，就同步更新」。
