---
title: tsd Assertions 完整參考
description: >-
  tsd 全部斷言的簽章、語意、判定時機與易混淆對比，供撰寫 `.test-d.ts` 時選擇正確斷言。
tags:
  - agents/skills
  - testing
  - testing/tsd
  - typescript/type-testing
---

# Assertions 完整參考

## 斷言簽章與語意

### `expectType<T>(expression: T)`

斷言 `expression` 的型別與 `T` **完全一致**（identical）。

```typescript
expectType<string>(concat('foo', 'bar'));
```

- 屬**嚴格**斷言：若實際為 `string`、預期寫 `string | number`，即失敗。
- 需要寬鬆語意時改用 `expectAssignable`。

### `expectNotType<T>(expression: any)`

斷言 `expression` 的型別**不是** `T`。

### `expectAssignable<T>(expression: T)`

斷言 `expression` 可賦值給 `T`（寬鬆）。

```typescript
expectAssignable<string | number>(concat('foo', 'bar'));
```

### `expectNotAssignable<T>(expression: any)`

斷言 `expression` **不可**賦值給 `T`。常用於反向確認「不會意外變寬」。

```typescript
expectNotAssignable<keyof Result4>('notExistsInA');
expectNotAssignable<Result1>(null as A1);
```

### `expectError<T = any>(expression: T)`

斷言 `expression` 會產生型別錯誤。**不忽略語法錯誤**。

用於「這段呼叫/表達式本來就不該通過型別檢查」，例如傳入不合法引數。

### `expectNever(expression: never)`

斷言 `expression` 的型別與回傳型別皆為 `never`。

```typescript
expectNever(null as K3);
```

適用：交集鍵為空、或需確認所有分支皆已窮盡。

### `expectDeprecated(expression: any)` / `expectNotDeprecated(expression: any)`

