---
name: test-file-best-practices
description: >-
  測試檔案最佳實踐規範。

  當執行相關任務或用戶請求時使用此技能：
  (1) Testing best practices,
  (2) Test file organization,
  (3) "測試檔案規範",
  (4) "測試最佳實踐",
  (5) "測試檔案組織",
  (6) "測試資料管理",
  (7) "臨時檔案管理",
  (8) "重構/改寫/修正/更新測試"（將其他測試轉換至 Node.js 原生測試請使用 test-convert-to-node-test 技能）,
  (9) "優化測試",
  (10) "整合測試",
  (11) "檔案內容驗證" / 避免非必要的檔案讀寫.

  Defines guidelines for writing and organizing test files,
  including test location patterns, naming conventions, snapshot testing, fixtures management,
  temporary file handling, and in-memory content verification (avoiding unnecessary file I/O).
tags:
  - agents/skills
  - agents/guidelines
  - testing
  - testing/jest
  - testing/snapshot
---

# 測試檔案最佳實踐規範 / Test File Best Practices

## 概述

本規則定義了撰寫或重構測試檔案時的最佳實踐，確保測試程式碼的可維護性和可讀性。

> 📌 **版本前提與探索限制**：執行相關任務時，除非已經得知版本資訊，否則一律**假設處於最新版環境**。
> **既有代碼就是使用指南**：指定測試檔或區塊時，直接依既有 import、呼叫、Mock 與斷言進行修改；嚴禁預先探索無關檔案、目錄、依賴、實作細節、API 或快照，亦不主動進行環境偵測與版本查詢（如 Node.js 版本、tsx 路徑等）。
> **Node.js 慣例**：測試指令基本上都是 `run test`（如 `pnpm run test`），不需主動查詢 `package.json` 來確認指令；依慣例直接執行，遇錯再依錯誤訊息被動處理。
> 僅實際遇錯、明確調查需求或必要資訊不足時，才進行與問題直接相關的最小範圍查詢；如果不相容，會被動地從錯誤訊息中得知。

## 核心原則

### 1. 測試檔案位置規範

**測試檔案的擺放位置應根據專案規模與測試特性選擇適當的模式。**

#### 模式說明

| 模式 | 說明 | 適用場景 |
|------|------|---------|
| **Centralized / Decoupled（集中/分離）** | 測試檔案統一放置於獨立的測試目錄（如 `test/`、`__tests__/`），與原始碼分離 | 大型專案、跨模組測試、多人協作 |
| **Co-located（同目錄）** | 測試檔案放置於原始碼相同目錄（如 `src/module.spec.ts`） | 小型專案、單一模組、簡易測試 |

#### 選擇原則

1. **優先採用 Centralized / Decoupled（集中/分離）**
   - 測試檔案與原始碼分離，結構更清晰
   - 便於設定不同的建置與發布流程
   - 適合大型專案與團隊協作

2. **若原始測試已採用 Co-located（同目錄），則沿用該模式**
   - 避免破壞既有的專案結構
   - 降低重構成本與風險
   - 保持一致性

3. **複雜或橫跨多模組的測試，應採用 Centralized / Decoupled**
   - 跨模組測試不應依賴特定模組的目錄位置
   - 集中管理有利於維護與共享測試資源
   - 避免測試邏輯散落各處

#### 範例

```
# Centralized / Decoupled（集中/分離）- 優先採用
project/
├── src/
│   └── modules/
│       ├── user/
│       │   └── user.service.ts
│       └── order/
│           └── order.service.ts
└── test/                          # 獨立測試目錄
    ├── fixtures/
    ├── helpers/
    ├── user/
    │   └── user.service.spec.ts
    └── order/
        └── order.service.spec.ts
```

```
# Co-located（同目錄）- 僅當原始測試已採用時沿用
project/
└── src/
    └── modules/
        ├── user/
        │   ├── user.service.ts
        │   └── user.service.spec.ts    # 測試檔案與原始碼同目錄
        └── order/
            ├── order.service.ts
            └── order.service.spec.ts
```

#### 強制要求

**無論選擇何種模式，皆須遵守以下章節的規則：**

