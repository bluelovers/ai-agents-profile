---
name: test-file-best-practices-tsd
description: |-
  `tsd` 型別測試（`.test-d.ts`）的撰寫與斷言規範。

  當執行相關行為或使用者提及時觸發（包含但不限於以下關鍵字或情境）：
  - tsd、.test-d.ts、.test-d.tsx、type test、型別測試、類型測試、型別斷言
  - expectType、expectNotType、expectAssignable、expectNotAssignable
  - expectError、expectNever、expectDeprecated、expectNotDeprecated、expectDocCommentIncludes
  - printType、printType 警告、「⚠ N warning 是否為錯誤」、tsd 輸出判讀
  - null as T 型別測試寫法、// @ts-expect-error 於型別測試
  - 窄化型別測試、正向/反向成對斷言、expectNotAssignable 反向測試
  - true 而非 boolean、'Alice' 而非 string、union / 魔術字串 / enum / 字面型別的窄化驗證
  - 撰寫 / 重構 / 修正 / 讀取 / 除錯 tsd 測試檔
tags:
  - agents/skills
  - agents/guidelines
  - testing
  - testing/tsd
  - typescript/type-testing
---

# tsd 型別測試規範 / tsd Type Test Best Practices

## 目的

規範 `tsd` 型別測試的檔案組織、斷言選擇與輸出判讀，使 `.test-d.ts` 能精確表達「型別契約」，
並避免把 `printType` 的正常輸出誤判為警告或失敗。

## 適用範圍

- 對 `.d.ts` / 型別工具（type helpers）撰寫的型別測試檔（`*.test-d.ts`）。
- 運行期行為測試仍遵循 [`test-file-best-practices`](../test-file-best-practices/SKILL.md)，本技能僅補充型別層。

## 工作流程

1. 確認目標為 `.test-d.ts` 檔，且專案以 `tsd` 靜態分析（非執行）該檔。
2. 依「驗證語意」選擇斷言，查閱 [斷言參考](./references/assertions.md) 對照嚴格度。
3. 依 [Usage 與輸出判讀](./references/usage.md) 確認檔案位置、執行方式與輸出格式。
4. 撰寫時套用本技能「專案慣例寫法」。
5. 遇 `⚠` / `N warning` 輸出，依「printType 輸出判讀」章節判定，不得逕行「修正」。

## 核心規則

### 1. 檔案與執行（Usage）

- 型別測試檔副檔名為 `.test-d.ts`（或 `.test-d.tsx`），**不會被執行，也不以一般方式編譯**；tsd 解析其中的斷言建構後靜態分析。
- `tsd [path]` 的尋找順序：`package.json` → `types` 欄位（或 `main` 對應 / `index.d.ts`）→ 測試檔（預設 `test-d` 目錄與根目錄）。
- 測試目錄可於 `package.json` 的 `"tsd": { "directory": "..." }` 調整。
- 專案有 `tsconfig.json` 時覆寫 tsd 預設 compilerOptions；亦可由 `"tsd": { "compilerOptions": {...} }` 指定（`moduleResolution`、`skipLibCheck` 不可覆寫）。

> **Reference**: [Usage、CLI 與輸出判讀](./references/usage.md) - 完整尋找流程、CLI flag、設定方式、程式化 API 與輸出格式對照。

### 2. 斷言選擇（Assertions）

**依「驗證語意」選斷言，不得以寬鬆斷言取代嚴格斷言。**

| 斷言 | 語意 | 嚴格度 |
|------|------|--------|
| `expectType<T>(expression: T)` | 型別與 `T` **完全一致**（identical） | 嚴格：`string` ≠ `string \| number` |
| `expectNotType<T>(expression: any)` | 型別非 `T` | — |
| `expectAssignable<T>(expression: T)` | 可賦值給 `T` | 寬鬆 |
| `expectNotAssignable<T>(expression: any)` | 不可賦值給 `T` | — |
| `expectError<T = any>(expression: T)` | `expression` 有型別錯誤（不忽略語法錯誤） | — |
| `expectNever(expression: never)` | 型別與回傳型別皆為 `never`（分支窮盡） | — |
| `expectDeprecated` / `expectNotDeprecated` | 是否標記 `@deprecated` | — |
| `expectDocCommentIncludes<T>(expression)` | 文件註解含字面型別 `T` | — |
| `printType(expression: any)` | 印出 `expression` 的型別 | **非斷言**，僅觀測 |

**選擇原則：**

- 想表達「就是這個型別」→ `expectType`；只表達「容得下」→ `expectAssignable`。
- `expectType` 與 `expectAssignable` 不可互換：把應嚴格的契約改寫成 `expectAssignable`，等同靜默放寬驗證。
- 「預期編譯失敗的**型別表達式**」（如條件型別不成立）用 `// @ts-expect-error`；「預期**表達式呼叫**報錯」用 `expectError`。

