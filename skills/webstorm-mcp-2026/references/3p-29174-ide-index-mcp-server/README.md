# jetbrains-index-mcp (3p-29174) — 實測紀錄

> [!NOTE]
> 本目錄記錄第三方 MCP `jetbrains-index-mcp`（3p-29174）的工具清單與實測結果（2026-12-30）。
> 命名空間為 `jetbrains-index-mcp`，工具以註冊名稱（含 `ide_` 前綴）參照。

---

## 概述

JetBrains IDE 程式碼 intelligence MCP：以 IDE 的 PSI 索引為基礎，提供符號搜尋、語意導航（定義、參照、實作、繼承／呼叫階層）與診斷、重構（rename／move）、檔案同步等能力。支援語言：Java、Kotlin、Python、JavaScript、TypeScript、PHP、Rust、Scala（qualified name `symbol` 定位僅 TypeScript／JavaScript 支援）。

---

## 工具清單（15 個）

| 工具 | 職責 | 實測狀態 |
|------|------|----------|
| `ide_find_references` | 查詢符號的所有參照引用 | ✅ 正常 |
| `ide_find_definition` | 跳轉至符號定義處 | ✅ 正常 |
| `ide_find_super_methods` | 尋找方法覆寫／實作的父層方法 | ✅ 正常 |
| `ide_type_hierarchy` | 類別／介面繼承階層 | ✅ 正常 |
| `ide_call_hierarchy` | 方法呼叫階層樹 | ✅ 正常 |
| `ide_index_status` | 檢查 IDE 索引完成狀態 | ✅ 正常 |
| `ide_project_status` | 回報所有已知專案狀態 | ✅ 正常 |
| `ide_find_class` | 依名稱搜尋類別／介面 | ✅ 正常 |
| `ide_find_file` | 依檔名搜尋檔案 | ✅ 正常 |
| `ide_find_implementations` | 尋找介面／抽象類別／抽象方法的具體實作 | ✅ 正常 |
| `ide_search_text` | Find in Files 文字搜尋（正則／檔名遮罩／glob） | ✅ 正常 |
| `ide_diagnostics` | 程式碼診斷（檔案分析／建置錯誤／測試結果） | ✅ 正常 |
| `ide_refactor_rename` | 語意化重新命名（符號或檔案，支援 dryRun） | 未測 |
| `ide_move_file` | 以 IDE 重構引擎搬移檔案 | 未測 |
| `ide_sync_files` | 強制同步外部修改檔案的 VFS／PSI 快取 | 未測 |

---

## 共同機制

- **符號定位三種互斥方式**：`symbolId`（session 範圍代控控制代，由先前語意呼叫回傳）、`file` + `line` + `column` 位置定位、`language` + `symbol` 全限定名稱（僅 TypeScript／JavaScript）。位置定位會自動吸附至最近的上層具名元素。
- **`scope`**：`project_files`（預設）／`project_and_libraries`／`project_production_files`／`project_test_files`。
- **分頁**：搜尋類工具回傳 `nextCursor` + `hasMore`；階層類工具以 `maxNodes`（1–500）進行 BFS 分頁。
- **`project_path`**：僅同時開啟多專案時必填。

---

## 實測狀態總覽

測試專案：`ws-segment`（`D:/Users/WebstormProjects/nodejs-cjk/ws-segment`）
測試樣本：`packages/novel-segment/lib/Segment.ts`（`Segment` 類別，繼承 `SegmentCore`）、`test/temp/002.ts`（模組級變數 `c`）

| 工具 | 結果 | 詳見 |
|------|------|------|
| `ide_find_references`（`c`） | ✅ 正確回傳 2 個用法，`resolvedSymbol` 指向 `001.ts` 宣告處 | [ide_find_references.md](ide_find_references.md) |
| `ide_find_references`（`Segment` 類別） | ✅ 84 個參照（首 50 個，可分頁） | 同上 |
| `ide_find_definition` | ✅ 正確定位 `SegmentCore` 定義 | [ide_find_definition.md](ide_find_definition.md) |
| `ide_find_super_methods` | ✅ 正確追溯 `doSegment` → `SegmentCore.doSegment` | [ide_find_super_methods.md](ide_find_super_methods.md) |
| `ide_type_hierarchy` | ✅ 父型別 `SegmentCore`，無子型別 | [ide_type_hierarchy.md](ide_type_hierarchy.md) |
| `ide_call_hierarchy` | ✅ 回傳 callers 樹（約 20 個頂層節點） | [ide_call_hierarchy.md](ide_call_hierarchy.md) |
| `ide_index_status` | ✅ 索引完成（`isDumbMode: false`） | [ide_index_status.md](ide_index_status.md) |
| `ide_project_status` | ✅ 1 個開啟專案，未啟用生命週期管理 | [ide_project_status.md](ide_project_status.md) |
| `ide_find_class` | ✅ `SegmentCore` 精確命中 1 筆 | [ide_find_class.md](ide_find_class.md) |
| `ide_find_file` | ✅ 6 個檔案（比對寬於字面子字串） | [ide_find_file.md](ide_find_file.md) |
| `ide_find_implementations` | ✅ `SegmentCore` 的 2 個子類別 | [ide_find_implementations.md](ide_find_implementations.md) |
| `ide_search_text` | ✅ 7 筆匹配（含 1 筆 COMMENT 上下文） | [ide_search_text.md](ide_search_text.md) |
| `ide_diagnostics` | ✅ 10 筆未使用變數警告（closed_batch 模式） | [ide_diagnostics.md](ide_diagnostics.md) |

---

## 重點觀察

1. **TypeScript 支援正常**：位置定位（file+line+column）對 TS 類別、模組級變數與方法解析正確；override 鏈（`Segment` → `SegmentCore`）追溯與原始碼吻合。
2. **結果含註解內匹配**：`ide_find_references` 與 `ide_call_hierarchy` 皆會將 JSDoc（如 `@param {Segment}`）中的型別參照計入結果。
3. **參照類型欄位**：以 `type` 區分 `IMPORT` / `REFERENCE`（對照 sibling MCP `jetbrains-code-intelligence` 的 `usage_type: READ`，粒度不同）。
4. **呼叫階層含非程式碼脈絡**：`ide_call_hierarchy` 結果包含 README.md 內嵌範例與 repl 腳本，文件示例亦視為呼叫端。
5. **狀態類工具輕量**：`ide_index_status` / `ide_project_status` 回應迅速、無副作用，適用作批次操作前導检查。
6. **`ide_find_file` 比對寬鬆**：query `Segment.ts` 回傳含 `test_segment.test.ts`、`novel-segment-cli.ts` 等非字面子串匹配，採大小寫不敏感的分詞／模糊比對；`ide_search_text` 則預設大小寫敏感，兩者行為不同。
7. **關閉檔案診斷走批次分析**：`ide_diagnostics` 對未開啟於編輯器的檔案回傳 `analysisMode: closed_batch`，`intentions` 為空、弱警告可能不完整（`analysisMessage` 明示）。
8. **尚未實測（寫入類）**：`ide_refactor_rename`、`ide_move_file`、`ide_sync_files` 涉及檔案寫入或快取同步，未於本輪唯讀測試範圍。