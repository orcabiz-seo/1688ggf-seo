# 文末雙按鈕標準

來源：2026-10-06 讀取《伴讀》文章 ID 29515，網址 `https://1688ggf.com.tw/showcases/curved-wood-parent-child-home-design`。使用者貼出的連結顯示文字與 href 不同，本標準以實際 href 指向的《伴讀》為準。

「點擊查看更多」連至 `https://1688ggf.com.tw/showcases/`；「加Line進行免費諮詢」連至 `https://lin.ee/Xm2aQnN`。若當次使用者指定其他目的地，以當次指示為準。

## Gutenberg 結構

```html
<!-- wp:buttons {"layout":{"type":"flex","justifyContent":"center"},"className":"ggf-showcase-actions"} -->
<div class="wp-block-buttons ggf-showcase-actions"><!-- wp:button {"className":"ggf-showcase-action ggf-showcase-action--more"} -->
<div class="wp-block-button ggf-showcase-action ggf-showcase-action--more"><a class="wp-block-button__link wp-element-button" href="https://1688ggf.com.tw/showcases/">點擊查看更多</a></div>
<!-- /wp:button -->
<!-- wp:button {"className":"ggf-showcase-action ggf-showcase-action--line"} -->
<div class="wp-block-button ggf-showcase-action ggf-showcase-action--line"><a class="wp-block-button__link wp-element-button" href="https://lin.ee/Xm2aQnN" target="_blank" rel="noreferrer noopener">加Line進行免費諮詢</a></div>
<!-- /wp:button --></div>
<!-- /wp:buttons -->
```

## 樣式與互動

以下 CSS 只限正文中的指定 class。相較來源的 `body.single-showcase`，使用 `body.single` 支援使用者要求的一般文章；視覺數值及互動維持來源設定。已載入相同規則時不重複加入 CSS。

新維護的共用CSS沿用主技能指定的Custom Code管理位置，先回讀現有規則，不在每篇正文複製本範例style。只有當次明確限定單篇局部樣式、且共用規則不足時才使用局部scope；保存技能不授權修改網站Custom Code。

```html
<!-- wp:html -->
<style>
body.single .elementor-widget-theme-post-content .ggf-showcase-actions{display:flex;justify-content:center;gap:14px;margin:36px 0 12px;flex-wrap:wrap}
body.single .elementor-widget-theme-post-content .ggf-showcase-action{margin:0}
body.single .elementor-widget-theme-post-content .ggf-showcase-action .wp-block-button__link{display:inline-flex;align-items:center;justify-content:center;min-width:190px;min-height:50px;padding:12px 24px;border:2px solid transparent;border-radius:999px;font-size:16px;font-weight:700;line-height:1.4;text-align:center;text-decoration:none;box-shadow:0 8px 20px rgba(21,57,96,.16);transition:transform .2s ease,box-shadow .2s ease,background-color .2s ease,color .2s ease,border-color .2s ease;box-sizing:border-box}
body.single .elementor-widget-theme-post-content .ggf-showcase-action--more .wp-block-button__link{background:#245b92;color:#fff;border-color:#245b92}
body.single .elementor-widget-theme-post-content .ggf-showcase-action--line .wp-block-button__link{background:#06c755;color:#fff;border-color:#06c755}
body.single .elementor-widget-theme-post-content .ggf-showcase-action .wp-block-button__link:hover,body.single .elementor-widget-theme-post-content .ggf-showcase-action .wp-block-button__link:focus-visible{transform:translateY(-3px);box-shadow:0 12px 26px rgba(21,57,96,.24);filter:brightness(1.04)}
body.single .elementor-widget-theme-post-content .ggf-showcase-action .wp-block-button__link:focus-visible{outline:3px solid rgba(36,91,146,.3);outline-offset:4px}
body.single .elementor-widget-theme-post-content .ggf-showcase-action .wp-block-button__link:active{transform:translateY(0) scale(.98);box-shadow:0 5px 12px rgba(21,57,96,.18)}
@media(max-width:600px){body.single .elementor-widget-theme-post-content .ggf-showcase-actions{gap:10px}body.single .elementor-widget-theme-post-content .ggf-showcase-action{width:100%}body.single .elementor-widget-theme-post-content .ggf-showcase-action .wp-block-button__link{width:100%;min-width:0}}
</style>
<!-- /wp:html -->
```

保留正常的三種回饋：hover 上浮 3px 並增強陰影／亮度、focus-visible 相同上浮及外框、active 回到原位並縮至 .98。桌機按鈕群置中且可換行；600px 以下各自滿版，不水平溢位。`box-sizing:border-box` 是滿版寬度的安全約束，不改變配色或圓角。

寫入後核對每個按鈕僅一個、文字與 href 正確，並於前台檢查配色、圓角、互動及手機版；保留其他正文、圖片、FAQ、分類與 Rank Math title。不可因保存這個樣式而主動改寫來源文章或批次套用到所有舊文章。
