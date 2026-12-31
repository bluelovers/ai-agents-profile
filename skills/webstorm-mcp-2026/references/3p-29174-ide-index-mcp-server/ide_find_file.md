# ide_find_file — 檔案查詢 (Find File)

> [!NOTE]
> `jetbrains-index-mcp` MCP 工具 `ide_find_file` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間為 `jetbrains-index-mcp`，工具以註冊名稱參照。

---

## 工具職責

以 IDE 檔案索引快速依名稱查詢檔案。回傳檔案名稱、路徑與所在目錄。支援分頁。

---

## 參數（重點）

| 參數 | 類型 | 說明 |
|------|------|------|
| `query` | string | fresh 查詢必填；檔案名稱模式（支援子字串與模糊比對） |
| `scope` | enum | 預設 `project_files`；另支援 libraries／production／test |
| `pageSize` | number | 預設 25、max 500；搭配 `cursor` 分頁 |
| `includeGenerated` | boolean | 預設 `false` |

---

## 實測紀錄：query `Segment.ts`

```
{ "query": "Segment.ts", "pageSize": 25 }
```

回傳（`totalCount: 6`）：

| 檔案 | 路徑 |
|---|---|
| `Segment.ts` | `packages/novel-segment/lib/Segment.ts` |
| `doSegment.ts` | `packages/novel-segment/lib/segment/methods/doSegment.ts` |
| `getOptionsDoSegment.ts` | `packages/novel-segment/lib/segment/methods/getOptionsDoSegment.ts` |
| `postpublish-segment.ts` | `script/run/postpublish-segment.ts` |
| `novel-segment-cli.ts` | `packages/novel-segment-cli/bin/novel-segment-cli.ts` |
| `test_segment.test.ts` | `packages/novel-segment/test/test_segment.test.ts` |

**結果：✅ 正確（比對寬於字面子字串）**——`test_segment.test.ts` 與 `novel-segment-cli.ts` 并不含字面子字串 `Segment.ts`，顯示比對為大小寫不敏感的分詞／模糊匹配（拆解 `segment` 與 `.ts` 部分）。

---

## 重點觀察

1. **比對寬於 `ide_find_class` 的 substring**：結果可含查詢詞非字面子串的檔案，精確需求時應以回傳 `name` 自行過濾。
2. 回傳所在目錄資訊，適合快速定位檔案位置。