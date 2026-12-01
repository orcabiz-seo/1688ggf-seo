# 1688ggf 共用閱讀目錄

適用本站既有與未來需要章節目錄的 Elementor Single 範本。2026-11-13 已驗證下列三個範本；ID、來源元件與條件仍須在每次修改前讀取 live 資料確認。

## 唯一樣式管理位置

- Elementor Pro Custom Code：`31485`。
- 名稱：`閱讀導覽｜作品・文章・專訪共用目錄 CSS`。
- 位置：`elementor_head`；priority：`9`；狀態：`publish`。
- 顯示條件：`include/singular`。CSS 主要限定 `.ggf-reading-toc-shell`；不是所有單頁都自動產生目錄。
- 公開 style ID：`ggf-reading-toc-shared`。
- 配色、寬度、斷點、陰影、連結與 active 狀態只在此修改。不要在範本 HTML、元件 custom CSS 或 Code Snippets 另存相同目錄樣式。
- 正文 `5238`、共用目錄 `31485`、公司卡片的專屬樣式是不同管理範圍，不合併、不互相覆蓋。作品範本的公司卡片 CSS 仍可留在其元件內；「三個範本共用」指目錄 CSS，不代表所有版面 CSS 共用。
- 使用 `orca-wp update-elementor-custom-code 31485 --code-file <檔案> --site 1688ggf` 更新既有項目，不另建第二份。詳細操作依 CLI 技能的 `references/elementor-custom-code.md`。

## 範本與掛載位置

| 範本 | 用途 | 整合 HTML 元件 | 外框 class | 原始目錄來源 |
|---|---|---|---|---|
| `5225` | 設計作品 | `ggfwtoc` | `ggf-work-toc-shell ggf-reading-toc-shell` | `[related_interior_card]` 元件 `11813da` 內的 `.related-interior-toc` |
| `370` | 文章 | `ggfatoc` | `ggf-article-toc-shell ggf-reading-toc-shell` | 元件 `43a3fea` 的 `[orca_toc height="240px" title="文章目錄"]` 所輸出的 `.orca-toc-wrapper` |
| `28772` | 設計師專訪 | `ggfitoc` | `ggf-interview-toc-shell ggf-reading-toc-shell` | 元件 `43a3fea` 的 `[orca_toc height="240px" title="文章目錄"]` 所輸出的 `.orca-toc-wrapper` |

- HTML 元件只負責獨立 `<aside>`、原生 `<details>/<summary>` 外框和 DOM 掛載程式，不是把文章或卡片改成 HTML。其他原生 Elementor 內容保持可編輯。
- 各範本保留自身短代碼、標題（作品目錄／文章目錄／專訪目錄）與掛載程式；HTML 元件內不含 `<style>`。
- 掛載程式移動既有目錄節點，不 clone、不重建第二個 `[orca_toc]`。保留原目錄的章節錨點、plugin event handlers、目前章節標示、mobile panel 和 overlay。
- 移動前以 comment marker 記錄來源位置，視窗回到手機／平板時把同一個節點放回原位置。`matchMedia` change 要能重複切換，不重複綁定 listener 或建立目錄。
- `370`、`28772` 只在桌機隱藏原本已空的目錄元件 `43a3fea` 與舊間距元件 `7a82978e`、`3ab00805`，不隱藏整個右側 CTA 容器；手機必須恢復來源元件可見。

## 響應式與互動契約

- `>=1720px`：左側目錄預設展開，寬 `230px`，左距 `max(20px, calc((100vw - 1720px)/2))`，top `140px`。可由 summary 收合，不能遮到中央內文。
- `1025–1719px`：左側窄版開合入口，預設收合；展開面板寬 `260px`，left `12px`，top `160px`。選章節後自動收合，避免覆蓋閱讀內容。
- `<=1024px`：獨立外框隱藏，既有目錄移回來源，由原插件／本站手機導覽處理，不另建新的手機浮動按鈕。以實際 plugin breakpoint 再確認平板顯示。
- 目錄採白底、淡藍 header、清楚的展開／收合文字及符號；維持 H2/H3 縮排、目前章節標示、hover 與鍵盤 focus。
- 目錄內容在自身區塊內捲動；共用 list 的 max-height 為 `min(440px, calc(100dvh - 250px))`，不可因章節多讓面板超出視窗。
- 作品右側公司卡片保持獨立，目錄展開不再隱藏公司資訊；「查看設計公司資料」「諮詢這間公司」仍排在卡片底部。

## 新增範本時

1. 先確認新範本用途、顯示條件與實際測試 URL，備份完整 Elementor JSON；不要改動其他 Single 條件、正文或 CTA。
2. 讀取上述最接近用途的 live 範本，參考掛載程式，不拿舊備份整份覆蓋。若新範本尚無目錄，使用現有 `[orca_toc]`；已有目錄則沿用，不重複產生。
3. 建立具獨立 element ID、繁中導覽器名稱及用途 class 的整合 HTML 元件；外框必須帶 `.ggf-reading-toc-shell`。程式的來源 selector、holder、marker 及初始化保護都依新範本調整，不能盲用 `43a3fea` 或作品卡片 selector。
4. 只掛載目錄，不搬動整個右側欄或 CTA。來源空元件／舊 spacer 若需桌機隱藏，在 `31485` 加新範本限定 selector；不得新增全站 `.elementor-element-43a3fea` 隱藏規則。
5. 不把目錄 CSS 複製到新範本；若需新用途的共用樣式擴充，在 `31485` 修改，並回歸測試既有三個範本。不要為新範本更動所有單頁寬度。
6. 保留手機原入口與還原路徑。整合不授權改寫既有作品或設計師專訪內容。

## 驗證與交付

- 回讀 Custom Code 的狀態、位置、條件與內容；逐一回讀範本 JSON，確認只改預期範圍。清 Elementor 與 WP Rocket 快取不等於前台成功。
- 公開頁確認 `#ggf-reading-toc-shared` 載入、範本 HTML 不再含重複目錄 CSS、同頁只有一份 `.orca-toc-wrapper`。
- 至少測 `1920px`、一般桌機（例如 `1512px`）、手機 `390px`；另檢查斷點兩側。實際量測目錄與內文位置，不以「左側固定」推定不遮擋。
- 測 summary 開合、目前章節標示、長目錄內捲動、點章節跳到正確標題、較窄桌機選章節後自動收合，以及連續桌機→手機→桌機的節點還原。
- 手機測原入口開啟、關閉、跳轉、overlay；文件不意外橫向溢出；作品公司按鈕與其他 CTA 保留且可見。
- 修改共用 CSS 時抽驗作品、文章、專訪三類實際 URL，另看首頁／不使用此目錄的頁面沒有誤套。
- 截圖交付物放專案 `output/1688ggf/<YYYYMMDD>-<任務>/`，備份／回讀 JSON 放 `tmp/1688ggf/`。不要以 tmp 檔作為長期共用 CSS 的管理來源。
