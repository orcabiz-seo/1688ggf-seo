# 滑動圖片比較

使用者於 2026-10-06 指定《WA》（文章 ID 29845）投影布幕收起／放下的 `jetpack/image-compare` 為標準。以後要求「圖片比較」時，使用可左右拖曳的比較元件；不要交付靜態並排圖或只標示比較文字。

## 圖片與區塊

- 只有同一空間、拍攝角度與構圖完全一致，且狀態不同的兩張照片，才製作圖片比較，例如開燈／關燈、布幕收起／放下、窗簾開／關。僅同一空間、角度相似或不同視角都不能製作圖片比較，維持一般圖片或並排 Gallery。
- 配對前須實際檢視兩張照片，核對固定物件位置、透視線與取景範圍；不可只憑檔名、空間分類或「開燈／關燈」文字判斷。無法確認角度與構圖完全一致時不轉為比較元件，也不自行裁切、變形或生成影像來製造一致角度。
- 使用原有獨立照片，不改色、不生成替代照片、不刪除任何原畫面。圖片已合成在同一檔案、且任務限制不可拆圖時，先取得拆分授權，不以靜態圖代替滑動元件。
- 保留原有附件 ID、網址、alt 與左右順序；既有元件只需調整間距／圓角時，不重建或改為 Gallery。
- 單純狀態比較不是施工前後；除非來源確實如此，不增加「施工前／施工後」標籤。

使用站台已支援的 `jetpack/image-compare`，將以下示例的 ID、URL、alt 及尺寸換成實際附件資訊：

```html
<!-- wp:jetpack/image-compare {"imageBefore":{"id":29913,"url":"https://1688ggf.com.tw/wp-content/uploads/2026/10/wa-gallery-29855-panel-1.png","alt":"投影布幕收起","width":1275,"height":797},"imageAfter":{"id":29916,"url":"https://1688ggf.com.tw/wp-content/uploads/2026/10/wa-gallery-29855-panel-2.png","alt":"投影布幕放下","width":1275,"height":797}} -->
<figure class="wp-block-jetpack-image-compare"><div class="juxtapose" data-mode="horizontal"><img id="29913" src="https://1688ggf.com.tw/wp-content/uploads/2026/10/wa-gallery-29855-panel-1.png" alt="投影布幕收起" width="1275" height="797" class="image-compare__image-before"/><img id="29916" src="https://1688ggf.com.tw/wp-content/uploads/2026/10/wa-gallery-29855-panel-2.png" alt="投影布幕放下" width="1275" height="797" class="image-compare__image-after"/></div></figure>
<!-- /wp:jetpack/image-compare -->
```

## 間距與圓角

整行寬度與其他橫式圖片一致，保留上方圖片的既有下間距；比較元件本身 `margin:0 0 22px`。圓角裁切整個比較視窗（14px），不是替左右兩層影像各自倒角，以免滑桿中間產生圓角缺口。

CSS 必須限於目標正文的圖片比較元件；以下 `.ggf-target-gallery` 換成該文章實際圖庫容器，不修改全站所有比較元件：

```css
body.single .elementor-widget-theme-post-content .ggf-target-gallery>.wp-block-jetpack-image-compare{display:block;width:100%;max-width:100%;margin:0 0 22px;box-sizing:border-box}
body.single .elementor-widget-theme-post-content .ggf-target-gallery>.wp-block-jetpack-image-compare .juxtapose,
body.single .elementor-widget-theme-post-content .ggf-target-gallery>.wp-block-jetpack-image-compare .jx-slider{border-radius:14px;overflow:hidden}
body.single .elementor-widget-theme-post-content .ggf-target-gallery>.wp-block-jetpack-image-compare img{border-radius:0!important}
```

驗證兩張圖仍可正常左右滑動、元件寬度切齊、上下圖片不黏連、四角完整裁切且手機無水平溢位。回讀確認比較區塊以外的正文、FAQ、按鈕、SEO 及排程未變。無法登入排程文章預覽時，明確區分後台儲存已驗證與前台效果未驗證，不以回讀成功代替滑動功能測試。
