---
title: MCP 工具與參數描述撰寫與重構對照指引
description: >-
  提供 MCP 工具描述（tool description）與參數描述（parameter description）的資訊歸屬判斷、
  常見雜訊與非一般使用範例的精簡前後對照，以及重構與審查檢查清單。
tags:
  - mcp
  - tool-design
  - refactoring
  - agents/skills
  - documentation/references
---

# MCP 工具與參數描述撰寫與重構對照指引

本文件配合 [SKILL.md](../SKILL.md)，提供實際編輯或重構 MCP 工具描述與參數描述時的對照範例與檢查清單。

---

## 1. 資訊保留判斷原則

逐句審查工具或參數描述時，依序判斷：

1. **呼叫者做決定需要這句嗎？**
   - 不需要（例如內部實作、效能技巧、重構背景、維護者備註）→ **從描述移除**（若開發者需要，改放程式碼註解或內部文件）。
2. **這句是否屬於跨工具共通規則？**
   - 是（例如整體服務用途、認證前提、共通路徑基準、通用工作流順序）→ **移至 MCP `instructions`**，個別工具只留自身差異。
3. **這句是否僅重複工具名、參數名或 Schema 型別？**
   - 是（例如「此參數為字串，代表 query」）→ **移除或改寫為真正的語意約束**。
4. **若為範例，是否涵蓋非一般使用狀況？**
   - 屬顯而易見的一般呼叫 → **移除**。
   - 屬非直覺格式、特殊值、省略 vs. 空值差異或易誤用組合 → **保留並保持精簡**。

---

## 2. 前後對照範例 (Before / After)

### 範例 A：移除實作細節雜訊

```text
❌ Before:
搜尋設定檔中的鍵值。內部會先讀取 config.json 並透過 fast-glob 掃描子目錄，
使用 LRU cache 快取最多 100 筆解析結果，再以正則表達式比對回傳。

✅ After:
依關鍵字搜尋設定鍵值，回傳符合的鍵名、來源檔案與目前值。
```

- **說明**：使用 `fast-glob`、LRU cache 上限或正則比對細節皆屬實作內部行為，呼叫者只需知道工具功能與回傳語意。

### 範例 B：分離整體 MCP `instructions` 與工具專屬描述

```text
❌ Before (重複出現在多個工具描述內):
本 MCP 伺服器需要有效的工作區環境與 API Token，所有操作皆相對於專案根目錄執行，
若發生 401 錯誤請通知使用者重新授權。請先確認檔案存在再執行更新。
更新指定設定項的值。

✅ After (MCP instructions 統一維護共通前提；工具僅保留專屬行為):
更新指定設定項的值；若鍵名不存在則建立該鍵。
```

- **說明**：工作區前提、認證錯誤處理與共通路徑基準屬整體 MCP `instructions`，放在單一工具內會造成重複維護與上下文雜訊。

### 範例 C：精簡參數描述並移除重複型別資訊

```text
❌ Before:
query: 字串類型（必填）。請填入你要搜尋的關鍵字字串，例如 "timeout" 或 "port"。

✅ After:
query: 搜尋關鍵字；支援以 `:` 指定區段前綴（例如 `server:timeout`）。
```

- **說明**：型別與必填已由 Schema 定義，`"timeout"` 屬無額外資訊量的一般範例；`server:timeout` 則說明非顯而易見的區段前綴語法，屬於具意義的範例。

### 範例 D：保留非一般使用狀況與邊界語意

```text
❌ Before:
tags: 要套用的標籤清單。例如 ["bug", "frontend"]。

✅ After:
tags: 覆寫項目的完整標籤清單。省略時維持原標籤不變；傳入空陣列 `[]` 會清除所有標籤。
```

- **說明**：`["bug", "frontend"]` 可由欄位名直接推知，資訊量低；「省略 vs. `[]`」的語意差異容易誤用，必須清楚表達。

### 範例 E：具特殊格式或組合語意的非一般範例

```text
✅ Good:
range: 行號範圍，採 1-based 閉區間。
- 單行：`"12"`
- 連續區間：`"10-25"`
- 檔案結尾未知時：`"10-"`（自第 10 行至檔尾）
```

- **說明**：`"10-"` 屬非一般寫法，簡短列出可避免呼叫者猜錯格式或改用無效值。

### 範例 F：精簡 Schema 重複約束與環境變數預設值

```text
❌ Before (Schema 已宣告 minimum: 64, maximum: 640):
The longest side of the captured frame in pixels (64–640); the built-in
GET_FRAME scales down to fit. Unset falls back to the MY_FRAME_SIZE
environment setting, then to the server's own default (320).

✅ After:
The longest side of the captured frame screenshot in pixels (default: MY_FRAME_SIZE or 320).
```

