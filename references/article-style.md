# 1688ggf Article Style Contract

## 品牌方向

- 首頁視覺基礎：黑 `#000000`、白 `#ffffff`、正文灰 `#333333`、淡底 `#f8f9fa`、細灰線。
- 文章樣式保持簡約、內容導向，不搬用首頁 CTA 的藍橘色。

## 技術落點

- Custom Code：Elementor snippet `5238`，標題 `文章內頁CSS`。
- `location=elementor_head`
- `condition=include/singular,exclude/singular/page`
- 所有規則以此正文 scope 開頭：

```css
body.single .elementor-widget-theme-post-content > .elementor-widget-container
```

一般文章與所有前台 CPT 單篇的 body 都有 `.single`，模板正文 widget 為 `.elementor-widget-theme-post-content > .elementor-widget-container`。Elementor condition 使用所有 singular 再排除 Page，是因為只列個別 CPT 可能無法命中 `showcase`，也會漏掉未來新增的 CPT。不要只用 `body.single-post`，也不要擴成 `body.wp-singular`；後者會污染一般 Page。正文 widget scope仍不可省略，以免影響目錄、推薦文章、文章標題或側欄。

## 元件契約

### 正文、FAQ 與字級

- 一般內文、表格表頭與儲存格、FAQ 問題與答案、H3 及文末按鈕文字皆為 16px；H2 為 18px。此為 2026-12-04 使用者確認的規則，以《JH Home》試行版本為例，取代本文件舊的相衝突字級敘述。
- 套用於後續授權範圍內的上架與排版優化；不因記錄此規則即批次修改其他既有文章或網站共用 CSS。字級調整不改寫正文、圖片、連結與未授權資訊。

### H2 / H3 / HR

- H2：字級 18px；黑字、細底線、短黑線，作為主要章節切分。
- H3：字級 16px；黑字、左側 3px 黑線，作為 H2 子題。
- HR：單一淡灰細線，保留充足上下距離。
- 桌機與手機遵循同一字級規則，間距可依螢幕調整，不改語意階層。

### 站內連結

- 僅匹配 `https://1688ggf.com.tw/`。
- 黑色文字、清楚底線、hover 轉灰。
- 排除 `.elementor-button` 與 `.wp-block-button__link`。

### 一般外部來源

- 匹配正文段落與清單中以 `http` 開頭、且非 `1688ggf.com.tw` 的文字連結。
- 排除 Facebook、Instagram、Linktree、Elementor 按鈕與 Gutenberg 按鈕，避免覆蓋專屬樣式。
- 使用黑色底線文字，並以 `::after` 顯示 `外部來源 ↗`；hover 轉灰，保留清楚的 `:focus-visible` 外框。

### Facebook

- `facebook.com/groups/` → `FB 社團 ↗`
- `facebook.com/share/` → `FB 貼文 ↗`
- `facebook.com/p/` → `FB 粉專 ↗`
- 文字連結使用淡灰底、黑色細框。
- Facebook Gutenberg 按鈕統一使用 Facebook 藍 `#1877f2`、白字，保留原 padding 與圓角，並用 `::after { content: "↗"; }` 增加圖示；此規則需覆蓋區塊上的 inline background。
- Facebook Gutenberg 按鈕在 `:hover` 與 `:focus-visible` 使用深藍 `#0f5fc7` 與白字；背景、邊框與文字色都加足夠權重，避免 inline 背景或佈景 hover 規則造成對比失控。
- 包含 Facebook、Instagram 或 Linktree 按鈕的 `.wp-block-buttons` 統一保留 `10px` 下間距，避免緊貼後方 FAQ details 或其他內容區塊。

### Instagram

- `instagram.com/p/`、`instagram.com/reel/` → `IG 貼文 ↗`
- 其他 `instagram.com/` → `Instagram ↗`
- 文字與按鈕規則同 Facebook。

### Linktree

- `linktr.ee/` → `Linktree ↗`
- 文字與按鈕規則同 Facebook。

### 表格

- 新增與優化文章時，表頭 th 與儲存格 td 的實際字級為 16px，與同篇一般正文一致；桌機與手機各自核對。
- 查figure、table與儲存格的繼承來源，優先繼承正文字級；不縮字塞欄。保留內容、欄列、配色、表頭粗體及必要的容器橫向捲動，頁面本身不能水平溢位。
- 用可用的樣式量測工具比對一般段落、th、td的font-size，不能只看font-size:inherit字樣；單篇任務限該篇，不擅改全站CSS。依共用規則不直接操控電腦；一般文章桌機／手機表格實際預覽由使用者確認，不反覆追問，也不能宣稱已代驗。

### Blockquote

- 使用 `blockquote.wp-block-quote`。
- 淡灰背景、4px 黑色左線、裝飾引號、舒適留白。
- 引言必須源自既有文字、受訪者內容或明確標示的編輯摘要。
- 不把一般宣傳句、未經確認的成效或認證包裝成直接引言。

### FAQ

- 使用 `details.wp-block-details`。
- 白底細框，展開後黑框；summary 展開時淡灰底。
- 以 CSS 加減號表達開合，保留原生 details 行為與鍵盤操作。
- 所有互動連結與 summary 都要有 `:focus-visible`。

## 修改與驗證

```bash
orca-wp update-elementor-custom-code 5238 \
  --code-file <file> \
  --condition 'include/singular,exclude/singular/page' \
  --site 1688ggf

orca-wp flush-elementor-cache --site 1688ggf
orca-wp flush-wp-rocket --site 1688ggf
```

驗證：

1. edit context 中 `_elementor_code` 含新 selector。
2. 目標 CPT、另一篇 CPT 與一般文章公開 HTML 都載入 CSS。
3. 首頁與一般 Page 不載入這份 Custom Code。
4. 內容 body 有 `single`，正文有 theme-post-content widget。
5. Gutenberg 按鈕的 inline background 與原 class 保留。
