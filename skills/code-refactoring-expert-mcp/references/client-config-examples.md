---
title: MCP 用戶端設定檔範例（opencode 與 Claude Code）
description: >-
  彙整免安裝執行器（uvx、pnpm dlx、npx）、本機開發（uv run --directory）
  與遠端 HTTP MCP 伺服器的 opencode 與 Claude Code 設定檔完整範例，
  並提供欄位對照與敏感資訊引用建議。
tags:
  - mcp
  - opencode
  - claude-code
  - configuration
  - agents/skills
  - documentation/references
---

# MCP 用戶端設定檔範例（opencode 與 Claude Code）

本文件配合 [SKILL.md](../SKILL.md)，提供撰寫 MCP 專案文件或設定範例時的標準寫法。

## 設計原則

1. **避免要求使用者事先安裝**：優先提供按需執行器（如 Python 的 `uvx`、Node.js 的 `pnpm dlx` 或 `npx`），讓使用者無需全域安裝套件即可啟動。
2. **補齊本機開發方式**：提供指向本機專案目錄的啟動方式（如 `uv run --directory`），方便開發與本機偵錯。
3. **敏感資訊一律使用環境變數引用**：不在設定檔中硬編碼 Token 或 API Key。
4. **使用通用佔位路徑**：文件範例中避免填入個人機器絕對路徑，改用如 `D:/path/to/<repo>` 或 `/path/to/<repo>`。

---

## 1. 格式欄位差異對照

| 項目 | opencode（`opencode.json` / `opencode.jsonc`） | Claude Code（`.mcp.json` / `~/.claude.json`） |
|------|-----------------------------------------------|-----------------------------------------------|
| 頂層鍵 | `"mcp"` | `"mcpServers"` |
| 傳輸類型欄位 `type` | `"local"` / `"remote"` | `"stdio"` / `"http"` |
| 啟動命令 | `"command"` 為字串陣列（含參數） | `"command"` 為字串，參數放 `"args"` 陣列 |
| 環境變數物件 | `"environment"` | `"env"` |
| 環境變數展開語法 | `"{env:VAR_NAME}"` | `"${VAR_NAME}"`（可選預設值 `"${VAR_NAME:-default}"`） |
| 遠端標頭 | `"headers"`（搭配 `"type": "remote"`） | `"headers"`（搭配 `"type": "http"`） |
| 停用開關／其他選項 | 依版本支援 `"disabled": true` / `"enabled": false`；部分設定亦使用 `"pool": true`、`"oauth": false` | 預設啟用，無需額外停用欄位 |

---

## 2. opencode 完整範例（`opencode.json` / `opencode.jsonc`）

涵蓋遠端 HTTP、Python `uvx` 免安裝、Python 本機開發，以及 Node.js `pnpm dlx` 免安裝四種常見情境：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "my-mcp-remote": {
      "disabled": true,
      "type": "remote",
      "url": "http://127.0.0.1:55357/mcp",
      "oauth": false,
      "headers": {
        "Authorization": "Bearer {env:MY_MCP_TOKEN}"
      }
    },

    "my-mcp-uvx": {
      "disabled": true,
      "pool": true,
      "type": "local",
      "command": [
        "uvx",
        "--from",
        "git+https://github.com/<owner>/<repo>",
        "my-mcp-server"
      ]
    },

    "my-mcp-dev": {
      "disabled": true,
      "pool": true,
      "type": "local",
      "command": [
        "uv",
        "run",
        "--directory",
        "D:/path/to/my-mcp-server",
        "my-mcp-server"
      ],
      "environment": {
        "API_KEY": "{env:MY_SECRET_API_KEY}"
      }
    },

    "my-mcp-nodejs": {
      "disabled": true,
      "pool": true,
      "type": "local",
      "command": [
        "pnpm",
        "dlx",
        "my-mcp-server"
      ]
    }
  }
}
```

> **提示**：
> - 若套件已發布至 PyPI，`uvx` 可直接簡寫為 `["uvx", "my-mcp-server"]`；尚未發布或需指定倉庫時，使用 `["uvx", "--from", "git+https://github.com/<owner>/<repo>", "my-mcp-server"]`。
> - `"disabled": true` 用於範例中避免預設全部自動連線，實際啟用時請移除或改為啟用狀態；`"pool"`、`"oauth"` 等欄位可視目標 opencode 版本與需求決定是否保留。
> - `"enabled"`／`"disabled"` 欄位名稱隨 opencode 版本而異，請依 `$schema` 提示或實際使用版本調整。

---

## 3. Claude Code 完整範例（`.mcp.json` / `~/.claude.json`）

對應相同的四種情境（遠端 HTTP、Python `uvx`、Python 本機開發、Node.js `pnpm dlx`）：

```json
{
  "mcpServers": {
    "my-mcp-remote": {
      "type": "http",
      "url": "http://127.0.0.1:55357/mcp",
      "headers": {
        "Authorization": "Bearer ${MY_MCP_TOKEN}"
      }
    },

    "my-mcp-uvx": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/<owner>/<repo>",
        "my-mcp-server"
      ]
    },

    "my-mcp-dev": {
      "type": "stdio",
      "command": "uv",
      "args": [
        "run",
        "--directory",
        "D:/path/to/my-mcp-server",
        "my-mcp-server"
      ],
      "env": {
        "API_KEY": "${MY_SECRET_API_KEY}"
      }
    },

    "my-mcp-nodejs": {
      "type": "stdio",
      "command": "pnpm",
      "args": [
        "dlx",
        "my-mcp-server"
      ]
    }
  }
}
```

> **提示**：
> - 若環境未安裝 `pnpm`，Node.js 執行器範例可提供等效的 `"command": "npx", "args": ["-y", "my-mcp-server"]` 作為備選。
> - Claude Code 中設定 `"url"` 時，應明確標註 `"type": "http"`。
> - 本機開發目錄於 Windows 環境建議使用正斜線（如 `D:/path/to/my-mcp-server`），避免 JSON 跳脫錯誤。

---

## 4. 檢查清單 (Checklist)

- [ ] 是否優先提供免安裝執行器（`uvx`、`pnpm dlx`、`npx`）而非要求使用者全域安裝？
- [ ] 是否包含本機開發用的啟動範例（如 `uv run --directory` 或對應語言的本機執行命令）？
- [ ] 若為遠端服務，是否提供對應的 `remote` / `http` 範例與環境變數引用標頭？
- [ ] 是否同時提供 opencode 與 Claude Code 兩種設定格式，並正確區分 `command` 陣列／`args`、`environment`／`env`、`{env:VAR}`／`${VAR}`？
- [ ] 是否已移除硬編碼密鑰與個人機器絕對路徑？