> **Reference**: [Assertions 完整參考](./references/assertions.md) - 各斷言簽章、判定時機、易混淆對比與選擇決策。

### 3. 專案慣例寫法

既有 `.test-d.ts` 的慣例如下，新增或修改時沿用：

```typescript
import { printType, expectType, expectAssignable, expectNotAssignable, expectNever } from 'tsd';

/** --- ITSLogicIsAny：any 檢測 --- */

expectType<true>(null as ITSLogicIsAny<any>);
expectType<false>(null as ITSLogicIsAny<string>);

/** union 含 any 會坍縮為 any */
expectType<true>(null as ITSLogicIsAny<string | any>);
```

- **`null as T` 慣例**：型別測試無運行期，以 `null as 待測型別` 產生型別表達式供斷言接收；不撰寫會實際執行的運算。
- **型別層布林判定**：以 `expectType<true>(null as Cond<...>)` / `expectType<false>(...)` 表達條件型別結果，而非用 `expectAssignable` 比對 `boolean`。
- **可賦值性雙向驗證**：`expectAssignable<T1>(null as T2)` 與 `expectNotAssignable<T2>(null as T1)` 成對表達「誰寬、誰窄」。
- **子型別細部驗證**：以 `expectAssignable<Pick<Result, 'k'>>(null as {...})` 驗證個別欄位的可選性、`readonly` 與窄化結果。
- **分支窮盡**：交集為空時以 `expectNever(null as K)` 斷言。
- **預期型別表達式不成立**：緊鄰上一行以 `// @ts-expect-error` 標註。
- **縮排沿用檔案既有慣例**，不整檔重排，保持 diff 乾淨。

