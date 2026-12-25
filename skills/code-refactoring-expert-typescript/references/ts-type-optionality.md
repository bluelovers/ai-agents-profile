# ts-type 便利型別：選用性操作工具與便利邏輯 (Optionality Manipulation & Convenience Logic)

> **職責與定位**：本檔是「型別應用 (Type Application) 與 ts-type 便利邏輯」的參照文件。

`ts-type` 提供**純型別層 (Pure Type-Level)** 的型別與便利邏輯：每個匯出皆為型別或編譯期計算，執行期零成本。型別一律以 `import type { ... } from 'ts-type';` 匯入，依賴完全停留在型別層。

---

## 選用性操作三型對照 (Optionality Manipulation Trio)

設來源型別 `T`、指定鍵集合 `K ⊆ keyof T`。三者皆**不修改 `readonly`**（TypeScript 的 `Partial` / `Required` 只改選用性修飾子）。

| 型別 | 指定鍵 K | 其餘鍵 (`keyof T \ K`) | 近似等價寫法 |
|---|---|---|---|
| `Pick<T, K>`（TS 內建） | 保留原屬性（必選／可選／唯讀不變） | **不存在（被移除）** | `{ [P in K]: T[P] }` |
| `ITSPickAndPartialOther<T, K>` | **不動**（信任來源的必選／可選／唯讀） | **存在且放寬為可選** | `Pick<T, K> & Partial<Omit<T, K>>` |
| `ITSPickPartialAndRequiredOther<T, K>` | **強制放寬為可選**（型別仍由來源推導） | **收緊為必選** | `Partial<Pick<T, K>> & Required<Omit<T, K>>` |

**方向對稱性**：兩支 ITS 工具的指定鍵與其餘鍵方向正好相反——`AndPartialOther` 指定鍵不動、其餘放寬；`PickPartialAndRequiredOther` 指定鍵放寬、其餘收緊。

**判斷口訣**：指定鍵要「不動」還是「放寬」？其餘鍵要「放寬」還是「收緊」？——兩個方向答完，三者只剩一個正確答案。

---

## 應用差異 (Application Differences)

### `Pick<T, K>` — 萃取子集，其餘不可見

- 型別可追溯性 (Type Traceability) 的標準手法：子集衍生、DTO、只描述消費鍵的契約。
- 下游存取非 K 鍵 → **編譯錯誤**（該鍵在型別上根本不存在）。
- 傳物件字面值且含非 K 鍵 → excess property check 報錯；傳變數則結構化型別寬進。
- **不適合「整份 opts 直傳」的參數位**：下游日後多讀一個選項，就必須改簽名把鍵加進 K。

### `ITSPickAndPartialOther<T, K>` — 指定鍵必備，其餘寬容 (參數收斂用)

- 下游宣告**真正消費的必備鍵**，且保留來源選用性語意（必選維持必選、可選維持可選）。
- 其餘鍵以可選形式**仍然可見**：來源新增選項時下游型別自動可得（可選）；升級為必備才加入 K；**呼叫端零改動**。
- 傳整份 `opts`（變數或物件字面值）皆通過——屬於來源的多餘鍵已宣告為可選，不觸發 excess property check；完全不存在的鍵仍報錯。
- 下游存取非指定鍵 → 編譯通過但需處理 `undefined`。
- 對應正文「參數收斂 (Parameter Convergence)」的 `mergeIgnoreFiles(opts)` 範例。

### `ITSPickPartialAndRequiredOther<T, K>` — 全部加嚴，少數豁免 (介面加嚴用)

- 全欄位必選的 runtime 介面，唯獨帶預設值／快照類的欄位可省略（有預設值的鍵列入 K）。
- 指定鍵**型別由來源推導、不手抄**——取代 `Omit<Required<T>, ...>` ＋ 手工補 `?` 的修補式寫法，杜絕 Type Drift。
- ⚠️ **誤用警戒**：若用在「指定鍵被無條件消費」的參數位，會把必填參數意外放寬（如 `cwd` 變可選）——K 的語意必須是「可豁免的鍵」。

---

## 選擇指引 (Selection Guide)

| 契約意圖 | 型別 |
|---|---|
| 「只要這些，其餘**不存在**」（子集萃取、欄位收窄） | `Pick<T, K>` |
| 「這些是**必備門檻**，其餘可有可無」（整份 opts 直傳、前向相容參數） | `ITSPickAndPartialOther<T, K>` |
| 「**全都要**，只有這幾把鍵可缺席」（全必填介面、少數豁免） | `ITSPickPartialAndRequiredOther<T, K>` |

---

## 技能既有 ts-type 引用索引 (Existing References Index)

| ts-type 型別 | 技能正文中的引用位置與用途 |
|---|---|
| `ITSPartialRecord` | 1.5 型別可追溯性：禁止鍵集合衍生（`Partial<Record<keyof S, never>>` 的 ts-type 等價） |
| `ITSTypeAndStringLiteral` | Enum 邊界互操作：對外 prop 型別接受 `` Enum \| `${Enum}` `` |
| `ITSKnownKeys` | 1.5 `as const satisfies` 段落：環境變數鍵清單宣告來源（`as const satisfies ITSKnownKeys<IEnv>[]`） |
| `ITSStringLiteralPrefixed` | 「推薦 ts-type」段落列舉之原語（樣板字串前綴收斂） |
| `ITSAnyOfUnion` | 「推薦 ts-type」段落列舉之原語（多條件聯集收斂） |
| `ITSStringLiteralPrefixedRecord` | Enum 遷移檢查清單：精確樣板字串的對照表 value 型別（避免標註 `string` 加寬字面值） |
| `ITSPickAndPartialOther` | 本技能「參數收斂 (Parameter Convergence)」：整份 `opts` 直傳的下游參數型別 |
| `ITSPickPartialAndRequiredOther` | 本技能「參數收斂 (Parameter Convergence)」的介面加嚴場景：指定鍵放寬、其餘必選 |

> 📌 `ITSPickAndPartialOther` 與 `ITSPickPartialAndRequiredOther` 係依既有使用案例之語意收錄；其在 `ts-type` 套件中的實際匯出名稱與簽章，以套件最新文件為準。
