# Options Normalization 與參數設計規則

## 核心設計原則

設計 Options、Config、Arguments 等參數處理邏輯時，應優先考慮保留原始參數語意、向前相容性，以及降低對預設值的依賴。

不得為了簡化實作或統一資料結構，而引入不必要的屬性丟棄、預設值依賴或語意不明確的選項。

---

## 1. 保留原始參數屬性（Preserve Unknown Properties）

除非目前的實作具有明確且嚴格的參數過濾需求，否則不得任意重建參數物件並只保留已知屬性。

### 規則

- 優先使用物件展開（Object Spread）保留原始屬性。
- 不得在一般性的 Options Normalization 中，只挑選目前已知的屬性重新建立物件。
- 應考慮未來新增選項時的向前相容性（Forward Compatibility）。
- 不得因為目前的實作尚未使用某個屬性，就將其視為可以安全丟棄。
- 只有在明確需要建立白名單、進行安全過濾、API 邊界驗證或其他嚴格資料限制時，才允許主動排除未知屬性。

### 不推薦

```typescript
return {
    force: _options.force ?? false,
    comments: _options.comments ?? true,
}
```

此實作會丟棄所有未列出的屬性，導致未來新增選項時，資料可能在 Normalization 階段被靜默捨棄。

### 推薦

```typescript
return {
    ..._options,
}
```

若有必要進行特定屬性的轉換或正規化，應在保留其他屬性的前提下處理。

---

## 2. 避免不必要的預設值（Avoid Unnecessary Defaults）

不得將所有可選屬性都習慣性地賦予預設值。

### 規則

- 只有在設計邏輯確實需要固定預設行為時，才賦予預設值。
- 不得單純為了消除 `undefined` 而增加不必要的預設值。
- 優先讓實際操作邏輯能夠自然處理屬性的缺省狀態。
- 不得將 `false`、`true`、`null`、`undefined` 等不同狀態，在沒有明確設計需求的情況下強制合併。
- 預設值應該是必要的行為定義，而不是單純的型別或資料結構補全手段。

### 不推薦

```typescript
return {
    ..._options,
    force: _options.force ?? false,
    comments: _options.comments ?? true,
}
```

### 設計目標

應讓未提供選項時，實際操作本身仍然能正確執行，而不是依賴 Normalization 預先補齊所有屬性。

---

## 3. 避免依賴預設值保證正確性（Do Not Rely on Defaults for Correctness）

不得讓程式的正確性依賴某個參數一定經過 Normalization，尤其是該參數可能在其他地方被直接使用的情況。

### 規則

- 實際操作邏輯應能正確處理未提供的選項。
- 不得假設所有呼叫端都一定會經過 Normalization。
- 不得將必要的行為條件隱藏在預設值機制中。
- 應優先在實際使用位置建立正確的條件判斷。
- Normalization 可以統一資料格式，但不應成為程式正確性的唯一保障。

### 特別注意

以下兩種狀態不應在沒有明確設計的情況下產生不一致行為：

1. 未提供屬性，依賴預設值機制取得 `true`。
2. 未經 Normalization，直接使用未提供該屬性的物件。

例如：

```typescript
if (options.comments)
{
    // ...
}
```

若 `comments` 的預設值為 `true`，則未經正規化的物件會直接產生不同結果。

應重新設計實際操作邏輯，使缺省狀態本身就具有正確的語意。

---

## 4. 選項命名必須符合實際操作語意（Semantic Naming）

選項名稱應描述實際操作的目的或行為，而不是單純描述某個資料類型或實作細節。

### 規則

- 選項名稱必須與實際控制的行為一致。
- 避免使用過於籠統、容易產生歧義的名稱。
- 當選項名稱與實際邏輯不一致時，應優先重新設計操作邏輯或調整命名。
- 應避免讓名稱與預設值共同決定一個不直觀的語意。

### 案例：`comments`

若 `comments` 實際上控制的是「是否保留註解」，則應重新考慮這個選項的語意。

例如：

- `stripComments`：是否移除註解。
- `preserveComments`：是否保留註解。

如果系統預設應保留註解，則 `stripComments` 可以透過缺省值自然達成目的：

```typescript
if (!options.stripComments)
{
    // 保留註解
}
```

如此不需要額外將 `comments` 預設為 `true`，也能讓未經 Normalization 的參數維持正確行為。

注意：命名轉換時必須同步確認既有 API 的相容性，不得只為改善命名而破壞既有呼叫端。

---

## 5. 區分參數正規化與實際操作邏輯（Normalization vs. Operational Logic）

Normalization 的主要目的應是統一參數格式，而不是承擔所有預設行為與業務邏輯。

### 規則

- Normalization 優先處理參數格式轉換。
- 不應將所有操作條件集中在 Normalization。
- 不應透過大量預設值掩蓋實際操作邏輯的缺陷。
- 若某個行為能透過合理的條件判斷直接處理缺省狀態，應優先採用該方式。
- 若確實需要預設值，應明確說明其必要性及適用範圍。

---

## 6. 嚴格參數過濾必須具有明確目的（Explicit Filtering Only）

允許在特定情況下丟棄未知屬性，但必須具有明確的設計理由。

允許的情況包括：

- 安全性需求。
- 外部輸入資料驗證。
- Schema 白名單限制。
- 第三方 API 的固定參數格式。
- 明確定義的資料序列化或轉換邊界。

除此之外，應預設保留原始物件屬性。

---

## 7. Coding Agent 實作檢查清單

在建立或修改 Options Normalization 時，必須檢查：

- [ ] 是否無意間丟棄了未知屬性？
- [ ] 是否可以透過 Object Spread 保留原始屬性？
- [ ] 是否存在不必要的預設值？
- [ ] 是否將 `undefined` 強制轉換成 `false` 或 `true`？
- [ ] 是否讓實際操作邏輯依賴 Normalization 才能正確執行？
- [ ] 未經 Normalization 的參數是否仍然能正確運作？
- [ ] 選項名稱是否符合實際操作語意？
- [ ] 是否可以透過反向命名，避免依賴 `true` 作為預設值？
- [ ] 是否有明確理由需要過濾未知屬性？
- [ ] 是否兼顧既有 API 的相容性？

---

## 最終原則

1. **Preserve by Default**：預設保留所有原始參數屬性。
2. **Default Only When Necessary**：只有必要時才賦予預設值。
3. **Correctness Without Normalization**：實際操作不得依賴參數一定經過正規化才能正確運作。
4. **Semantic Naming**：選項名稱必須符合實際操作語意。
5. **Explicit Filtering**：只有具有明確設計需求時才允許丟棄未知屬性。
6. **Behavior Over Data Completion**：優先設計正確的操作行為，而不是透過補齊資料來掩蓋邏輯問題。

以上規則適用於 TypeScript / JavaScript 的 Options、Config、Arguments、API Parameters 及其他具有可選屬性的參數物件設計。