- **說明**：移除已由 Schema 表達的 `(64–640)` 與底層命令縮放實作細節；保留精簡的預設值回退標註（省略內部解析規則如 `1/true/yes/on`）。

### 範例 G：單端標註前置呼叫、移除錯誤包裝與載體格式

```text
❌ Before:
list_native_tools: List tools on the built-in MCP server (nightly builds). Call before call_native_tool. Fails on HTTP 401.
call_native_tool: Invoke a tool on the built-in MCP server (prefer curated tools). Call list_native_tools first. Transport/HTTP 401 errors raise; tool failures carry '[isError]' prefix. May return inline PNG image blocks.

✅ After:
list_native_tools: List the tools and inputSchemas exposed by the built-in MCP server.
call_native_tool: Invoke a tool on the built-in MCP server (prefer curated tools); call list_native_tools first.
```

- **說明**：前置呼叫順序只在 `call_native_tool` 標註一次；移除可交由 `instructions` 或錯誤訊息承擔的環境前提／HTTP 診斷，以及 `raise`、`[isError]` 前綴、`inline PNG image blocks` 等包裝與載體細節。

### 範例 H：不預先列舉回應欄位清單與載體格式

```text
❌ Before:
Retrieve a retroarch_press_until job by ID: the native PRESS answer (frames / met / waiting / value / rows, as JSON), still running, or failed

✅ After:
Retrieve a retroarch_press_until job by ID: native PRESS answer, still running, or failed
```

- **說明**：欄位清單屬回應結構，應由回應本身承擔，預先列舉不僅冗餘，欄位變更時還會與回應各自維護而漂移。主規則要求提供「判斷結果與決定下一步所需的資訊」，但欄位名清單不屬此列——判斷所需的是狀態與摘要值，而非回應結構。描述僅保留用途與狀態，供呼叫者判斷後續動作。

### 範例 I：後續步驟指引由回應帶出，不寫入描述

```text
❌ Before:
Start a frame-exact press: hold control for frames, let go, then run on until the condition holds; finishes paused. Returns a job ID — fetch the outcome with retroarch_press_until_result(id).

✅ After:
Start a frame-exact press: hold control for frames, let go, then run on until the condition holds; finishes paused.
```

- **說明**：`Returns a job ID` 屬回應結構預列；`fetch the outcome with ...` 屬後續步驟指引，兩者皆由回應負責——回應直接帶出 job ID 與下一步 `retroarch_press_until_result(id)`（狀態＋後續判斷依據），描述僅保留用途與狀態。

---

## 3. 審查檢查清單 (Review Checklist)

- [ ] 工具 `description` 是否在第一句即清楚說明用途，並在有相似工具時標明差異或優先選用時機？
- [ ] 若工具具有無法從名稱推知的副作用 (Side Effects)，是否仍保留簡潔警示（未因精簡誤刪）？
- [ ] 跨工具呼叫順序是否僅在有前置需求的一端標註一次（避免雙向重複）？
- [ ] 是否已移除所有呼叫者無需知道的實作細節（內部函式、套件、底層命令名、特例推導、錯誤包裝與載體格式）？
- [ ] 是否已將跨工具共通前提與政策抽回 MCP `instructions`，避免在多個工具重複貼上（且自明狀態碼不在描述預先列舉）？
- [ ] 是否已移除與 Schema（型別、必填、Enum、`minimum`/`maximum` 等約束）重複的冗餘敘述？
- [ ] 環境變數預設值是否採精簡標記（省略內部解析規則如 `1/true/yes/on`）？
- [ ] 是否已移除無額外資訊量的一般性範例與可預期行為補充？
- [ ] 對於非直覺格式、特殊空狀態／回傳值、省略／空值差異、互斥／相依參數等非一般使用狀況，是否已提供簡潔清楚的說明或範例？
- [ ] 描述是否未預先列舉回應欄位清單與傳輸載體格式（回應結構由回應本身承擔，避免與實際回應漂移）？
- [ ] 工具描述是否未寫「回傳 X — 再呼叫 Y(id)」式後續步驟指引（回傳結構與下一步由回應帶出）？
- [ ] 描述中的預設值、範圍、Enum 語意與術語是否與實際 Schema／程式碼維持單一事實來源且一致？
- [ ] 描述與 `instructions` 是否未假設特定 Agent 環境具有特定名稱的外部工具？
- [ ] 描述是否以 Agent 為主要服務對象，省略完整的自然語言主詞與客套句式，直接表達語意與判斷依據？