斷言 `expression` 是否被標記為 [`@deprecated`](https://jsdoc.app/tags-deprecated.html)。

### `expectDocCommentIncludes<T>(expression: any)`

斷言 `expression` 的文件註解包含字面型別 `T`。

### `printType(expression: any)`

印出 `expression` 的型別，**以 warning 形式呈現**。屬觀測工具，**不是斷言**。

適用：型別過於複雜、或尚不確定實際展開結果，需先看清再決定斷言。

輸出判讀（`⚠` / `N warning` **不是**失敗）→ [Usage、CLI 與輸出判讀](./usage.md#printtype-輸出判讀)。

## 選擇決策

```
要驗證什麼？
    │
    ├─ 型別「完全一致」 ──────────── expectType<T>
    │
    ├─ 型別「不一致」 ────────────── expectNotType<T>
    │
    ├─ 「可賦值給」某型別（寬鬆）── expectAssignable<T>
    │
    ├─ 「不可賦值」（反向鎖邊界）── expectNotAssignable<T>
    │
    ├─ 這個表達式本來就該報錯 ───── expectError(...)
    │
    ├─ 這個「型別表達式」不成立 ─── // @ts-expect-error（tsc 層，非 tsd 斷言）
    │
    ├─ 分支窮盡 / 交集為空 ──────── expectNever(...)
    │
    ├─ @deprecated 標記 ─────────── expectDeprecated / expectNotDeprecated
    │
    └─ 只想先看清實際型別 ───────── printType(...)（觀測，非斷言）
```

## 易混淆對比

| 對比 | 差異 | 選擇 |
|------|------|------|
| `expectType` vs `expectAssignable` | identical vs assignable | 契約要求「就是它」用前者；容許更寬用後者 |
| `expectError` vs `// @ts-expect-error` | 表達式層（tsd 解析） vs 型別表達式層（tsc） | 呼叫/運算報錯用前者；`type X = Cond<...>` 不成立用後者 |
| `expectNever` vs `expectNotType<never>` | 「是 never」vs「不是 never」 | 窮盡性檢查用前者 |
| `expectType<boolean>` vs `expectType<true>` | `boolean` = `true \| false` | 條件型別結果用 `true` / `false` 才有鑑別力 |
| `printType` vs 任一 `expect*` | 觀測 vs 斷言 | `printType` 不驗證任何事，不會使測試失敗 |

## 窄化型別的正反成對驗證

**僅憑正向斷言無法證明「已窄化」—— 寬型別同樣能通過正向測試。**
正向只證明「容得下」，反向才證明「沒變寬」。

```typescript
// ❌ 只有正向：實際型別為 string 時照樣通過
expectAssignable<Result1['name']>('Alice');

// ✅ 成對：正向收下合法值，反向拒掉近似值
expectAssignable<Result1['name']>('Alice');
expectNotAssignable<Result1['name']>('Alice2');

// ✅ 型別層成對：證明 Result1 確實比 A1 窄
expectAssignable<A1>(null as Result1);
expectNotAssignable<Result1>(null as A1);
```

### 成對形式

| 目的 | 正向 | 反向 |
|------|------|------|
| 型別層：證明 `N` 比 `W` 窄 | `expectAssignable<W>(null as N)` | `expectNotAssignable<N>(null as W)` |
| 值層：`v` 收、`v'` 拒 | `expectAssignable<N>(v)` | `expectNotAssignable<N>(v')` |
| 布林字面：確為 `true` 非寬鬆 `boolean` | `expectType<true>(null as C<A>)` | `expectNotType<boolean>(null as C<A>)` ＋ `expectType<false>(null as C<B>)` |

### 各類窄化的反例取值

| 窄化類型 | 正向 | 反向（必拒） |
|----------|------|-------------|
| 布林字面 `true` | `expectType<true>` | `expectNotType<boolean>`；同族另一分支 `expectType<false>` |
| 魔術字串 `'Alice' \| 'Bob'` | `expectAssignable<N>('Alice')` | `expectNotAssignable<N>('Alice2')` |
| 數字字面 `1` | `expectAssignable<N>(1)` | `expectNotAssignable<N>(2)` |
| union | 逐一覆蓋成員 | 非成員近似值 |
| enum | enum 成員 | 非成員值或另一成員 |
| 原始型別（`string` / `number`） vs 字面 | `expectAssignable<W>(null as N)` | `expectNotAssignable<N>(null as W)` |
| 物件結構（`?` / `readonly` / 欄位窄化） | `expectAssignable<Pick<N, ...>>(null as {...})` | `expectNotAssignable<Pick<N, 'k'>>(null as {...})` |
| 原型 / `instanceof` 窄化 | 合法實例 | 非實例值 |

### 方向陷阱：排除寬鬆布林

`expectNotAssignable<boolean>(x)` **不可用於此目的** —— `true` 可賦值給 `boolean`，
該斷言在 `x` 為 `true` 時反而失敗，方向完全相反。正確作法是用 identical 層級的 `expectNotType<boolean>`：

```typescript
expectType<true>(null as IsAny<any>);          // 正向：確為 true
expectNotType<boolean>(null as IsAny<any>);    // 反向：排除寬鬆 boolean
expectType<false>(null as IsAny<string>);      // 同族分支：證明具鑑別力
```

## 多型別（union）結果的覆蓋

**單一成員通過 ≠ union 正確。** `expectAssignable<'A' | 'B'>('A')` 在實際型別塌縮為 `'A'` 時依然通過。

```typescript
// ❌ 只驗一個成員
expectAssignable<Result1['name']>('Alice');

// ✅ 逐一覆蓋所有成員 + 反向排除非成員
expectAssignable<Result1['name']>('Alice');
expectAssignable<Result1['name']>('Bob');
expectNotAssignable<Result1['name']>('Alice2');
```

1. **值層逐一覆蓋**：以值斷言時，每個 union 成員都要有一筆正向案例。
2. **型別層一次鎖死**：優先 `expectType<'A' | 'B'>(null as X)`（identical），強度高於逐值抽樣。
3. **反向必備**：至少一筆形狀相近的非成員近似值。
4. **大 union 的抽樣下限**：無法逐一列舉時，覆蓋每種成員分支的代表、邊界值與已知易錯成員，且**必須**搭配第 2 點的整體 `expectType`。
5. **布林是特例**：`boolean` = `true | false`，兩分支都要斷言，缺一即無法排除寬鬆 `boolean`。
6. **禁止**以單一正向案例代表整個 union，或以「有測到一個」推定整體無誤。

## 撰寫慣例

### 以 `null as T` 產生型別表達式

型別測試無運行期，故以斷言「接收一個被斷言為某型別的表達式」：

```typescript
expectType<true>(null as ITSLogicIsAny<any>);
expectAssignable<A1>(null as Result1);
expectNotAssignable<Result1>(null as A1);
expectNever(null as K3);
```

### 成對表達寬窄關係

```typescript
// ✅ 雙向：Result1 寬於 A1（可賦值），A1 不可賦值給 Result1
expectAssignable<A1>(null as Result1);
expectNotAssignable<Result1>(null as A1);
```

### 逐欄位驗證子型別細節

```typescript
expectAssignable<Pick<Result1, 'optional' | 'readonlyName'>>(null as {
	optional?: EnumStatus;
	readonly readonlyName: 'foo' | 'bar';
});
```

### 以 `// @ts-expect-error` 標註預期不成立的型別

```typescript
// @ts-expect-error
type Result3 = ITSRefineOverrideLooseTypeWithSameKeyOnly<A1, C1>;
```

### 分節與差異點註解

```typescript
/** --- ITSLogicIsAny：any 檢測 --- */

/** union 含 any 會坍縮為 any */
expectType<true>(null as ITSLogicIsAny<string | any>);

// T2 比 T1 寬鬆：無條件替換（與 Narrow 版差異點）
type Over2 = ITSRefineOverrideTypeWithSameKeyOnly<I1, I2>;
```
