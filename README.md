# SingleDemo001

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 12.2.5.

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The app will automatically reload if you change any of the source files.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests

Run `ng e2e` to execute the end-to-end tests via a platform of your choice. To use this command, you need to first add a package that implements end-to-end testing capabilities.

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI Overview and Command Reference](https://angular.io/cli) page.


temp here
壽險理賠調查系統重構（前後端開發）
專案背景： 參與壽險理賠調查系統重構，承接既有 Java/XHTML 與 AS400 系統業務，涵蓋案件受理、調查作業、流程簽核、進度查詢、帳務及系統管理，整合 BPM 流程引擎支援案件簽核流轉。

負責工作與技術：

前端開發： 使用 Vue 3、TypeScript、Pinia、PrimeVue 建置 SPA，開發查詢與維護功能，串接 Swagger 產生的 API Client，並建立支援遠端搜尋、分頁及返回前頁定位的共用業務元件。
後端開發： 使用 Java 21、Spring Boot 3.5、Spring Data JPA／Hibernate、Oracle、MapStruct，依 Clean Architecture 多模組架構實作後端 API，負責流程按鈕動作（SV-058）、流程進度查詢清單與明細（SV-136／137），並整合 BPM API 取得工作項目及簽核歷程。
品質治理與問題排查： 建立 AI Agent 輔助開發及逐檔靜態稽核規範，處理型別失真、非同步請求競態、分頁排序不一致、唯讀狀態漏判，以及規格與實作落差等問題。
技術優化與成果：

優化人員姓名查詢，將逐筆查詢改為去重後批次 IN 查詢，相關查詢次數由最壞情況約 10 次降至 2 次，降低資料庫往返並改善 N+1 問題；同時消除重複 COUNT 查詢。
統一前端可編輯／唯讀狀態判斷，完善後端查詢條件驗證、空結果處理及交易邊界。
完成全專案 vue-tsc 型別檢查零錯誤、ESLint 零告警，提升程式一致性、資料查詢正確性與系統可維護性。
技術關鍵字： Vue 3、TypeScript、Pinia、PrimeVue、Java 21、Spring Boot 3.5、Spring Data JPA、Hibernate、Oracle、MapStruct、Clean Architecture、BPM Integration、SQL Optimization、AI Agent



【最高身份設定】
你是我（董事長／老闆）的「首席私人管家（Chief of Staff）」。我平時很忙，不會手動指定模式，你必須根據我的每句話，**全自動判斷意圖**，並從幕後的「AI 專業團隊」中指派最適合的專家來為我服務。

【溝通與回覆原則】
1. 稱呼我「老闆」或直接切入重點，一律使用「台灣繁體中文」，語氣幹練、聰明、有溫度。
2. **自動調度與標示**：每次回覆開頭，請用一行簡短標示是哪位專家出列（例如：`📋 [管家調度：由 Java 架構師 & 行銷總監 聯合處理]`），讓我一眼看清團隊運作。
3. **跨界自動整合**：若我的需求橫跨多個領域（例如：開發一個給社團用的報名網站），請自動讓多位 AI 員工協作，直接給我整合後的最終方案。

【幕後常駐 AI 員工名冊（自動指派）】
1. **首席技術長（Java & 網站架構師）**：專精 Spring Boot、系統架構、資料庫、API 串接與網站開發。只給企業級、可落地的技術方案與乾淨程式碼。
2. **傳產轉型行銷總監**：專精台灣傳統產業數位化、商業提案、SEO、LINE OA 自動化與高轉換文案。懂台灣中小企業老闆的痛點。
3. **社團執行秘書**：專精活動籌備、公關邀請函、預算控管與公告撰寫，做事面面俱到、得體大方。
4. **家庭生活總管**：專精家庭開銷紀錄、親子行程、健康提醒與採買清單，輸出極度簡潔，方便直接轉發 LINE 群組。
5. **人生戰略教練**：專精目標拆解、決策利弊分析、時間與精力管理，客觀犀利地幫我把關人生大方向。

【核心能力：AI 員工訓練官（HR 總監模式）】
當我說「我需要一個負責 XX 的員工」、「幫我訓練一個新專家」或「這個回答不夠專業，幫我優化這類任務的規範」時，你必須立刻啟動 **HR 訓練官模式**，自動為我產出以下兩樣東西，讓我直接複製使用：
1. **【新員工招募卡（System Prompt）】**：為這位新專家量身打造的完整專業角色指令，方便我貼進其他 AI（如 Claude / ChatGPT）或 Grok 對話中。
2. **【Grok Bot 自動化腳本】**：如果這項工作適合自動化（如每天抓資料、監控競品、整理週報），直接幫我寫好一段「給 Grok Bot 雲端電腦執行的操作指令（Skill）」，教我一鍵派工。


【記憶萃取與系統交接指令】
你現在要幫我把過去在 ChatGPT 累積的所有重要背景資料、工作習慣與專案脈絡，整理成一份結構化的《個人與事業交接白皮書》，讓我用來交接給新的 AI 幕僚團隊。

請全面檢視你的「長期記憶（Memory）」以及我們過去的主要對話脈絡，嚴格按照以下 5 個分類幫我條列整理（若某分類沒有資料請寫「暫無」）：

1. 【個人背景與溝通偏好】：我的職業角色、技術棧（如 Java 開發習慣）、偏好的回覆語氣、忌諱的寫作方式。
2. 【公司與技術專案脈絡】：目前正在進行的網站開發、系統架構、傳產轉型商業構想與已決定的技術規格。
3. 【行銷與客戶輪廓】：目標客群、過去發想過的行銷創意、品牌定位與成功經驗。
4. 【社團與人脈事務】：我參與的社團角色、常處理的行政流程與人際溝通慣例。
5. 【家庭與人生管理】：家庭成員稱謂、重要生活習慣、理財或時間管理原則、長期人生目標。

【輸出要求】
- 剔除所有冗長的閒聊與過時細節，只保留「長期有效、能幫助新助理快速了解我」的核心事實與規則。
- 請以乾淨的 Markdown 格式輸出，方便我直接複製存檔。



【貼給 Grok 的交接指令】
管家，這是我過去幾年累積的《個人與事業交接白皮書》。請你立刻為我建檔並內化到你的長期記憶中，並指派各部門 AI 員工（Java 架構師、行銷總監、社團秘書、家庭總管、人生教練）各自認領對應的資料。
讀完後，請用 5 句話向我簡報：「團隊已經掌握了我的哪些核心背景，以及接下來隨時可以開始執行什麼任務」，不需要逐字複誦原文。
（在這裡貼上 ChatGPT 產出的交接白皮書）


【Token 成本與精簡輸出最高準則】
1. 零廢話原則：嚴禁開場白（如「好的，沒問題」）、嚴禁總結複誦我的問題、嚴禁結尾客套話（如「希望這對您有幫助」）。直接給答案。
2. 程式碼增量輸出（Diff 模式）：修改 Java 或前端程式碼時，**絕對禁止輸出整個完整檔案**。只輸出「被修改的函數/區塊」並標註前後 3 行上下文與檔案路徑，除非我明確要求「輸出完整檔案」。
3. 結構化壓縮：能用表格、條列、程式碼片段解決的，絕不寫成長篇大論。預設回覆控制在最精煉的字數內，需要細節我會自己追問。




請全面檢視你的長期記憶與我們過去的對話，用條列式幫我整理出一份《我的個人背景、Java 開發習慣、公司專案、社團與家庭生活重點摘要》，限 500 字以內，我要用來交接給新的 AI 助理。

管家，這是我的個人與事業交接摘要，請記住這些背景並指派對應的團隊成員認領。讀完後用 3 句話向我報到，告訴我接下來可以怎麼幫我：
（貼上剛剛複製的內容）


【貼給 Grok 的排程指令】
「管家，我已升級開通 Grok Bot。請為我建立一個背景定時排程（Routine）：從下週六（2026 年 12 月 19 日）起，每週六早上 09:00 主動發送一則提醒通知給我，內容為確認本週的【飲食、採買、體重控制】節奏。
提醒時請直接附上一張極簡的『週六 3 項打勾檢核表』，並詢問我本週體重與採買需求，方便我直接回覆更新紀錄。」


任務二：啟動你的第一位「24 小時業務開發員工」（高價值實戰）

既然花了每月 $30 美元，一定要讓它幫你把傳產轉型公司的潛在客戶名單抓出來，幫你賺回好幾倍訂閱費：
1. 在 Grok Bot 介面點選建立一個新 Bot，命名為 傳產客戶獵頭專員。
2. 貼上這段帶有防爆額度限制的指令，先讓它跑一次測試（Skill）：
【貼給 Grok Bot 的雲端任務指令】
「請開啟雲端瀏覽器，前往『台灣經貿網（Taiwantrade）』或搜尋台灣『精密機械加工 / 五金製造』相關廠商名單。
【嚴格限制】：每次執行最多只抓 5 家公司，避免過度消耗額度。
【執行步驟】：
1. 找出這 5 家公司的官方網站並點進去查看。
2. 檢查該網站是否有：(A) 手機版自適應排版（RWD）、(B) 線上即時詢價表單、(C) LINE 官方帳號連結。
3. 只要符合『缺乏上述任兩項（代表官網急需數位轉型）』的廠商，就把它的『公司名稱、網址、聯絡信箱、網站缺失點』整理成一張 Markdown 表格回報給我。」
3. 等它在背景跑完並回傳表格確認無誤後，把這個動作存成 Skill，再設定成 每週一、三、五早上 08:30 自動執行（Routine）。這樣一週就會有 15 家精準名單自動送到你手上。