- [測試檔案分割原則](#2-測試檔案分割原則) - 避免單一檔案過大
- [測試檔命名與 Header](./references/framework-compatibility.md) - 依框架選用檔名與正確引入類型定義
- [Fixtures 與測試資料管理](#fixtures-與測試資料管理) - 集中管理測試資料
- [測試資料集規範](#測試資料集規範) - 測試資料應包含輸入與預期輸出
- [測試職責單一原則](#測試職責單一原則--one-test-one-purpose) - 一個測試只驗證一個目的
- [共用邏輯提取原則](#6-共用邏輯提取原則) - 提取共用測試邏輯（包括函式參數設計）

---

### 2. 測試檔案分割原則 / Test File Splitting

**避免在單一測試檔案中放置過多測試案例。**

#### 分割準則

- 每個測試檔案應專注於單一功能模組或單一類別
- 當測試案例超過 100 行或包含多個 `describe` 區塊時，考慮分割
- 依功能面向分割，而非單純依測試數量

#### 分割策略

```
test/
├── module/
│   ├── feature-a.spec.ts      # 功能 A 相關測試
│   ├── feature-b.spec.ts      # 功能 B 相關測試
│   └── edge-cases.spec.ts     # 邊界案例測試
```

#### 不良範例

```typescript
// ❌ 單一檔案包含過多測試
describe('UserService', () => {
	describe('create', () => { /* 50+ 測試案例 */ });
	describe('update', () => { /* 50+ 測試案例 */ });
	describe('delete', () => { /* 50+ 測試案例 */ });
	describe('query', () => { /* 50+ 測試案例 */ });
});
```

#### 良好範例

```typescript
// ✅ 分割後的測試檔案
// test/user-service/create.spec.ts
describe('UserService.create', () => { /* 相關測試 */ });

// test/user-service/update.spec.ts
describe('UserService.update', () => { /* 相關測試 */ });
```

---

### 3. 測試檔案命名規範 / Test File Naming

**根據測試框架使用不同的檔案副檔名，以便未來同時使用多個測試工具時能夠區分。**

- Jest / Vitest → `*.spec.ts`
- Bun / Mocha / Node.js 原生測試 → `*.test.ts`

採用不同命名慣例的優點：**框架識別**、**並行使用**、**設定隔離**（各框架於設定檔限定匹配模式）。

> **Reference**: [測試框架相容性與 API 對應](./references/framework-compatibility.md) - 五框架命名規則表、預設檔名匹配模式、設計理念與注意事項。

---

### 4. Snapshot 測試原則 / Snapshot Testing Principles

**在結果可控的情況下，優先使用 snapshot 測試，並與關鍵斷言相輔相成。**

#### 快照與斷言互補原則：不得偏廢 / Complementary Snapshots & Assertions

**不得將快照視為斷言而捨棄斷言，亦不得因具有斷言而捨棄快照。**

> ⚠️ **虛假測試紅線**：除了**專門為了快照而做的測試**（特定意圖例外，見下方第 3 點）以外，**沒有進行驗證斷言的快照就是虛假測試（Fake Test）**——它只記錄當下輸出、未驗證任何行為契約，執行 `--updateSnapshot` 即可讓實質錯誤靜默通過，等於從未測試。

快照與明確斷言各司其職，兩者相輔相成，不可偏廢：

1. **不得將快照視為斷言而捨棄斷言**
   - 快照記錄的是回傳值全貌或走訪結構。若無明確斷言鎖定核心契約，快照一旦隨實作變更而重新產生（如執行 `--updateSnapshot`），開發者極易盲目接受更新，導致核心業務邏輯的實質錯誤被靜默放行。
   - 測試必須對受測目標的核心行為與關鍵關注點提供明確斷言。

2. **不得因具有斷言而捨棄快照**
   - 明確斷言通常僅驗證少數預期的欄位，容易遺漏非預期的結構變更、新增/遺失的副作用欄位或底層型別破壞。
   - 快照負責守護資料結構的整體輪廓與防止未預期的回歸（Regression Detection）。

3. **特定意圖的例外情境**
   - 僅在具有**明確特定意圖**時，才允許單獨使用快照而不搭配核心斷言，例如：
     - **利用快照了解實際產出結果**（探索性測試、初次研究未知第三方套件的實例結構、記錄複雜黑盒輸出的演變過程）。

4. **進行必要性斷言：優先使用部分斷言**
   - 當快照與斷言並行時，**應優先使用部分斷言（針對關注點進行斷言），而非全量斷言**：
     - **聚焦關注點**：針對本次測試真正關心的屬性或邊界條件進行精確驗證（如 `expect(res.status).toBe(200)` 或使用 Property Matchers）。
     - **避免全量重複**：禁止手動對物件的所有屬性逐一進行全量深層斷言；全量結構的比對應交由快照保護，避免產生冗長雜訊與過度脆弱的維護成本。

#### 適用場景

- 輸出結構複雜但穩定的測試
- 錯誤訊息格式驗證
- 物件序列化結果驗證
- 大型資料結構比對

#### 優先使用的 Matcher

1. **`toMatchSnapshot()`** - 用於一般輸出比對
2. **`toThrowErrorMatchingSnapshot()`** - 用於錯誤訊息比對

#### 使用範例

```typescript
// ❌ 不良範例 1：將快照視為斷言而捨棄斷言（缺乏核心關注點驗證，盲目更新快照即會靜默失效）
test('should parse configuration correctly', () => {
	const result = parseConfig(rawConfig);
	expect(result).toMatchSnapshot(); // 無任何業務關注點斷言
});

// ❌ 不良範例 2：因有斷言而捨棄快照，且進行全量逐欄斷言產生大量雜訊
test('should parse configuration correctly', () => {
	const result = parseConfig(rawConfig);
	expect(result.name).toBe('config');
	expect(result.version).toBe('1.0.0');
	expect(result.enabled).toBe(true);
	expect(result.rules).toEqual(['rule1', 'rule2']);
	expect(result.createdAt).toBeDefined();
	// 遺漏結構快照，且欄位繁多時維護成本極高
});

// ✅ 良好範例：使用 Property Matchers 針對關注點進行部分斷言 + 快照保護全量結構
test('should parse configuration correctly', () => {
	const result = parseConfig(rawConfig);
	expect(result).toMatchSnapshot({
		name: 'config',
		version: '1.0.0',
	});
});

// ✅ 良好範例：以快照 property matchers 同時比對關注點與完整輸出結構
test('should create order successfully', async () => {
	const result = await orderService.createOrder(input);

	// 同時比對：鎖定核心契約，其餘欄位交由快照守護
	expect(result).toMatchSnapshot({
		status: 'CREATED',
		total: 100,
	});
});

// ✅ 良好範例（特定意圖例外）：純粹利用快照了解實際產出結果
test('探索第三方套件回傳的實例結構（特定意圖）', () => {
	const instance = createThirdPartyClient();
	// 意圖：非驗證業務邏輯，而是記錄並了解第三方實例的結構全貌
	expect(instance).toMatchSnapshot();
});

// ✅ 使用 toThrowErrorMatchingSnapshot 驗證錯誤
test('should throw error for invalid input', () => {
	expect(() => validateInput(invalidInput)).toThrowErrorMatchingSnapshot();
});
```

#### Property Matchers - 驗證特定欄位

**如有驗證結果的必要，應適度加上指定值或類型。**

使用 `toMatchSnapshot()` 的 property matchers 參數，可以同時驗證特定欄位的值，並將其餘欄位交給 snapshot 處理。

```typescript
// ✅ 驗證特定欄位，其餘交給 snapshot
const result = npa('my-lodash@npm:lodash@4.17.21');

expect(result).toMatchSnapshot({
  "name": "my-lodash",
  "subSpec": {
    "name": "lodash",
    "rawSpec": "4.17.21",
  }
});
```

這樣 snapshot 會比對完整物件結構，同時確保 `name` 和 `subSpec.name`、`subSpec.rawSpec` 的值正確。

對於動態資料（如時間戳、隨機 ID），可使用 Asymmetric matchers 例如：
- `expect.any(constructor)`
- `expect.arrayContaining(array)`

參閱：
- [Asymmetric matchers - Expect · Jest](https://jestjs.io/docs/expect#asymmetric-matchers)

#### 快照內容標準化 / Snapshot Normalization

**快照內容應進行標準化 (Normalize)，防止變動性資料 (Volatile Data) 或環境路徑導致快照不穩定。**

未經標準化的快照會因執行環境不同（使用者目錄、專案絕對路徑、暫存目錄）或每次執行產生不同值（時間戳、隨機 ID、UUID、PID、Port）而頻繁變動，導致：

- CI 與本機、不同使用者機器之間產生無意義的快照差異
- `--updateSnapshot` 淪為例行公事，快照失去回歸檢測能力
- 真正的行為變更淹沒在環境雜訊中，易被盲目接受

##### 標準化時機

優先在**產生快照前**標準化輸入資料 (Capture-time Normalization)，而非事後編輯 `.snap` 檔案（事後編輯會在下次執行時被覆寫，且難以審查）：

1. **環境路徑標準化**：將環境相依路徑替換為固定佔位符 (Placeholder)，保持語意可讀
   - 暫存目錄 → `<tmpdir>`
   - `node_modules` 安裝位置 → `<node_modules>/`
   - 專案根目錄 / Workspace 根 → `<workspace>/`
   - 版本管理工具的 shell 目錄、使用者 Home 等 → 對應固定標記
2. **變動性資料標準化**：時間戳、隨機 ID、UUID、PID、Port 等
   - 序列化前替換為固定佔位符
   - 或交由 Property Matchers / Asymmetric matcher 處理（見上方章節）

##### 共用標準化 Helper

標準化邏輯應集中於測試端共用 helper（如 `test/lib/normalizePathForSnapshot.ts`），避免各測試檔各自實作正則而維護不一致：

```typescript
// ✅ 共用 helper：統一將環境相依路徑替換為佔位符
export function _normalizePathForSnapshot(path: string): string
{
	if (!path?.length)
	{
		return path;
	}

	return normalize(path)
		.replace(normalize(tmpdir()), '<tmpdir>')
		.replace(/^.+node_modules\//, '<node_modules>/')
		.replace(/^.+my-workspace\//, '<workspace>/');
}

// ✅ 測試：部分斷言鎖定關注點，標準化後再比對快照
test('should resolve dependency path', () => {
	const result = resolveDependency('lodash');

	// 部分斷言：明確鎖定核心契約
	expect(result.path).toContain('lodash');

	// 快照比對：守護標準化後的完整路徑
	expect(_normalizePathForSnapshot(result.path)).toMatchSnapshot();
});
```

##### 注意事項

- 佔位符應標明原路徑類別（如 `<tmpdir>` 而非刪減字元），維持快照可讀性與可審查性
- 標準化只消除**環境雜訊**，不得掩蓋真實的行為差異（如不應一併正則抹除業務上應固定的路徑片段）
- 變動性資料若屬「應驗證的關注點」（如產出 UUID 的格式），應以 Property Matchers 驗證其型別/格式，而非一律標準化掉

#### 注意事項

- **沒有驗證斷言的快照就是虛假測試**：除專門為了快照而做的測試（探索性記錄等特定意圖）外，快照必須搭配明確斷言或 property matchers，防止 `--updateSnapshot` 盲目更新
- **不得因具有斷言而捨棄快照**：除特定意圖外，應讓快照承擔全量結構檢測，斷言則專注於關注點（優先使用部分斷言而非全量斷言）
- Snapshot 應定期審查，避免過時或錯誤的 snapshot 被接受
- 對於動態資料（如時間戳、隨機 ID），應先處理或使用 Asymmetric matcher 再比對
- **快照內容應標準化**：環境路徑與變動性資料須於產生快照前以共用 helper 替換為固定佔位符（如 `<tmpdir>`、`<workspace>/`），防止跨環境快照不穩定
- 避免過度使用 snapshot，簡單的單純純量值比對仍使用傳統 matcher
- 重要欄位應使用 property matchers 或部分斷言明確驗證，而非完全依賴 snapshot
- 發生錯誤時應能輕鬆比對錯誤的值與鍵值，了解是哪一個鍵值不正確
- 更多 API 重構範例（數值、布林、字串、陣列、型別、Promise、Mock 等）請參閱 [references/examples.md](./references/examples.md)

---

### 5. 測試組織結構 / Test Organization

#### 測試檔案 Header

**測試檔案開頭應加入 TypeScript 三斜線參考指令（並依框架匯入測試函數），以確保正確引入類型定義。**

- **Node.js 原生測試斷言原則**：在測試中，除非有**不可抗的環境因素**、**相容性問題**或**特定意圖**以外，否則**應一律使用 `t.assert` 而非 `node:assert/strict`**（避免使用獨立全域斷言，以確保斷言計入上下文並精準隔離失敗）。
- **回呼型別約束**：範例與測試回呼參數一律標註 `t: test.TestContext`，確保編輯器能完整推導型別。
- **框架轉換指引**：將其他測試框架（Jest / Vitest / Bun 等）遷移為 Node.js 原生測試，請參閱專屬技能 [test-convert-to-node-test](../test-convert-to-node-test/SKILL.md)。

> **Reference**: [測試框架相容性與 API 對應](./references/framework-compatibility.md) - 通用／Jest／Vitest／Bun／Node.js 原生測試的 Header 範例、框架注意事項（如 Jest v30 移除 `toThrowError`）與 matcher API 對應表。

#### 建議的測試檔案結構

```typescript
// 測試檔案頭部（Jest，依框架選用對應參考指令）
//@noUnusedParameters:false
/// <reference types="node" />
/// <reference types="jest" />
import { functionToTest } from '../src/module';

// 常數與測試資料
const TEST_FIXTURES = {
  validInput: { /* ... */ },
  invalidInput: { /* ... */ },
};

// 測試套件
describe('functionToTest', () => {
  describe('正常案例', () => {
    test('should handle valid input', () => {
      // ...
    });
  });

  describe('邊界案例', () => {
    test('should handle edge case', () => {
      // ...
    });
  });

  describe('錯誤處理', () => {
    test('should throw error for invalid input', () => {
      expect(() => functionToTest(invalidInput)).toThrowErrorMatchingSnapshot();
    });
  });
});
```

#### 測試職責單一原則 / One Test, One Purpose

**一個 `test()` 應只驗證一個目的。**

當測試標題只描述行為 A、內容卻也斷言行為 B，或在測試內重新實作被測函式的控制流時，失敗訊息將無法指出真正出錯的環節。

**常見徵兆：**

- **標題與內容不符** — 標題只寫守衛行為，內容卻也斷言了後續邏輯的具體輸出
- **測試內重複實作控制流** — 測試自己寫了一份 `if (!guard) return ...`，複製被測函式的走訪流程
- **前置守衛 early return** — `if (!condition) return` 讓守衛失敗時測試未執行任何斷言卻仍通過
- **冗餘斷言** — `Array.isArray(x)` 與 `deepStrictEqual` 重複、`.length` 與陣列比對重複

**原則：快照記錄「走訪結果與實例結構」，具體輸出交給明確斷言。** 兩者各司其職，不要在同一筆測試中同時承擔。

> **Reference**: [單一測試混雜多個目的](./references/mixed-purpose-tests.md) - 完整不良案例、問題解析、改善版本與不必要雜訊速查表。

#### 測試標題與註解避免使用計數

**測試檔案的註解或測試標題不應出現非必要的計數/序列。**

測試隨時都有可能會增減或移動位置，這些計數會增加額外的非必要修改工作。

```typescript
// ❌ 不良範例：包含計數的測試標題
/**
 * 測試 12：deep 巢狀物件
 */
test('should correctly validate deeply nested structures', () => {
    // ...
});

// ✅ 良好範例：移除計數的測試標題
/**
 * 測試：deep 巢狀物件
 */
test('should correctly validate deeply nested structures', () => {
    // ...
});
```

**原則：**

- 測試標題應描述測試內容的用途或行為，而非依賴計數來識別
- 當測試需要分組時，使用 `describe` 區塊進行邏輯組織
- 如有需要區分多個相似測試，可使用描述性標題而非數字序列

```typescript
// ✅ 良好範例：使用描述性標題區分測試
describe('validation', () => {
    test('should handle valid input', () => { /* ... */ });
    test('should handle invalid input', () => { /* ... */ });
    test('should handle empty input', () => { /* ... */ });
});

// ✅ 良好範例：使用 describe 區塊分組
describe('UserService', () => {
    describe('create', () => {
        test('should create user with valid data', () => { /* ... */ });
        test('should reject duplicate email', () => { /* ... */ });
    });

    describe('update', () => {
        test('should update user info', () => { /* ... */ });
        test('should handle not found error', () => { /* ... */ });
    });
});
```

---

### 6. 共用邏輯提取原則 / Shared Logic Extraction

**當多個測試有共通邏輯時，應建立共用的工具函數，方便日後更新擴充時能夠輕鬆維護。**

#### 適用場景

- 多個測試案例使用相同的初始化邏輯
- 測試資料的建構邏輯重複出現
- 驗證邏輯在多個測試中一致

#### 不良範例

```typescript
// ❌ 邏輯重複，維護困難
describe('UserService', () => {
  test('should create user', () => {
    const user = {
      id: generateId(),
      name: 'Test User',
      email: 'test@example.com',
      createdAt: new Date(),
      status: 'active'
    };
    // ...測試邏輯
  });

  test('should update user', () => {
    const user = {
      id: generateId(),
      name: 'Test User',
      email: 'test@example.com',
      createdAt: new Date(),
      status: 'active'
    };
    // ...測試邏輯
  });
});
```

#### 良好範例

```typescript
// ✅ 提取共用邏輯至工具函數
// test/lib/helpers/user-factory.ts
export function _createTestUser(overrides?: Partial<IUser>) {
  return {
    id: generateId(),
    name: 'Test User',
    email: 'test@example.com',
    createdAt: new Date(),
    status: 'active',
    ...overrides
  };
}

// test/user-service.spec.ts
import { _createTestUser } from './lib/helpers/user-factory';

describe('UserService', () => {
  test('should create user', () => {
    const user = _createTestUser();
    // ...測試邏輯
  });

  test('should update user', () => {
    const user = _createTestUser({ name: 'Updated Name' });
    // ...測試邏輯
  });
});
```

#### 注意事項

- 工具函數應放在 `test/lib/helpers/` 或 `test/lib/utils/` 目錄下
- 函數名稱應清楚表達其用途（如 `_createTestUser`、`_mockApiResponse`）
- 使用參數允許測試案例覆寫特定欄位
- 當邏輯變更時，只需修改一處即可影響所有相關測試

---

#### 函式參數設計原則

**對於可能會後續擴充的參數，應使用物件參數（Object Parameters）而非多個獨立參數。**

##### 設計理念

當函式接收多個參數時，若這些參數未來可能有增減的需求，使用物件參數可以：

1. **擴充彈性** - 新增參數時無需修改函式簽章，避免破壞相容性
2. **命名清晰** - 物件屬性自帶語義，呼叫時可清楚看出每個參數的用途
3. **可選性** - 可輕鬆地將部分參數標記為可選（`?`）
4. **TypeScript 支援** - 物件參數可定義完整型別，增強類型安全

##### 不良範例

```typescript
// ❌ 使用多個獨立參數，未來擴充困難
function _createAndValidateSnapshot(
  capturedData: any,
  validData: any,
  result: any
): void {
  // ...實作
}

// 呼叫時語意不清，且未來新增參數需修改函式簽章
_createAndValidateSnapshot(data, expected, actual);
```

##### 良好範例

```typescript
// ✅ 使用物件參數，彈性擴充
/**
 * 建立並驗證 Snapshot
 *
 * @param data - 測試資料物件
 * @param data.capturedData - 擷取的資料
 * @param data.validData - 驗證用的資料
 * @param data.result - 測試結果
 */
export function _createAndValidateSnapshot(
  data: {
    capturedData: any;
    validData: any;
    result: any;
  }
): void {
  const { capturedData, validData, result } = data;
  // ...實作
}

// 呼叫時語意清晰
_createAndValidateSnapshot({
  capturedData: data,
  validData: expected,
  result: actual
});
```

##### 未來擴充範例

```typescript
// 未來需要新增參數時，只需擴充物件型別
interface ICreateAndValidateSnapshotData {
  /** 擷取的資料 */
  capturedData: any;
  /** 驗證用的資料 */
  validData: any;
  /** 測試結果 */
  result: any;
  /** 是否需要更新 snapshot */
  updateSnapshot?: boolean;
  /** 自定義驗證選項 */
  validationOptions?: {
    strict?: boolean;
    ignoreKeys?: string[];
  };
}

export function _createAndValidateSnapshot(
  data: ICreateAndValidateSnapshotData
): void {
  // ...實作
}
```

##### 決策流程

```
函式參數數量是否 >= 3？
    │
    ├─ 是 → 參數是否可能未來擴充？
    │         │
    │         ├─ 是 → 使用物件參數
    │         │
    │         └─ 否 → 可考慮使用物件參數或獨立參數
    │
    └─ 否 → 使用獨立參數
```

##### 注意事項

- 此原則特別適用於測試輔助函數（helper functions）和工具函數
- 物件參數應包含清晰的 JSDoc 註解，說明每個屬性的用途
- 對於確定不會擴充且參數數量少的函式，可保持獨立參數風格
- 物件參數的屬性應有明確的型別定義，避免使用 `any`（除非必要）

---

### 7. 測試資料管理 / Test Data Management

測試資料相關的主題集中於此章節，包含 Fixtures 檔案管理、資料集結構規範，以及用於產生/整理測試資料的輔助腳本，避免測試資料邏輯散落各處。

#### Fixtures 與測試資料管理

##### 適用場景

- 多個測試檔案共用的測試資料
- 大型資料結構（如 JSON、CSV）
- 靜態配置檔案
- 模擬檔案或圖片等資源

##### 目錄結構建議

```
test/
├── fixtures/                    # 測試靜態資料集中管理
│   ├── users/                   # 按功能模組分類
│   │   ├── valid-user.json      # 有效的使用者資料
│   │   └── invalid-users.json   # 多種無效使用者資料
│   ├── configs/                 # 配置文件
│   │   └── app-config.json
│   └── api-responses/           # API 回應模擬
│       └── mock-api-response.json
├── module/
│   ├── feature-a.spec.ts
│   └── feature-b.spec.ts
└── scripts/                     # 測試輔助腳本（可選）
```

##### 使用範例

```typescript
// ✅ 從 fixtures 目錄載入測試資料
import validUser from '../fixtures/users/valid-user.json';
import mockApiResponse from '../fixtures/api-responses/mock-api-response.json';

describe('UserService', () => {
  test('should create user with valid data', () => {
    const result = createUser(validUser);
    expect(result).toBeDefined();
  });

  test('should handle API response correctly', () => {
    const result = processResponse(mockApiResponse);

    // 部分斷言：明確鎖定核心契約
    expect(result.status).toBe('success');

    // 快照比對：守護完整輸出結構
    expect(result).toMatchSnapshot();
  });
});
```

##### 注意事項

- Fixtures 應按功能模組分類，避免全部放在同一層目錄
- 大型 fixture 檔案建議使用 `.json`、`.csv` 等標準格式
- 若 fixture 需要動態生成或更新，可考慮使用測試腳本（見下方說明）
- 避免在 fixtures 中放置敏感資訊，如需使用敏感資料應建立 mock 資料

#### 測試資料集規範

**測試資料應獨立於測試邏輯，使用專門的 fixture 文件定義，每個測試用例應包含完整的測試資料，包括輸入、預期輸出和描述。**

##### 分離測試資料與測試邏輯

**規則：** 測試資料應獨立於測試邏輯，使用專門的 fixture 文件定義。

```
test/
├── fixtures/                    # 測試資料集中管理
│   └── <module>-test-cases.ts   # 各模組測試資料集
└── <module>/
    └── <feature>.test.ts        # 測試邏輯（引用 fixture）
```

##### 測試資料集結構

**規則：** 每個測試用例應包含完整的測試資料，包括輸入、預期輸出和描述。

```typescript
/**
 * 測試用例結構
 */
export interface ITestCase
{
	/** 測試用例名稱 */
	name: string;
	/** 輸入資料（測試目標） */
	input: any;
	/** 預期結果 */
	expected: any;
	/** 備註（可選） */
	note?: string;
}

/**
 * 測試群組結構
 */
export interface ITestGroup
{
	/** 測試群組名稱 */
	name: string;
	/** 測試用例陣列 */
	testCases: ITestCase[];
}
```

##### 測試資料集格式

**規則：** 使用單一陣列導出所有測試群組，便於自動產生測試。

```typescript
/**
 * 完整測試資料集
 *
 * 所有測試群組的集合
 */
export const testGroups: ITestGroup[] = [
	{
		name: "基本類型",
		testCases: [
			{
				name: "stringWithDefault",
				input: z.string().default("hello"),
				expected: "hello",
			},
			// ... 更多測試用例
		],
	},
	// ... 更多測試群組
];
```

##### 測試腳本自動產生

**規則：** 測試腳本應自動遍歷測試資料集，無需手動定義每個測試。

```typescript
import { testGroups } from "../fixtures/zod-defaults-test-cases";

/**
 * 自動產生所有測試群組
 */
for (const group of testGroups)
{
	describe(group.name, () =>
	{
		for (const testCase of group.testCases)
		{
			test(testCase.name, () =>
			{
				// 執行測試邏輯
				runTestCase(testCase);
			});
		}
	});
}
```

##### 測試資料集命名規範

**規則：** 測試資料集文件應與被測模組對應。

| 模組 | 測試資料集 | 測試文件 |
|------|-----------|---------|
| `src/config/schema.ts` | `test/fixtures/config-test-cases.ts` | `test/issues/config-all.test.ts` |
| `src/utils/helper.ts` | `test/fixtures/helper-test-cases.ts` | `test/issues/helper-all.test.ts` |

##### 測試資料集組織

###### 按功能分組

```typescript
export const testGroups: ITestGroup[] = [
	{
		name: "基本類型",
		testCases: [
			// 基本類型測試用例
		],
	},
	{
		name: "巢狀結構",
		testCases: [
			// 巢狀結構測試用例
		],
	},
	{
		name: "邊界情況",
		testCases: [
			// 邊界情況測試用例
		],
	},
];
```

###### 按輸入類型分組

```typescript
export const testGroups: ITestGroup[] = [
	{
		name: "字串輸入",
		testCases: [
			// 字串輸入測試用例
		],
	},
	{
		name: "數字輸入",
		testCases: [
			// 數字輸入測試用例
		],
	},
	{
		name: "物件輸入",
		testCases: [
			// 物件輸入測試用例
		],
	},
];
```

##### 注意事項

1. **避免硬編碼** - 測試資料不應直接寫在測試邏輯中
2. **資料集獨立** - 測試資料集文件應可獨立維護
3. **自動產生** - 測試腳本應自動遍歷資料集，無需手動定義
4. **類型安全** - 使用 `ITestCase` 和 `ITestGroup` 接口確保類型安全
5. **雙語註解** - 測試資料集的註解產出前先**實際閱讀** [bilingual-standardization-rule](../bilingual-standardization-rule/SKILL.md) 並遵循其雙語標準化規範（SSoT，含最高原則）；「應包含中英文」只是語言組合，不是規則。
6. **完整資料** - 每個測試用例應同時包含輸入（測試目標）與預期輸出（expected）

#### 測試輔助腳本

**若有需要額外建立腳本用於抓取更新資料、整理歸納等，可放置於 `test/scripts` 資料夾。**

##### 適用場景

- 從遠端 API 抓取測試資料並儲存為 fixtures
- 自動化更新測試用的模擬資料
- 整理與歸納測試資料格式
- 生成測試用的隨機資料
- 清理或重置測試資料庫

##### 目錄結構建議

```
test/
├── fixtures/                    # 靜態測試資料
├── scripts/                     # 測試輔助腳本
│   ├── fetch-test-data.ts       # 從遠端抓取測試資料
│   ├── update-mock-data.ts      # 更新模擬資料
│   └── generate-fixtures.ts     # 生成測試 fixtures
└── module/
    └── feature-a.spec.ts
```

##### 執行方式

```bash
# 直接使用 tsx 執行測試腳本
tsx test/scripts/fetch-test-data.ts
tsx test/scripts/update-mock-data.ts

# 或使用 ts-node（若 tsx 無法正常運作）
ts-node test/scripts/generate-fixtures.ts
```

##### 注意事項

- 測試腳本通常只需要執行一次，用於準備測試環境
- 建議在腳本開頭加入說明文件註解，說明腳本用途與執行方式
- 抓取的遠端資料應驗證格式後再儲存為 fixtures
- 腳本產生的資料應加入 `.gitignore`（如大型資料庫或臨時檔案）

---

### 8. 臨時檔案管理原則 / Temporary File Management

**當測試需要創建臨時檔案或臨時目錄時，應在專案內建立專用的臨時目錄來操作，而非直接在根目錄或 src 目錄下創建。**

#### 驗證檔案內容應優先使用非 I/O API / Prefer In-Memory API for Content Verification

**當實作或測試需要驗證「檔案內容」時，除非有必要性的意圖與理由，否則應建立不需實際寫入檔案也能取得內容的 API 或 helper 邏輯，避免不必要的讀寫行為，甚至還得額外建立臨時檔案並且清除。**

##### 不良範例：寫入 → 讀回 → 清理

```typescript
// ❌ 只為了取得內容，付出 寫入 → 讀回 → 清理 的代價
	const optimized = new IgnoreFile(path.join(__TEMP_DIR, 'finalized.gitignore'), raw.join('\n'));
	optimized.save();

	t.assert.deepStrictEqual(readFileSync(optimized.path, 'utf8'), [
		'# note',
		'*.log',
		'',
		'',
		'',
	].join('\n'));
```

##### 良好範例：分離「產生內容」與「寫入檔案」

```typescript
// ✅ 生產程式碼：stringify() 產生內容，save() 只負責持久化
stringify(opts?: IIgnoreFileOptions): string
{
	// do something

	return this.content;
}

save(opts?: IIgnoreFileOptions): this
{
	outputFileSync(this.path, this.stringify(opts), {
		encoding: ENCODING,
	});

	return this;
}

// ✅ 測試：path 僅為路徑宣告，不會實際建立檔案
	const optimized = new IgnoreFile(path.join(__TEMP_DIR, 'finalized.gitignore'), raw.join('\n'));

	t.assert.deepStrictEqual(optimized.stringify(), [
		'# note',
		'*.log',
		'',
		'',
		'',
	].join('\n'));
```

##### 虛擬路徑也須限制範圍 / Constrain Virtual Paths Too

**即使路徑僅供內容驗證、預期不會實際建檔，也必須限制在專案臨時目錄內**，避免任何非預期的副作用（遺漏的 `save()`、第三方函式庫內部讀寫、誤呼叫 `readFileSync` 等）在專案根目錄或其他位置意外造成真實讀寫。

```typescript
// ❌ 裸相對路徑：一旦意外被讀寫，會落在當前工作目錄（專案根目錄）
const __VIRTUAL_GITIGNORE = 'virtual/.gitignore';

// ✅ 以臨時目錄為根：即使意外讀寫也只會發生在 test/temp/ 範圍內
const __VIRTUAL_GITIGNORE = path.join(__TEST_TEMP, 'virtual/.gitignore');
```

- 虛擬路徑應以共享路徑定義（如 `__TEST_TEMP`、`__TEMP_DIR`）為根，使用 `path.join()` 組出
- **禁止裸相對路徑**（`'virtual/.gitignore'`、`'./out.json'`）與專案臨時目錄外的絕對路徑
- 命名可保留語意（如 `__VIRTUAL_*`），但其值必須落在臨時目錄範圍內
- 路徑範圍判定規則請參閱 [references/temp-file-management.md](./references/temp-file-management.md#路徑控管模組--path-control-modules)

##### 設計原則

- **職責分離**：內容產生（`stringify()` / `render()` / `serialize()` / `toJSON()`）與檔案持久化（`save()` / `write()`）應拆為兩個方法，且 `save()` 內部應呼叫 `stringify()`，確保兩者行為一致
- **虛擬路徑限制在臨時目錄內**：內容驗證用的路徑一律以 `path.join(__TEST_TEMP, ...)` 組出，避免意外的真實讀寫落於臨時目錄之外
- **驗證內容時優先斷言回傳值**：以純函式 API 取得內容後直接斷言，省去 write → read → assert → cleanup 流程與臨時檔案的建立/清除
- **無法修改被測 API 時，建立測試端 helper**：例如 mock fs 的記憶體讀取、或封裝 `_serialize()` 等 helper，同樣以不落盤的方式取得內容
- **必要性的意圖與理由**：只有當測試目標本身就是「實際讀寫行為」時，才可真的寫入並讀回驗證，且應在測試標題或註解說明理由

##### 允許實際讀寫的情境（例外）

- 驗證寫入副作用本身：檔案是否存在、路徑是否正確、換行符（`\n` / `\r\n`）、編碼、檔案權限
- 與第三方函式庫 / CLI 的整合行為，且其 API 無法拆分出純內容產生方法
- 模組匯出時即以副作用寫檔（無可呼叫的內容產生 API），此時應建立最小可行的臨時檔案流程並於測試後清理

#### 安全原則

**禁止對臨時目錄以外的路徑進行讀取以外的行為（包含但不限於 寫入/更改/刪除/建立）。**

如果需要測試，則必須建立安全的 mock/sandbox 環境以模擬的方式執行，確保測試隔離性，避免意外修改或刪除重要的專案檔案。

```typescript
// ✅ 正確：在臨時目錄下進行操作
const tempDir = path.join(process.cwd(), 'test', 'temp', 'test-output');
const tempFile = path.join(tempDir, 'output.json');
fs.writeFileSync(tempFile, data);    // ✅ 允許
fs.readFileSync(tempFile);           // ✅ 允許
fs.unlinkSync(tempFile);              // ✅ 允許（在臨時目錄內）

// ❌ 錯誤：對臨時目錄外的路徑進行寫入/刪除
const srcFile = path.join(process.cwd(), 'src', 'config.json');
fs.writeFileSync(srcFile, data);      // ❌ 禁止：寫入
fs.unlinkSync(srcFile);               // ❌ 禁止：刪除
fs.mkdirSync(path.join(process.cwd(), 'new-dir'));  // ❌ 禁止：新增

// ✅ 正確：對臨時目錄外的路徑僅進行讀取
const configData = fs.readFileSync(
    path.join(process.cwd(), 'src', 'config.json'),
    'utf-8'
);  // ✅ 允許：僅讀取
```

> 涉及檔案寫入/刪除的模組或測試，應使用 Mock 環境防止 fs 操作臨時目錄以外的路徑。詳細的 Mock 安全規則、路徑控管模組用法與共享路徑定義，請參閱 [references/temp-file-management.md](./references/temp-file-management.md)。

#### 為什麼需要專用臨時目錄

- 保持專案結構整潔，避免臨時檔案與正式代碼混淆
- 便於集中管理與清理臨時資料
- 避免意外提交臨時檔案至版本控制系統
- 降低誤刪重要檔案的風險

#### 目錄結構建議

```
project/
├── src/                         # 原始碼
├── test/                        # 測試目錄
│   ├── fixtures/                # 靜態測試資料
│   └── temp/                   # 臨時檔案專用目錄 ⭐
│       ├── test-output-1708152000000/  # 測試輸出檔案（具有唯一性 ID）
│       ├── mock-cache/         # 模擬快取資料（可覆寫）
│       └── uploads/            # 上傳測試檔案
└── temp/                        # 專案層級臨時目錄 ⭐
    ├── test-output-1708152000000/  # 測試輸出檔案
    ├── build-cache/            # 建置快取（可覆寫）
    └── uploads/                # 上傳測試檔案
```

#### 重要原則

**原則一：禁止直接建立在臨時主目錄下，必須建立在子目錄中。**

```typescript
// ✅ 正確：建立於 temp 子目錄下
const tempDir = path.join(process.cwd(), 'temp', 'test-output');

// ❌ 錯誤：直接建立在 temp 主目錄
const tempDir = path.join(process.cwd(), 'temp');
```

**原則二：臨時子目錄名稱應具有唯一性的 ID（例如 timestamp），除非是多個測試共用的臨時子目錄或者可以被多次覆寫的臨時子目錄。**

```typescript
// ✅ 正確：具有唯一性 ID 的臨時目錄
const timestamp = Date.now();
const tempDir = path.join(process.cwd(), 'temp', `test-output-${timestamp}`);

// ✅ 正確：可覆寫的共用臨時目錄（不需要唯一性 ID）
const tempDir = path.join(process.cwd(), 'temp', 'mock-cache');

// ❌ 錯誤：直接建立在 temp 主目錄
const tempDir = path.join(process.cwd(), 'temp');
```

#### 使用範例

```typescript
// ✅ 正確：在專用臨時目錄下操作
import * as path from 'path';
import * as fs from 'fs';

// 取得臨時目錄路徑（具有唯一性 ID）
const getTempDir = (subDir: string) => {
    const timestamp = Date.now();
    const tempDir = path.join(process.cwd(), 'test', 'temp', `${subDir}-${timestamp}`);

    // 確保目錄存在
    if (!fs.existsSync(tempDir)) {
        fs.mkdirSync(tempDir, { recursive: true });
    }

    return tempDir;
};

// 取得共用臨時目錄路徑（可覆寫，無需唯一性 ID）
const getSharedTempDir = (subDir: string) => {
    const tempDir = path.join(process.cwd(), 'test', 'temp', subDir);
    if (!fs.existsSync(tempDir)) {
        fs.mkdirSync(tempDir, { recursive: true });
    }
    return tempDir;
};

// 在具有唯一性 ID 的臨時目錄下創建檔案
test('should generate output file', async () => {
    const outputDir = getTempDir('test-output');
    const outputFile = path.join(outputDir, 'result.json');

    const result = await processData(inputData);
    fs.writeFileSync(outputFile, JSON.stringify(result));

    expect(fs.existsSync(outputFile)).toBe(true);
});
```

#### 清理策略

使用 `afterEach` 僅清理**本次測試**創建的臨時子目錄，避免廣域性清除影響並行測試。完整的自動清理範例、需要審閱時的保留策略與輔助資訊類型，請參閱 [references/temp-file-management.md](./references/temp-file-management.md#清理策略--cleanup-strategy)。

```typescript
// ❌ 錯誤：廣域性清除會影響其他正在運行的測試
afterEach(() => {
    fs.rmSync(path.join(process.cwd(), 'test', 'temp'), { recursive: true });
});
```

#### 版本控制配置

確保臨時目錄不會被提交至版本控制系統：

```gitignore
# .gitignore

# 測試臨時檔案
test/temp/

# 專案層級臨時目錄
temp/
tmp/

# 特定臨時檔案
*.tmp
*.temp
```

#### 注意事項

- **禁止直接建立在臨時主目錄下** - 必須使用子目錄（如 `temp/test-output/` 而非 `temp/`）
- **驗證檔案內容優先使用非 I/O API** - 除非有必要性的意圖與理由（驗證實際讀寫副作用），否則應以 `stringify()` 等回傳內容的 API 取得內容後斷言，避免非必要的讀寫與臨時檔案建立/清除
- **即使是虛擬路徑也要限制範圍** - 預期不會實際建檔的路徑，仍須以 `path.join(__TEST_TEMP, ...)` 組出，禁止裸相對路徑，避免意外造成真實讀寫
- **臨時子目錄名稱應具有唯一性 ID** - 例如使用 timestamp，避免並行測試衝突
- **清理臨時目錄時不得直接清理 temp 目錄** - 應清理 `temp/xxxx/` 底下的檔案或目錄，而非刪除 temp 目錄本身
- 除非必要否則不應主動廣域性清除 - 應只清理本次測試創建的臨時目錄，防止影響其他並行測試
- 臨時目錄應具有明確的命名（如 `test/temp/`、`temp/`），讓團隊成員一目了然
- 臨時檔案應在測試完成後清理，避免殘留資料影響後續測試
- 若需要審閱臨時檔案，可暫時不刪除，測試完成後應手動清理
- 對於需要持久化的測試資料（如 fixtures），應放在 `test/fixtures/` 而非臨時目錄
- 若臨時檔案體積較大，應考慮使用 `.gitignore` 排除或使用虛擬檔案系統
- 避免在臨時目錄中存放敏感資訊，如需使用敏感資料應建立 mock 資料

---

### 9. 系統依賴與 Mock 規範 / System Dependencies & Mock

**測試中涉及系統資源（檔案系統、日期時間、環境變數、網路請求）時，應遵循以下處理原則：**

| 系統資源 | 處理方式 | 優先順序 |
|---------|---------|---------|
| **檔案系統 (fs)** | `jest.mock('fs')` 或臨時目錄 | Mock 優先 |
| **日期時間 (Date)** | `jest.useFakeTimers()` / `spyOn(Date, 'now')` | Mock 優先 |
| **環境變數** | `beforeEach` 複製 `process.env` | 備份與恢復 |
| **網路請求** | `fetchMock` / `nock` / `msw` | 一律 Mock |

**日期時間相關參考資源：**
- [Jest Timer Mocks](https://jestjs.io/docs/timer-mocks)
- [Bun MockTimers](https://bun.com/reference/node/test/default/MockTimers)

#### 系統依賴處理流程圖

```
需要使用系統資源?
    │
    ├─ 檔案系統 ───────────────────────────────────┐
    │   可以 Mock?                                  │
    │   ├─ 是 → 使用 jest.mock('fs') + memfs-extra │
    │   │         或 spyOn 模組方法                 │
    │   └─ 否 → 使用專案內臨時目錄 + try/finally 清理 │
    │                                               │
    ├─ 日期時間 ───────────────────────────────────┤
    │   使用 jest.useFakeTimers()                   │
    │   或 spyOn(Date, 'now')                       │
    │                                               │
    ├─ 環境變數 ───────────────────────────────────┤
    │   beforeEach: 複製 process.env                │
    │   afterAll:   恢復原值                         │
    │                                               │
    └─ 網路請求 ───────────────────────────────────┘
        一律使用 fetchMock / nock / msw
```

#### 重要提醒

- **非臨時目錄禁止寫入**：絕對不要讓測試寫入 `/etc/`、`/usr/`、`C:\Windows\` 等系統目錄，或專案根目錄下的固定路徑
- **僅限專案內臨時目錄**：測試產生的臨時檔案**只能**寫入專案下的臨時目錄（如專案根目錄下的 `tmp/` 或 `.tmp/`），禁止寫入系統級臨時目錄（如 `/tmp`、`os.tmpdir()`）
- ⚠️ 即使有 mock 檔案系統，仍須確保路徑不超過臨時目錄範圍，詳細說明請參考 [test-file-best-practices-mock - 路徑安全原則](../test-file-best-practices-mock/SKILL.md#mock-安全防護與路徑白名單--security--path-constraints)
- **優先使用框架 Mock**：當 Jest/Bun 提供的 `jest.mock()`、`spyOn()`、`useFakeTimers()`, `memfs-extra` 能滿足需求時，**不要**自行實作複雜的 mock 機制
- **自訂 Mock 作為最後手段**：僅當框架提供的 API 無法滿足特殊需求時，才考慮自行設計 mock 實作，且應妥善封裝並充分測試

#### 詳細範例與實作

**完整的系統依賴處理範例（檔案系統 Mock、依賴模組內部 fs 的 Mock 策略、日期時間 fake timers、環境變數備份與恢復、網路請求 Mock）請參閱：**

- [測試模擬與系統依賴隔離規範 (`test-file-best-practices-mock`)](../test-file-best-practices-mock/SKILL.md)
- [測試框架 API 重構範例 - 系統依賴謹慎處理原則](./references/examples.md#系統依賴謹慎處理原則)
- [references/temp-file-management.md](./references/temp-file-management.md)（臨時檔案管理與清理策略）

---

### 10. 避免無意義的測試 / Avoid Meaningless Tests

**不應撰寫僅斷言常數字面值的測試（tautological tests，重言式/同義反覆）。** 此類測試只是重複原始碼中的常數定義，無法捕捉行為錯誤，且每次調整常數都需同步修改，徒增維護成本。

#### 判斷準則

- 若斷言只是 `expect(CONSTANT).toBe(<該常數的字面值>)` → 多半為無意義測試
- 預期值若是「本模組已宣告的常數」→ **引用常數**，不要重複寫死同一個字面值
- 常數的值是否正確，應由「使用該常數的函式/模組行為」間接驗證
- 若常數來自外部設定或協定（如 API contract），可針對該**邊界**寫一筆契約測試，而非逐個字面斷言

```typescript
// ❌ 無意義：重複常數定義，且預期值寫死字面值
	t.assert.strictEqual(DEFAULT_WORKSPACE_PROTOCOL, 'workspace:');
	t.assert.strictEqual(getWorkspaceProtocol(), 'workspace:');

// ✅ 良好：刪除常數定義斷言，預期值引用常數
	t.assert.strictEqual(getWorkspaceProtocol(), DEFAULT_WORKSPACE_PROTOCOL);
```

> **Reference**: [避免無意義的測試](./references/meaningless-tests.md) - 無意義斷言類型速查、常數字面值與重複字面值的錯誤／正確案例，以及允許字面值斷言的例外情境。

---

### 11. 斷言寫法原則 / Assertion Syntax

**編寫測試時，應盡量使用具有可讀性/識別性的 API / Helper，使錯誤訊息更容易理解、更具語意性；而不是發生錯誤時只知道錯了什麼，卻不知道從何而來——是屬性，還是值。**

#### 重點

- **優先使用語意明確的 matcher**：單一屬性用 `toHaveProperty()`、陣列長度用 `toHaveLength()`、部分比對用 `toMatchObject()` / `objectContaining()`；避免直接存取屬性、`.length.toBe()` 與 `===` 等低辨識度寫法
- **多個連續欄位斷言改用比對式**：有快照時以 property matchers 同時比對（`toMatchSnapshot({ 欄位: 值 })`），無快照時用物件比對（`toMatchObject()`），避免多行 `expect(x).toBe()` 逐欄斷言

> **Reference**: [斷言語法優化](./references/assertion-syntax.md) - API 可讀性原則、`toHaveProperty`、`toHaveLength` 與物件比對（`toMatchObject` / `objectContaining`）等與 Snapshot 無關的斷言寫法優化。

---

## 決策流程 / Decision Flow

```
開始撰寫測試
    │
    ▼
測試案例是否超過 100 行？
    │
    ├─ 是 → 考慮依功能分割成多個檔案
    │
    └─ 否 → 繼續在同一檔案
              │
              ▼
          輸出是否複雜且穩定？
              │
              ├─ 是 → 使用 toMatchSnapshot()
              │
              └─ 否 → 使用傳統 matcher
                        │
                        ▼
                    是否測試錯誤拋出？
                        │
                        ├─ 是 → 使用 toThrow() / toThrowErrorMatchingSnapshot()
                        │
                        └─ 否 → 使用適當的斷言 matcher
                                  │
                                  ▼
                          是否涉及系統資源（fs / Date / env / 網路）？
                              │
                              ├─ 是 → 是否只需驗證檔案內容？
                              │         ├─ 是 → 以非 I/O API（stringify 等）取得內容後斷言
                              │         └─ 否 → 使用框架 Mock 或專案內臨時目錄 + 清理
                              │
                              └─ 否 → 完成測試
```

---

## 相關資源

- [測試轉換為 Node.js 原生測試規範 (`test-convert-to-node-test`)](../test-convert-to-node-test/SKILL.md)
- [測試框架 API 重構範例](./references/examples.md)
- [測試框架相容性與 API 對應（Jest / Vitest / Bun / Node.js）](./references/framework-compatibility.md)
- [斷言語法優化：可讀性 matcher 與物件比對](./references/assertion-syntax.md)
- [避免無意義的測試：判定與改寫](./references/meaningless-tests.md)
- [單一測試混雜多個目的：不良實作與改善](./references/mixed-purpose-tests.md)
- [臨時檔案管理：Mock 安全規則與清理策略](./references/temp-file-management.md)
- [測試模擬與系統依賴隔離規範 (`test-file-best-practices-mock`)](../test-file-best-practices-mock/SKILL.md)
