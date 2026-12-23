---
name: test-convert-to-node-test
description: |-
  將其他測試框架（Jest、Vitest、Bun、Mocha 等）轉換或遷移至 Node.js 原生測試（node:test + t.assert），以及新增、編寫與編輯 Node.js 原生測試的規範與實作指南。

  於執行相關行為前、執行期間、任務執行過程中發現、遭遇或涉及相關情況，或使用者提及相關內容時觸發（包含但不限於以下列舉的情境與關鍵字）：
  - 將測試轉換為 nodejs 原生測試
  - 測試遷移至 node:test
  - 建立 node:test 測試
  - 新增／編寫 Node.js 原生測試案例
  - 編輯既有 node:test 測試
  - "轉換為 node:test" / "轉為原生測試"
  - "Jest 轉 node:test" / "Vitest 轉 node:test" / "Bun 轉 node:test" / "Mocha 轉 node:test"
  - "測試框架遷移"
  - "node:test 斷言轉換" / "t.assert 規範"
  - "撰寫 t.assert 斷言" / "t.assert 用法"
  - "node:test 實踐指南"
  - "測試快照遷移至 node:test"
  - "Mock 遷移至 t.mock"
  - partialDeepStrictEqual
tags:
  - agents/skills
  - testing
  - testing/nodejs
  - testing/node-test
  - testing/migration
  - testing/jest
  - testing/vitest
  - testing/bun
---

# 測試轉換與 Node.js 原生測試實作規範 (Migration & Authoring Guide)

## 概述

本技能為 **Node.js 原生測試（`node:test` + `t.assert`）** 的規範與實作指南，承擔兩類任務：

1. **轉換與遷移**：將既有測試（Jest、Vitest、Bun、Mocha 等）完整轉換至 Node.js 原生測試執行器，提供標準作業程序、語法對應與約束原則。
2. **新增與編輯**：作為新增、編寫與編輯 Node.js 原生測試的實踐指南，涵蓋斷言寫法、部分比對、快照、Mock 與測試結構等規範。

> 📌 **版本前提與探測限制**：執行遷移與改寫時，除非專案已明定版本，否則一律**假設處於支援 `node:test` 與 `t.assert` 的最新版 Node.js 環境（v22+ / v24+）**；不主動進行環境探測或版本查詢，若遇不相容將自錯誤訊息被動得知。

---

## 核心原則與最高約束 (Core Principles & Constraints)

在將任何測試重構或遷移至 `node:test` 時，必須嚴格遵守以下五大強制規範：

### 1. 範例與測試回呼參數一律標註 `t: test.TestContext` (Strict Type Annotation)

**所有測試函式（`test`、`it`）的回呼參數，一律顯式標註 `t: test.TestContext`。**

```typescript
// ❌ 錯誤：未標註回呼參數型別
test('驗證計算結果', (t) => {
	t.assert.strictEqual(add(1, 2), 3);
});

// ✅ 正確：一律顯式標註 t: test.TestContext
test('驗證計算結果', (t: test.TestContext) => {
	t.assert.strictEqual(add(1, 2), 3);
});
```

- **理由**：部分編輯器與語言伺服器（如 VSCode、WebStorm、TypeScript LSP）在未顯式標註回呼參數型別時，對 `t.assert.*` 或 `t.mock.*` 可能因型別上下文推導不完整而產生誤報（即使在執行期能正常運行）。顯式標註 `t: test.TestContext` 能確保所有開發環境與靜態分析工具皆具備完美的型別推導與自動補完。

---

### 2. 測試中一律強制使用 `t.assert`，嚴禁使用 `node:assert/strict` (Assert via Test Context)

**在測試中，除非有不可抗的環境因素、相容性問題或特定意圖以外，否則應一律使用 `t.assert` 而非 `node:assert/strict`（或 `import assert from 'node:assert/strict'`）。**

```typescript
// ❌ 不良寫法：直接使用獨立的 node:assert/strict 進行斷言
import assert from 'node:assert/strict';

test('驗證字串轉換', (t: test.TestContext) => {
	assert.strictEqual(toUpper('hello'), 'HELLO');
});

// ✅ 良好寫法：一律透過測試上下文 t.assert 呼叫斷言
test('驗證字串轉換', (t: test.TestContext) => {
	t.assert.strictEqual(toUpper('hello'), 'HELLO');
});
```

#### 為什麼必須使用 `t.assert`？

1. **斷言計數追蹤（Assertion Plan & Count）**：
   - `t.assert` 是綁定於當前測試上下文（`TestContext`）的斷言代理。
   - 只有透過 `t.assert` 呼叫的斷言才會被 `node:test` 執行器計入測試案例的斷言數，對應 Jest 等框架回報的斷言數與 plan 檢驗。
   - 使用獨立的 `node:assert/strict` 時，執行器無法感知斷言的發生，斷言數統計將保持為 0。
2. **測試生命週期與子測試隔離（Subtest Isolation & Diagnostics）**：
   - `t.assert` 能精確將斷言失敗定位在對應的子測試或測試步驟中，並附帶該測試步驟的診斷資訊。
   - 若使用全域或獨立的 `assert`，在非同步並行或深層巢狀子測試中，失敗堆疊與錯誤關聯可能無法精準歸屬至該特定測試案例。
