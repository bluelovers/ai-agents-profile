---
description: >-
  yarn 遷移 pnpm 的陷阱：pnpm 不支援的 yarn 參數、須停用的 yarn 專屬工具、
  packageManager 欄位的處理、批次取代的比對模式陷阱與收尾驗證方式。
tags:
  - package-managers/pnpm
  - package-managers/yarn
  - migration
  - monorepo
---

# 遷移陷阱與驗證

## pnpm 不支援的 yarn 參數

### `-W`（大寫）

pnpm **不支援** yarn 的大寫 `-W`，傳入會報錯 `unexpected argument '-W' found`。pnpm 的 workspace root 參數是小寫 `-w` / `--workspace-root`：

```bash
# ❌ yarn
yarn add -W <pkg>

# ✅ pnpm
pnpm add -w <pkg>
```

### `--ignore-engines`

pnpm **不支援** `--ignore-engines`（傳入會報錯 `unexpected argument '--ignore-engines' found`）。對應做法：

- 跳過 scripts 執行改用 `--ignore-scripts`
- engines 檢查改用 config `engine-strict`（pnpm 預設不強制；需跳過時設為 `false`）

## 停用 yarn 專屬工具

### `fix-ws-links`

`fix-ws-links`（`@yarn-tool/fix-ws-links`）是設計給 **yarn** 的工具，會改寫 yarn 的 workspace 軟連結結構。pnpm 使用自己的 `node_modules/.pnpm` 內容尋址儲存與 `node_modules` 符號連結佈局；用 yarn 的工具修正連結會**破壞 pnpm 的依賴樹**。

若 scripts 中有呼叫 `fix-ws-links`（如 `prepare:fix-ws-links`、`prepublishOnly:root` 串接的 `node --run prepare:fix-ws-links`），遷移後應停用：

```json
// ❌ yarn：會去修正 yarn 的 workspace 連結
"prepare:fix-ws-links": "ynpx --quiet @yarn-tool/fix-ws-links",
"prepublishOnly:root": "node --run prepublishOnly:check-bin && node --run prepare:fix-ws-links",

// ✅ pnpm：移除 fix-ws-links 呼叫
"prepare:fix-ws-links": "echo skip fix-ws-links (yarn-only)",
"prepublishOnly:root": "node --run prepublishOnly:check-bin"
```

> 只要 scripts 含 `fix-ws-links` / `@yarn-tool/fix-ws-links`，遷移時就必須停用，不得讓它在 publish 流程中執行。

### `packageManager` 欄位

`package.json` 的 `packageManager` 欄位**不應使用**，遷移時應**刪除**而非改寫：

- 強制特定工具版本，綁死 CI / 本地環境
- 不同工具對該欄位的解析行為不一致
- 與既有工具鏈（`yarn-tool`、自訂 CI 步驟）容易衝突，導致無法混用工具

建議改由 CI 工作流程明確安裝並鎖定版本；本地環境各自管理工具版本。

### `lerna.json`

若專案使用 Lerna，遷移 pnpm 時同步更新 `lerna.json`：

- `"npmClient"` 改為 `"pnpm"`
- **移除** `"useWorkspaces": true`

```json
// ❌ yarn
"npmClient": "yarn",
"useWorkspaces": true

// ✅ pnpm
"npmClient": "pnpm"
```

其餘欄位（`packages`、`command`、`version`）不需更動。

### `npx`

本節含兩條規則，各自適用範圍不同，**同時生效、互不衝突**：

**規則一：`npx` 轉換** — 適用於 scripts 中出現的 `npx` 本身。遷移後 scripts 中不出現 `npx`，遇 `npx <pkg>` 一律改寫為：

- 直接呼叫指令名稱，或使用 scripts 中的指令
- `ynpx <pkg>` 或 `pnpm dlx <pkg>`（`ynpx` 新版已支援 yarn 與 pnpm，非 yarn 專屬）

其中 `jest`、`tsc`、`yarn-tool` 應**直接呼叫**，不得經 `npx` / `ynpx` / `pnpm dlx`。

**規則二：其餘指令保持原有寫法** — 適用於除規則一（`npx` 轉換）與上述指定模組以外的指令。這些指令一律照原樣保留，**不增刪 `npx` 這類執行器**：原本帶執行器（如 `npx`、`ynpx`）的維持不動，原本直接呼叫的也不加執行器。

> 規則一改寫腳本中的 `npx` 屬於轉換，不違反規則二；規則二只約束其餘指令，不阻止規則一的轉換。

## 批次替換腳本時的陷阱

用搜尋／取代工具批次處理 scripts 時，若比對模式帶了**前導引號**，只會取代開頭那一個：

- ❌ 用 `"yarn run `（含前導 `"`）：只有緊接在 `"` 後的第一個 `yarn run` 被取代；`&&` 串接的後續指令前是空格，會被漏掉。

  ```json
  "prepublishOnly_": "pnpm run ncu && yarn run sort-package-json && yarn run test"
  ```

- ✅ 改用 `yarn run `（**不含**前導引號）做全域取代：

  ```json
  "prepublishOnly_": "pnpm run ncu && pnpm run sort-package-json && pnpm run test"
  ```

同樣原則適用於 `yarn install ` 與 `yarn add -W `：比對模式都**不要帶前導引號**，並確認 `yarn-tool` 這類套件名稱（不含 `yarn run ` / `yarn install ` / `yarn add -W `）不被誤判。

## 收尾驗證（僅執行一次）

1. 重新搜尋範圍內的 `yarn run ` / `yarn install ` / `yarn add ` / `yarn workspace `，確認無殘留。
2. 對每個改動的 `package.json` 做 JSON 校驗。
3. 不執行安裝行為，也不在驗證項目與報告中提及安裝。
