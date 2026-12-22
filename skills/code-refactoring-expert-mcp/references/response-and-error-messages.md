---
title: MCP 回應訊息與錯誤訊息撰寫指引
description: >-
  說明 MCP 工具回應訊息與錯誤訊息的簡潔清晰原則、適度的人類可讀性優化方式，
  並提供常見不良寫法與精簡後寫法的對照範例與檢查清單。
tags:
  - mcp
  - tool-design
  - error-handling
  - refactoring
  - agents/skills
  - documentation/references
---

# MCP 回應訊息與錯誤訊息撰寫指引

本文件配合 [SKILL.md](../SKILL.md)，協助設計與重構 MCP 工具的回應訊息與錯誤訊息，使其在簡潔清晰與人類可讀性之間取得平衡。

---

## 1. 核心原則

1. **簡潔清晰、去冗餘**：只回傳呼叫者判斷結果與決定下一步所需的資訊，省去客套語、重複標題與無關原始欄位。
2. **適度人類可讀性**：適時使用短句、鍵值分行、簡短清單或一致的結構化格式；避免將大段未排版 JSON 或單行長字串直接傾倒給使用者與呼叫者。
3. **錯誤訊息可行動 (Actionable)**：清楚說明「失敗原因」與「如何修正或建議下一步」，並使用與 Schema 相同的參數名稱與術語。
4. **不外漏實作雜訊**：避免回傳無助於排錯的內部堆疊、內部函式名、底層模組路徑或未過濾的傳輸層除錯日誌。

---

## 2. 前後對照範例 (Before / After)

### 範例 A：回應訊息過於冗長且夾帶無用原始欄位

```text
❌ Before:
我們已成功為您完成查詢操作！以下是系統從後端資料庫讀取並經過轉換後的完整結果物件：
{"status":200,"headers":{"x-req-id":"abc-123","date":"..."},"payload":{"items":[{"id":1,"name":"alpha","internalFlag":false,"createdByUid":"u_99"}],"total":1,"tookMs":14}}

✅ After:
找到 1 筆結果：
- `alpha`（id: `1`）
```

- **說明**：去除客套話與傳輸層中繼欄位（`headers`、`internalFlag`、`tookMs`），保留呼叫者與使用者真正需要辨識的摘要與識別碼。

### 範例 B：錯誤訊息模糊或外漏實作細節

```text
❌ Before (過於模糊):
Error: INVALID_ARG (code 400)

❌ Before (外漏內部實作):
TypeError: Cannot read properties of undefined (reading 'split')
  at parseRangeToken (src/utils/rangeParser.ts:42:18)
  at executeReadTool (src/tools/read.ts:19:9)

✅ After:
無效的 `range` 格式：`"abc"`。請使用 `"12"`、`"10-25"` 或 `"10-"`（1-based 閉區間）。
```

- **說明**：指出錯誤參數名與收到值、省略無助於排錯的堆疊，並直接提供合法格式指引。

### 範例 C：空結果與部分失敗的清晰區分

```text
✅ Good (查無結果，非錯誤):
未找到符合 `server:timeout` 的設定鍵。

✅ Good (部分成功):
已更新 2/3 個項目：
- 成功：`host`、`port`
- 失敗：`timeout`（數值須為正整數，收到 `-5`）
```

- **說明**：區分「正常查無結果」與「執行錯誤」；批次操作明確列出成功與失敗明細，方便呼叫者精準重試。

---

## 3. 檢查清單 (Checklist)

- [ ] 回應訊息是否移除客套語與無關的傳輸層／內部中繼欄位？
- [ ] 回應內容是否具備適度的人類可讀性（避免未排版的長串原始 dump）？
- [ ] 錯誤訊息是否明確指出問題所在（相關參數／值）與可行修正方式？
- [ ] 錯誤訊息是否已排除內部堆疊、內部函式名等非呼叫者所需雜訊？
- [ ] 回應與錯誤訊息所使用的參數名稱、狀態詞彙與值域是否與工具 Schema 一致？
- [ ] 查無結果、部分失敗與完全失敗是否清楚區分？
