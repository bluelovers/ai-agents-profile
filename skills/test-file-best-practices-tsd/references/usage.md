---
title: tsd Usage 與輸出判讀
description: >-
  tsd 的測試檔尋找流程、CLI、設定與程式化 API，並對照輸出格式，判讀 warning 與 error 的差異。
tags:
  - agents/skills
  - testing
  - testing/tsd
  - typescript/type-testing
---

# Usage 與輸出判讀

## Overview

`tsd` 為 `.d.ts`（型別定義）撰寫測試：建立副檔名為 `.test-d.ts` 的檔案。

- 這些檔案**不會被執行，也不以一般方式編譯**。
- tsd 解析其中的斷言建構（如 `expectError<Foo>(bar)`），再對型別定義靜態分析。
- CLI：

```sh
[npx] tsd [path]
```

`tsd --help` 可查閱用法。CLI 主要用於測試**整個專案**，而非單一檔案。

## 基本用法

```ts
// index.d.ts
declare const concat: {
	(value1: string, value2: string): string;
	(value1: number, value2: number): number;
};

export default concat;
```

```ts
// index.test-d.ts
import { expectType } from 'tsd';
import concat from '.';

expectType<string>(concat('foo', 'bar'));
expectType<number>(concat(1, 2));
```

- 型別定義變更而測試未同步 → `tsd` 失敗。
- `expectType` 屬嚴格斷言；需要寬鬆語意改用 `expectAssignable` → [Assertions 完整參考](./assertions.md)。
- 回傳 `Promise` 時可用 top-level `await` 取代包 `async` IIFE。

## Order of Operations

tsd 尋找與執行測試的順序：

1. 尋找專案 `package.json`（須在指定目錄或 `process.cwd()`），找不到即失敗。
2. 尋找 `.d.ts`：指定的檔案、`package.json` 的 `types` 欄位，或 `main` 對應檔 / `index.d.ts`；找不到即失敗。
3. 尋找 `.test-d.ts` / `.test-d.tsx`：專案根目錄、測試目錄（預設 `/[project-root]/test-d`），或以 CLI / 程式化 API 個別指定；找不到即失敗。
4. 以 TypeScript 編譯器處理測試檔，靜態分析其中的錯誤。
5. 以 [assertions](./assertions.md) 比對錯誤並回報不符項。

## Configuration

### 透過 `package.json`

```json
{
	"name": "my-module",
	"tsd": {
		"directory": "my-test-dir"
	}
}
```

預設 compilerOptions：

```json5
{
	"strict": true,
	"jsx": "react",
	"target": "es2020",
	"lib": ["es2020", "dom", "dom.iterable"],
	"module": "commonjs",
	"esModuleInterop": true,
	"noUnusedLocals": false,
	// 以下不可覆寫：
	"moduleResolution": "node" | "node16" | "nodenext",
	"skipLibCheck": false
}
```

- 找得到 `tsconfig.json` 時以該檔覆寫預設值。
- 亦可指定 `"tsd": { "compilerOptions": { "strict": false } }`（`moduleResolution`、`skipLibCheck` 不可覆寫）。

### 透過 CLI

| Flag | Alias | 說明 |
|------|-------|------|
| `--typings` | `-t` | 要測試的型別定義檔路徑（同 `typingsFile`） |
| `--files` | `-f` | 指定測試檔路徑陣列（同 `testFiles`） |

## Programmatic API

```ts
import tsd from 'tsd';

const diagnostics = await tsd();
console.log(diagnostics.length);
```

使用 CLI formatter 取得相同格式輸出：

```ts
import tsd, { formatter } from 'tsd';

const formatted = formatter(await tsd());
```

### `tsd(options?)`

| Option | 型別 | 預設 | 說明 |
|--------|------|------|------|
| `cwd` | `string` | `process.cwd()` | 專案工作目錄 |
| `typingsFile` | `string` | `package.json` 的 `types` | 要測試的型別定義檔 |
| `testFiles` | `string[]` | 探測 `.test-d.ts(x)` | 指定測試檔（底層為 globby） |

## 輸出判讀

### printType 輸出判讀

`printType(expression)` 的官方定義為 *Prints the type of `expression` as a warning* ——
輸出**刻意**帶有 `⚠` 與 `N warning` 字樣，僅代表「印出了這個型別」：

```
  test\spec\helper\record\merge-refine.test-d.ts:69:0
  ⚠  69:0  Type for expression null as keyof Result4 is: keyof A1

  1 warning
```

#### 對照表

| 輸出特徵 | 意義 | 是否失敗 |
|----------|------|---------|
| `⚠ <行>:<col> Type for expression ... is: <型別>` | `printType` 印出的型別 | **否** |
| 末尾 `N warning` | 本次累計的 `printType` 印出次數 | **否** |
| `error ...` / diagnostics 中的 TS 診斷 | 斷言不符或型別錯誤 | **是**（退出碼非 0） |

#### 處理原則

- **不是警告訊息**，不需「修復」、不需清零。
- **禁止**因出現 `⚠` / `N warning` 而刪除 `printType`、改寫斷言或調整型別定義。
- 僅下列動機明確的後續處理為合格行為：
  1. **保留** —— 尚在探索，仍需觀測型別。
  2. **以 `expectType<T>(null as ...)` 取代** —— 已確認結果，固化為斷言（動機是固化，不是消除 warning）。
  3. **移除該行** —— 探索結束不再需要（動機是不需要，不是警告未處理）。

### 失敗輸出的長相

真正的失敗來自斷言不符或型別錯誤，由 diagnostics 以 `error` 呈現並使退出碼非 0；
與 `printType` 的 warning 類別輸出在本質與後果上皆不同。