3. **避免冗餘頂層匯入**：
   - 使用 `t.assert` 讓測試檔通常**不需要**再額外 `import assert from 'node:assert/strict'`，減少模組污染。

#### 允許使用 `node:assert/strict` 的三大例外情境

僅在以下情境下，才允許使用獨立的 `node:assert` 或 `node:assert/strict`：

| 例外情境 | 具體情境說明 | 範例與處理方式 |
|---------|------------|---------------|
| **不可抗的環境因素** | 執行於非 `node:test` 回呼上下文（例如模組頂層前置檢查、獨立測試前置／後置腳本），或極舊 Node.js 環境不支援 `t.assert` | 在非測試回呼的獨立初始化腳本中斷言前置環境 |
| **相容性問題** | 現有共用函式庫、第三方 helper 或既有 utility 尚未重構注入 `t: test.TestContext` 參數 | 過渡期間共用 helper 內部維持 `node:assert/strict`，但測試檔本體呼叫時仍使用 `t.assert` |
| **特定意圖** | 測試的目標本身就是驗證斷言庫（Assert library）的原生丟錯行為，或需檢驗未綁定上下文的原生斷言實例 | 測試斷言庫擴充插件時直接斷言 `node:assert` 本體行為 |

---

### 3. 一律使用 Strict 系方法

**`t.assert` 內含 Legacy 與 Strict 兩系方法，一律呼叫 Strict 系（如 `t.assert.strictEqual` 等），禁止使用 Legacy 鬆散比對（如 `equal`）。**

- `t.assert.strictEqual` 代替 `t.assert.equal`
- `t.assert.notStrictEqual` 代替 `t.assert.notEqual`
- `t.assert.deepStrictEqual` 代替 `t.assert.deepEqual`
- `t.assert.notDeepStrictEqual` 代替 `t.assert.notDeepEqual`

---

### 4. 絕對禁止無意義的檔案探索：既有代碼就是使用指南 (Avoid Unnecessary Probing)

**轉換測試時，既有代碼就是使用指南，已展現完成轉換所需的用法與行為合約。當使用者指定特定測試檔或區塊時，預設指定的函式、變數、模組與路徑存在且正確，直接轉換或輸出 Patch；嚴禁為了「確認用法」「了解實作」「確保可行」而預先讀取、搜尋或檢查無關檔案、目錄、依賴、快照或環境。僅實際遇錯、明確調查需求或必要資訊不足時，才進行最小範圍查詢。**

- **大多數轉換或重構測試的任務，都不需要讀取測試檔案以外的內容**：測試檔內的 import、呼叫方式、Mock 與斷言已完整體現完成任務所需的資訊，僅讀取被指定的測試檔本身即可完成；讀取範圍外檔案須由「缺少該資訊即無法完成任務」明確觸發，不得預先擴大。

- **嚴禁主動探索無關實作細節或 API**：
  - 轉換的核心在於「測試語法與斷言 API 的映射轉換」（如 `expect().toBe()` → `t.assert.strictEqual()`）。
  - 測試案例的名稱、輸入參數、預期回傳值與 Mock 定義已完整體現受測行為的合約，**不得主動深入閱讀與轉換無關的被測試業務代碼底層實作**。
- **嚴禁預先讀取快照檔（Snapshot）內容**：
  - 遷移快照測試時，只需將語法轉換為相應的原生快照 API（如 `t.assert.snapshot()` 或 `toMatchSnapshot(t, ...)` helper）。
  - 快照檔案的內容由測試執行器在帶入 `--test-update-snapshots` 旗標時自動建立或校驗，**主動讀取 `.snap` 或 `.snapshot` 的檔案內容屬禁止的前置探索**。
- **嚴禁主動偵測環境（Node.js 版本、tsx 路徑等）**：
  - 一律假設處於支援最新特性的現代 Node.js 環境。
  - **禁止主動執行指令偵測環境**（如 `node -v`、`which tsx`、查詢 `package.json` 中的各類執行路徑等）；若有環境不相容，執行測試時自然會被動地從錯誤訊息中得知，無需事前主動探查。

---

### 5. 任務目標與使用者指名即為既定輸入 (Task Goal & User Designation Are Final)

**使用者已指名以 Node.js 原生測試撰寫測試時，不讀取環境設定、不判別是否存在非 `node:test` 測試；一切以任務目標為準：**

- **建立測試**：不考慮任何既存的非 Node.js 原生測試——既存 Jest / Vitest / Bun 測試是否存在、位於何處，皆與本次建立的 `node:test` 測試無關。
- **重構／遷移測試**：僅以任務目標範圍內指定的檔案與區塊判定；範圍外的既存測試不讀取、不盤點。
- **以上皆不需讀取環境設定**：測試框架設定檔（如 `jest.config`）、`package.json` scripts、既存測試分布皆不讀取，任務目標即是唯一判準。
- **禁止以「尋找先例」為由探索範圍外**：不掃描同層套件、範圍外的既存測試或專案結構尋找參考寫法；寫法一律以本技能規範與任務目標為準。

