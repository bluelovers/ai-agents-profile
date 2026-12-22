---
name: code-refactoring-expert-mcp
description: |-
  MCP 工具設計、編輯與重構指南，專注於工具與參數描述、回應與錯誤訊息的簡潔清晰與適度人類可讀性、
  資訊邊界控管（排除實作細節與整體 MCP instructions 等非呼叫者所需雜訊，保留具意義的非一般使用狀況範例），
  以及免安裝執行器（uvx、pnpm dlx 等）
  與 Claude Code／opencode 設定檔範例規範，
  並承襲單一事實來源 (SSoT)、職責分離與命名一致性原則。

  於執行相關行為前、執行期間、任務執行過程中發現、遭遇或涉及相關情況，或使用者提及相關內容或情境時觸發（包含但不限於以下列舉的情境與關鍵字）：
  - 設計、新增、編輯或重構 MCP 工具（tool / schema / parameter）
  - 撰寫、精簡、審查或重構 MCP 工具描述（tool description）、參數描述（parameter description）、回應訊息或錯誤訊息
  - 區分整體 MCP `instructions` 與個別工具／參數描述的職責邊界
  - 消除 MCP 工具定義中的重複說明、實作細節雜訊或冗餘範例
  - 撰寫或重構 MCP 設定檔範例（Claude Code / opencode / `uvx` / `pnpm dlx` / 本機開發設定）
  - "MCP 重構" 或 "refactor MCP" 或 "MCP tool design" 或 "MCP tool description"
  - "參數描述" 或 "工具描述" 或 "MCP instructions" 或 "MCP 錯誤訊息" 或 "MCP 設定範例"
tags:
  - mcp
  - tool-design
  - refactoring
  - design
  - single-source-of-truth
  - separation-of-responsibilities
  - agents/skills
  - agents/guidelines
---

# Code Refactoring Expert for MCP | MCP 工具設計與重構專家

本技能基於 [code-refactoring-expert-fine-tuned](../code-refactoring-expert-fine-tuned/SKILL.md)，專責於設計、編輯或重構 MCP（Model Context Protocol）工具時的指南與審查準則。

> 📋 **本指南雙重用途**：
> - **重構既有 MCP 工具**：移除工具與參數描述中的雜訊、修正錯置的資訊層級、收斂重複定義與不一致術語
> - **設計／新增 MCP 工具**：從定義第一個工具與參數起，即維持簡潔清晰的呼叫者介面與單一事實來源

---

## 與 `code-refactoring-expert-fine-tuned` 的關聯與特化

1. **承襲通用原則**：單一事實來源 (SSoT)、職責分離、命名可識別性與術語一致、消除魔術值與無約束字面值集合，以及「以當前檔案內容為事實基準、不要求重構前先撰寫或執行測試、提交 (Commit) 僅在使用者明確授權時才允許執行」。
2. **特化於 MCP 工具介面**：聚焦呼叫者（LLM / MCP Client）在選用工具與填寫參數時真正需要的資訊邊界，避免將內部實作或伺服器層級說明混入個別工具與參數描述。

---

## 黃金法則 (Golden Rules)

1. **只寫呼叫者需要知道的資訊** — 工具與參數描述的讀者是呼叫者，不是維護原始碼的開發者；會進入呼叫者上下文的每個字都必須有助於正確選用工具或正確填入參數。
2. **工具與參數描述須簡潔清晰，去除非必要雜訊** — 省略從工具名稱、參數名稱、型別或 `enum` 即可直接推知的重複敘述，避免冗長背景介紹與無資訊量的客套用語。
3. **不寫內部實作細節** — 除非實作行為會直接改變呼叫者的選用判斷或傳參方式，否則不得在描述中揭露內部架構、函式名稱、底層套件、檔案路徑、快取或轉譯步驟等實作細節。
4. **不將整體 MCP `instructions` 混入個別工具** — 跨工具共通的前提、認證方式、全域約束、整體工作流總覽或通用政策，應集中於 MCP 層級 `instructions`（單一事實來源），不得重複複製到每個工具描述中。
5. **範例僅用於非一般使用狀況** — 一般、直覺的用法無需舉例；可針對邊界情況、非直覺格式、特定組合語意、省略／覆寫行為或易誤用情境提供精簡且具意義的使用範例。
6. **回應與錯誤訊息須簡潔清晰，並兼顧適度的人類可讀性** — 回傳內容應直達重點、結構清楚，避免傾倒冗餘原始資料；錯誤訊息應明確指出問題與可行方向，不外漏無助於排除問題的堆疊或實作雜訊。
7. **設定範例以免安裝執行器為優先** — 撰寫 MCP 文件或設定檔範例時，盡量提供 `uvx`、`pnpm dlx`（或同類執行器）與本機開發的啟動方式，避免要求使用者執行全域或手動安裝步驟；並同時提供 Claude Code 與 opencode 兩種設定格式。
8. **描述、Schema 與程式碼維持單一事實來源 (SSoT)** — 欄位約束、有限狀態集（Enum）、預設值與術語應在單一權威處定義，並與實際行為保持一致；避免各處各自維護導致描述與實作漂移。
9. **不假設呼叫端環境的工具名稱** — 撰寫描述或 `instructions` 時，避免假設特定 Agent 環境具有特定名稱的外部工具；若需引用其他工具，僅引用本 MCP Server 自身已定義的工具名稱。

