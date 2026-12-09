---
name: sk-goal
description: 給一個目標，由 Claude Code 當總指揮，派 Antigravity（agy）寫程式、派獨立 Subagent 驗收，反覆修到驗收標準全部通過才回報；過程中的錯誤自動寫進 ERROR-LEARN.md 候選規則。使用者打 /sk-goal、說「目標是…做到…為止」、或交給你一份 Spec.md 要自動完成時使用。
---

# sk-goal：目標循環（派工 → 驗收 → 修正，直到達標）

> 這個 skill 的正本放在 `/Users/hongshuoheng/多工合作agent/給agent學習/sk-goal/SKILL.md`
> （GitHub：https://github.com/redisuu/agent-rules ）。所有 agent 都讀同一份。
> 跟使用者溝通一律用**繁體中文**。

## 0. 開工前必讀（依序）
1. 在 `/Users/hongshuoheng/多工合作agent/給agent學習/` 跑 `git pull`，拿最新版。
2. 讀 `AGENTS規範.md`（角色、省額度鐵律、Spec 格式）。
3. 讀 `ERROR-LEARN.md` 的「二、通用規則」和跟這次專案有關的「三、專案規則」。
4. 讀專案自己的 `CLAUDE.md` / `AGENTS.md` / `GEMINI.md`。
   **專案規則和這份 skill 衝突時，以專案規則為準**（例如專案規定誰寫程式、誰驗收、commit 要不要問）。

## 1. 確認目標（拿到 Spec.md）
- 正常流程：使用者在 **Gemini App 的 Gem「sk-goal 架構師」** 發想、寫好 `Spec.md`，放進專案（專案有任務卡資料夾就放那裡，沒有就放 `specs/`）。
- 只有一句話的目標、沒有 Spec：
  - 小目標（改 1～3 個檔案）：你照下面「Spec 範本」寫一份簡版，**給使用者看一次**，他說好就開工。
  - 大目標：請使用者先到 Gemini Gem 寫 Spec，不要自己花額度發想。
- Spec 開工前檢查，缺一項就退回，不開工：
  - [ ] 限定修改的檔案清單
  - [ ] 驗收標準是**可以用指令檢查**的（例：`pytest` 全過、某個網址回 200）
  - [ ] 資安底線
- 把「全部驗收指令」寫成一行，存成變數，後面每輪都用它檢查。

## 2. 循環（每一輪）
**第 1 步　派工給 agy**
- 用 Antigravity CLI 的一次性模式（`agy -p`）在專案資料夾派工：
  ```bash
  mkdir -p .sk-goal
  agy -p "<派工提示詞>" --mode accept-edits < /dev/null > .sk-goal/agy.log 2>&1
  tail -30 .sk-goal/agy.log
  cat .sk-goal/agy回報.md
  ```
  - `agy -p` 被程式呼叫時，畫面輸出有時會是空的。所以**一律要 agy 把回報寫進 `.sk-goal/agy回報.md`**，以檔案為準。
  - 不用 `--dangerously-skip-permissions`。
  - 第一次使用先跑 `agy --help` 對照旗標；跟這裡寫的不一樣就修正這段，並記進 ERROR-LEARN。
  - 跑出 `authentication required` → 停下來請使用者在終端機打一次 `agy` 登入。
  - `.sk-goal/` 要加進專案的 `.gitignore`。
- 派工提示詞（照抄，填入 Spec 路徑）：
  ```
  先讀 AGENTS.md 與 /Users/hongshuoheng/多工合作agent/給agent學習/ERROR-LEARN.md。
  照 <Spec 路徑> 施工：只改「限定修改檔案」，補齊測試，
  跑完本地測試、Linter、資安掃描並自己修到全綠。
  同一個錯修 2 次還不行就停，只保留最後 30 行錯誤。
  不要 git commit。完成或停止時，把 200 字內的回報寫進 .sk-goal/agy回報.md：
  修改的檔案、測試結果、資安掃描狀態（停止的話附最後 30 行錯誤）。
  ```
- 一張 Spec 一次派完，不要拆成很多小單（避免冷啟動燒額度）。

**第 2 步　自己重跑驗收指令（不相信自我回報）**
- 輸出寫進暫存檔，只看**最後 30 行**。不要讀整份原始碼。
- 要跑模型、要 GPU、或 Mac 跑太慢的測試 → 用 **Colab CLI**（見下方「Colab 測試」）。

**第 3 步　派獨立 Subagent 驗收**
- 全新上下文，只給它：`git diff` 和 Spec 路徑。只看不改。
- 它只能回這個格式：
  ```
  1. 狀態：PASS / FAIL
  2. 待修改清單（PASS 免填）：
     - [檔案:行號] 問題 -> 具體修改建議
  ```

**第 4 步　判斷**
- 驗收指令全過 **且** Subagent 回 PASS → 跳到「4. 收尾」。
- 否則把「待修改清單」原封不動交回 agy，回到第 1 步。

