# checkpoint — 專案快照 (Project Checkpoint)

> [!NOTE]
> `jetbrains-code-intelligence` MCP 工具 `checkpoint` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間名稱因環境註冊而異，工具以裸名稱 `checkpoint` 參照。

---

## 工具職責

專案本地快照管理：`CREATE`（建立）、`HISTORY`（列出）、`ROLLBACK`（還原）、`DIFF`（檢視差異）。官方建議：任何多檔案重構或風險變更前，**一律先 CREATE**。

---

## 參數

| 參數 | 類型 | 必填 | 說明 |
|------|------|------|------|
| `operation` | enum | 是 | `CREATE` / `HISTORY` / `ROLLBACK` / `DIFF` |
| `label` | string | CREATE / ROLLBACK 時 | 快照標籤 |
| `file` | string | DIFF 時 | 目標檔案路徑 |
| `target_label` | string | DIFF 時 | 要比較的目標快照標籤 |
| `project_path` | string | 否 | 專案路徑 |

---

## 回傳契約

- DIFF：回傳 `diff` 欄位（差異內容或錯誤訊息）。
- CREATE / ROLLBACK：回傳 `label`、`timestamp`、`restored_files` 等。

---

## 實測紀錄：DIFF（檢視 refactor 自動建立的檢查點）

前序：`refactor(MOVE)` 回傳 `checkpoint_label: "auto-move-1798590963493"`。

```
operation: "DIFF"
file: "test/temp/002.ts"
target_label: "auto-move-1798590963493"
```

回傳：

```json
{
  "diff": "Checkpoint 'auto-move-1798590963493' not found or file not captured in snapshot",
  "hint": "💡 Next: if diff looks wrong, checkpoint(operation='ROLLBACK', label='auto-move-1798590963493')."
}
```

**結果：找不到自動檢查點**——`refactor` 回傳的 `checkpoint_label` 無法透過 DIFF 檢視，亦無 snapshot 被建立（或該檔案未被捕獲）。

---

## 重點觀察

1. **自動檢查點不可追溯**：`refactor` 宣稱建立的 `auto-move-*` 檢查點無法 DIFF；ROLLBACK 是否有效未驗證（依指示未執行寫入操作）。
2. **建議流程**：多檔案重構前先手動 `checkpoint(CREATE, label=...)`，勿依賴 `refactor` 的自動檢查點。
