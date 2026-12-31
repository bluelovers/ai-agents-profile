# ide_search_text — 文字搜尋 (Find in Files)

> [!NOTE]
> `jetbrains-index-mcp` MCP 工具 `ide_search_text` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間為 `jetbrains-index-mcp`，工具以註冊名稱參照。

---

## 工具職責

使用 IntelliJ 的 Find in Files 引擎進行文字搜尋，比對行為與 IDE 自身搜尋一致。純文字查詢採子字串比對；`regex: true` 時以正則表達式比對。

支援上下文過濾（`context`: code／comments／strings）、檔案遮罩（`filePattern`，如 `*.kt`、`*.java,!*Test.java`）與路徑 glob 過濾（`paths`，`!` 前綴排除）。回傳檔案、行、列、內容片段與上下文類型（`contextType`）。支援分頁。

---

## 參數（重點）

| 參數 | 類型 | 說明 |
|------|------|------|
| `query` | string | fresh 查詢必填；純文字時為子字串比對 |
| `regex` | boolean | 預設 `false` |
| `context` | enum | 預設 `all`；可限縮 code／comments／strings |
| `filePattern` | string | IntelliJ 檔案遮罩 |
| `paths` | string[] | 專案相對 glob（`!` 前綴排除） |
| `caseSensitive` | boolean | 預設 `true` |
| `wholeWord` | boolean | 預設 `false`（子字串比對） |
| `pageSize` | number | 預設 100、max 500；搭配 `cursor` 分頁 |

---

## 實測紀錄：query `searchFirstSync`

```
{ "query": "searchFirstSync", "pageSize: 50 }
```

回傳（`totalCount: 7`）：

| 位置 | 內容 | contextType |
|---|---|---|
| `Segment.ts:10:10` | `import { searchFirstSync, searchGlobSync } from './fs/get';` | CODE |
| `Segment.ts:217:18` | `let filename = searchFirstSync(name, options);` | CODE |
| `fs/get.ts:162/164/166` | 函式多過載簽名（3 筆） | CODE |
| `fs/get.ts:306:9` | `let k = searchFirstSync('index', {`（註解內） | COMMENT |
| `fs/get.ts:332:16` | `export default searchFirstSync;` | CODE |

**結果：✅ 正確**——7 筆與磁盤內容完全吻合。

---

## 重點觀察

1. **`contextType` 可區分匹配來源**：本測含 1 筆 COMMENT（註解內匹配）；可據此過濾。
2. **多過載簽名獨立計數**：TS function overload 各佔一筆。
3. 預設大小寫敏感（`caseSensitive: true`），與 `ide_find_file` 的寬鬆比對行為不同。