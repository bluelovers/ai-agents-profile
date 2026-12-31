# ide_find_implementations — 實作查詢 (Find Implementations)

> [!NOTE]
> `jetbrains-index-mcp` MCP 工具 `ide_find_implementations` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間為 `jetbrains-index-mcp`，工具以註冊名稱參照。

---

## 工具職責

尋找介面 (interface)、抽象類別或抽象方法的所有實作。處理抽象時用於發現的具體實作。回傳實作類別／方法的檔案路徑、行／列號與 kind。支援分頁。

---

## 參數（重點）

- 定位目標：三選一互斥（`symbolId` / `file`+`line`+`column` / `language`+`symbol`，qualified name 僅 TS/JS）
- `scope`：預設 `project_files`
- `pageSize`：預設 100、max 500；搭配 `cursor` 分頁
- `includeGenerated`：預設 `false`

---

## 實測紀錄：`SegmentCore` 的實作

```
file: "packages/novel-segment/lib/segment/core.ts", line: 52, column: 14
```

回傳（`totalCount: 2`）：

| 實作 | 位置 | kind |
|---|---|---|
| `Segment` | `packages/novel-segment/lib/Segment.ts:63:14` | CLASS |
| `SegmentBase` | `packages/novel-segment/lib/segment/index.ts:26:14` | CLASS |

**結果：✅ 正確**——兩者皆為 `SegmentCore` 的具體子類別。

---

## 重點觀察

1. **非抽象類別亦有「實作」語意**：對具體類別查詢時回傳其子類別（ extends 關係）。
2. TS 查詢結果的 `qualifiedName` 為 `null`（對照 `ide_find_class` 有值），符號識別應以 `symbolId` 或位置為準。