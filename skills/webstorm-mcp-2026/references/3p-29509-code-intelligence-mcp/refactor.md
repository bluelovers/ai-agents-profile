# refactor — 重構操作 (Refactor Operations)

> [!NOTE]
> `jetbrains-code-intelligence` MCP 工具 `refactor` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間名稱因環境註冊而異，工具以裸名稱 `refactor` 參照。

---

## 工具職責

安全的重構操作：`RENAME` / `MOVE` / `EXTRACT` / `SAFE_DELETE` / `CHANGE_SIGNATURE`，跨 Java+Kotlin+XML+Manifest。官方描述明確要求：重新命名符號時**絕不使用 sed 或文字取代**——本工具會自動處理所有引用、import 與 override chain。

---

## 參數

| 參數 | 類型 | 必填 | 說明 |
|------|------|------|------|
| `operation` | enum | 是 | `RENAME` / `MOVE` / `EXTRACT` / `SAFE_DELETE` / `CHANGE_SIGNATURE` |
| `file` | string | 是 | 目標檔案路徑（相對於專案根目錄） |
| `line` / `column` | number | 否 | 1-based 定位（RENAME / MOVE 等需定位的操作） |
| `new_name` | string | RENAME 時必填 | 新名稱 |
| `target_package` | string | MOVE 時必填 | 目標 package |
| `start_line` / `end_line` | number | EXTRACT 時必填 | 擷取範圍（1-based） |
| `method_name` | string | EXTRACT 時必填 | 新方法名稱 |
| `new_parameters` | array | CHANGE_SIGNATURE 時 | 新參數清單（`name` / `type` / `default_value`） |
| `new_return_type` | string | CHANGE_SIGNATURE 時 | 新回傳型別 |
| `project_path` | string | 否 | 專案路徑（多專案環境建議攜帶） |

---

## 回傳契約

```json
{
  "success": true,
  "affected_files": ["..."],
  "changes_count": 1,
  "preview": null,
  "conflicts": null,
  "checkpoint_label": "auto-move-*",
  "next_action": "💡 Next: checkpoint(operation='DIFF', ...) to review, or ROLLBACK to revert."
}
```

- `success` + `changes_count` + `checkpoint_label`：回報已建立自動檢查點，可 DIFF 檢視或 ROLLBACK 還原。
- **實測顯示 `success: true` 不代表磁盤實際變更**（見下）。

---

## 實測紀錄：MOVE（TypeScript 變數跨檔案移動）

樣本：`ws-segment` 的 `test/temp/002.ts`（`let a: string` 於第 7 行）→ 目標 `test/temp/001.ts`

```
operation: "MOVE"
file: "test/temp/002.ts", line: 7, column: 5
target_package: "./001"
```

回傳：

```json
{
  "success": true,
  "affected_files": ["test/temp/002.ts"],
  "changes_count": 1,
  "checkpoint_label": "auto-move-1798590963493"
}
```

**實際結果：無操作 (no-op)**——磁盤讀取確認 `002.ts` 與 `001.ts` 均未變更（`a` 仍在原位）；`resolve_symbol` 亦確認 `a` 仍在 `002.ts:7:5`。自動檢查點 `auto-move-*` 無法透過 `checkpoint(DIFF)` 檢視（見 [checkpoint.md](checkpoint.md)）。

---

## 重點觀察

1. **TS 變數跨檔案 MOVE 為 no-op**：工具訴求 Java+Kotlin+XML，`target_package: "./001"` 對 TS 變數未被實際套用，卻回報 `success: true`——**`success` 不可作為寫入完成的信號**。
2. **對照 `rename_refactoring`**：`webstorm-stream` 的重新命名至少回報 `applied` 欄位與 legacy path note；本工具連 note 都沒有，需自行以 `resolve_symbol` 或磁盤讀取驗證。
3. **寫入驗證建議**：任何 `refactor` 呼叫後，以 `resolve_symbol`（位置解析）或磁盤讀取確認實際狀態。
