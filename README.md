# 1688ggf SEO 團隊技能

極簡風居家裝潢平台的共用工作規則，供同仁透過支援技能的AI助理執行文章SEO、作品草稿上架、設計師專訪、公司與建案關聯，以及Elementor共用元件維護。

本技能整合 **Mandy／Angela** 工作規則：使用者已分兩批確認二十三項共用規則，不再依操作者切換或選擇員工模式；依內容類型與當次授權套用適用流程。這是技能文件，不是WordPress外掛，也不會自行發布文章或在背景同步Git。

- GitHub：[orcabiz-seo/1688ggf-seo](https://github.com/orcabiz-seo/1688ggf-seo)
- 共用主分支：`main`
- AI執行規則：[SKILL.md](SKILL.md)
- 已確認的共用工作流程：[workflow-profiles.md](references/workflow-profiles.md)
- Git協作規則：[git-collaboration.md](references/git-collaboration.md)

## 第一次安裝

先確認使用的工具能讀取本機技能，並具有此GitHub儲存庫的讀取權限。透過SSH連線時，SSH key須綁定正確GitHub帳號；推送另外需要儲存庫Write權限及已接受的協作者邀請。

以下擇一安裝；若目標目錄已存在（包括共用連結），先請助理比對，**不要刪除或覆蓋舊技能**。

Codex預設技能目錄：

```bash
git clone git@github.com:orcabiz-seo/1688ggf-seo.git ~/.codex/skills/1688ggf-seo
```

使用Claude個人技能目錄時：

```bash
git clone git@github.com:orcabiz-seo/1688ggf-seo.git ~/.claude/skills/1688ggf-seo
```

若同一台電腦讓多個工具共用技能，可沿用既有symlink及單一實體repo，不必各自複製一份。更新後請助理重新讀取本技能；仍無法識別時，依所用工具的方式重新載入技能。

技能不包含WordPress、Google試算表或圖片服務的登入憑證；相關能力仍須由使用者在各工具中另行授權。不要把Application Password、token或私鑰放入repo。

## 怎麼使用

文章、作品、建案、專訪與社群草稿依已確認的共用規則執行，不必指定Mandy或Angela。請直接說明內容、來源與操作範圍，例如：

```text
依共用作品上稿流程，將試算表第 X 列作品建立為後台草稿，圖片用附件 ZIP。
```

```text
將試算表第 X 列作品建立草稿；內文改用以下內容：……
```

```text
用 1688ggf-seo 優化這篇一般文章，保留發布狀態：〈文章網址〉
```

```text
只修正這篇設計師專訪重複的 FAQ，其他內容與公司卡不要動：〈文章網址〉
```

二十三項規則均已統一，不再詢問員工模式；當次明確指示仍優先，局部修改不擴張成完整上稿。不要用同仁姓名、電腦帳號或ZIP時間猜測流程。

共用規則採用來源：Mandy＝建案摘要、新草稿初始顯示基數、住宅圖片動線、同空間直圖、無建案關聯但來源有名稱、電腦控制；Angela＝建案標題、建案正文缺值、平配圖、試算表I欄回填。其餘十三項中，前十二項採Mandy，第十三項FB配圖依當次指定範圍，不預設ZIP來源或排除建案圖／平面圖。完整二十三項以[工作規則](references/workflow-profiles.md)為準。

## 重要界線

- 新建設計作品、設計公司及建案維持草稿，交由人工驗證與發布；一般文章排程另需明確指令及適用審核條件。
- 既有作品或專訪遵守原文保護；只改標題、FAQ或圖片時，不連帶重寫其他內容。
- Rank Math title預設不修改；作品原有《作品名稱》逐字保留。
- FAQ只保留一套可見問答與一致schema；輪播依正文圖片首次出現順序、不額外插封面、同圖一次。
- 技能中的初始顯示基數不等於真實瀏覽量，不用於流量或成效報告。

細節請讀[主技能](SKILL.md)及對應參考文件；本README不取代正式規則，當次使用者的明確指示優先。

## 有修改時，助理會怎麼提醒？

助理使用此技能時，會在工作前後檢查本技能repo：

- 有未提交修改：提示是否commit，並詢問是否一併push。
- 已commit但尚未push：提示未推送的commit，不再重複提交。
- 已知遠端有新版本或分歧：提示先比對，不直接pull、覆蓋或強制推送。
- 沒有變動：不重複打擾。

**檢查與提示不是commit／push授權，也不是背景監控。** 助理未使用技能時，不會自動監看檔案；其他同仁須先取得含此規則的版本。未刷新遠端時，助理只能確認本機追蹤快照，不能稱已確認GitHub最新狀態。

## 提交與推送修改

可以直接請助理處理：

```text
檢查這次技能修改，驗證後幫我 commit 並 push 到 origin/main。
只納入這次確認的檔案，保留其他同仁尚未提交的修改。
```

只說「commit」不包含push；只說「push」不代表可以順便提交其他修改。助理會檢查差異、憑證、技能格式及遠端狀態，再依授權執行，完成後提供commit連結並核對遠端SHA。

手動操作時，先進入實際技能repo，再檢查：

```bash
git status --short --branch
git diff
```

例如本次只更新README，確認內容及暫存區沒有無關修改後：

```bash
git add -- README.md
git diff --cached
git diff --cached --check
git commit -m "docs: update team README"
git fetch origin
git rev-list --left-right --count HEAD...origin/main
```

只有目前分支為main、遠端behind數為0且沒有未整合更新時，才推送：

```bash
git push origin main
```

若有分歧或新遠端commit，先停止並請助理比對，不使用force push、reset或直接覆蓋。推送失敗不需要再建立相同commit；先修正權限或連線問題。

## 同步同仁的新版本

先請助理處理最安全：

```text
檢查 1688ggf-seo 的本機修改及 GitHub 新版本；乾淨且可 fast-forward 時才同步，
有衝突或本機修改先列出讓我確認，不覆蓋。
```

手動更新時，在實際技能repo先讀status；只有工作目錄乾淨、分支為main且upstream正確指向origin/main時才執行：

```bash
git pull --ff-only
```

遇到錯誤先停下比對，不刪除本機變更，也不要從ZIP直接覆蓋整份資料夾。GitHub更新不會自動更新每位同仁的電腦。

## 文件入口

| 工作 | 文件 |
|---|---|
| 共用規則與任務路由 | [SKILL.md](SKILL.md) |
| 已確認的共用工作流程 | [工作規則](references/workflow-profiles.md) |
| 一般文章及封面 | [文章上稿](references/article-publishing.md) |
| 表單、公司與建案關聯 | [表單上稿](references/form-publishing.md) |
| 作品原文與標題保護 | [作品版面](references/showcase-layout.md) |
| 作品圖片與圖庫 | [作品圖片](references/showcase-images.md) |
| 建案資料與圖片 | [建案上稿](references/construction-publishing.md) |
| 設計師專訪 | [專訪流程](references/designer-interviews.md) |
| 技能commit／push提醒 | [Git協作](references/git-collaboration.md) |

維護規則時修改對應文件，保留已確認的統一規則與當次操作範圍，並檢查本地參考連結。可請具備skill-creator的助理執行技能格式驗證；格式驗證不等於WordPress前台、SEO分數或實際上稿流程已驗證。
