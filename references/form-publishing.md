# 設計作品表單、公司與建案關聯

先讀 [共用工作規則](workflow-profiles.md) 與 [作品原文保護](showcase-layout.md)；實作圖片再讀 [showcase-images.md](showcase-images.md)。

## 設計作品表單上架與關聯規則

- 設計作品來源表：`極簡風網站-作品上傳 (回覆)`，完整連結 `https://docs.google.com/spreadsheets/d/1BKpm5lvsosodMB9BCb7Og1JVAVolkti59vBpuqki_iE/edit?gid=858321022#gid=858321022`，spreadsheet ID `1BKpm5lvsosodMB9BCb7Og1JVAVolkti59vBpuqki_iE`。
- 設計公司來源表：`極簡風網站-公司介紹頁資訊上傳 (回覆)`，完整連結 `https://docs.google.com/spreadsheets/d/1cjMslSgJ-O-nVk-eIwpcXWLgxuc3s73_OZqrY85nTJ8/edit?gid=1522152413#gid=1522152413`，spreadsheet ID `1cjMslSgJ-O-nVk-eIwpcXWLgxuc3s73_OZqrY85nTJ8`，主要分頁 `表單回應 1`（sheetId `1522152413`）。此表只作為來源時保持唯讀，除非使用者明確要求更新。
- 表單上架建立的設計公司、建案與設計作品一律使用 `draft`，不得直接使用 `publish`、`future` 或其他公開狀態。完成欄位、媒體與關聯回讀後仍保持草稿，交由人工驗證及人工發布；任何自動流程都不得替人工執行正式發布。
- 試算表「官網已上架」欄同時作為流程狀態：空白＝尚未建立；`d`＝WordPress 草稿已建立、待人工驗證；`v`＝人工驗證後已正式發布；既有 `x` 保留原本人工標示語意，不可自動覆寫。
- 往後從上述作品來源表上架使用者指定列的文章後，必須將該列的 I 欄（標題「官網已上架」）填入小寫 `d`，並回讀確認。例如上架第 906 列，目標為 `I906`；只改指定儲存格，不改其他列、欄位、格式或公式。寫入前核對 spreadsheet ID、分頁 gid `858321022`、I 欄標題，以及該列公司／作品名稱，避免排序或插列後標錯資料。此規則是未來指定列上架流程的既定授權，不授權回填先前文章或批次修改其他列。
- 指定列上稿／補圖的既定授權統一採 Angela 的 I 欄回填規則：文章、圖片與必要關聯完成後台回讀核對後，直接填同列小寫 `d` 並回讀，無需重問。只改已核對的指定儲存格，不新增權限、不改分享設定、不覆寫 `v`／`x`；已為 `d` 只核對。電腦控制統一採 Mandy 規則，不直接操控電腦、應用程式或瀏覽器；只用已授權的資料連接／服務工具，沒有工具或寫入權限時明列尚未標記，不改用瀏覽器回填。
- 若缺少試算表寫入工具或權限，明確回報「文章已儲存，但 I<列號> 尚未標記 d」，不得省略狀態回填步驟或宣稱已完成；維持下述草稿完成條件，既有 `v`／`x` 不自動降級或覆寫。
- 文章與本次要求的圖片上架完成，並回讀核對 WordPress 內容、圖片附件、必要 ACF 欄位及應有的公司／建案關聯後，即可將指定列 I 欄標記為 `d`；不必等待文章正式發布或登入前台人工預覽。`d` 表示文章與圖片已儲存完成，不代表公開發布。若圖片尚未完成或必要寫入失敗，不新增完成標記，明確列出待補項目；既有標記不擅自清除。
- 草稿建立成功不等於「官網已上架」，不可標記為 `v`。`d` 只能由自動上架流程寫入；`v` 必須在人工正式發布並驗證公開頁後才可由人工或經使用者明確授權的流程寫入。
- 每次準備上架 `showcase`，在任何網站寫入前先向使用者提示「需先確認／建立設計公司與建案」，並列出：作品名稱、表單公司名稱、公司查找結果、表單建案名稱、建案查找結果，以及預計建立或沿用的物件。完成這個前置提示後，才依使用者授權進行建立與作品上架。
- Google 表單／試算表上架 `showcase` 前，必須先解析並核對設計公司與建案；不可只建立作品後留下未關聯資料。
- 設計公司使用 `interior` CPT。先以設計作品表的公司名稱查設計公司來源表，再以正規化後的公司名稱搜尋 WordPress，並以會員編號 `base_serial_number`、統一編號 `base_company_no`、官網網域 `base_official_site` 等可用的穩定資料交叉確認。名稱相近但證據不足時停止並回報，不可自行合併。
- 找到既有設計公司後，將其文章 ID 寫入作品關聯欄位。現有欄位包括單選 `sc_rel_id`（`field_67af56c32527c`）與新版 relationship `sc_rel_id_v2`（`field_6984095d039c2`）；寫入前先讀取目前範本實際使用者，未完成欄位遷移確認前預設同步寫入兩者，並回讀兩欄 ID。
- 找不到設計公司時，依試算表的公司名稱建立 `interior` 草稿，再填入表單確實提供的欄位。不得猜測會員到期日、續約次數、電話、統編、設立日期、服務項目、得獎、證照、社群網址或服務地區。
- 設計公司可用欄位包括：`base_serial_number`、`base_addr`、`base_service_local`、`base_tel`、`base_open_hour`、`base_company_no`、`base_created_at`、`base_intro`、`base_official_site`、`base_fb`、`base_ig`、`base_logo`、`base_banner`、`id_resume_award`、`id_resume_cert`、`id_service_item`、`id_empolyee`。只寫入有來源證據的值。
- 設計公司來源表欄位對應：會員編號→`base_serial_number`、公司名稱→`interior` 標題、營業地址→`base_addr`、服務地區→`base_service_local`、設計師／統包服務項目→`id_service_item`、聯絡電話→`base_tel`、服務時間→`base_open_hour`、統一編號→`base_company_no`、設立日期→`base_created_at`、公司介紹／經營理念→`base_intro`、官網／FB／IG→對應 URL 欄位、LOGO→`base_logo`、作品圖→`base_banner`、證照與得獎經歷→對應 repeater。表中的「相關建案作品」僅作查找線索，仍須逐筆確認建案物件與作品關聯。
- 建案使用建案 CPT；先以正規化建案名稱搜尋，再以縣市 `co_local`、地址 `co_addr` 與建案官網 `co_official_site` 交叉確認，避免不同縣市同名建案誤合併。
- 找到既有建案後，將其文章 ID 寫入作品 `sc_rel_co`（`field_67b0355c28caa`）；找不到時搜尋可靠資料及合格圖片，依 [建案流程](construction-publishing.md) 核對新建門檻。只填有證據的 `co_local`、`co_addr`、`co_houses` 等欄位，不猜測。
- 建案可用欄位包括：`co_banner`、`co_local`、`co_addr`、`co_houses`、`co_house_type`、`co_ping_min`、`co_ping_max`、`co_public_area_ratio_min`、`co_public_area_ratio_max`、`co_official_site`。
- 試算表「裝修地區」可轉為作品 `sc_local`，但只有在它確實也是建案所在地時才可用於 `co_local`；「建案總戶數」對應 `co_houses`，不是作品欄位。
- 表單的「屋況」值在新上架 `showcase` 時先正規化：若原值為「舊屋翻新」，作品 ACF `sc_house_condition` 與正文「作品資訊」的「房屋狀況」一律寫成「中古屋」。作品理念／簡介若原文提到「舊屋翻新」或其他用語，仍須原樣保留，不得因此改寫正文。
- 表單「室內格局-透天樓層數」若為空白、非數字或 `0`，不在正文格局中顯示樓層；若為大於 `0` 的數字，仍將原數值寫入作品樓層 ACF，並在「作品資訊」的「室內格局」既有房、廳、衛、陽台組合後追加 `，<中文數字>層樓透天`。例如房、廳、衛為 `2／2／2`、陽台為 `0`、樓層為 `2`，顯示為 `二房二廳二衛，二層樓透天`。
- 建立關聯物件後才建立或更新 `showcase`，並在最後回讀作品的公司與建案關聯 ID、關聯文章標題及狀態。只有作品與必要關聯都成功後，才可把試算表「官網已上架」更新為完成標記。

## 建案建立與圖片流程

建立建案前完整讀取 [construction-publishing.md](construction-publishing.md)，不可沿用單有名稱即建案的舊規則。

## 裝潢總價款缺值時的後台欄位（2026-12-04 使用者指定）

- 往後上架作品時，若試算表 T 欄「裝潢總價款」未提供或數字為 0，作品中繼資料的數值欄位 `sc_price` 一律填入數字 `0`，不可留空或填 null；寫入後回讀確認。
- 此為後台欄位填值規則，不代表實際費用為零。正文作品資訊仍省略未知／0 的裝潢總價整行，標籤不加預算區間；不猜測實際價格。
