# ide_find_super_methods — 父方法查詢 (Find Super Methods)

> [!NOTE]
> `jetbrains-index-mcp` MCP 工具 `ide_find_super_methods` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間為 `jetbrains-index-mcp`，工具以註冊名稱參照。

---

## 工具職責

尋找方法所覆寫 (override) 或實作的父層方法，沿繼承鏈向上追溯（從實作到介面、從覆寫到原始宣告）。回傳自直接父層（depth=1）至根節點的完整階層鏈，含檔案位置與所屬類別資訊。

**不支援 Rust**：Rust 使用 trait 實作而非經典繼承，無傳統「父方法」概念（請改用 `ide_find_definition` 或 `ide_type_hierarchy`）。

---

## 參數（重點）

定位目標與其他語意導航工具相同（三選一互斥）；位置可位於方法主體內的任意處。

---

## 回傳契約

```json
{
  "method": {
    "name": "doSegment",
    "containingClass": "Segment",
    "file": "packages/novel-segment/lib/Segment.ts",
    "line": 636, "column": 11
  },
  "hierarchy": [
    {
      "name": "doSegment",
      "containingClass": "SegmentCore",
      "file": "packages/novel-segment/lib/segment/core.ts",
      "line": 391, "column": 2,
      "depth": 1
    }
  ],
  "totalCount": 1
}
```

---

## 實測紀錄：`Segment.doSegment`

```
file: "packages/novel-segment/lib/Segment.ts", line: 636, column: 11
```

回傳階層：`SegmentCore.doSegment`（`core.ts:391:2`，depth 1）。

**結果：✅ 正確**——`Segment.doSegment` 內部以 `super.doSegment` 呼叫父層，向上追溯結果與原始碼吻合。

---

## 重點觀察

1. **`method.signature` 含內部佔位**：如 `doSegment(text, options): #typeof(13525,13562)`，數值為 IDE 內部元素代，不宜依賴此欄位判讀簽名。
2. 單層覆寫僅回傳 1 個父層方法；多層繼承時 `depth` 會遞增。