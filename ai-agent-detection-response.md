---
title: AI 代理人開始動手做事，企業如何看見並控制它的行動？
subtitle: 從一份企業安全報告看權限、提示注入與 AI 安全偵測
date: 2026-12-08
language: zh-Hant-TW
sources:
  - type: 報告
    title: Securing the enterprise with AI detection and response
    url: https://wp.technologyreview.com/wp-content/uploads/2026/11/MITTR-Crowdstrike-e-Brief-final-30nov2026.pdf
---

# AI 代理人開始動手做事，企業如何看見並控制它的行動？

**從一份企業安全報告看權限、提示注入與 AI 安全偵測**

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。

客戶經理請 AI 代理人準備續約資料。代理人讀取筆電上的合約、查詢客戶關係管理系統（CRM）與定價工具，再分享草稿。最後交出的文件看起來沒問題，但安全人員可能還不知道：代理人讀了哪些客戶資料？使用了誰的權限？有沒有把資料送到不該去的地方？

這是 [MIT Technology Review Insights 報告](https://wp.technologyreview.com/wp-content/uploads/2026/11/MITTR-Crowdstrike-e-Brief-final-30nov2026.pdf#page=4)舉出的情境。當 AI 開始操作工具，資安人員除了看最終產出，也要了解它**如何完成任務**。單一動作各自看似正常，接起來卻可能形成跨越權限邊界的路徑。

這份 2026 年 12 月報告由 CrowdStrike 贊助，兩位受訪者皆任職該公司。MIT Technology Review Insights 表示，報告的研究結果由其獨立蒐集與報導。本文將 AI 偵測與回應（AI detection and response，AIDR）視為一種安全能力的分類，而非預設特定產品必然有效。

## 代理人用得越多，能碰觸的系統也越廣

代理人通常接收目標、選擇步驟，並透過工具讀取或改變外部世界。它可能在筆電上開啟文件、執行程式，也可能透過應用程式介面（API）存取雲端服務。模型提供判斷與生成能力，**決定代理人能造成什麼影響的，還包括工具、身分、權限與執行環境**。

[McKinsey 2026 年調查](https://www.mckinsey.com/~/media/mckinsey/business%20functions/quantumblack/our%20insights/the%20state%20of%20ai/the-state-of-ai-in-2026-on-the-road-to-roi.pdf#page=6)顯示，在年營收至少 10 億美元的受訪者所屬組織中，表示已在一個以上職能擴大部署 AI 代理人的比例，由 2025 年的 27% 升至 2026 年的 40%。這是受訪者回報的部署階段，不能直接解讀為所有企業、所有代理人或投資報酬率的變化。

<div class="figure chart" role="group" aria-label="大型組織的 AI 代理人使用階段，2025 年與 2026 年比較">
<div class="figure-kicker">圖表 01 · 原報告第 3 頁改繪</div>
<h3>大型組織正從嘗試走向擴大部署</h3>
<p class="figure-intro">年營收至少 10 億美元之組織，受訪者回報比例</p>
<div class="legend"><span class="swatch old"></span>2025 <span class="swatch new"></span>2026</div>
<div class="bar-row"><strong>至少已擴大部署</strong><div class="bar-pair"><div class="bar old" style="--value:27"><span>27%</span></div><div class="bar new" style="--value:40"><span>40%</span></div></div></div>
<div class="bar-row"><strong>試點</strong><div class="bar-pair"><div class="bar old" style="--value:18"><span>18%</span></div><div class="bar new" style="--value:17"><span>17%</span></div></div></div>
<div class="bar-row"><strong>實驗</strong><div class="bar-pair"><div class="bar old" style="--value:25"><span>25%</span></div><div class="bar new" style="--value:16"><span>16%</span></div></div></div>
<div class="bar-row"><strong>未使用代理人</strong><div class="bar-pair"><div class="bar old" style="--value:30"><span>30%</span></div><div class="bar new" style="--value:27"><span>27%</span></div></div></div>
<p class="figure-source">資料來源：MIT Technology Review Insights 報告第 3 頁；<a href="https://www.mckinsey.com/~/media/mckinsey/business%20functions/quantumblack/our%20insights/the%20state%20of%20ai/the-state-of-ai-in-2026-on-the-road-to-roi.pdf#page=6">McKinsey，2026，第 6 頁</a>。問題僅詢問至少一項職能經常使用 AI 的受訪者，結果再換算至完整樣本；2026 年大型組織 n＝595。各年為調查結果比較，不表示同一批企業的追蹤結果。</p>
</div>

調查顯示大型組織的部署進度，但看不出這些代理人是否安全。各組織的流程與資料敏感度不同，不能用單一比例推斷風險。

## 從一個請求追到實際後果

傳統自動化通常由事先指定的規則決定路徑；代理人可能根據任務和取得的內容，動態決定下一步。兩者不是完全對立：代理人仍受程式與工具限制，只是路徑未必能由人預先逐步列出。

<div class="figure chain" role="group" aria-label="續約任務的行動鏈與安全檢查">
<div class="figure-kicker">圖表 02 · 依原報告第 4 頁情境整理</div>
<h3>從一個請求，追到資料流向</h3>
<p class="figure-intro">同一項任務經過多個系統，每一步都有不同的檢查重點。</p>
<ol class="risk-flow">
<li><div><b>提出請求</b><span>客戶經理委託代理人準備續約資料</span></div><p><strong>檢查：</strong>誰發起？哪個代理人接手？</p></li>
<li><div><b>讀取合約</b><span>代理人開啟筆電上的文件</span></div><p><strong>風險：</strong>文件中的指令可能誘導代理人偏離任務。</p></li>
<li><div><b>查詢資料</b><span>代理人存取 CRM 與定價工具</span></div><p><strong>控制：</strong>限制權限，確認只讀取這次任務所需的資料。</p></li>
<li><div><b>產出與分享</b><span>代理人彙整並分享草稿</span></div><p><strong>檢查：</strong>分享對象和目的地是否在核准範圍？</p></li>
</ol>
<p class="figure-source">任務情境依<a href="https://wp.technologyreview.com/wp-content/uploads/2026/11/MITTR-Crowdstrike-e-Brief-final-30nov2026.pdf#page=4">原報告第 4 頁</a>整理；檢查與控制為本文依情境歸納，並非已發生的事件。</p>
</div>

值得查的是各步驟之間的關係：這個查詢是不是為了這項任務？代理人查到的是否仍屬於同一名客戶？結果送給誰？如果只看最終草稿，可能看不見中間曾經讀到其他客戶資料；如果只看一筆 CRM 存取紀錄，也未必能知道它來自哪次代理人任務。

因此，**稽核紀錄需要把請求、發起人、代理人、授權、工具呼叫、資料存取與目的地串起來**。報告提出這條稽核路徑；本文進一步區分發起人、代理人與授權。實際能否做到仍取決於各系統是否提供可關聯的識別碼與紀錄。時間戳接近不等於因果關係；當多個任務共用帳號，歸屬會更加困難。

## 給代理人的權限，不該只是複製人的權限

員工可能有權處理多個客戶，但某一次續約任務只需要其中一份合約。若代理人直接繼承員工全部權限，代理人拿到的權限便可能超出這次任務的需要。帳號若被共用，事後也很難分辨是員工、哪個代理人，還是哪個自動化流程採取行動。

[NIST 2026 年的概念文件](https://www.nist.gov/news-events/news/2026/02/new-concept-paper-identity-and-authority-software-agents)討論了代理人的識別、授權與稽核。實務上可把這些需求整理成四個問題：**誰委託、哪個代理人、為了什麼任務、在多長時間內可以做什麼**。

例如，查閱客戶 A 的續約資料時，只開放該客戶必要的讀取權限；授權在任務結束或期限到達後失效。發送到外部、修改價格或刪除紀錄等高影響操作，則可設為額外審核。這些措施要由身分系統、應用程式或工具端執行；單靠提示詞要求代理人「不要越權」，不是可靠的權限邊界。

檢查服務帳號、憑證輪替、授權範圍與撤銷能力，可以幫助企業了解自己的代理人身分管理缺口。

## 提示注入：把資料誤認為命令

代理人處理的資料不一定可信。外部郵件、網頁、文件或工具回傳值，可能包含試圖改變代理人行為的文字。若代理人把這些內容當成高優先權指令，就可能偏離原本任務。攻擊者不需要直接取得模型的系統設定，也可能利用代理人原本就能讀到的內容影響下一步。

[NIST 的 2025 年實驗](https://www.nist.gov/news-events/news/2025/01/technical-blog-strengthening-ai-agent-hijacking-evaluations)在五項選定的注入任務中，平均劫持成功率為 57%；每項攻擊最多嘗試 25 次後，平均成功率升至 80%。這是特定模型、任務與攻擊設計下的實驗結果，不能推論任何企業代理人都會有相同成功率。它提醒我們：一次測試沒有成功，並不代表持續重試也不會成功。

以續約情境來看，若一份文件試圖要求代理人把資料送到另一個位置，防禦者需要檢查輸入來源、身分與權限、工具與目的地，以及攔截和調查能力。**可疑文字是線索，風險高低取決於代理人能否執行受影響的動作。**

| 觀察角度 | 可以檢查什麼 | 可能的控制 |
|---|---|---|
| 輸入 | 外部內容與任務指令是否混在一起 | 將不可信內容標記為資料，限制其可影響的操作 |
| 身分與權限 | 代理人能否讀取任務以外的資料 | 獨立身分、最小權限與限時授權 |
| 工具與目的地 | 是否呼叫未核准工具或傳送到陌生位置 | 工具允許清單、目的地限制、對外傳送審核 |
| 調查與處置 | 能否把呼叫、身分、資料及結果串接 | 保留可關聯紀錄；必要時撤銷權限或中止工作 |

沒有任何一列能獨立解決所有問題。例如允許清單能縮小工具範圍，卻無法保證合法工具不被用來處理不該讀取的資料；監控也只有在紀錄完整、警示有人處理時才有價值。

## 影子 AI 反映風險，也反映需求

員工未經核准使用 AI，不一定是刻意規避規定。CrowdStrike 資訊長 Justin Acquaro 認為，這也可能反映現有工具無法滿足工作需求。如果只下禁令、沒有好用的替代工具，企業可能更難掌握資料流向。報告引用墨爾本大學與 KPMG 的研究，指出受訪員工自陳的資料上傳與違反規範行為。

<div class="figure stats" role="group" aria-label="員工使用 AI 的風險數據">
<div class="figure-kicker">圖表 03 · 原報告第 5 頁改繪</div>
<h3>使用 AI 的受訪員工回報的兩種行為</h3>
<div class="stat-grid"><div class="stat"><strong>48<span>%</span></strong><p>曾將公司資訊（如財務、銷售或客戶資訊）上傳至公開 AI 工具。</p></div><div class="stat"><strong>44<span>%</span></strong><p>曾以違反組織政策或指引的方式使用 AI。</p></div></div>
<p class="figure-source">來源：<a href="https://mbs.edu/-/media/PDF/Research/Trust_in_AI_Report.pdf#page=77">墨爾本大學與 KPMG，2025，圖 44</a>；MIT Technology Review Insights 報告第 5 頁；另見<a href="https://fbe.unimelb.edu.au/newsroom/media-release-global-study-reveals-trust-of-ai-remains-a-critical-challenge-reflecting-tension-between-benefits-and-risks">大學研究摘要</a>。數值為在工作中使用 AI 的受訪者自陳「曾經」的比例（包含很少至非常頻繁）；兩項行為可能重疊，不可相加，也不代表確認發生外洩。</p>
</div>

原研究圖表將「很少」與「有時到非常頻繁」分開：上傳公司資訊者「很少」為 14%、「有時到非常頻繁」為 34%；違反政策或指引者分別為 13% 與 31%。這些是受訪者自己回報的行為，不代表每次上傳都造成資料外洩，也不能直接推算某家企業的事件發生率。治理的起點應是理解員工要完成什麼工作，提供可核准的服務與清楚的資料邊界，再透過教育和監測確認是否可行。

## AIDR：追蹤代理人的行動，必要時介入

報告將 AIDR 描述為一組能力：發現 AI 使用、追蹤代理人活動、執行政策，並在執行期間偵測、調查及回應風險。它與治理、態勢管理、存取控制、AI 防火牆和資料外洩防護（DLP）互補；不同廠商對 AIDR 的功能邊界可能不同，不能只看產品名稱。

<div class="figure questions" role="group" aria-label="AI 偵測與回應的三個問題">
<div class="figure-kicker">圖表 04 · 依原報告第 6 頁整理</div>
<h3>從發現到控制的三個問題</h3>
<div class="question-grid"><div><b>01 / 發現</b><p>AI 在哪裡運作？哪些代理人已獲組織核准？</p></div><div><b>02 / 執行期間</b><p>代理人存取、呼叫、執行或變更了什麼？</p></div><div><b>03 / 控制</b><p>越過政策邊界時，哪些動作可以阻擋或圍堵？</p></div></div>
<p class="figure-source">依<a href="https://wp.technologyreview.com/wp-content/uploads/2026/11/MITTR-Crowdstrike-e-Brief-final-30nov2026.pdf#page=6">原報告第 6 頁</a>改繪。</p>
</div>

報告特別強調端點：代理人若在使用者裝置上執行，端點紀錄可能看到本機程序、檔案或命令。但這不是所有代理人的共同起點。純雲端代理人可能根本不在員工筆電執行；即使本機有紀錄，也不一定能看到雲端軟體服務（SaaS）內部的資料操作或雲端工作負載。報告也強調，端點事件須與任務、身分及下游 SaaS、雲端活動關聯；實務上應依架構串接各類訊號。

評估方案時，可要求供應商展示一個完整任務：從使用者發起，到代理人呼叫工具、存取資料、產生警示及停止後續動作。再確認哪些事件來自實際系統紀錄，哪些只是模型自行回報的文字；後者可以協助調查，但不應被視為唯一證據。

## 從小範圍開始，先測能不能收回控制權

原報告建議企業在未來六到十二個月盤點代理人、工具與影子 AI，強化治理、依風險分級、採取最小權限與限時授權，並監控代理人。以下依報告原則整理起步方式，先選擇業務價值明確、資料範圍有限的工作流程。

<div class="figure pilot" role="group" aria-label="代理人試點與撤權演練的六個步驟">
<div class="figure-kicker">實務流程 · 本文依報告原則整理</div>
<h3>代理人試點：從一個任務開始</h3>
<p class="figure-intro">先縮小範圍，再驗證出問題時能否收回控制權。</p>
<ol class="pilot-flow">
<li><b>選定任務</b><span>價值明確、資料範圍有限</span></li>
<li><b>畫出路徑</b><span>列出身分、工具、資料與目的地</span></li>
<li><b>設定權限</b><span>最小權限、限時授權與必要核准</span></li>
<li><b>確認紀錄</b><span>核對各系統能否串回同一次任務</span></li>
<li><b>演練中止與撤權</b><span>模擬越界，測試阻擋、撤權與通知</span></li>
<li><b>檢視結果</b><span>衡量時間、人工負擔與誤報漏報</span></li>
</ol>
<p class="flow-warning"><strong>停止代理人之後：</strong>繼續確認下游工作、有效憑證與資料副本；已送出的請求不一定會自動停止。</p>
<p class="figure-source">依<a href="https://wp.technologyreview.com/wp-content/uploads/2026/11/MITTR-Crowdstrike-e-Brief-final-30nov2026.pdf#page=7">原報告第 7 頁</a>的優先事項及本文實務步驟整理。</p>
</div>

1. **畫出路徑**：列出使用者、代理人、模型、工具、資料來源、輸出目的地與執行位置。
2. **設定邊界**：為每個工具與資料來源指定最小權限、期限及禁止的動作；高影響行為安排人工核准。
3. **確認紀錄**：測試能否依任務識別碼串接身分、工具呼叫、資料存取與對外傳送紀錄，並明列看不到的部分。
4. **演練處置**：模擬代理人存取錯誤客戶資料或準備送往錯誤目的地，驗證阻擋、撤權、中止與通知的實際效果。
5. **衡量取捨**：記錄完成任務所需時間、人工審核負擔、誤報及漏報；依結果調整授權和控制，而非只看部署數量。

停止代理人，不代表已送出的 API 請求和下游工作也會停止；已外洩的資料也不會自動收回。演練需要涵蓋下游工作、尚未失效的憑證、資料副本與復原流程。組織需要知道哪些動作能被阻止、哪些只能事後發現，以及出錯後由誰負責處理。

## 來源

- [MIT Technology Review Insights，Securing the enterprise with AI detection and response](https://wp.technologyreview.com/wp-content/uploads/2026/11/MITTR-Crowdstrike-e-Brief-final-30nov2026.pdf)，2026 年 12 月，CrowdStrike 贊助。
- [McKinsey，The State of AI in 2026: On the road to ROI](https://www.mckinsey.com/~/media/mckinsey/business%20functions/quantumblack/our%20insights/the%20state%20of%20ai/the-state-of-ai-in-2026-on-the-road-to-roi.pdf#page=6)，2026 年 8 月，第 6 頁。
- [The University of Melbourne 與 KPMG，Trust, attitudes and use of artificial intelligence: A global study 2025](https://mbs.edu/-/media/PDF/Research/Trust_in_AI_Report.pdf#page=77)，2025 年，圖 44；[大學研究摘要](https://fbe.unimelb.edu.au/newsroom/media-release-global-study-reveals-trust-of-ai-remains-a-critical-challenge-reflecting-tension-between-benefits-and-risks)。
- [NIST，Strengthening AI Agent Hijacking Evaluations](https://www.nist.gov/news-events/news/2025/01/technical-blog-strengthening-ai-agent-hijacking-evaluations)，2025 年。
- [NIST，New Concept Paper on Identity and Authority of Software Agents](https://www.nist.gov/news-events/news/2026/02/new-concept-paper-identity-and-authority-software-agents)，2026 年。

## 製作說明

本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿：Codex 統籌，Claude Code 與 agy 協助審稿。圖表依原報告重製，研究數據另核對第一手來源；本文屬非官方導讀，原報告權利屬原權利人。

[閱讀英文原報告](https://wp.technologyreview.com/wp-content/uploads/2026/11/MITTR-Crowdstrike-e-Brief-final-30nov2026.pdf)
