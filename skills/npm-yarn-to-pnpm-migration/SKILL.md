---
name: npm-yarn-to-pnpm-migration
description: |-
  將舊的 yarn（含 yarn workspace / monorepo）設定遷移到 pnpm：改寫 package.json 的 scripts 指令、
  換算 pnpm 不支援的 yarn 參數、停用 yarn 專屬工具（fix-ws-links）、刪除 packageManager 欄位，
  將 scripts 內的 `tsdx` / `dts-bundle-generator` 換為 `@bluelovers/` 對應套件，並更新 GitHub Actions 工作流程。

  當執行相關行為或使用者提及時觸發（包含但不限於以下關鍵字或情境）：
  - "yarn 遷移 pnpm" / "migrate yarn to pnpm"
  - 更新為 pnpm
  - "yarn workspace 轉 pnpm" / monorepo 套件管理工具遷移
  - 將 package.json scripts 中的 yarn 指令換成 pnpm
  - yarn 參數（-W、--ignore-engines）在 pnpm 的對應做法
  - 停用 fix-ws-links 等 yarn 專屬腳本
  - 刪除 packageManager 欄位
  - lerna.json 的 npmClient 改為 pnpm / 移除 useWorkspaces
  - GitHub Actions 從 yarn cache / yarn install 遷移到 pnpm
  - 更新轉換為 pnpm 工作流程
tags:
  - package-managers/pnpm
  - package-managers/yarn
  - migration
  - monorepo
  - github-actions
  - agents/skills
---

# yarn 遷移 pnpm

將舊的 yarn 設定（scripts 指令、workspace 操作、CI 工作流程）遷移到 pnpm。指令對照與陷阱細節分列於 `references/`，按需載入。

## 工作流程

0. **先以工具替代探索** — 在執行探索之前，先以 `ynpx @yarn-tool/ws-yarn-to-pnpm --write`（或 `pnpm dlx @yarn-tool/ws-yarn-to-pnpm --write`）執行轉換；需要限定目錄時加 `--cwd <dir>`。由該工具直接完成轉換，替代對 yarn 殘留的探索與盤點行為。若指令執行錯誤，則改以手動探索（回下列步驟 1 起的流程）。
1. **盤點 yarn 殘留** — 在使用者指定的範圍內搜尋 `yarn run `、`yarn install `、`yarn add `、`yarn workspace `、`yarn-tool root`、`fix-ws-links`、`packageManager`。探索邊界以使用者指定的檔案為準，不預先掃描無關目錄；搜尋時依需求將目標限定於對應檔名或副檔名（如 `*.json`、`*.yaml`、`*.yml`），不做無限制掃描，避免結果混入無關雜訊。
2. **改寫 scripts 指令** — 依 [command-mapping.md](./references/command-mapping.md) 將 yarn 指令換成 pnpm。
3. **換算不支援的參數** — 見 [migration-pitfalls.md](./references/migration-pitfalls.md)（`-W` → 小寫 `-w`、`--ignore-engines` 移除等）。
4. **停用 yarn 專屬工具** — `fix-ws-links` 停用、刪除 `packageManager` 欄位、`lerna.json` 的 `npmClient` 改為 `pnpm` 並移除 `useWorkspaces`，見 [migration-pitfalls.md](./references/migration-pitfalls.md)。
5. **額外檢測：tsdx / dts-bundle-generator** — 搜尋 scripts 內的 `tsdx` 與 `dts-bundle-generator` 指令，換為 `@bluelovers/` 對應套件（如 `ynpx tsdx ...` → `ynpx @bluelovers/tsdx ...`），對照見 [command-mapping.md](./references/command-mapping.md)。
6. **更新 CI 工作流程** — yarn cache / `yarn install` → pnpm setup，見 [ci-workflow.md](./references/ci-workflow.md)。
7. **收尾驗證（僅一次）** — 重新搜尋確認範圍內已無 yarn 指令殘留，並對每個改動的 `package.json` 做 JSON 校驗。

## 關鍵紅線

- **批次取代的比對模式不得帶前導引號**，否則 `&& yarn run ...` 會漏替換（詳見 [migration-pitfalls.md](./references/migration-pitfalls.md)）。
- **`yarn-tool` 是 npm 套件名稱**，不是 yarn 指令，不得替換。
- **pnpm 的 workspace root 參數是小寫 `-w`**；大寫 `-W` 在 pnpm 會直接報錯。
- **傳參分隔符 `--` 的去留由呼叫方式決定**：`pnpm run` 不需 `--`（引數直接加在 script 名稱後），`node --run` 需要 `--`；依改寫後的呼叫方式移除或保留（見 [command-mapping.md](./references/command-mapping.md)）。
- **不新增 `packageManager` 欄位**（該欄位應刪除）。
- **不探索非任務目標的檔案** — lockfile（`yarn.lock`、`pnpm-lock.yaml`）與 `.yarnrc` / `.yarnrc.yml` 等不屬遷移目標的檔案，不讀取、不搜尋；僅在使用者明確指定為目標時才處理。
- **不為 README 增加安裝指令** — 為專案 README 新增或改寫安裝步驟（如安裝 pnpm、切換套件管理工具的說明）不屬遷移任務範圍：開發環境與使用者環境是不同的事情，README 屬使用者面向文件，未經明確指示不得變更。
- **遷移只改設定檔**（package.json、lerna.json、CI workflow 等），不觸碰依賴狀態。
- **不詢問也不報告是否刪除 lockfile** — `yarn.lock` 等 lockfile 的刪除與否不屬任務範圍，不主動提出、不在報告中提及。
- **不執行、不思考、不報告安裝行為** — 依賴安裝（`pnpm install`、`yarn install` 等）不在任務範圍內：不執行、不將其列入計畫或待辦思考，也不在報告中提及。

## 相關資源

- [command-mapping.md](./references/command-mapping.md) — yarn 與 pnpm 的 scripts / workspace 指令對照表
- [migration-pitfalls.md](./references/migration-pitfalls.md) — 不支援參數、yarn 專用工具、批次取代陷阱與驗證
- [ci-workflow.md](./references/ci-workflow.md) — GitHub Actions 從 yarn 遷移到 pnpm
- [nodejs-npm-scripts](../nodejs-npm-scripts/SKILL.md) — 遷移後 scripts 的執行方式規範