**使用者已指名以特定指令執行時，不進行非必要的指令確認**：不預先驗證該指令是否存在、是否有效、版本是否相符；有效性於執行當下自然顯現，遇錯再依錯誤訊息被動處理。

**禁止以「驗證指名指令如何運作」為由讀取任何檔案**：不推演、不查證該指令如何執行目標檔案類型（如 `.ts` 副檔名、type stripping、loader、匯入格式），不讀取 `package.json` 的 scripts 與 devDependencies 確認資源是否存在——指令能否運作屬**執行期事實**，不預先推演，於執行當下自然顯現。

**Node.js 慣例：測試指令基本上都是 `run test`（如 `pnpm run test`）**，script 名稱慣例即 `test`；**不需主動查詢 `package.json` 來確認指令**——依慣例直接以模組管理工具 `run` 執行即可，遇錯再依錯誤訊息被動處理。

**防禦性必要主張不構成例外**：「我需要知道環境有什麼」「這是必要的」式的不確定感不是任務需求；判準只有任務目標與使用者指名，不以 agent 自身的疑慮為準。

---

## 測試檔案 Header 與 檔名規範

### 檔名規範

除非有特殊需求，或多測試框架共存，否則不需要更改檔名。

### Header 標準寫法

```typescript
/// <reference types="node" />
import { after, afterEach, before, beforeEach, describe, it, test, type TestContext } from 'node:test';
```

> ⚠️ 測試中斷言一律由回呼傳入的 `t.assert.*` 提供，**通常無需匯入 `node:assert/strict`**。

---

## Matcher / API 遷移對照表

將 Jest / Vitest / Bun 的斷言語法遷移至 Node.js `t.assert`：

> 圖例：✅ 原生支援　⚠️ 可表達但需改寫　❌ 無對應（以替代方案呈現）

| 原始斷言 (Jest / Vitest / Bun) | Node.js 原生測試 (`t.assert`) | 說明與改寫注意事項 |
|--------------------------------|-------------------------------|-------------------|
| `expect(a).toBe(b)` | ✅ `t.assert.strictEqual(a, b)` | 嚴格相等（`===`） |
| `expect(a).not.toBe(b)` | ✅ `t.assert.notStrictEqual(a, b)` | 嚴格不相等（`!==`） |
| `expect(a).toEqual(b)` | ⚠️ `t.assert.deepStrictEqual(a, b)` | 比 Jest 嚴格：比對型別標記與原型 |
| `expect(a).toStrictEqual(b)` | ✅ `t.assert.deepStrictEqual(a, b)` | 語意最接近 |
| `expect(a).toMatchObject(b)` | ⚠️ `t.assert.partialDeepStrictEqual(a, b)` | v22.13.0+ / v23.4.0+，部分深度比對；物件、陣列、`Set`、`Map` 皆適用，優先使用（詳見「部分比對優先原則」） |
| `expect(a).toHaveProperty(k, v)` | ⚠️ `t.assert.strictEqual(a[k], v)` | 需自行讀取屬性比對；存在性可用 `'k' in a` |
| `expect(a).toHaveLength(n)` | ❌ `t.assert.strictEqual(a.length, n)` | 需直接斷言 `.length` 屬性 |
| `expect(a).toBeGreaterThan(b)` | ⚠️ `t.assert.ok(a > b)` | 無專用 matcher，以布林斷言表達 |
| `expect(a).toBeGreaterThanOrEqual(b)` | ⚠️ `t.assert.ok(a >= b)` | 無專用 matcher，以布林斷言表達 |
| `expect(a).toBeLessThan(b)` | ⚠️ `t.assert.ok(a < b)` | 無專用 matcher，以布林斷言表達 |
| `expect(a).toBeLessThanOrEqual(b)` | ⚠️ `t.assert.ok(a <= b)` | 無專用 matcher，以布林斷言表達 |
| `expect(a).toBeCloseTo(b, p)` | ⚠️ `t.assert.ok(Math.abs(a - b) < 10 ** -p)` | 浮點精度比對 |
| `expect(a).toContain(item)` | ⚠️ `t.assert.ok(a.includes(item))` | 陣列或字串包含 |
| `expect(a).toContainEqual(item)` | ⚠️ `t.assert.ok(a.some(x => isDeepStrictEqual(x, item)))` | 需搭配 `node:util` 的 `isDeepStrictEqual` |
| `expect(a).toMatch(regex)` | ✅ `t.assert.match(a, regex)` | **僅接受 RegExp**，不接受純字串 |
| `expect(a).not.toMatch(regex)` | ✅ `t.assert.doesNotMatch(a, regex)` | 正則不匹配 |
| `expect(a).toBeNull()` | ✅ `t.assert.strictEqual(a, null)` | Null 檢查 |
| `expect(a).toBeUndefined()` | ✅ `t.assert.strictEqual(a, undefined)` | Undefined 檢查 |
| `expect(a).toBeDefined()` | ✅ `t.assert.notStrictEqual(a, undefined)` | 已定義檢查 |
| `expect(a).toBeTruthy()` | ⚠️ `t.assert.ok(a)` | 真值檢查 |
| `expect(a).toBeFalsy()` | ⚠️ `t.assert.ok(!a)` | 假值檢查 |
| `expect(a).toBeInstanceOf(Class)` | ⚠️ `t.assert.ok(a instanceof Class)` | 實例檢查 |
| `expect(fn).toThrow(expected)` | ✅ `t.assert.throws(fn, expected)` | 詳見下方 `toThrow` 形式差異 |
| `expect(fn).not.toThrow()` | ⚠️ `t.assert.doesNotThrow(fn)` | 不拋出錯誤 |
| `await expect(p).rejects.toThrow(...)` | ✅ `await t.assert.rejects(p, ...)` | 非同步拋錯（`error` 參數同 `throws`） |
| `await expect(p).resolves.toBe(v)` | ⚠️ `t.assert.strictEqual(await p, v)` | 直接 await 後斷言 |
| `expect(fn).toHaveBeenCalled()` | ⚠️ `t.assert.strictEqual(fn.mock.callCount() > 0, true)` | 搭配 `t.mock.fn()` |
| `expect(fn).toHaveBeenCalledTimes(n)` | ⚠️ `t.assert.strictEqual(fn.mock.callCount(), n)` | 搭配 `t.mock.fn()` |
| `expect(fn).toHaveBeenCalledWith(...args)` | ⚠️ `t.assert.deepStrictEqual(fn.mock.calls[0].arguments, [...args])` | 檢查特定呼叫參數 |
| `expect(a).toMatchSnapshot()` | ✅ `t.assert.snapshot(a)` | 快照測試（詳見快照章節） |
| `expect(a).toMatchSnapshot(partial)` | ⚠️ `t.assert.snapshot(a)` + `t.assert.partialDeepStrictEqual(...)` | 近似寫法或使用封裝 helper |
| `expect(fn).toThrowErrorMatchingSnapshot()` | ⚠️ `t.assert.throws` 驗證函式內呼叫 `t.assert.snapshot()` | 詳見近似寫法或使用封裝 helper |

