# rename_refactoring — 重新命名重構 (Rename Refactoring)

> [!NOTE]
> 本檔為 `webstorm-stream` MCP 工具 `rename_refactoring` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間名稱因環境註冊而異，工具以裸名稱 `rename_refactoring` 參照（見 SKILL.md「命名空間」章節）。

---

## 工具職責

符號重新命名重構：由 IDE 透過 PSI (Program Structure Interface) 解析符號，並更新**所有引用**（包含純文字搜尋找不到的引用）。官方描述明確要求：重新命名符號時**一律優先使用本工具，而非文字取代 (text replacement)**。

限制：函式庫或編譯產物符號 (compiled symbol) 無法重新命名。

---

## 參數

| 參數 | 類型 | 必填 | 說明 |
|------|------|------|------|
| `pathInProject` | string | 是 | 檔案路徑（相對於專案根目錄） |
| `symbolName` | string | 是 | 要重新命名的符號名稱（精確、區分大小寫） |
| `newName` | string | 是 | 新名稱（須為該符號語言的合法 identifier） |
| `contextSnippet` | string | 否 | 定位用的檔案片段：須在檔案中**唯一匹配**，且包含 `symbolName`。定位方式的**最高優先序** |
| `line` / `column` | number | 否 | 1-based 行／欄定位（兩者是否同時提供）；次優先序 |
| `targetIndex` | number | 否 | 從先前呼叫回傳的 `candidates` 清單中选取；**不是第三種定位方式**——須重複先前那次呼叫的全部參數再加本參數 |
| `preview` | boolean | 否 | 預設 `false`。`true` 時只分析（回報 affects 與 conflicts）不寫入 |
| `applyAutomaticRenamers` | boolean | 否 | 預設 `true`。一併重新命名 IDE 隨符號連帶處理的標記（如以被重新命名類別命名的變數），依 IDE 設定啟用 |
| `projectPath` | string | 建議 | 專案路徑；**知道時務必每次都帶**，可減少 ambiguous 呼叫次數 |

### 符號定位優先序

官方指定順序：`contextSnippet` → `line` ＋ `column` → 僅 `symbolName`（此時檔案中須只有一個同名符號宣告）。定位解析到其他名稱時，重新命名會被拒絕。

---

## 回傳契約

- **`applied` 是唯一的成功信號**；部分寫入 (write in part) 不會發生，唯一例外是 `error.kind=write_failed`（其 hint 會說明已寫入的內容）。
- `ok=false` ＋ `candidates`：符號解析有多個候選，須以 `targetIndex` 选取後重複該次呼叫。
- `ok=false` ＋ `conflicts`：新名稱有衝突，須換一個 `newName`。
- `ok=false` ＋ `error`：依 `error.hint` 修正後重試。

---

## 實測紀錄：各參數用法示範

樣本專案：`ws-segment`（根目錄 `D:/Users/WebstormProjects/nodejs-cjk/ws-segment`）
樣本檔案：`packages/@novel-segment/assert/test/temp.ts`

### 1. `preview: true` — TypeScript 不支援 headless preview

四次呼叫（含下列各種定位方式）皆回傳：

```json
{
  "ok": false,
  "applied": false,
  "error": {
    "kind": "preview_not_supported",
    "hint": "TypeScript has no headless rename support, so a preview reports nothing. ..."
  }
}
```

**結論**：TypeScript 的重新命名**無法只分析不寫入**，`preview` 對 TS 無效，須直接執行實際重新命名。

### 2. 僅 `symbolName` 定位（無位置參數）

```
symbolName: "tests_lazy_array" → newName: "lazyMatchTestCases"
```

結果：`ok: true, applied: true`。檔案中只有一個同名宣告時，可省略定位參數；解析結果指向 `temp.ts` 第 3 行的 `const` 宣告。