---

## 核心原則：工具與參數描述

### 1. 工具描述 (Tool Description)

- **聚焦用途與差異**：用簡短句子說明工具「做什麼」，以及在多個相似工具並存時「與其他工具的區別／何時該選用本工具」。
- **排除雜訊與錯置資訊**：
  - 不複述整體 MCP `instructions` 的共通規則。
  - 不寫內部實作細節（如「內部會先解析 AST 再呼叫 API」「使用 regex 過濾」等）。
  - 不寫變更歷史、遷移紀錄或與呼叫無關的維護備註。
- **保留具意義的非一般使用範例**：僅當存在非直覺呼叫模式、特殊值語意或容易誤用的邊界狀況時，加入簡潔範例。

### 2. 參數描述 (Parameter Description)

- **聚焦語意、約束與非預設行為**：說明參數代表什麼、單位或格式要求、必填／選填的差異語意、預設行為，以及與其他參數的互斥或相依關係。
- **避免重複 Schema 已表達的資訊**：型別（如 `string`、`number`、`boolean`）、是否必填、以及自明的值列表由 Schema 本身承擔；描述只補充 Schema 無法單獨表達的語意。
- **非一般格式或邊界值給出精簡範例**：例如特殊路徑形式、跳脫規則、空陣列與省略該參數的語意差異、複合字串語法等。
- **區分單一缺失語意**：除非確實存在不同語意（如「未提供」vs.「明確清空」），否則避免在描述與 Schema 中製造雙重缺失標記。

> 📚 資訊歸屬矩陣、前後對照範例與審查清單：[tool-and-parameter-descriptions.md](./references/tool-and-parameter-descriptions.md)

### 3. 回應訊息與錯誤訊息 (Response & Error Messages)

- **回應訊息**：保持簡潔清晰與適度的人類可讀性——優先回傳呼叫者判斷後續行動所需的關鍵欄位與摘要，適度排版（如短行鍵值、精簡列表或明確欄位結構），避免傾倒未篩選的龐大原始輸出或冗長客套文字。
- **錯誤訊息**：說明「發生什麼問題」與「呼叫者／使用者如何修正或下一步」，維持簡潔可讀；避免只回傳模糊代碼或無助於排錯的內部堆疊與實作細節。
- **保持術語一致**：訊息中的參數名、值域與狀態詞彙須與工具 Schema 及描述一致（SSoT）。

> 📚 回應與錯誤訊息對照範例與檢查清單：[response-and-error-messages.md](./references/response-and-error-messages.md)

### 4. 用戶端設定檔範例 (Client Config Examples)

- **免安裝執行器優先**：優先展示可按需執行、不需事先全域安裝的方式（如 Python 的 `uvx`、Node.js 的 `pnpm dlx` 或同類執行器），避免要求使用者手動安裝套件或管理全域環境。
- **同時涵蓋本機開發方式**：提供指向本機專案目錄的啟動範例（如 `uv run --directory <path> <bin>`），方便開發與偵錯。
- **涵蓋遠端連線與密鑰引用**：遠端 HTTP 端點與敏感環境變數／Token 一律以環境變數佔位語法引用（opencode `{env:VAR}`、Claude Code `${VAR}`），不硬編碼密鑰。
- **兼顧兩種主流設定格式**：同時提供 **opencode**（`mcp`、`local`/`remote`、`command` 陣列、`environment`、`{env:VAR}`）與 **Claude Code**（`mcpServers`、`stdio`/`http`、`command` + `args`、`env`、`${VAR}`）範例。

> 📚 完整設定檔範例與欄位對照：[client-config-examples.md](./references/client-config-examples.md)

---

## 資訊歸屬與職責分層

依「作用範圍」與「讀者」決定每一段資訊的唯一落點：

| 層級 | 讀者 | 應放內容 | 不應放內容 |
|------|------|----------|------------|
| **MCP `instructions`** | 呼叫者（全域） | 跨工具共通規則、整體定位、全域前提與建議工作流 | 單一工具的詳細參數規格、內部實作細節 |
| **Tool `description`** | 呼叫者（單一工具） | 該工具專屬用途、選用時機／與相似工具差異、非一般使用範例 | 整體 MCP `instructions` 重複內容、實作細節、冗餘參數清單複述 |
| **Parameter `description`** | 呼叫者（單一欄位） | 參數語意、格式／單位、缺失／空值語意、非一般值範例、跨參數約束 | 重複型別字面資訊、內部解析流程、無關的全域政策 |
| **回應／錯誤訊息** | 呼叫者與使用者 | 精簡可讀的結果摘要／關鍵欄位、明確錯誤原因與修正指引 | 龐雜原始 dump、模糊代碼、無關內部堆疊與實作細節 |
| **文件／設定檔範例** | 使用者／整合者 | 免安裝執行器（`uvx`、`pnpm dlx` 等）、本機開發與遠端範例（opencode / Claude Code） | 強制全域安裝步驟、硬編碼真實密鑰或個人絕對路徑 |
| **程式碼註解／內部文件** | 開發者／維護者 | 實作細節、設計理由 (Why)、底層相依與演變限制 | （不應外漏至工具或參數描述） |