---

## 部分比對優先原則 (Prefer Partial Matching)

**優先使用 `t.assert.partialDeepStrictEqual` 進行部分比對**。它不只能用於物件，也能部分比對**陣列、`Set`、`Map`**，使每個測試只關注自身的結果，而不需要對「非關注點」也進行完整斷言比對。尤其對於有各種條件、複雜場景或持續迭代更新的邏輯，可避免因其他邏輯的變動導致斷言失敗、再次調整測試。

```typescript
// 物件：只斷言關注的欄位，其餘欄位不關心
t.assert.partialDeepStrictEqual(result, { id: 1, status: 'ok' });

// 陣列：expected 元素依序為 actual 的部分子序列
t.assert.partialDeepStrictEqual(
	[1, 2, 3, 4, 5, 6, 7, 8, 9],
	[4, 5, 8],
);
// OK

// Set：只要求包含 expected 的成員
t.assert.partialDeepStrictEqual(
	new Set([{ a: 1 }, { b: 1 }]),
	new Set([{ a: 1 }]),
);
// OK

// Map：只要求包含 expected 的鍵值對
t.assert.partialDeepStrictEqual(
	new Map([['key1', 'value1'], ['key2', 'value2']]),
	new Map([['key2', 'value2']]),
);
// OK
```

### 常見用法：物件陣列只斷言關注欄位 (Partial Array of Objects)

以 `order.map(item => item.path)` 之類的「僅抽取單一欄位」比對為例，可改寫為物件陣列的部分比對，直接斷言結構而免去 map 抽取，其他欄位（`size`、`mime` 等）不受非關注邏輯變動影響：

```typescript
// ❌ 舊寫法：只比對抽出的欄位，且陣列全等
t.assert.deepEqual(order.map(item => item.path), [
	join(__TEST_FIXTURES, 'txt2img-images', '02027.png'),
	join(__TEST_FIXTURES, 'txt2img-images', '03050.png'),
]);

// ✅ 新寫法：物件陣列部分比對（只斷言 path）＋ 長度完整性斷言
t.assert.partialDeepStrictEqual(order, [
	{ path: join(__TEST_FIXTURES, 'txt2img-images', '02027.png') },
	{ path: join(__TEST_FIXTURES, 'txt2img-images', '03050.png') },
]);
// 根據語意是要求包含還是相等來判斷是否需要斷言長度
t.assert.strictEqual(order.length, 2);
```

- `partialDeepStrictEqual` 保證 expected 元素依序出現（子序列），但不阻止 actual 夾帶額外元素；搭配 `strictEqual(order.length, 2)` 即等價於「恰好 2 個、順序正確、`path` 正確」。
- **長度／數量完整性本身即是被測行為**，根據語意決定是否需要斷言長度。

- **選用準則**：當完整比對（`deepStrictEqual`）會因非關注的欄位／元素變動而失敗時，一律改用部分比對；僅在「完整性本身即是被測行為」（如長度、全量內容、集合全等）時才使用完整斷言。

---

## 斷言寫法原則 (Readable Assertions)

