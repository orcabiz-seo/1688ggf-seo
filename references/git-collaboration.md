# 1688ggf-seo Git協作與主動提示

適用本技能檔案，不管理WordPress站台或其他技能儲存庫。來源：2026-12-01使用者要求把commit／push加入技能，供同仁在有變動時得到自動提示；這不是永久推送授權。

## 儲存庫識別與工作前檢查

- 共用遠端：`git@github.com:orcabiz-seo/1688ggf-seo.git`，或同一儲存庫的HTTPS網址 `https://github.com/orcabiz-seo/1688ggf-seo.git`；共用主分支為main。不要為了網址格式差異擅自改remote。
- 從當前實際載入的SKILL.md定位技能資料夾，解析symlink；不寫死任何員工的帳號／絕對路徑，也不把symlink本身改成另一份技能。
- 讀取 `git rev-parse --show-toplevel`、`git remote get-url origin`、`git status --short --branch`、`git branch --show-current`，確認操作目錄就是本技能獨立儲存庫、origin指向正確repo，並記錄起始HEAD、已暫存／未暫存及未追蹤檔。
- 目錄不是獨立repo、remote不符、detached HEAD、已有合併衝突或無upstream時，明確說明，不能自行init、換origin、切分支、猜upstream或把上層repo當本技能。可以繼續不受影響的已授權本機技能編輯，但不能宣稱Git已同步。
- 在有upstream時讀 `git rev-list --left-right --count HEAD...@{upstream}` 判斷本機ahead／behind。這使用本機遠端追蹤快照，未fetch時必須說明不代表GitHub最新狀態。
- 本機乾淨、無已知未推送commit時不為Git單獨打斷一般上稿工作；結束前再查一次。有變動時彙總一次，不每改一行就問。

## 主動提示的內容

| 狀態 | 提示與行動界線 |
|---|---|
| 有未提交檔案 | 列必要檔名與本次／原有異動區別，簡述變更；問「技能有修改尚未提交，是否要我commit？也要push到GitHub嗎？」 |
| 只有本機ahead | 列commit簡碼與數量，問是否push；不重複建立commit |
| 已知遠端behind | 提醒可能有同仁新版本，建議先查遠端差異；不直接pull覆蓋 |
| ahead與behind都有 | 回報分歧，先讀差異並請使用者決定整合方式；不force push、不自行merge／rebase |
| 遠端不可讀或無upstream | 回報已能確認的本機狀態及未知部分，不稱已同步，也不反覆要求登入 |

- 本次只要求更新技能時，先完成更新與驗證，交付時詢問是否commit／push；如果當次已明確授權兩者，直接執行不用重問。
- 「commit」只授權本機提交；「push」只推送已確認的commit，不順便提交其他修改。「commit並push」才涵蓋兩步，範圍仍限當次確認的檔案／commit。
- 預先存在的修改、別人已暫存的內容與無關檔案不自動納入。本次與原有修改重疊且無法乾淨分離時，先請確認，不直接git add整個檔案。
- 提醒不是背景監控；不建立cron、launchd、Git hook、排程、自動更新器或其他常駐程序，除非使用者另行要求。

## 明確授權後的commit／push

1. 重新確認repo、分支、status及授權範圍；檢查diff與原有暫存內容。僅指定路徑／必要hunk加入暫存，避免 `git add .` 或 `git add -A` 混入其他同仁資料。
2. 查核待提交內容不含Application Password、token、私鑰、Basic Authorization等憑證，也不把備份ZIP、下載圖片、output／tmp或`.DS_Store`混入技能commit。不把真實憑證印在對話或commit訊息。
3. 執行可用的skill-creator quick_validate；檢查變更的參考連結、相關腳本（如有）及 `git diff --cached --check`。失敗先修本次範圍，不提交未驗證或無關改動。
4. 用簡短具體訊息commit，例如 `docs: add skill Git collaboration reminders`。沿用既有Git身分，不為繞過錯誤更改全域user、SSH、credential helper或登入帳號；失敗如實回報。
5. 當次已要求同步／push時，確認origin後以唯讀 `git fetch origin` 更新遠端追蹤，再查要推送分支的差異。若有新遠端commit或分歧，停止push並報告，不自行整合、不amend他人commit、不reset或force push。
6. 共用main且確認沒有未整合的遠端更新時使用 `git push origin main`；僅在已確認應追蹤該分支且缺upstream時用 `-u`。當次指定其他分支則依授權分支，不自行改名或新開分支。
7. push成功後，以 `git ls-remote origin refs/heads/<已確認分支>` 比對本次本機commit SHA，並讀status確認未推送／未提交狀態。列commit、分支、GitHub連結；有保留的其他修改就如實說明，不宣稱工作目錄乾淨。
8. 權限拒絕時停止，不改remote或憑證來規避。若訊息已辨識帳號但拒絕寫入，區分SSH登入成功與repo無Write權限，請確認協作者邀請、正確帳號及權限；使用者說已修好後可重試一次，不建立重複commit。

