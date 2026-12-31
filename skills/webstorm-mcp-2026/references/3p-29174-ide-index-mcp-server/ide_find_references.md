# ide_find_references — 參照查詢 (Find References)

> [!NOTE]
> `jetbrains-index-mcp` MCP 工具 `ide_find_references` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間為 `jetbrains-index-mcp`，工具以註冊名稱參照。

---

## 工具職責

查詢符號在專案中的所有參照引用。以 IDE PSI 為基礎，能發現純文字搜尋找不到的引用。回傳檔案路徑、行號、內容片段與參照類型（`IMPORT` / `REFERENCE` 等）；`resolvedSymbol` 回傳實際被搜尋的宣告位置。

---

## 參數（重點）

| 參數 | 類型 | 說明 |
|------|------|------|
| 定位目標（三選一互斥） | — | `symbolId` / `file`+`line`+`column` / `language`+`symbol`（qualified name 僅 TS/JS 支援） |
| `scope` | enum | 預設 `project_files`；另支援 `project_and_libraries`、production／test |
| `paths` | string[] | 結果路徑 glob 過濾（`!` 前綴排除） |
| `pageSize` | number | 預設 100、max 500；搭配 `nextCursor` 分頁 |
| `includeGenerated` | boolean | 預設 `true`（保留生成碼中的參照） |
| `project_path` | string | 多專案同時開啟時必填 |

---

## 回傳契約

```json
{
  "usages": [
    { "file": "...", "line": 1, "column": 10, "context": "...", "type": "IMPORT", "astPath": [] }
  ],
  "totalCount": 2,
  "totalIsExact": true,
  "truncated": false,
  "nextCursor": null,
  "resolvedSymbol": {
    "symbolId": "sym_...", "name": "c", "kind": "變數",
    "file": "test/temp/001.ts", "line": 2, "column": 12
  }
}
```

---

## 實測紀錄 1：查詢 `c` 的用法

樣本：`c` 宣告於 `test/temp/001.ts:2:12`；查詢位置為 `test/temp/002.ts` 的 import 處。

```
file: "test/temp/002.ts", line: 1, column: 10
```

回傳（`totalCount: 2`，`totalIsExact: true`）：

| 位置 | 程式碼 | type |
|------|--------|------|
| `002.ts:1:10` | `import { c } from './001';` | IMPORT |
| `002.ts:14:2` | `c,`（物件成員） | REFERENCE |

`resolvedSymbol` 指向宣告處 `test/temp/001.ts:2:12`（變數，TypeScript）。

**結果：✅ 正確**——與磁盤內容完全吻合；宣告本身（在 `001.ts`）不計入 usage，僅列 import 與使用處。

---

## 實測紀錄 2：查詢 `Segment` 類別的參照

```
file: "packages/novel-segment/lib/Segment.ts", line: 63, column: 14
```

回傳：`totalCount: 84`、`totalIsExact: true`，首 50 個（`hasMore: true`，含 `nextCursor`）。分布：`index.ts` 匯出、多個測試檔（`word.test.ts`、`z.gc.test.ts` 等）、`novel-segment-cli`、`defaults/`、`mod/Optimizer.ts`；含 JSDoc 註解內的型別參照（如 `@param {Segment}`）。

**結果：✅ 正常**。

---

## 重點觀察

1. **`resolvedSymbol` 具實用價值**：回傳實際被搜尋符號的宣告位置（含 `symbolId`）；位置定位於註解或空白處會自動吸附至最近的上層具名元素，須核對其與目標符號一致。
2. **`type` 粒度**：區分 `IMPORT` / `REFERENCE`。
3. **分頁可用**：`nextCursor` 可續查剩餘參照（84 個時首頁僅回 50）。
4. **`totalCount` 語意**：`totalIsExact: false` 時為下限（"at least N"）。