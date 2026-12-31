# ide_type_hierarchy — 型別階層 (Type Hierarchy)

> [!NOTE]
> `jetbrains-index-mcp` MCP 工具 `ide_type_hierarchy` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間為 `jetbrains-index-mcp`，工具以註冊名稱參照。

---

## 工具職責

取得類別或介面的完整繼承階層（父型別 supertypes + 子型別 subtypes）。回傳 legacy 嵌套樹；設定 `maxNodes`（1–500）可改為有界 BFS 分頁。

**Rust 備註**：不支援 `className` 參數，須改用 `file` + `line` + `column` 位置定位。

---

## 參數（重點）

- 定位目標：`symbolId` / `className` / `file`+`line`+`column` / `language`+`symbol`
- `maxNodes`：1–500，BFS 分頁（省略則回傳 legacy 樹，cursor 頁預設 100）
- `includeGenerated`：預設 `true`（保留生成碼中的型別）
- `scope`：預設 `project_files`

---

## 回傳契約（實測刪節）

```json
{
  "element": { "name": "Segment", "kind": "CLASS", "language": "TypeScript" },
  "supertypes": [
    { "name": "SegmentCore", "file": "packages/novel-segment/lib/segment/core.ts", "kind": "CLASS" }
  ],
  "subtypes": [],
  "returnedNodes": 1,
  "elapsedMs": 144
}
```

---

## 實測紀錄：`Segment` 類別

```
file: "packages/novel-segment/lib/Segment.ts", line: 63, column: 14
```

回傳：父型別 `SegmentCore`（`segment/core.ts`）；子型別為空（`Segment` 為該繼承鏈底）。耗時 144ms。

**結果：✅ 正確**——與原始碼 `export class Segment extends SegmentCore` 吻合。

---

## 重點觀察

1. 小型階層一次即完整回傳，回應迅速（<200ms）。
2. 大型階層可以 `maxNodes` 限制回傳規模並沿 `cursor` 續查。
3. 與 `ide_find_super_methods` 互補：本工具同時涵蓋向下（subtypes）與向上（supertypes）。