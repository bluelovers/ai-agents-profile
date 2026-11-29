---
description: >-
  yarn 與 pnpm 在 package.json scripts 中的指令對照表，涵蓋 install、add、run、
  workspace 子指令與 workspace root 執行方式的換算。
tags:
  - package-managers/pnpm
  - package-managers/yarn
  - migration
  - monorepo
---

# yarn 與 pnpm 指令對照

`package.json` scripts 中 yarn 指令換成 pnpm 的對照表。

## 基本指令

| yarn | pnpm |
| --- | --- |
| `yarn install --frozen-lockfile` | `pnpm install --frozen-lockfile` |
| `yarn add -W <pkg>` | `pnpm add -w <pkg>` |
| `yarn run <script>` | `pnpm run <script>` |

> **`yarn-tool` 是 npm 套件名稱**（不是 yarn 指令），不需更動。

## workspace 內執行 script

pnpm 用 `--filter` 取代 yarn 的 `workspace` 子指令：

| yarn | pnpm |
| --- | --- |
| `yarn workspace <pkg> run <script>` | `pnpm --filter <pkg> run <script>` |

`--filter` 支援萬用字元，可一次對多個 workspace 執行：

```bash
pnpm --filter "@scope/*" run build
```

若需包含該 workspace 的依賴鏈，加 `...` 前綴：

```bash
pnpm --filter "...@scope/pkg" run build
```

## workspace root 執行 script

| yarn | pnpm |
| --- | --- |
| `yarn-tool root run <script>` | `pnpm -w run <script>` |
| | `pnpm --filter . exec <command>` |

> **大小寫差異**：pnpm 的 workspace root 參數是小寫 `-w` / `--workspace-root`；yarn 是大寫 `-W`。兩者不可混用。

## 傳遞參數給 script

| 指令 | 範例 | 需要 `--` |
| --- | --- | --- |
| yarn | `yarn run test -- -u` | 是 |
| pnpm | `pnpm run test -u` | 否 |
| node | `node --run test -- -u` | 是 |

pnpm 直接在 script 名稱後加引數即可，會自動傳遞。

## 相關筆記

- [migration-pitfalls.md](./migration-pitfalls.md) — pnpm 不支援的 yarn 參數與批次取代陷阱
