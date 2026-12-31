# ide_call_hierarchy — 呼叫階層 (Call Hierarchy)

> [!NOTE]
> `jetbrains-index-mcp` MCP 工具 `ide_call_hierarchy` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間為 `jetbrains-index-mcp`，工具以註冊名稱參照。

---

## 工具職責

建構方法 (method) 的呼叫階層樹：追溯呼叫端 (callers) 或被呼叫端 (callees)。回傳 legacy 嵌套樹；設定 `maxNodes`（1–500）可改為有界 BFS 分頁。

**Rust 備註**：`callees` 方向結果可能受限（Rust 外掛 PSI 解析限制）；`callers` 方向正常。

---

## 參數（重點）

| 參數 | 類型 | 說明 |
|------|------|------|
| `direction` | enum | `callers` / `callees`（fresh 查詢必填） |
| `depth` | number | 預設 3、max 5 |
| `maxNodes` | number | 1–500，BFS 分頁（省略則回傳 legacy 樹） |
| 定位目標 | — | 三選一互斥（同其他語意導航工具） |

---

## 回傳契約（實測刪節）

```json
{
  "element": { "name": "Segment.doSegment", "file": "...", "line": 636 },
  "calls": [
    { "name": "CACHED_SEGMENT", "file": "packages/novel-segment-cli/index.ts", "children": [ ... ] }
  ],
  "returnedNodes": 50,
  "elapsedMs": 7808
}
```

---

## 實測紀錄：`Segment.doSegment` 的 callers

```
file: "packages/novel-segment/lib/Segment.ts", line: 636, column: 11
direction: "callers", depth: 2
```

回傳約 20 個頂層呼叫端節點（`returnedNodes: 50`，耗時約 7.8 秒），含嵌套子樹（如 `CACHED_SEGMENT` 下含 6 個呼叫點）。來源分布：

- 測試檔：`test_segment.test.ts`、`word.test.ts`、`word.novel.test.ts`、`z.gc.test.ts`、`z.0010.test.ts`、`bug.spec.ts`、`lazy.fixme.ts`
- CLI：`novel-segment-cli/index.ts`
- 建置腳本：`@novel-segment/api-server/build.ts`
- 範例／文件：`test/demo.glob.ts`、`test/demo.ts`、`test/lib/demo.cache.core.ts`、`repl` 腳本、README.md 內嵌範例

**結果：✅ 正常**——呼叫端與實際使用處吻合；耗時為本輪測試工具中最長。

---

## 重點觀察

1. **非程式碼脈絡亦計入 callers**：README.md 內嵌範例與 repl 腳本均出現在結果中。
2. **耗時偏高**：depth 2 查詢約 7.8 秒；大型符號建議以 `maxNodes` 限制規模。
3. 若 `hasMore: true` 卻無 `cursor`，須檢查 `truncationReason` 並縮小查詢範圍。