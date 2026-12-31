# jetbrains-code-intelligence MCP — 實測紀錄

> [!NOTE]
> 本目錄記錄第三方 MCP `jetbrains-code-intelligence`（3p-29509）的工具清單與實測結果（2026-12-30）。
> 命名空間名稱因環境註冊而異，工具以裸名稱參照（見 SKILL.md「命名空間」章節）。

---

## 概述

JetBrains 程式碼 intelligence MCP：以 IDE 的 PSI (Program Structure Interface) 為基礎，提供符號解析、引用查詢、資料流分析、架構規則驗證與重構等能力。工具描述訴求跨 Java+Kotlin+XML+Manifest；實際對 TypeScript 的支援程度因工具而異（見實測狀態）。

---

## 工具清單（13 個）

| 工具 | 職責 | 實測狀態 |
|------|------|----------|
| `query_project` | ⭐ 進入陌生專案首選：回傳專案架構（模組、關鍵類別、框架、build variants） | 未測 |
| `find_symbol` | 依名稱查詢符號，回傳全限定名稱、宣告位置、kind | ❌ 伺服器端錯誤 |
| `resolve_symbol` | 解析精確位置（file+line+column）的符號 | ✅ 正常 |
| `find_references` | 查詢符號的用法、呼叫端、被呼叫端、型別階層 | ✅ 正常 |
| `get_scope` | 列出程式碼位置可見的所有符號（區域變數、參數、欄位、imports） | 未測 |
| `query_framework` | 框架專屬結構：Room entities/DAOs、Retrofit APIs、Hilt bindings、Compose composables、Navigation graphs | 未測 |
| `refactor` | 安全 rename/move/extract/safe-delete/change-signature（跨 Java+Kotlin+XML+Manifest） | ⚠️ MOVE 為 no-op |
| `structural_search` | 以 IntelliJ SSR (Structural Search & Replace) 進行 AST 模式搜尋 | 未測 |
| `analyze_data_flow` | 追蹤值的流動路徑或 null 可能性 | 未測 |
| `analyze_quality` | 程式碼品質熱點：複雜度、dead code、重複、模式違規、不良錯誤處理 | 未測 |
| `check_rules` | 驗證架構規則（如「UI 不可依賴 DB 層」），回傳違規清單（file:line） | 未測 |
| `checkpoint` | 專案本地快照：儲存／列出／rollback／diff | ⚠️ DIFF 找不到自動檢查點 |
| `sandbox` | 進階操作：反編譯函式庫類別、Java→Kotlin 轉換、批次 IDE inspections 自動修復 | 未測 |

---

## 實測狀態總覽

測試專案：`ws-segment`（`D:/Users/WebstormProjects/nodejs-cjk/ws-segment`）
測試樣本：`test/temp/001.ts`（`export let c`）、`test/temp/002.ts`（`a`、`b`、import `c`）

| 工具 | 結果 | 詳見 |
|------|------|------|
| `find_references` (USAGES) | ✅ 正確回傳 2 個用法 | [find_references.md](find_references.md) |
| `resolve_symbol` | ✅ 3 個位置皆正確解析 | [resolve_symbol.md](resolve_symbol.md) |
| `refactor` (MOVE) | ⚠️ 回報 success 但磁盤無變更（no-op） | [refactor.md](refactor.md) |
| `checkpoint` (DIFF) | ⚠️ 自動檢查點找不到 | [checkpoint.md](checkpoint.md) |
| `find_symbol` | ❌ 伺服器端 `PsiShortNamesCache` 錯誤 | [find_symbol.md](find_symbol.md) |

---

## 重點觀察

1. **Java 導向，TS 支援因工具而異**：工具描述明示跨 Java+Kotlin+XML+Manifest；`find_references` / `resolve_symbol` 對 TS 正常，`refactor` MOVE 對 TS 變數為 no-op。
2. **`refactor` 的 `success` 不可信**：回傳 `success: true`、`changes_count: 1`，但磁盤與 IDE 均無變更——不可作為寫入完成的信號（對照 `webstorm-stream` 的 `rename_refactoring`，其至少回報 `applied` 欄位與 legacy path note）。
3. **`find_symbol` 為伺服器端缺陷**：`com/intellij/psi/search/PsiShortNamesCache` 類別載入失敗，與參數無關；位置定位需求可改用 `resolve_symbol`。
4. **自動檢查點不可追溯**：`refactor` 回傳的 `checkpoint_label`（`auto-move-*`）無法透過 `checkpoint(DIFF)` 檢視，DIFF 回報「not found or file not captured in snapshot」。
5. **寫入驗證建議**：任何 `refactor` 呼叫後，以 `resolve_symbol` 或磁盤讀取確認實際狀態，勿以 `success` 欄位判定完成。