**編寫測試時，應盡量使用具有可讀性/識別性的 API / Helper，使錯誤訊息更容易理解、更具語意性；而不是發生錯誤時只知道錯了什麼，卻不知道從何而來——是屬性，還是值。**（概念定義見 [test-file-best-practices §11 斷言寫法原則](../test-file-best-practices/SKILL.md)）

Jest / Vitest 的失敗訊息標頭自帶 matcher 語意（如 `expect(received).toHaveProperty(...)`、`expect(received).toHaveLength(expected)`），可直接辨識斷言意圖；**Node `t.assert` 沒有語意 matcher**，失敗訊息僅為 `Expected values to be strictly equal` 一類的通用文案。若照對照表逐字直譯，屬性辨識度會隨之喪失，遷移時應以「預期結構點名欄位」補償：

| 語意 | Jest / Vitest（✅ 標頭自帶語意） | Node 直譯（⚠️ 失去語意） | Node 可讀寫法 |
|------|-------------------------------|--------------------------|---------------|
| 屬性比對 | `expect(result).toHaveProperty('enableGlobalCache', false)` | `t.assert.strictEqual(result.enableGlobalCache, false)` — 僅裸值比對，不知屬性從何而來 | `t.assert.partialDeepStrictEqual(result, { enableGlobalCache: false })`：expected 字面值直接點名屬性，失敗時以結構 diff 歸屬問題欄位 |
| 多欄位逐欄斷言 | `expect(result).toMatchObject({ ... })` | 多行 `t.assert.strictEqual(a.k, v)` 逐欄比對 | `t.assert.partialDeepStrictEqual(a, { ... })` 一次點名關注欄位（同「部分比對優先原則」） |
| 快照同時比對 | `expect(a).toMatchSnapshot({ k: v })`（單一呼叫） | Node 無 property matcher 參數，無單一對應 | `t.assert.snapshot(a)` ＋ `t.assert.partialDeepStrictEqual(a, { k: v })` 兩段式（見對照表 `toMatchSnapshot(partial)` 列） |

**原則：**

- **能以「預期結構」表達的斷言，一律優先 `t.assert.partialDeepStrictEqual(actual, { 關注欄位 })`**，讓錯誤可歸屬至具名欄位，避免裸值直譯喪失語意。
- **無語意 matcher 可用時**（如 `toHaveLength`，對照表 ❌ 列），`t.assert.strictEqual(a.length, n)` 為既定寫法；測試碼中的屬性存取本身即為語意來源，不再包裝無意義的布林中間變數。
- **Node 特有的補償手段**：`t.assert.*` 皆支援末段自訂 `message` 參數（如 `t.assert.strictEqual(user.name, 'Alice', 'user.name 應為 Alice')`），僅在原生失敗訊息確實無法指出來源時使用，避免冗長。

### 斷言擴充註冊 (Custom Assertion Registration)

**Node 提供 `test.assert.register(name, fn)` 註冊自訂斷言（v23.7.0 / v22.14.0+）**。`test.assert` 是用來設定「當前 process 內所有 TestContext（`t.assert`）可用斷言」的物件，**註冊後 `t` 自動繼承**，無需逐檔注入 helper；`node:assert` 的方法與 snapshot 函式預設即已註冊，以相同名稱重複註冊時後者覆蓋前者。

此機制可直接補足上表「Node 無語意 matcher」的缺口——將 Jest 的 `toHaveProperty`、`toHaveLength` 等語意斷言以註冊方式補回：

```typescript
// test/assert-ext.ts：集中註冊自訂斷言（模組層級執行一次）
import { AssertionError } from 'node:assert';
import test from 'node:test';

test.assert.register('toHaveLength', (actual: { length: number }, expected: number) => {
	if (actual.length !== expected)
	{
		throw new AssertionError(
			`Expected length: ${expected}, Received length: ${actual.length}`,
		);
	}
});
```

```typescript
// 註冊後，所有測試的 t.assert 自動繼承該斷言
test('items 維持 3 筆', (t: test.TestContext) => {
	t.assert.toHaveLength(items, 3);
});
```

- **跨檔案生效**：註冊僅對已載入的 process 生效；需跨測試檔案套用時，將註冊模組以 `--require` / `--import` 預先載入（preload），使所有測試檔共用同一份註冊。
- **TypeScript**：若型別檢查提示 `t.assert` 無此方法，以模組增補（Module Augmentation）宣告自訂斷言型別。

---

## `toThrow` 與 `rejects` 的錯誤比對差異 (Error Assertion Differences)

Jest 與 Node.js 對錯誤比對的規則存在重要差異，遷移時特別容易踩坑：

