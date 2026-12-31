# find_references — 引用查詢 (Find References)

> [!NOTE]
> `jetbrains-code-intelligence` MCP 工具 `find_references` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間名稱因環境註冊而異，工具以裸名稱 `find_references` 參照。

---

## 工具職責

查詢符號的所有用法 (usages)、呼叫端 (callers)、被呼叫端 (callees) 或型別階層 (type hierarchy)。以 IDE PSI 為基礎，能發現純文字搜尋找不到的引用。

---

## 參數

| 參數 | 類型 | 必填 | 說明 |
|------|------|------|------|
| `mode` | enum | 否 | `USAGES`（預設）/ `CALLERS` / `CALLEES` / `TYPE_HIERARCHY` |
| `file` + `line` + `column` | string / number | 位置定位時 | 1-based 定位（三者須同時提供） |
| `qualified_name` | string | 名稱定位時 | 全限定符號名稱，與位置定位二擇一 |
| `depth` | number | 否 | 呼叫階層深度（預設 3） |
| `limit` / `offset` | number | 否 | 分頁（預設 20 / 0） |
| `scope` | string | 否 | 搜尋範圍：`project`（預設）或 `module:<name>` |
| `project_path` | string | 否 | 專案路徑 |

---

## 回傳契約

```json
{
  "total": 2,
  "usages": [
    { "file": "...", "line": 1, "code": "...", "usage_type": "READ" }
  ],
  "truncated": false
}
```

---

## 實測紀錄：查詢 `c` 的用法（USAGES）

樣本：`c: string` 宣告於 `test/temp/001.ts:2:12`

```
mode: "USAGES"
file: "test/temp/001.ts", line: 2, column: 12
```

回傳（`total: 2`，皆在 `002.ts`）：

| 位置 | 程式碼 | usage_type |
|------|--------|------------|
| `002.ts:1` | `import { c } from './001';` | READ |
| `002.ts:14` | `c,`（物件成員） | READ |

**結果：✅ 正確**——與磁盤內容完全吻合（import 宣告與使用處各 1 筆）。

---

## 重點觀察

1. **TS 支援正常**：位置定位（file+line+column）對 TS 模組級變數解析正確。
2. **回傳含 `usage_type`**：可區分 READ / WRITE 等用法類型。
3. **`next_action` 提示**：可接續 `resolve_symbol` 檢視型別；工具亦提示可改用 `find_references(qualified_name=...)` 依名稱查詢（未實測）。
