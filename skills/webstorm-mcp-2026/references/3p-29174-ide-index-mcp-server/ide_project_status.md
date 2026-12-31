# ide_project_status — 專案狀態 (Project Status)

> [!NOTE]
> `jetbrains-index-mcp` MCP 工具 `ide_project_status` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間為 `jetbrains-index-mcp`，工具以註冊名稱參照。

---

## 工具職責

以單一表格回報所有已知專案的狀態，結合兩個來源：

- **開啟中的專案**：目前載入於 IDE 的專案
- **受管理的專案**：註冊於 MCP 生命週期管理 (lifecycle management) 的專案

每列含是否開啟、是否受管理，以及受管理時的當前生命週期模式（active／background／dormant／closed）。

---

## 參數

- `project_path`：路由提示 (routing hint)，僅多專案同時開啟時必填。

---

## 實測紀錄

```
{}
```

回傳：

```json
{
  "projects": [
    {
      "name": "ws-segment",
      "path": "D:/Users/WebstormProjects/nodejs-cjk/ws-segment",
      "open": true,
      "managed": false
    }
  ],
  "summary": {
    "total": 1,
    "open": 1,
    "managed": 0,
    "open_not_managed": 1,
    "managed_closed": 0,
    "lifecycle_enabled": false
  }
}
```

**結果：✅ 正常**——與當前環境一致（僅 1 個開啟專案，未受生命週期管理）。

---

## 重點觀察

1. 適合快速回答「哪些專案開啟／受管理」類問題；`summary` 提供彙總統計。
2. 當前環境 `lifecycle_enabled: false`，生命週期管理未啟用。