---

## 常見問題與重構手法

| 常見異味 | 判定方式 | 重構手法 |
|----------|----------|----------|
| **實作細節外漏** | 描述出現內部函式名、套件名、快取／查詢步驟等非呼叫決策資訊 | 移除並移回內部程式碼註解（若維護者需要） |
| **全域說明散落** | 多個工具描述重複貼上同一段認證、環境前提或共通規則 | 收斂至 MCP `instructions`（SSoT），工具處僅留專屬差異 |
| **冗餘型別複述** | 參數描述僅重複「字串型別，填入名稱」「可選布林值」等 Schema 已知資訊 | 精簡至真正有資訊量的語意，或若名稱已完全自明則僅保留必要約束 |
| **噪音範例／缺失關鍵範例** | 列出顯而易見的一般呼叫範例，卻未說明空字串、負數、特殊前綴等邊界用法 | 移除一般性範例，補上具意義的非一般使用狀況範例 |
| **描述與 Schema 漂移** | 描述宣稱的預設值、enum 值或必填條件與 Schema／實作不一致 | 以單一權威來源（Schema／常數／Enum）對齊並同步清理舊描述 |
| **回應／錯誤訊息不易讀或過冗** | 傾倒未整理原始輸出、模糊錯誤碼，或夾帶內部堆疊與客套話 | 改寫為精簡、適度人類可讀的摘要／結構，錯誤處補上明確修正方向 |
| **設定範例強迫安裝或格式單一** | 要求先全域安裝套件、硬編碼密鑰，或只提供單一用戶端格式 | 改用 `uvx`／`pnpm dlx` 等執行器並補齊本機開發與 opencode／Claude Code 範例 |
| **術語與命名混用** | 同概念在不同工具或參數間使用不同詞彙 | 統一術語與命名慣例；若涉及破壞性公開參數改名，須先向使用者確認 |

---

## 範圍紀律與作業流程

> [!IMPORTANT]
> **以當前檔案內容為事實基準**：僅讀取完成當前 MCP 工具設計、編輯或重構所需的檔案與直接契約；禁止無根據掃描無關目錄或藉版本紀錄推測意圖。

1. **界定範圍與讀取指定定義** — 檢視目標 MCP 工具的 `description`、參數 Schema／描述、相關 `instructions` 與直接對應的契約；不要求先撰寫或執行測試。
2. **分類既有描述內容** — 標記每段內容屬於：工具專屬資訊、參數專屬資訊、全域 `instructions` 層級、內部實作細節，或非必要雜訊。
3. **判定範例價值** — 移除從名稱與型別即可推知的一般性範例；保留或補充針對非一般使用狀況、邊界語意或易誤用情境的精簡範例。
4. **執行小型、漸進式變更** — 逐項精簡與歸位描述，確保工具描述、參數描述、Schema 與 Enum 維持單一事實來源且語意一致；破壞性參數或工具改名須先向使用者報告並請求許可。
5. **依任務授權決定驗證** — 僅在使用者要求或任務明確指定時執行對應驗證指令。
6. **提交 (Commit)** — 僅在使用者明確授權時才允許考慮與執行，並與功能變更分開。

---

## 輸出格式 (建議用於審查或重構提案)

```markdown
## 現況與問題 (Current Issues)
[指出的雜訊、實作細節外漏、錯置的 MCP instructions、冗餘範例或描述與 Schema 不一致處]

## 建議調整 (Proposed Changes)
[預計精簡／移除的內容、移至 MCP instructions 或內部註解的項目、保留或補充的非一般使用範例]

## 調整後內容 (Before / After)
[精簡對照，確認資訊邊界清晰且未遺失關鍵呼叫約束]

## 風險與確認項目 (Risks & Notes)
[若涉及工具名、參數名或行為語意調整，說明是否具破壞性並列出需使用者確認的項目]
```

---

## 相關參照資源

- 📋 **工具與參數描述對照範例與檢查表**：[tool-and-parameter-descriptions.md](./references/tool-and-parameter-descriptions.md)
- 💬 **回應訊息與錯誤訊息指引**：[response-and-error-messages.md](./references/response-and-error-messages.md)
- ⚙️ **MCP 用戶端設定檔範例（opencode / Claude Code）**：[client-config-examples.md](./references/client-config-examples.md)
- 🔧 **通用重構與設計微調基準**：[code-refactoring-expert-fine-tuned](../code-refactoring-expert-fine-tuned/SKILL.md)
- 📘 **TypeScript／Node.js 重構進階參考**：[code-refactoring-expert-typescript](../code-refactoring-expert-typescript/SKILL.md)
- 🤖 **Agent 行為標準化指南**：[agent-behavior-standardization](../agent-behavior-standardization/SKILL.md)
