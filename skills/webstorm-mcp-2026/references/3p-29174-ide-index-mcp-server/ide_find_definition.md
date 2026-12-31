# ide_find_definition — 定義跳轉 (Find Definition)

> [!NOTE]
> `jetbrains-index-mcp` MCP 工具 `ide_find_definition` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間為 `jetbrains-index-mcp`，工具以註冊名稱參照。

---

## 工具職責

跳轉至符號的定義處（Go to Definition）。適用於類別、方法、變數與 import；回傳檔案路徑、定義位置、程式碼預覽與符號名稱。

---

## 參數（重點）

定位目標與 `ide_find_references` 相同（三選一互斥：`symbolId` / 位置 / qualified name）。另有：

| 參數 | 類型 | 說明 |
|------|------|------|
| `fullElementPreview` | boolean | 預設 `false`（僅預覽片段）；`true` 回傳完整元素程式碼 |
| `maxPreviewLines` | number | 完整預覽行數上限，預設 50、max 500（僅 `fullElementPreview: true` 時生效） |

---

## 回傳契約

```json
{
  "symbolId": "sym_...",
  "file": "packages/novel-segment/lib/segment/core.ts",
  "line": 52,
  "column": 14,
  "preview": "52: export class SegmentCore ...",
  "symbolName": "SegmentCore"
}
```

---

## 實測紀錄：跳轉 `SegmentCore` 定義

```
file: "packages/novel-segment/lib/Segment.ts", line: 36, column: 10（import 語句處）
```

回傳：`packages/novel-segment/lib/segment/core.ts:52:14`，`export class SegmentCore`，含程式碼預覽。

**結果：✅ 正確**——import 處直接解析至父類別定義。

---

## 重點觀察

1. TS import 語句的位置定位解析正確。
2. `preview` 直接提供定義處上下文，無需二次讀檔。
3. 與 `ide_find_references` 共用定位機制，可先以 `symbolId` 跨工具複用符號控制代。