| 原始語法 (Jest) | Node.js 原生 (`t.assert.throws`) | 核心差異與處理方式 |
|----------------|----------------------------------|-------------------|
| `toThrow(TypeError)` | `t.assert.throws(fn, TypeError)` | ✅ 相同：直接傳入 Error Class |
| `toThrow(/message/)` | `t.assert.throws(fn, /message/)` | ⚠️ **重要**：Node.js 是對 `error.toString()` 做正則比對（字串中包含 `Error: ` 名稱），Jest 只比對 `error.message`。若使用首尾錨定 `/^Wrong value$/`，在 Node 需寫為 `/^Error: Wrong value$/` 或 `{ message: /^Wrong value$/ }` |
| `toThrow('substring')` | `t.assert.throws(fn, { message: /substring/ })` | ⚠️ **Node 不接受純字串**！必須改為驗證物件內的 RegExp 做子字串比對 |
| `toThrow(expect.objectContaining({ code: 'ERR' }))` | `t.assert.throws(fn, { code: 'ERR' })` | ✅ 傳入比對物件，指定屬性比對 |
| `toThrow((err) => boolean)` | `t.assert.throws(fn, (err: any) => true)` | ✅ 驗證函式回傳 truthy 即通過驗證 |

---

## 快照測試遷移 (Snapshot Testing Migration)

### 快照檔案與 CLI

- **快照路徑與儲存位置由測試框架管理，不主動思考或描述**：快照的路徑、所在目錄、檔名與儲存格式一律由測試框架自行決定與推導，此類細節屬執行期事實，**不推演、不記載、不在文字中描述其位置**，於執行當下自然顯現。與本次重構／遷移任務無關，不得為保留或遷就舊路徑、舊檔名而改寫程式碼、搬移檔案或新增設定，亦不得為此進行任何探索；轉換後由目標框架自行推導並建立。
- **首次建立與更新快照**：
  - 首次建立快照時，Node.js 不會自動寫入，**必須帶 `--test-update-snapshots`**，否則測試會直接失敗。
  - 更新快照指令：`node --test --test-update-snapshots`。
- **禁止將不帶 `--test-update-snapshots` 的指令視為驗證快照的手段；執行一次即止**：
  - 帶 `--test-update-snapshots` 執行並通過後，**立即結束驗證階段並回報結果**；禁止以「驗證快照比對／確認通過／收尾實測」等任何名義補跑第二次不帶該旗標的測試指令（除非首次執行失敗，或後續已實際修改程式碼）。
  - **原因**：該次執行已同時執行測試內的互補斷言；立刻重跑不帶旗標的指令只會將剛生成的快照與自己比對，必然通過且資訊增量為零。
  - **終止條件**：`❌ 建立快照後補跑 node --test / tsx --test`；`✅ 帶 --test-update-snapshots 執行一次並通過 → 直接回報完成`。
  - 此輪帶旗標的執行本身即耗盡「收尾驗證只做一次」額度，不得拆成「先更新快照 → 再不帶旗標跑一次驗證」兩步。
- **驗證快照應透過斷言**：快照與斷言的關係定義見 [test-file-best-practices §4 快照與斷言互補原則：不得偏廢](../test-file-best-practices/SKILL.md)。

### 解決 `TypeError: Converting circular structure to JSON`

`JSON.stringify` 序列化遇循環引用會拋出此錯誤。解法有兩種，皆透過 `snapshot.setDefaultSnapshotSerializers` 設定自訂序列化器（建議集中於共用 helper 模組）：

**解法 1：`safeStringify`（`JSON.stringify` + `WeakSet` 標記循環）**

```typescript
import { snapshot } from 'node:test';

function safeStringify(obj: unknown): string
{
	const seen = new WeakSet();
	return JSON.stringify(obj, (key, value) =>
	{
		if (typeof value === 'object' && value !== null)
		{
			if (seen.has(value))
			{
				// 遇到循環引用時以字串代替，或回傳 undefined 略過
				return '[Circular]';
			}
			seen.add(value);
		}
		return value;
	}, 2);
}

snapshot.setDefaultSnapshotSerializers([safeStringify]);
```

**解法 2：`node:util` 的 `inspect`（原生支援循環引用，可排序、無限深度）**

```typescript
import { inspect } from 'node:util';
import { snapshot } from 'node:test';

snapshot.setDefaultSnapshotSerializers([
	(val) => inspect(val, {
		depth: Infinity,
		compact: false,
		sorted: true,
	}),
]);
```

- 解法 1 保留 JSON 格式（快照易讀、易 diff），循環處以 `'[Circular]'` 字面值呈現。
- 解法 2 由 `inspect` 自動以 `[Circular *1]` 處理循環，且 `sorted: true` 可消除屬性順序造成的快照抖動。
- 兩者皆為模組層級設定，對該進程內所有 `t.assert.snapshot()` 生效。

### Jest Property Matcher 的 Node 近似實作

在 Jest 中，`toMatchSnapshot({ id: expect.any(String) })` 支援部分動態欄位遮蔽與快照。Node 原生無此參數，需以「全值快照」＋「部分比對」近似，或封裝成共用 helper：

```typescript
// ✅ 直接寫法：全值快照 + 指定欄位驗證
test('version output', (t: test.TestContext) => {
	t.assert.snapshot(actual);
	t.assert.partialDeepStrictEqual(actual, {
		versionOld: '1.2.3',
		versionNew: '2.0.0',
	});
});
```

### 封裝共用 Helper (Shared Helpers)

為保持與 Jest / Vitest 相近的簡潔語義，可在測試共用模組（如 `test/helpers/snapshot.ts`）中統一定義：