附帶 note（TS 適用）：「本語言無 headless rename 支援，重新命名走 legacy path；只回報是否已寫入、不帶原因，且可能在 IDE 弹出對話框。」

### 3. `contextSnippet` 定位 — 不唯一時遭拒

```
symbolName: "lazyMatch", contextSnippet: "lazyMatch002"
```

結果：`ok: false`，`error.kind: "snippet_not_unique"`，hint 要求「延長 snippet 直到在檔案中唯一」。

### 4. `contextSnippet` 加長至唯一 — 成功

```
symbolName: "lazyMatch", contextSnippet: 'import { lazyMatch, lazyMatch002 } from "../src";'
→ newName: "lazyMatchSafe"
```

結果：`ok: true, applied: true`。**關鍵觀察**：即使 snippet 指向 import 行，解析結果仍是 `src/index.ts:252` 的函式本體定義——重新命名為**全專案層級**，套用到所有引用處。

### 5. `line` ＋ `column` 定位 ＋ `applyAutomaticRenamers: false`

```
symbolName: "lazyMatchTestCases" → newName: "tests_lazy_array"（還原）
line: 3, column: 7（「const 」共 6 字元，符號自第 7 欄起始）
```

結果：`ok: true, applied: true`。此樣本無 IDE 連帶重新命名的標記，故 `applyAutomaticRenamers` 開關無可觀測差異。

### 6. `targetIndex` — 第二輪測試觸發（`ws-yarn-workspaces` 樣本）

第一輪樣本符號名稱皆唯一，無法產生 `candidates`；
第二輪改以 `ws-yarn-workspaces` 的 `packages/fnm-migration/test/temp.ts` 測試，其中 `fnmDetectMap` 有 **4 個同名宣告**（頂層 `let` ＋ 三個函式參數），成功觸發 `ambiguous_symbol`：

```json
{
  "ok": false,
  "error": {
    "kind": "ambiguous_symbol",
    "hint": "'fnmDetectMap' matches 4 symbols here. Nothing changed. Call again with every argument of this call plus targetIndex, or narrow the call with a contextSnippet that shows the one you mean."
  },
  "candidates": [
    { "targetIndex": 1, "kind": "区域变量", "symbol": { "declarationLine": 17 } },
    { "targetIndex": 2, "kind": "参数", "symbol": { "declarationLine": 21 } },
    { "targetIndex": 3, "kind": "参数", "symbol": { "declarationLine": 26 } },
    { "targetIndex": 4, "kind": "参数", "symbol": { "declarationLine": 31 } }
  ]
}
```

依契約以**完全相同參數**重呼叫並加上 `targetIndex: 1`（頂層 `let` 宣告）→ `applied: true`。參數符號與頂層變數為獨立符號，重命名 `let` 不影響函式參數。

---

## 重點觀察

1. **TypeScript 走 legacy path**：所有成功呼叫均附帶「無 headless rename 支援」note；`affects`（檔案數／引用數）欄位因此不出現，成功與否僅看 `applied`。
2. **`contextSnippet` 解析到宣告處**：定位片段指向使用處（import）時，解析結果仍為符號的正確宣告定義。
3. **錯誤契約具可操作性**：`snippet_not_unique` / `preview_not_supported` 等 `error.kind` 的 hint 即為修正指引，依hint調整後重試即可。
4. **精確匹配優先於前綴包含**：`_getFnmPath` 為 `_getFnmPath2` / `_getFnmPath3` 的前綴，但僅 `symbolName` 解析時直接命中精確匹配、不產生 candidates——前綴包含不構成歧義；同名多處宣告（不同作用域）才會觸發 `ambiguous_symbol`。
5. **跨專案測試須先於 WebStorm 開啟該專案**：`projectPath` 指向未開啟的專案時，錯誤訊息会附帶目前已開啟專案清單；以 `webstorm` CLI 開啟目標專案、等待約 20 秒後，以相同參數重試即成功（第二輪測試實測）。