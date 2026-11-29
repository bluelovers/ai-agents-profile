---
description: >-
  GitHub Actions 工作流程從 yarn 遷移到 pnpm 的設定：pnpm/setup@v1 安裝與快取、
  install 指令替換，以及 build.yml 的對應更動。
tags:
  - package-managers/pnpm
  - github-actions
  - migration
---

# GitHub Actions 遷移到 pnpm

工作流程中的 yarn 步驟換成 pnpm。

## 安裝 pnpm 與快取

`pnpm/setup@v1` 支援 pnpm v12：

```yaml
- name: Set up Node.js + pnpm
  uses: pnpm/setup@v1
  with:
    version: next-12
    runtime: node@26
    cache: true
```

- `version: next-12` 安裝 pnpm v12
- `runtime: node@26` 同時安裝 Node.js，可取代 `actions/setup-node`
- `cache: true` 自動快取 pnpm store

> 若使用 pnpm v11+，舊的 `pnpm/action-setup` 已不適用，一律改用 `pnpm/setup@v1`。

## 快取

`pnpm/setup` 的 `cache: true` 已封裝 `actions/cache`，以 `pnpm-lock.yaml` 內容雜湊作為 key，**不需要**手動加入 `actions/cache`。

## 安裝依賴

```yaml
- name: install deps
  run: |
    pnpm install --frozen-lockfile
    pnpm run ci:install
```

> `--ignore-engines` 為 yarn 參數，pnpm 不支援；如原文有此參數須移除（見 [migration-pitfalls.md](./migration-pitfalls.md)）。

## 工作流程替換清單

以 `.github/workflows/build.yml` 為例：

- yarn cache 步驟 → pnpm store（由 `cache: true` 承擔）
- `yarn install` → `pnpm install`
- `yarn run` → `pnpm run`