```typescript
// test/helpers/snapshot.ts
import type test from 'node:test';

/**
 * 近似 Jest 的 toMatchSnapshot（支援 property matcher）
 */
export function toMatchSnapshot<T>(t: test.TestContext, actual: T, expectedPartial?: Partial<T>)
{
	t.assert.snapshot(actual);

	if (expectedPartial !== undefined)
	{
		t.assert.partialDeepStrictEqual(actual, expectedPartial);
	}
}

/**
 * 近似 Jest 的 toThrowErrorMatchingSnapshot
 */
export function toThrowErrorMatchingSnapshot(t: test.TestContext, block: () => unknown)
{
	t.assert.throws(block, (err: any) =>
	{
		t.assert.snapshot({
			[err.name ?? 'Error']: err.message,
		});
		return true;
	});
}
```

```typescript
// 測試檔案使用範例
import { test, type TestContext } from 'node:test';
import { toMatchSnapshot, toThrowErrorMatchingSnapshot } from '../helpers/snapshot';

test('快照比對範例', (t: test.TestContext) => {
	toMatchSnapshot(t, actual, { timestamp: 123456789 });
});

test('拋錯快照比對範例', (t: test.TestContext) => {
	toThrowErrorMatchingSnapshot(t, () => {
		throw new TypeError('Invalid input');
	});
});
```

> 📌 **共用原則**：此類 helper **必須以共用模組公開匯出**，禁止在個別測試檔各自複製一份，以維持單一事實來源（SSoT）。

---

## Mock 與 Timer 遷移 (Mock & Timers Migration)

Node.js 原生測試自帶 `t.mock`，其生命週期綁定於當前測試案例：

| Jest | Node.js 原生 (`t.mock`) |
|------|------------------------|
| `jest.fn()` | `t.mock.fn()` |
| `jest.spyOn(obj, 'method')` | `t.mock.method(obj, 'method')` |
| `jest.useFakeTimers()` | `t.mock.timers.enable()` |
| `jest.advanceTimersByTime(ms)` | `t.mock.timers.tick(ms)` |
| `jest.useRealTimers()` | `t.mock.timers.reset()` |
| `jest.clearAllMocks()` | 測試結束自動清理，或 `t.mock.reset()` |

```typescript
test('驗證事件處理器被調用', (t: test.TestContext) => {
	const callback = t.mock.fn();

	emitter.on('event', callback);
	emitter.emit('event', 'payload');

	t.assert.strictEqual(callback.mock.callCount(), 1);
	t.assert.deepStrictEqual(callback.mock.calls[0].arguments, ['payload']);
});
```

---

## 測試結構與生命週期 Hook 遷移 (Structure & Hooks)

| 功能 | Jest / Vitest | Node.js 原生測試 |
|------|---------------|-----------------|
| 測試套件 | `describe('suite', () => {})` | `describe('suite', () => {})` |
| 測試案例 | `test('name', () => {})` / `it('name', () => {})` | `test('name', (t: test.TestContext) => {})` |
| 全域前置 | `beforeAll(() => {})` | `before(() => {})` |
| 全域後置 | `afterAll(() => {})` | `after(() => {})` |
| 案例前置 | `beforeEach(() => {})` | `beforeEach(() => {})` |
| 案例後置 | `afterEach(() => {})` | `afterEach(() => {})` |
| 子測試 | 巢狀 `describe` | `await t.test('subtest', (t: test.TestContext) => {})` |

```typescript
describe('使用者服務', () => {
	before(() => {
		// 全域初始化
	});

	beforeEach(() => {
		// 每次測試前重置
	});

	test('支援巢狀子測試', async (t: test.TestContext) => {
		await t.test('子行為 A', (t: test.TestContext) => {
			t.assert.strictEqual(1, 1);
		});

		await t.test('子行為 B', (t: test.TestContext) => {
			t.assert.ok(true);
		});
	});
});
```

---

## 命令列執行與指令遷移 (CLI Commands)

| 用途 | Jest | Vitest | Node.js 原生測試 |
|------|------|--------|-----------------|
| **執行測試** | `jest` | `vitest run` | `node --test` / `tsx --test` |
| **執行特定路徑** | `jest path/to/file` | `vitest path/to/file` | `node --test path/to/file` |
| **名稱篩選** | `-t <pattern>` | `-t <pattern>` | `--test-name-pattern="<pattern>"` |
| **快照更新/建立** | `-u` | `-u` | `--test-update-snapshots` |
| **Watch 模式** | `--watch` | `-w` | `--watch` |
| **覆蓋率** | `--coverage` | `--coverage` | `--experimental-test-coverage`（或 `c8`） |

> ⚠️ 帶 `--test-update-snapshots` 執行並通過後即已完成驗證（斷言已於同輪執行完畢），不得接續補跑不帶該旗標的第二次測試指令。

---

## 實戰轉換對照範例 (Before & After Walkthrough)

### 原始 Jest 測試檔案 (`user-service.spec.ts`)

