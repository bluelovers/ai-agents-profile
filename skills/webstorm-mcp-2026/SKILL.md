---
name: webstorm-mcp-2026
description: |-
  啟動並呼叫 WebStorm MCP (Model Context Protocol) 服務，提供與 WebStorm IDE 的整合能力；當 MCP 連接失敗時，自動回退至 CLI 指令。本技能為 webstorm-mcp 的 2026 修訂版。

  於使用者提及相關內容或情境時觸發（包含但不限於以下列舉的情境與關鍵字）：
  - "WebStorm MCP"
  - "WebStorm MCP 2026"
  - "啟動 WebStorm"
  - "開啟 WebStorm 檔案"
  - "WebStorm MCP 命名空間"
  - "WebStorm MCP 故障排除"
  - "webstorm_open_file_in_editor"
  - "webstorm_reformat_file"
tags:
  - jetbrains/webstorm
  - mcp
  - jetbrains
  - ide-integration
  - agents/skills
---

# WebStorm MCP Skill (2026 修訂版)

## 概述

本技能用於啟動並呼叫 WebStorm MCP (Model Context Protocol) 服務，提供與 WebStorm IDE 的整合能力。當 MCP 連接失敗時，會自動回退至使用 CLI 指令。

---

## 注意事項：官方設計限制

- **單一專案限制**：同一時間只允許使用 MCP 操作已開啟的一個專案／工作區，不支援多專案／多工作區。
- **操作對象**：被操作的對象是實際開啟的編輯器。
- **部分操作需使用者許可**：部分操作會要求使用者於編輯器內許可，請避免執行這類指令。

---

## 命名空間 (Namespace)

> [!IMPORTANT]
> 命名空間由**本 MCP 於當前 Agent 環境中註冊／配置時所取的名稱**決定，而非 MCP 協議本身固有的規範。

- 工具在該命名空間下以**裸名稱**形式出現，例如 `tools["webstorm-stream"].open_file_in_editor`。
- 文件中見到的 `webstorm_*` / `webstorm_stream_*` 前綴，僅為「註冊名稱 ＋ 工具名稱」的組合，會因各環境的註冊名稱而異。
- 因此不應將特定前綴視為固定命名規範；**實際命名空間以當前環境的 MCP 配置為準**。

---

## 故障排除

當 MCP 連線失敗時，請依以下順序嘗試解決：

```
┌─────────────────────────────────────────┐
│  1. 嘗試執行 MCP 指令（stream 版本）       │
│     例如：webstorm_stream_open_file_in_editor │
└─────────────────────────────────────────┘
                    ↓
        ┌───────────────────┐
        │   是否成功？        │
        └───────────────────┘
           ↓ 是          ↓ 否
       ┌──────────┐  ┌─────────────────────────┐
       │  完成    │  │ 2. 改用非 stream 版本     │
       └──────────┘  │    例如：webstorm_open_file_in_editor │
                     └─────────────────────────┘
                                 ↓
                     ┌───────────────────┐
                     │   是否成功？        │
                     └───────────────────┘
                        ↓ 是          ↓ 否
                   ┌──────────┐  ┌─────────────────────────┐
                   │  完成    │  │ 3. 使用 CLI 啟動 WebStorm │
                   └──────────┘  │    webstorm "專案路徑"    │
                                 └─────────────────────────┘
                                             ↓
                                 ┌───────────────────┐
                                 │   是否成功？        │
                                 └───────────────────┘
                                    ↓ 是          ↓ 否
                               ┌──────────┐  ┌──────────────┐
                               │ 等待 10~30 │  │ 檢查 IDE 狀態  │
                               │ 秒後重試   │  │ 或手動開啟    │
                               └──────────┘  └──────────────┘
```

**重點原則**：
- 優先嘗試 `webstorm_stream_*` 指令（效能較好）
- Stream 版本失敗時，改用 `webstorm_*` 非 stream 版本
- 非 stream 版本也失敗時，才使用 CLI 啟動 WebStorm
- CLI 啟動後需等待 10~30 秒再嘗試 MCP 指令

> [!NOTE]
> 「stream 版本」與「非 stream 版本」為**同一個 MCP 伺服器**的兩種不同連線方式；流程中的回退指的是切換連線方式，而非切換至不同的工具或伺服器。
> `http://127.0.0.1:<port>/stream` vs `http://127.0.0.1:<port>/sse`

**啟動後確認狀態（推薦）**：

使用 CLI 啟動 WebStorm 後，建議透過 MCP 狀態檢查確認 IDE 已就緒：

```
1. 執行 CLI 開啟專案
2. 等待 10~30 秒（讓 WebStorm 完全啟動）
3. 使用 MCP 指令確認狀態
```

**等待時間建議**：
| 情境 | 建議等待時間 |
|------|-------------|
| WebStorm 已開啟 | 10 秒 |
| WebStorm 冷啟動 | 20~30 秒 |
| 大型專案 | 30 秒以上 |

**MCP 狀態確認方式**：
- 嘗試執行任意 MCP 指令（如 `webstorm_get_file_problems`）
- 若返回正常結果，表示 MCP 連線已就緒
- 若出現 `Ability to connect`，表示仍需等待或 WebStorm 未完全啟動

### 錯誤訊息與解決方式

| 錯誤訊息 | 解決方式 |
|----------|----------|
| `Ability to connect` | 確認 WebStorm IDE 正在執行 |
| `Streamable HTTP session not found` | 使用 CLI 重新開啟專案 |
| `session-id` 失效 | 手動關閉並重新開啟 MCP 連線 |
