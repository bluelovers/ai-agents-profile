# find_symbol — 符號查詢 (Find Symbol)

> [!NOTE]
> `jetbrains-code-intelligence` MCP 工具 `find_symbol` 的參數文件與實測紀錄（2026-12-30）。
> 命名空間名稱因環境註冊而異，工具以裸名稱 `find_symbol` 參照。

---

## 工具職責

依名稱查詢符號（類別、方法、欄位），回傳全限定名稱 (FQN)、宣告檔案、行號與 kind。

---

## 參數

| 參數 | 類型 | 必填 | 說明 |
|------|------|------|------|
| `name` | string | 是 | 符號名稱：簡單名稱（`UserRepository`）或全限定名稱（`com.example.UserRepository`） |
| `kind` | enum | 否 | `CLASS` / `METHOD` / `FIELD` / `ALL`（預設） |
| `limit` | number | 否 | 最大結果數（預設 10） |
| `scope` | string | 否 | 搜尋範圍：`project`（預設）或 `module:<name>` |
| `project_path` | string | 否 | 專案路徑 |

---

## 實測紀錄：查詢 `a` / `b` — 伺服器端錯誤

```
name: "a", limit: 10   （與 name: "b" 同樣結果）
```

回傳：

```json
{
  "error": "MCP tool \"find_symbol\" on server \"jetbrains-code-intelligence\" failed: com/intellij/psi/search/PsiShortNamesCache"
}
```

**結果：❌ 失敗**——`com/intellij/psi/search/PsiShortNamesCache` 類別載入錯誤，屬伺服器端缺陷，與參數無關（兩次呼叫、不同名稱皆同錯）。

---

## 重點觀察

1. **伺服器端錯誤**：`PsiShortNamesCache` 為 IntelliJ 內部類別，載入失敗表示 MCP 伺服器端環境缺陷，非參數問題。
2. **替代方案**：已知位置改用 [`resolve_symbol`](resolve_symbol.md)；工具提示亦建議以 `find_references(qualified_name=...)` 依名稱查詢（未實測）。
