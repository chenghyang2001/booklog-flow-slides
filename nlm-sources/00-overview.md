# booklog 演練總覽：Boris Cherny 的 Claude Code 工作方法

## 這份素材在講什麼

2026 年 12 月 22 日，依照 Lex Fridman Podcast 第 507 集（影片 <https://youtu.be/Ghu6Od2nCuA）裡> Boris Cherny 談到的工作方法，做了一個叫 booklog 的演練專案。Boris 是 Anthropic Claude Code 的創造者與負責人，訪談中他說自己大學念經濟學、沒念資工，Claude Code 頭幾個月只有他一個人在做。

booklog 是一個書單小網頁：列出讀過的書、搜尋、依作者篩選、排序、每月統計、CSV 匯入、筆記、想再讀一次。整個專案分成 9 章（9 個單元），由易到難，每章對應 Boris 方法裡的一個重點，每章結束都打一個 git tag（unit-01 到 unit-09）。另外有一個三欄流程圖網站，把 51 支必學程式各畫成流程圖並配上繁體中文語音說明，網址是 <https://chenghyang2001.github.io/booklog-flow-slides/flow/> 。

原本的演練計畫寫的是 Vite＋TypeScript，實作時改成 Python 版，而且只用 Python 標準庫（3.10 以上），唯一的選用套件是第 9 章截圖用的 Playwright。改成 Python 的理由是錄影時在 VS Code 就能看完所有邏輯，前端只留最少量的 HTML、JS、CSS。

## Boris 的工作方法：五句話

1. 程式碼 100% 交給 Claude 寫。他說「It's actually been 100% for about a year.」，也說大約半年前就不再逐行讀程式碼。
2. 九成工作在 Claude Code 的 Projects 裡做：他只跟最上層的 project 講話，由 Claude 自己把工作分派給其他 Claude，需要他時才浮上來。他以前同時開終端機分頁的上限是 6 個，再多就像滑 TikTok，注意力被切碎。
3. 下指令只給大方向和目標。以前的 prompt 是「Fix this test」，現在是「Keep the code base healthy」「Keep doing it forever」；他很久沒用 plan mode，並用 auto mode 讓另一個 Claude 代替人判斷權限，不必按一千次 yes。
4. 寫碼、審碼、安全掃描、隱私掃描、核准、合併，每一關都是不同的 Claude。人不讀程式碼，改成定義系統必須滿足的性質，讓系統去驗證。
5. 重複的事就自動化，讓 Claude 負責更高一層；有可量測的目標時就叫它「keep going until it's faster」，並用真實資料做 profiling。

其他相關觀點：多 agent 只在問題夠大、可以平行切開時才有用；持續刪除鷹架，選最簡單的做法（例如記憶就用文字檔加 grep）；把「感覺」轉成 eval；在乎結果而不是程式碼本身。

## 九章對照

| 章 | 主題 | 對應的 Boris 方法 |
| --- | --- | --- |
| 1 | 全程不手改程式碼，用 auto mode 長出骨架 | 100% 交給 Claude 寫 |
| 2 | 目標式 prompt 對照步驟式 prompt | 給大方向，不用 plan mode |
| 3 | 建第一個 Project，寫好 instructions | 往上一層，範圍是 app 不是功能 |
| 4 | Projects 平行多工 | 只處理需要你注意的事 |
| 5 | 性質測試與 eval | 定義性質、把感覺轉成 eval |
| 6 | 全自動 PR 流水線 | 每一關都是不同的 Claude |
| 7 | keep going 優化迴圈 | 可量測目標＋真實資料 |
| 8 | 每日健康檢查＋審查意見變 lint | 重複的事交給自動化 |
| 9 | auto mode、本機 thread、手機語音派工 | 讓 agent 跑得更久、隨口派工 |

## 專案結構與常用指令

核心套件在 booklog/（models、store、query、normalize、sorting、importer、charts、search_index、build、cli），測試在 tests/，搜尋 eval 在 evals/，效能量測在 bench/，開發工具在 tools/，每章的 prompt 原文與錄影清單 units.json 在 drill/，四個 GitHub Actions workflow 在 .github/workflows/。

宣告完成前必跑 `python -m tools.run_checks`（全部測試＋建置網頁）。其他常用指令：`python -m evals.run_eval --min 5`（搜尋 eval）、`python -m bench.bench_search`（5 萬本書的搜尋效能）、`python -m tools.health_check`（每日健康檢查）、`python -m tools.smoke_all`（每支 .py 的冒煙測試）。Windows 要先設 `PYTHONUTF8=1`。

CLAUDE.md 裡寫了專案規則：只用標準庫；前端一律用 textContent、禁止 innerHTML；樣式只寫在 web/style.css；改搜尋效能後 p95 要低於 16 毫秒；路徑從專案根目錄推算、不寫死使用者路徑；改到搜尋或匯入相關程式就要跑 eval，分數不可下降；性質測試失敗時要修程式，不可以改測試。

## 學到的重點

- 驗證標準要先存在，Claude 才能自己判斷做完了沒：run_checks、eval、性質測試、bench 門檻，都是讓 agent 有客觀的「完成」定義。
- 目標式 prompt 找到的問題遠比步驟式多（第 2 章：1 個檔對 6 個檔、0 條測試對 9 條）。
- 性質測試真的抓到 bug：重複匯入同一本書，修的是程式不是測試。
- 用真實資料量效能，搜尋 p95 從 191.99 毫秒降到 4.05 毫秒。
- 審查留言統計後，把前兩名寫成確定性 lint 規則，便宜又穩定。
- 有些步驟一定要人做：GitHub 授權、Projects 裡的點擊、最後按合併。repo 裡標示 `part: true` 的檔案，代表該章有一部分在雲端 Projects 完成，repo 只放得進產出。

## 一對一互動教材

除了錄影版，另有一份一對一互動教材：Claude 當教練、使用者自己動手，每一步停下來等「繼續」。每章從上一章的 tag 開練習分支，在另外的 worktree（~/workspace/booklog-practice）重做，最後跟完成版 tag 比較。錄影版預估約 425 分鐘，互動版約 495 分鐘，建議分三天做。教材狀態標示為「尚未執行」。
