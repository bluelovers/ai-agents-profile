# ide_diagnostics — 程式碼診斷 (Diagnostics)

> [!NOTE]
> `jetbrains-index-mcp` MCP 工具 `ide_diagnostics` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間為 `jetbrains-index-mcp`，工具以註冊名稱參照。

---

## 工具職責

取得多來源的程式碼診斷：檔案分析（錯誤、警告、意圖 quick fixes）、建置輸出（上次建置的編譯器錯誤／警告）與測試結果（開啟的 test run 分頁）。至少須啟用一個來源（`file`／`files`、`includeBuildErrors`、`includeTestResults` 擇一或組合）。

檔案未開啟於编辑器時走公開批次分析（`closed_batch`），弱警告與 quick-fix intentions 可能不完整；檔案已在编辑器中開啟時則使用 daemon highlights。

---

## 參數（重點）

| 參數 | 類型 | 說明 |
|------|------|------|
| `file` / `files` | string / string[] | 互斥；`files` 最多 100 路徑，共用一個逾時預算 |
| `line` + `column` | number | 選填，用於 intentions 查詢（僅單檔） |
| `includeBuildErrors` | boolean | 含上次建置錯誤 |
| `includeTestResults` | boolean | 含測試結果 |
| `severity` | enum | 預設 `all`；另支援 `errors` / `warnings` |
| `maxProblems` | number | 預設 100、max 500 |
| `testResultFilter` | enum | 預設 `failed`；另支援 `all` |

---

## 實測紀錄：`Segment.ts` 診斷

```
{ "file": "packages/novel-segment/lib/Segment.ts", "maxProblems": 50 }
```

回傳（`problemCount: 10`，皆 WARNING，`problemsTruncated: false`，`analysisMode: closed_batch`）：

| 位置 | 訊息 |
|---|---|
| `248:8`、`327:8`、`393:8`、`482:8` | 未使用的区域变数 `self`（×4） |
| `262:9`、`338:9`、`402:9`、`493:9` | 未使用的常數 `TABLE`（×4） |
| `263:9` | 未使用的常數 `TABLE2` |
| `273:9` | 未使用的常數 `POSTAG` |

**結果：✅ 正確**——10 筆皆與檔案實際內容吻合（`let self = this;` 均未使用；`TABLE`／`TABLE2`／`POSTAG` 僅於註解掉的代碼區塊使用）。

---

## 重點觀察

1. **closed_batch 模式限制**：未開啟於編輯器的檔案走批次分析，`intentions` 為空；回傳 `analysisMessage` 明示此限制。
2. **訊息在地的語系**：診斷訊息以 IDE 語系回報（本測為繁體中文「未使用的…」）。
3. `analysisFresh: true` 表示結果為新鲜分析；多檔案查詢時每檔有獨立狀態（`analyzed`／`timed_out`／`failed` 等）。