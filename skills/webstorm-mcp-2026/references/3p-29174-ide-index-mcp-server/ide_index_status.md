# ide_index_status — 索引狀態 (Index Status)

> [!NOTE]
> `jetbrains-index-mcp` MCP 工具 `ide_index_status` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間為 `jetbrains-index-mcp`，工具以註冊名稱參照。

---

## 工具職責

檢查 IDE 是否已準備好進行程式碼 intelligence 操作。當其他工具因索引錯誤失敗時使用，或於批次操作前預檢。回傳 `isDumbMode`（`true` = 索引進行中，多數工具功能受限）與 `isIndexing`。

---

## 參數

- `project_path`：選填，僅多專案同時開啟時必填。

---

## 實測紀錄

```
{}
```

回傳：

```json
{
  "isDumbMode": false,
  "isIndexing": false,
  "indexingProgress": null,
  "edtResponsive": true,
  "edtLastHeartbeatAgoMs": 2839
}
```

**結果：✅ 正常**——索引已完成，EDT (Event Dispatch Thread) 回應正常。

---

## 重點觀察

1. **額外健康欄位**：實際回傳含 `edtResponsive` / `edtLastHeartbeatAgoMs`（工具描述未提及），可用於判斷 IDE 主執行緒健康狀態。
2. `isDumbMode: true` 時應等待並重試，多數語意工具需索引完成後才可正常運作。