# Elementor 卡片 Post View

## 適用範圍

將 `[orca_post_views]` 加入設計作品、建案或其他 Elementor Loop Item 卡片時，使用本規格。已套用的主要範本：

- `22953`：首頁設計作品卡片
- `14002`：設計作品彙整卡片
- `5444`：建案卡片
- `27752`：裝修專欄文章卡片 v2（`/articles` 與文章分類 Archive Loop Grid）

若媒體區使用設計作品輪播，取圖與順序依 [showcase-card-gallery.md](showcase-card-gallery.md)，不要為了加入瀏覽數改回特色圖片元件。

## 元件與結構

1. 先用 `orca-wp get-elementor-data <id> --site 1688ggf` 讀取並保存原始 JSON。
2. 確認圖片元件與圖片容器，不依外觀猜測 Elementor 結構。
3. 短代碼元件只填入 `[orca_post_views]`。
4. 短代碼元件設定 `_css_classes: sc-card-post-views`。
5. 將圖片與瀏覽數放在同一個媒體容器；媒體容器使用 `position: relative`，瀏覽數使用 `position: absolute`。
6. 已有媒體容器時不要再包一層。沒有媒體容器時，新增內層 container 包住原圖片與 Post View，其他卡片內容保持原順序。
7. 不要使用 `<span class="eye_view">`、內嵌 `<i>`、emoji 或依固定圖片高度計算的 `top`。

建議結構：

```text
卡片根容器
├── 媒體容器（position: relative）
│   ├── 原有動態圖片／作品輪播
│   └── Shortcode：[orca_post_views]（sc-card-post-views）
└── 原卡片內容
```

## 標準 CSS

將 `.CARD_SCOPE` 換成該範本卡片根 class，`.CARD_MEDIA` 換成媒體容器 class。CSS 必須留在範本範圍內，不可污染全站其他短代碼。

```css
.CARD_SCOPE .CARD_MEDIA {
  position: relative;
  width: 100%;
  overflow: hidden;
}

.CARD_SCOPE .sc-card-post-views {
  position: absolute;
  right: 16px;
  bottom: 16px;
  z-index: 3;
  width: auto;
  pointer-events: none;
}

.CARD_SCOPE .sc-card-post-views .elementor-widget-container {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 7px 11px;
  border: 1px solid rgba(255, 255, 255, .28);
  border-radius: 999px;
  background: rgba(17, 17, 17, .72);
  color: #fff;
  font-size: 13px;
  font-weight: 600;
  line-height: 1;
  box-shadow: 0 4px 12px rgba(0, 0, 0, .18);
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
}

.CARD_SCOPE .sc-card-post-views .elementor-widget-container::before {
  content: "\f06e";
  font-family: "Font Awesome 5 Free";
  font-weight: 900;
  font-size: 12px;
}

@media (max-width: 767px) {
  .CARD_SCOPE .sc-card-post-views {
    right: 12px;
    bottom: 12px;
  }

  .CARD_SCOPE .sc-card-post-views .elementor-widget-container {
    gap: 5px;
    padding: 6px 9px;
    font-size: 11px;
  }
}
```

若 Elementor 舊設定仍產生 `_position`、`top`、`left` 或固定 offset，移除舊定位設定，或在範本 scope 內精準覆寫。不要使用全站 `!important`；只有舊 Elementor 產生的定位規則無法移除時，才在該卡片 scope 使用。

## 圖片容器注意事項

- 保留原圖片比例與高度。新增 wrapper 後若原圖片依賴父層高度，替 wrapper 明確設定原比例，例如 `aspect-ratio: 4 / 3`，並讓圖片、連結與 widget container 使用 `width: 100%; height: 100%`。
- Post View 的 `pointer-events` 必須為 `none`，不可阻擋圖片或整張卡片連結。
- 不可把 Post View 放進文字內容容器，也不可讓它占用正常文流高度。

## 寫入與驗證

```bash
orca-wp update-elementor-data <id> --file <json> --site 1688ggf
orca-wp get-elementor-data <id> --site 1688ggf --output <readback-json>
orca-wp regenerate-elementor-css <id> --site 1688ggf
orca-wp flush-elementor-cache --site 1688ggf
orca-wp flush-wp-rocket --site 1688ggf
```

前台至少確認：

- 實際引用頁顯示眼睛圖示與數字，不是字面短代碼。
- 桌機距媒體容器右、下各 16px；手機各 12px。
- 背景為 `rgba(17, 17, 17, .72)`，圓角為 `999px`。
- 圖片尺寸、卡片欄寬、內容順序與連結未改變。
- 頁面沒有水平溢位。
