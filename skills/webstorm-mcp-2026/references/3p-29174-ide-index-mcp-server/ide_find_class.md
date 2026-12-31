# ide_find_class — 類別查詢 (Find Class)

> [!NOTE]
> `jetbrains-index-mcp` MCP 工具 `ide_find_class` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間為 `jetbrains-index-mcp`，工具以註冊名稱參照。

---

## 工具職責

依名稱搜尋類別與介面。僅需類別時比 `ide_find_symbol` 更快。比對支援 camelCase（`USvc` → `UserService`）、子字串（`Service` → `UserService`）與萬用字元（`User*Impl`）。回傳全限定名稱、檔案路徑、行號與 kind（class／interface／enum）。

---

## 參數（重點）

| 參數 | 類型 | 說明 |
|------|------|------|
| `query` | string | fresh 查詢必填；camelCase／子字串／萬用字元比對 |
| `matchMode` | enum | 預設 `substring`；另支援 `prefix` / `exact` |
| `language` | string | 依語言過濾（大小寫不敏感） |
| `scope` | enum | 預設 `project_files`；另支援 libraries／production／test |
| `pageSize` | number | 預設 25、max 500；搭配 `cursor` 分頁 |
| `includeGenerated` | boolean | 預設 `false`（生成碼中的類別） |

---

## 實測紀錄：query `SegmentCore`

```
{ "query": "SegmentCore", "pageSize": 25 }
```

回傳（`totalCount: 1`）：

| 符號 | kind | 位置 |
|---|---|---|
| `SegmentCore` | CLASS | `packages/novel-segment/lib/segment/core.ts:52:14` |

**結果：✅ 正確**——精確命中，與磁盤吻合。

---

## 重點觀察

1. TS 類別的子字串查詢正常。
2. 回傳含 `symbolId`，可複用於其他語意工具（如 `ide_find_implementations`）。