## 3. 停止條件（保險絲，不可以拿掉）
- **同一個問題**來回修 2 次還沒過 → 停。
- **整個目標**跑滿 5 輪還沒 PASS → 停。
- 遇到要使用者決定的事（改需求、動到 Spec 以外的檔案、要裝新套件、碰 `.env` 或金鑰）→ 停。
- 停下來時回報：卡在哪、試過什麼、最後 30 行錯誤、建議下一步。**不要自己繼續硬修。**

## 4. 收尾
- `git commit`、`git push`：通過驗收就由你自己判斷存版、上傳（有設定遠端才 push），不用問（G-001）。
- 對外發布（上線網站、公開貼文）、刪除使用者的檔案：先問使用者。
- 最後回報（給使用者，繁體中文、白話）：
  1. 結果：達標 / 未達標
  2. 改了哪些檔案、各做了什麼
  3. 驗收指令結果、跑了幾輪
  4. 這次新增或升級的 ERROR-LEARN 規則
  5. 還需要使用者決定的事

## 5. 從錯誤中學習（自動）
以下情況發生時，**不用問使用者**，直接寫進 `ERROR-LEARN.md` 的「候選規則」區：
- Subagent 回 FAIL 的問題、驗收指令失敗的原因、被使用者糾正的事、花超過 2 輪才解決的問題。

寫法：
1. 先看候選區和正式規則有沒有同一件事。
   - 正式規則已經有 → 不寫（代表 agent 沒照規則做，在最後回報提出來）。
   - 候選區已經有 → 把「出現次數」+1、補上這次日期。
   - 都沒有 → 新增一條候選，次數 1。
2. **出現次數到 2** → 移到正式規則（通用 `G-` 或專案代號），從候選區拿掉。
3. 改完直接 `git add ERROR-LEARN.md`、commit、push，不用問。
   push 失敗就留在本機，在最後回報提醒使用者。
4. 一次性的意外（網路斷線、額度用完）**不要寫**；只寫「下次很可能再遇到」的。

## 6. 省額度鐵律
- 主對話只做派工、判斷、收尾；**不親自讀大量程式碼、不跳下去自己除錯**。
- 報錯一律只看最後 30 行；長輸出寫進暫存檔。
- 驗收交給 Subagent，只收精簡清單。
- 發想、查資料、寫 Spec 在 Gemini App 做（用 Google AI Pro 的月額度），不在 Claude 這邊做。
- 一個目標完成就 commit，接著做無關的事前先 `/clear`。

## Colab 測試（用 Colab CLI，不用 MCP）
Google 官方的 Colab CLI（指令叫 `colab`）讓你在終端機直接借 Colab 的機器跑程式。
- **GPU 預設用 L4**（使用者指定）。
- **每次開機前先查餘額**：`colab usage`（會印出運算單元餘額和每小時消耗）。
  - 餘額 **≥ 20 運算單元** → 直接用 L4。
  - 餘額 **< 20** → 停下來問使用者：「Colab 剩 N 個運算單元，要繼續用 L4、改 T4，還是改 CPU？」等他回答才開機。
- 一次性測試（最常用，跑完自動釋放機器，不浪費運算單元）：
  ```bash
  colab usage
  colab run --gpu L4 tests/run_eval.py > .sk-goal/colab.log 2>&1; tail -30 .sk-goal/colab.log
  ```
- 要分好幾步、保留變數時：`colab new -s 名稱 --gpu L4` 開機 → `colab exec -s 名稱 -f 檔案.py` 執行 → 做完一定 `colab stop -s 名稱` 關機（閒置的機器也會一直扣運算單元）。
- `colab exec` 預設 30 秒就逾時，跑模型要加 `--timeout`（秒數照預估時間給）。
- 規則：
  - 輸出一律導進 `.sk-goal/colab.log`，只看最後 30 行。
  - 不上傳 `.env` 或任何含金鑰的檔案；測試需要的金鑰，請使用者自己設定。
  - 停下來或失敗時，確認沒有忘記關掉的機器（`colab sessions`）。
  - 指令細節以 `colab --help` 為準；Google 隨 CLI 附的 colab-operator skill 也可以參考。
- 跑出要登入的訊息 → 停下來請使用者在終端機登入一次。

## Spec 範本
```markdown
# Task: [任務名稱]

## 1. 目標與範圍
- 核心目標：[一句話]
- 限定修改檔案：
  - `path/to/file_a.py`（修改重點）
  - `path/to/test_a.py`（要補的測試）

## 2. 規格與邊界條件
- 輸入 / 輸出：[資料格式]
- 防呆與例外處理：[不能出錯的邊界條件]

## 3. 資安底線
- 不寫死金鑰、密碼、Token，一律從環境變數讀；agent 不讀 `.env`
- [輸入驗證、參數化查詢、權限檢查…]

## 4. 驗收標準（每一項都要能用指令檢查）
- [ ] `[測試指令]` 全部通過
- [ ] 無新增 Linter / 型別警告：`[指令]`
- [ ] 資安掃描無高風險：`[指令]`
```
