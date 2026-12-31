# resolve_symbol — 符號解析 (Resolve Symbol)

> [!NOTE]
> `jetbrains-code-intelligence` MCP 工具 `resolve_symbol` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間名稱因環境註冊而異，工具以裸名稱 `resolve_symbol` 參照。

---

## 工具職責

解析精確位置（file+line+column）的符號，回傳其全限定型別、宣告位置與 kind。可作為 `find_symbol`（依名稱查詢）失敗時的替代方案。

---

## 參數

| 參數 | 類型 | 必填 | 說明 |
|------|------|------|------|
| `file` | string | 是 | 檔案路徑（相對於專案根目錄） |
| `line` | number | 是 | 1-based 行號 |
| `column` | number | 是 | 1-based 欄號 |
| `project_path` | string | 否 | 專案路徑 |

---

## 回傳契約

```json
{
  "qualified_type": "a: string",
  "declaration_file": "test/temp/002.ts",
  "declaration_line": 7,
  "declaration_column": 5,
  "kind": "VARIABLE",
  "total_matches": null
}
```

---

## 實測紀錄：解析 `a` / `b` / `c` 三個位置

| 呼叫 | 位置 | 回傳 |
|------|------|------|
| #1 | `002.ts:7:5` | `a: string` (VARIABLE)，宣告於 `002.ts:7:5` |
| #2 | `002.ts:9:5` | `b: string` (VARIABLE)，宣告於 `002.ts:9:5` |
| #3 | `001.ts:2:12` | `c: string` (VARIABLE)，宣告於 `001.ts:2:12` |

**結果：✅ 三者皆正確**——與磁盤內容吻合，且確認 `a`/`b` 仍在原位置（用於驗證 `refactor(MOVE)` 為 no-op）。

---

## 重點觀察

1. **TS 支援正常**：位置解析對 TS 變數正確。
2. **可用於寫入驗證**：`refactor` 回報 `success` 後，以 `resolve_symbol` 確認符號是否真的移動——本次實測即以此判定 MOVE 為 no-op。
3. **`find_symbol` 的替代方案**：`find_symbol`（依名稱）因伺服器端錯誤不可用時，已知位置可改用本工具。