## 其他同仁取得更新

- 共用GitHub有新版不代表所有電腦已更新。建議同仁在自己的技能repo檢查狀態，再明確要求同步；有本機修改先比對保留，不直接覆蓋。
- 當次明確要求拉新版時，乾淨且可fast-forward才可用 `git pull --ff-only`；有本機修改、分歧或衝突就停下請確認。不把「有變動提醒」當作自動pull授權。
- 驗證同步後仍保留已確認的統一規則、其他技能及既有共用連結；不聲稱已改動別人的聊天歷史或電腦。

## 每日技能同步與跨聊天彙整（2026-12-01）

- 使用者已持續授權Codex排程：每日台灣時間（Asia/Taipei）10:00更新／同步已核實GitHub來源的本機技能包；每日18:00彙整所有可讀取聊天當日新增／更正的技能及持續性指令，維護對應技能，檢查後commit並push至各自已確認的GitHub儲存庫，不需每日重問。
- 涵蓋所有可存取聊天的新使用者指令，保留人員、專案及任務適用範圍；一次性指示不擴為持續規則。記錄來源及處理進度；無法讀取的聊天或技能無對應遠端時明確列待處理，不宣稱全部同步完成。不將完整聊天或機密上傳GitHub。
- 保留工作樹、index及其他聊天正在編輯的內容；同步前fetch並核對遠端。可明確判斷的非衝突更新可直接整合，衝突先保留原件並回報，不強制覆寫、不刪除個人技能、不force push。驗證後只提交已確認完成的技能／指令變更。
- 此排程授權取代先前僅提醒、逐次要求commit／push確認及不建立排程的限制，僅限本排程範圍；不授權網站寫入或電腦UI控制。新增技能沒有已確認發布目的地時不擅自搬入1688ggf共用repo。Git提交名稱使用MANDY，Email須有已確認設定，缺少則回報。
- 排程已於本聊天建立為每日10:00及18:00兩項Codex自動化；跨聊天共用技能更新不代表改寫其他聊天歷史或同步所有裝置。
- 來源：2026-12-01使用者要求「以後每天早上10:00自動更新/同步技能包，每天18:00將今日有新增的技能/指令上傳去Github」，補充「包含所有的對話框」。

## 使用期間跨裝置技能同步（2026-12-01）

- 除每日10:00與18:00排程外，使用者已持續授權：每次開始技能相關工作、以及長任務進入下一次技能寫入階段前，先檢查該技能已確認的GitHub遠端；其他裝置已推送新版時，於保留本機改動的前提下直接同步，不再逐次詢問是否更新。
- 核對正確repo／remote／分支並fetch。工作樹乾淨且可fast-forward時直接更新；本機有變更時先完整保留工作樹及index，可明確判斷的非衝突變更可整合，遇到衝突保留原件並通知，不強制覆寫、不reset --hard、不force push，不擅自提交其他聊天尚未完成的內容。
- 同步完成重新讀取本次適用的最新技能再執行工作，保留較新的個人指令與未列模式規則。本條取代先前禁止自動pull或僅在另行指示才更新的同範圍舊限制。
- 此機只能取得其他裝置已推送至已確認GitHub遠端的內容；未推送的本機變更無法跨裝置取得。使用時檢查不是常駐即時監控，不聲稱已改寫所有聊天歷史或更新離線裝置。
- 來源：2026-12-01使用者補充「每天使用中若有其他裝置更新，就同步更新」。