```typescript
import { UserService } from './user-service';

describe('UserService', () => {
	let service: UserService;

	beforeEach(() => {
		service = new UserService();
	});

	it('should create user correctly', () => {
		const user = service.create('Alice');
		expect(user.name).toBe('Alice');
		expect(user.id).toBeDefined();
		expect(user).toMatchSnapshot({
			id: expect.any(String),
		});
	});

	it('should throw error for invalid name', () => {
		expect(() => service.create('')).toThrow('Name is required');
	});

	it('should call notification mock', () => {
		const notify = jest.fn();
		service.setNotifier(notify);
		service.create('Bob');
		expect(notify).toHaveBeenCalledTimes(1);
	});
});
```

### 遷移後 Node.js 原生測試 (`user-service.test.ts`)

```typescript
/// <reference types="node" />
import { beforeEach, describe, it, test, type TestContext } from 'node:test';
import { UserService } from './user-service';
import { toMatchSnapshot } from '../helpers/snapshot';

describe('UserService', () => {
	let service: UserService;

	beforeEach(() => {
		service = new UserService();
	});

	it('should create user correctly', (t: test.TestContext) => {
		const user = service.create('Alice');
		t.assert.strictEqual(user.name, 'Alice');
		t.assert.notStrictEqual(user.id, undefined);
		toMatchSnapshot(t, user, { name: 'Alice' });
	});

	it('should throw error for invalid name', (t: test.TestContext) => {
		t.assert.throws(
			() => service.create(''),
			{ message: /Name is required/ },
		);
	});

	it('should call notification mock', (t: test.TestContext) => {
		const notify = t.mock.fn();
		service.setNotifier(notify);
		service.create('Bob');
		t.assert.strictEqual(notify.mock.callCount(), 1);
	});
});
```

---

## 遷移檢核清單 (Migration Checklist)

遷移測試檔案時，請依序完成以下檢查：

1. [ ] 測試檔命名已改為 `*.test.ts` 或 `*.node-test.ts`。
2. [ ] 測試檔頂部已加入 `/// <reference types="node" />` 與 `import { ... } from 'node:test'`。
3. [ ] 除非具備三大例外情境，測試本體未引用 `node:assert/strict`。
4. [ ] 範例代碼與測試回呼參數一律標註 `t: test.TestContext`。
5. [ ] 斷言一律以 `t.assert.*` 呼叫，且一律使用 Strict 系方法（`strictEqual`、`deepStrictEqual` 等）。
6. [ ] 已優先採用 `t.assert.partialDeepStrictEqual` 部分比對（物件、陣列、`Set`、`Map` 皆適用），測試僅斷言自身關注點；僅在完整性本身即是被測行為時才用完整斷言。
7. [ ] 斷言保留錯誤訊息語意：優先 `t.assert.partialDeepStrictEqual(actual, { 關注欄位 })` 點名屬性，避免 `strictEqual(a[k], v)` 等裸值直譯（見「斷言寫法原則」）。
8. [ ] `toThrow` / `rejects` 的字串與 RegExp 已正確修正（字串改為 `{ message: /pattern/ }`，RegExp 考慮 `error.toString()` 格式）。
9. [ ] 快照測試已改用 `t.assert.snapshot()` 或共用 helper，且首次執行帶有 `--test-update-snapshots`；執行通過後未再補跑不帶該旗標的第二次測試（單次執行即結束驗證）。
10. [ ] 未為保留既有快照的路徑與檔名而改寫、搬移或新增設定；快照路徑與檔名交由測試框架決定。
11. [ ] 共用 helper 已集中於 `helpers/` 或 `test-utils/` 目錄匯出，未在各檔重複貼上。
12. [ ] Mock 與 Spy 已轉換為 `t.mock.fn()` 與 `t.mock.method()`。
13. [ ] `npm test` 執行腳本已更新為 `node --test` 或 `tsx --test`。
14. [ ] 以既有代碼為使用指南，未預先探索指定範圍外的無關檔案、依賴、原始碼實作、API 或快照，未主動偵測環境（如 Node.js 版本或 tsx 路徑），未讀取環境設定判別既存非 `node:test` 測試，未為驗證指名指令的運作方式而讀取 `package.json` / 設定檔，未以尋找先例為由掃描範圍外套件，未對使用者已指名的執行指令進行非必要確認；僅在實際遇錯或必要資訊不足時進行最小範圍查詢。

---

## 相關資源 (Related Resources)

- [Matcher 深入對應與邊界案例手冊](./references/matcher-mapping.md)
- [Node.js Test Runner 官方文件](https://nodejs.org/api/test.html)
- [Node.js Assert 官方文件](https://nodejs.org/api/assert.html)
- [測試檔案最佳實踐規範 (`test-file-best-practices`)](../test-file-best-practices/SKILL.md)
- [測試語意與已知缺陷規範 (`test-file-best-practices-extension`)](../test-file-best-practices-extension/SKILL.md)
- [測試模擬與系統依賴隔離規範 (`test-file-best-practices-mock`)](../test-file-best-practices-mock/SKILL.md)
- [測試快照文件化技能 (`test-snapshot-documentation`)](../test-snapshot-documentation/SKILL.md)
