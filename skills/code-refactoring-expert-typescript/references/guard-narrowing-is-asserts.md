---
title: 以守衛函式強化收窄：is 與 asserts 完整內容 (Guard Functions: `is` vs `asserts`)
description: >-
  收納主技能 §3 守衛函式小節的完整內容：
  is 與 asserts 簽章對照表、
  分支收窄失效與作用域收窄範例、
  一般推導無法收窄時以守衛重建關係（ok === false && obj.error）、
  asserts 獨有的三項能力（含無斷言的內部假邏輯）、
  與約束注意事項（顯式標註、空函式體、ts-type-predicates）
tags:
  - documentation/references
  - refactoring
  - TypeScript
  - type-narrowing
  - type-predicates
---

# 以守衛函式強化收窄：is 與 asserts 完整內容 (Guard Functions: `is` vs `asserts`)

> 本文自 SKILL **§3 嚴格類型控制**抽離，收納「守衛函式強化收窄」的**完整內容**：`is` 與 `asserts` 對照表、收窄失效範例、一般推導無法收窄時的重建方式、`asserts` 獨有能力與約束。

---

## 核心概念

執行期驗證與編譯期收窄必須存在於**同一個函式**：共用守衛函式即單一事實來源——呼叫端不必手動重複檢查，也不得以 `as T` 硬掩型別。TypeScript 提供兩種簽章，而 **`asserts` 是更強效的一種**。

| | `is` (Type Predicate, 型別謂詞) | `asserts` (Assertion Function, 斷言函式) |
|---|---|---|
| 簽章 | `function f(x: unknown): x is T` | `function f(x: unknown): asserts x is T` |
| 呼叫端用法 | 必須作為條件：`if (f(x)) …` | 一般陳述：`f(x);` |
| 收窄範圍 | 僅該分支內 | **整個後續作用域** |
| 失敗路徑 | 呼叫端必須處理 `false` 分支 | 搶先丟出錯誤 (fail-fast)；後續程式保證已收窄 |
| 函式體內沒有真實檢查 | 仍需 `return true` **且**每個呼叫端包 `if` | 仍會收窄——等同集中管理的具名轉型 |

---

## ❌ 只用 `is`：收窄在分支結束時即失效

```typescript
function typeNarrowed<T>(actual: unknown, isValid?: (v: unknown) => boolean): actual is T { /* … */ }

if (typeNarrowed<string>(value)) {
    value.toUpperCase(); // ✅ 此分支內已收窄
}
value.toUpperCase(); // ❌ 又變回 unknown —— 每個呼叫端都要重建相同的 `if`
```

## ✅ `asserts`：一次呼叫收窄其下每一行

```typescript
function typePredicates<T>(actual: unknown, isValid?: (v: unknown) => boolean, message?: string): asserts actual is T { /* … 失敗時丟出 AssertionError */ }

typePredicates<string>(value, v => typeof v === 'string');
value.toUpperCase(); // ✅ 其下皆已收窄，無需 `if` 外框，失敗即丟錯
```

---

## ⚠️ 當一般推導無法收窄：以 `is` / `asserts` 重建關係

區別聯合 (Discriminated Union) 只有在編譯器仍「看得見」檢查與值之間的關係時才會收窄。一旦該關係被抹除——值被放寬 (widened)、通過回傳裸 `boolean` 的輔助函式、或卡在編譯器無法推導的型別參數——推導就中途停止。此時**即使執行期確實 `ok === false`，`error` 仍無法被正確推導**：

```typescript
export type IPathStepNormalizeResult =
    | { ok: true, step: INormStep }
    | { ok: false, error: string };

// ❌ 檢查與值的關係已對編譯器不可見 —— 即使執行期 ok 為 false，
//    error 也不會被推導為 string
if (obj.ok === false && obj.error) {
    obj.error; // ❌ 仍非 string
}
```

更複雜的多型 (Polymorphism) 型別同樣無法到達。守衛函式重建的正是這條關係：

```typescript
// ✅ `is` 指名目標成員 —— 呼叫端的 `if` 恢復收窄
function isNormalized(
    r: IPathStepNormalizeResult,
): r is Extract<IPathStepNormalizeResult, { ok: true }> {
    return r.ok;
}

// ✅ `asserts` 無需 `if` 即恢復收窄，且能指名編譯器無法自行推導的目標
//    ——執行期區分鍵、複雜的多型實例化
function assertNotNormalized(r: IPathStepNormalizeResult): asserts r is Extract<IPathStepNormalizeResult, { ok: false }> {
    if (r.ok) throw new TypeError('expected a failed normalize result');
}

// ✅ 明確型別實參將 `unknown` 收窄為 INormStep —— 即使參數中沒有任何線索
//    讓 TypeScript 推導出該關係
typePredicates<INormStep>(value, v => /* runtime check */ true);
```

---

## `asserts` 能解決 `is` 做不到的情況

1. **無需控制流程腳手架即可收窄**——收窄是呼叫的副作用。`is` 只在其布林值被消費處收窄，因此 guard-clause / 提早丟錯的結構必須在每個呼叫端重寫，漏寫任一分支，值就靜默地維持寬型別。
2. **檢查＋收窄一步完成**——`is` 迫使每個呼叫端既要分支、又要決定 `false` 路徑怎麼辦；`asserts` 把兩者收斂成單一 fail-fast 陳述。
3. **內部「假邏輯」——完全沒有斷言也有用**——函式體內即使什麼都不檢查，仍會收窄，可作為散落 `as T` 的集中具名替代：

```typescript
// ⚠️ 僅編譯期：函式體不做任何執行期斷言——是承諾，不是證明
function assertIsString(actual: unknown): asserts actual is string {
    // 刻意留空：受信任的內部不變條件
}
```

---

## 約束與注意事項

- 斷言函式的呼叫目標必須**顯式標註型別**——`function` 宣告即可；`const` 箭頭函式需明確標註 `: (x: unknown) => asserts x is T`（TypeScript 無法推導 `asserts`）。
- 空的 `asserts` 函式體在執行期不改變任何行為：僅限用於你真正掌控的內部不變條件，絕不可用來消音未受信任/外部資料的驗證，並須將意圖註解於宣告處。
- 姊妹套件 **`ts-type-predicates`** 即提供這對函式——`typeNarrowed`（`is`，回傳布林值）與 `typePredicates`（`asserts`，失敗丟出 `AssertionError`，並可選擇不丟錯僅收窄）。