> **Reference**: [窄化型別的正反成對驗證與 union 覆蓋](./references/assertions.md#窄化型別的正反成對驗證) - 成對斷言方向表、各類窄化的反例取值與 union 覆蓋規則。

### 4. 窄化型別的正反成對驗證

**僅憑正向斷言無法證明「已窄化」—— 比預期更寬的型別同樣能通過正向測試。**
任何窄化結果都必須以**反向斷言**證成，否則寬鬆型別會冒充窄化結果：

- 只驗 `expectAssignable<N>(true)` → 寬鬆的 `boolean` 也能通過
- 只驗 `expectAssignable<N>('Alice')` → 寬鬆的 `string` 也能通過
- 只驗 `expectAssignable<N>(1)` → 寬鬆的 `number` 也能通過

```typescript
// ❌ 只有正向：實際型別為 string 時，'Alice' 一樣通過
expectAssignable<Result1['name']>('Alice');

// ✅ 成對：放入「寬型別接受、窄型別必拒」的近似值
expectAssignable<Result1['name']>('Alice');
expectNotAssignable<Result1['name']>('Alice2');
```

#### 成對形式（依語意擇一）

| 目的 | 正向 | 反向 |
|------|------|------|
| 證明 `N` 確實比 `W` 窄（型別層） | `expectAssignable<W>(null as N)` | `expectNotAssignable<N>(null as W)` |
| 證明值 `v` 被收、近似值 `v'` 被拒（值層） | `expectAssignable<N>(v)` | `expectNotAssignable<N>(v')` |
| 證明條件型別具鑑別力（布林字面） | `expectType<true>(null as C<A>)` | `expectNotType<boolean>(null as C<A>)` ＋ 同族 `expectType<false>(null as C<B>)` |

#### 各類窄化的反例取值

| 窄化類型 | 正向 | 反向（必拒） |
|----------|------|-------------|
| 布林字面 `true` | `expectType<true>(...)` | `expectNotType<boolean>(...)` 排除寬鬆 `boolean`；同族另一分支 `expectType<false>(...)` |
| 魔術字串 `'Alice' \| 'Bob'` | `expectAssignable<N>('Alice')` | `expectNotAssignable<N>('Alice2')` |
| 數字字面 `1` | `expectAssignable<N>(1)` | `expectNotAssignable<N>(2)` |
| union | 逐一覆蓋成員 | 非成員值（見下一節） |
| enum | enum 成員 | 非成員值或另一成員 |
| 原始型別 vs 字面 | `expectAssignable<W>(null as N)` | `expectNotAssignable<N>(null as W)` |
| 物件結構（`?` / `readonly` / 欄位窄化） | `expectAssignable<Pick<N, ...>>(null as {...})` | `expectNotAssignable<Pick<N, 'k'>>(null as {...})` |
| 原型 / `instanceof` 窄化 | 合法實例 | 非實例值 |

#### 強制要求

- **任何窄化結果必須成對斷言**，禁止只寫正向即認定成立。
- **反例取值必須是「寬型別會收、窄型別必拒」的近似值（distractor）**，不得拿完全無關的型別充數。
- **排除寬鬆布林只能用 `expectNotType<boolean>`**，不可用 `expectNotAssignable<boolean>` —— `true` 可賦值給 `boolean`，該斷言方向相反、永遠無法達成目的。

### 5. 多型別（union）結果須覆蓋全部成員

**單一成員通過 ≠ union 正確。** `expectAssignable<'A' | 'B'>('A')` 即使實際型別只有 `'A'` 也照樣通過，無法區分 `'A'` 與 `'A' | 'B'`。

```typescript
// ❌ 只驗一個成員：實際型別塌縮成 'Alice' 時依然通過
expectAssignable<Result1['name']>('Alice');

// ✅ 逐一覆蓋所有成員 + 反向排除非成員
expectAssignable<Result1['name']>('Alice');
expectAssignable<Result1['name']>('Bob');
expectNotAssignable<Result1['name']>('Alice2');
```

#### 覆蓋規則

1. **值層逐一覆蓋**：以值斷言（`expectAssignable`）時，union 的**每一個成員**都必須有一筆正向案例。
2. **型別層一次鎖死**：優先以 `expectType<'A' | 'B'>(null as X)`（identical）完整比對，其強度高於逐值抽樣；值層覆蓋作為可讀性補充。
3. **反向必備**：至少一筆非成員反例，且須為「形狀相近的近似值」（如 `'Alice2'` 之於 `'Alice' | 'Bob'`）。
4. **成員過多時的抽樣下限**：大 union 無法逐一列舉時，至少覆蓋 —— 每一種成員型別分支的代表、邊界值（首/尾）、以及已知易錯成員，並**必須**搭配第 2 點的 `expectType<整體 union>` 完整斷言。
5. **布林是特例**：`boolean` = `true | false`，兩分支都要斷言，缺一即無法排除寬鬆 `boolean`（見上一節）。
6. **禁止以單一正向案例代表整個 union**，亦禁止以「有測到一個」推定整體無誤。

### 6. printType 輸出判讀（重要）

**`printType()` 的輸出不是警告訊息。**

tsd 官方對 `printType` 的定義即為 *Prints the type of `expression` as a warning* —— 其輸出**刻意**以 warning 形式呈現，僅表示「印出了某個型別」：

```
  test\spec\helper\record\merge-refine.test-d.ts:69:0
  ⚠  69:0  Type for expression null as keyof Result4 is: keyof A1

  1 warning
```

#### 判讀對照

| 輸出 | 意義 | tsd 是否失敗 |
|------|------|-------------|
| `⚠ <行>:<col> Type for expression ... is: <型別>` 與末尾 `N warning` | `printType` 的型別印出結果 | **否**（warning 不計入失敗） |
| `error ...` / TS 診斷列於 diagnostics | 斷言不符或型別錯誤 | **是**（退出碼非 0） |

#### 強制要求

- **禁止**因見到 `⚠` 或 `N warning` 即判定測試有問題，進而刪除 `printType`、改寫斷言或「修正」測試。
- **禁止**把 `N warning` 當作待清零的指標；tsd 只在存在 error 時才失敗。
- `printType` 屬觀測/探索工具：複雜型別或未知實際展開結果時，用它取得真實型別。
- 後續處理僅限下列動機明確者：
  1. **保留** —— 仍在探索階段，尚需觀測型別。
  2. **以 `expectType<T>(null as ...)` 取代** —— 動機是「已確認結果，固化為斷言」，不是消除 warning。
  3. **直接移除該行** —— 動機是探索結束不再需要，不是「警告未處理」。

### 7. 常見錯誤

- ❌ 只寫正向斷言即認定窄化成立（寬型別同樣通過正向）。
- ❌ 以單一成員通過就代表整個 union 正確，未逐一覆蓋其餘成員。
- ❌ 反例取完全無關的值（如以 `123` 反驗字串 union），失去鑑別意義。
- ❌ 以 `expectNotAssignable<boolean>(...)` 排除寬鬆布林（方向相反，應為 `expectNotType<boolean>`）。
- ❌ 以 `expectAssignable` 擔任本應嚴格的型別契約驗證。
- ❌ 為讓 `tsd` 通過而放寬或改寫預期型別（同基礎規範「不得為讓測試通過而修改預期結果」）。
- ❌ 濫用 `// @ts-expect-error` 遮罩不相關錯誤，掩蓋真實型別缺陷。
- ❌ 把 `printType` 的 `⚠ ... N warning` 誤判為警告並加以「修正」。
- ❌ 在 `.test-d.ts` 中撰寫運行期斷言（`test()`、`expect()`、`describe()`）；`tsd` 不執行該檔。
- ❌ 以 `expectType<boolean>(...)` 取代 `expectType<true>` / `expectType<false>`，喪失精確度。

## 參考資源

- [Assertions 完整參考（簽章、語意、選擇決策）](./references/assertions.md)
- [Usage、CLI 與輸出判讀（含 printType）](./references/usage.md)
