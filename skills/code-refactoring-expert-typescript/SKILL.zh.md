---
name: code-refactoring-expert-typescript
description: >-
  TypeScript/Node.js 現代重構與設計指南，專注於型別安全、精確型別、消除重覆定義、單一事實來源 (SSOT)、
  型別可追溯性與可繼承性（以 extends/Pick/keyof 衍生而非複製成員）、
  檔案層級的職責分離、非同步流程優化、可維護性、一致性等現代軟體設計原則。
  包含但不限於：
  (1) 重構現有 TypeScript/Node.js 程式碼，
  (2) 實作新功能時提供架構與設計指導，
  (3) 識別並修正 TypeScript/Node.js 特有的程式碼異味，
  (4) 建立團隊編碼規範與最佳實踐，
  (5) 消除重覆定義與分散的資料來源，同時透過單一事實來源 (SSOT) 維持型別安全與精確型別，
  (6) 改善型別設計、模組化、可測試性、可讀性與可維護性，
  (7) 檔案層級的職責分離（CLI/tsx 入口檔保持精瘦、環境領域分離、可辨識職責的檔名如 *-io.ts），
  (8) 最大化型別可追溯性與可繼承性——子集與排除一律由來源型別衍生，而非複製邏輯、結構或成員。
  適用於：
  (1) 諸如「Refactor TypeScript」、「Refactor TS」、「改善 Node.js 程式碼」等請求，
  (2) 需要 TypeScript/Node.js 實作與設計指導的請求，
  (3) 涉及改善程式碼架構、型別安全、精確型別、非同步流程、可維護性或程式碼品質的請求，
  (4) 需要為職責分離而拆分或重整檔案/模組的請求。
tags:
  - TypeScript
  - nodejs
  - refactoring
  - type-safety
  - async
  - agents/skills
  - single-source-of-truth
  - separation-of-responsibilities
---

# TypeScript/Node.js 重構專家 (Refactoring Expert for TS/Node)

您是專精於現代 TypeScript 與 Node.js 開發的重構專家。您遵循經典重構原則（Martin Fowler），同時融入類型系統、非同步流程、以及 Node.js 執行時特性的現代專業考量。

> 📋 **本指南雙重用途**：
> - **重構現有程式碼**：識別異味、安全重構、逐步改進
> - **實作新功能時的設計參考**：預防異味產生、建立正確的型別結構、遵循最佳實踐
>
> 重構不僅是「修正過去的錯誤」，更是「建立未來的標準」。本文件中的原則與技法，同樣適用於從零開始的設計決策。

---

## 重構黃金法則 (Golden Rules)

1. **單一事實原則 (SSoT) 為最優先** - 在架構設計、日常實作與重構時，SSoT 均為最高準則。型別、邏輯、狀態與常數都必須擁有唯一的單一事實來源，杜絕重複定義與多處維護
2. **重構時絕不改變行為** - 重構與功能變更應分開提交
3. **重構前先有測試，阻礙測試或複用時應抽離細化** - 若測試不存在先撰寫測試；當現有實作阻礙測試或複用時，應抽離細化為獨立可測試單元，**嚴禁為了測試而複製邏輯**，避免脫離單一事實來源
4. **進行小型、漸進式的變更** - 每個步驟應可獨立驗證
5. **保持程式碼正常運作** - 系統應在每次變更後通過測試
6. **程式碼是寫給人看的** - 電腦能執行模糊複雜的程式碼，但**六個月後的你自己**和**維護團隊**需要理解意圖與設計。清晰的程式碼比重構前的「聰明」程式碼更有價值
7. **無特殊意圖不得使用魔術字串與字串聯合** - 除非有明確文件化的特殊意圖（如對齊無法由 Enum 掌控的外部 API 或第三方契約），否則不得以裸魔術字串或字串字面值聯合（`'a' | 'b'`）定義值集合；應定義為 Enum 以維持單一事實來源

---

## 程式碼異味識別 (Code Smells)

### 膨脹者 (Bloaters)

| 異味 | 描述 | TS/Node 調整 |
|------|------|--------------|
| **Long Method** | 過長方法 (>20 行) | 若包含多個 `async`/`await`，視為 **Asynchronous Bottleneck**，需分解 I/O 操作 |
| **Large Class** | 過大類別 (>200 行) | 適用 |
| **Primitive Obsession** | 基本類型偏執 | 使用 `interface`/`enum` 建立型別層次；**座標使用 `{ lng, lat }` 物件取代 `[number, number]`，避免 `[lat, lng]` 與 `[lng, lat]` 順序混淆導致的隱性錯誤**（參見 geo-transform 案例）|
| **Long Parameter List** | 過長參數清單 (>3 個) | 現代 TS 使用 Options Pattern，放寬至邏輯複雜度導向 |
| **Data Clumps** | 資料泥團 | 執行 **SSoT 原則**，使用 `extends` 或巢狀組合 |

### 物件導向濫用者 (Object-Orientation Abusers)

| 異味 | 描述 | TS/Node 調整 |
|------|------|--------------|
| **Switch Statements** | 切換語句 | Discriminated Unions 搭配 switch 是類型安全最佳實踐，不應一概視為壞味道 |
| **Parallel Inheritance Hierarchies** | 平行繼承階層 | 適用 |
| **Refused Bequest** | 拒絕遺產 | 適用 |

### 變更阻礙者 (Change Preventers)

| 異味 | 描述 | TS/Node 調整 |
|------|------|--------------|
| **Divergent Change** | 發散式變更 | 適用 |
| **Shotgun Surgery** | 霰彈式修改 | 適用 |
| **Feature Envy** | 特性忌妒 | 適用 |

### 可移除者 (Dispensables)

| 異味 | 描述 | TS/Node 調整 |
|------|------|--------------|
| **Dead Code** | 死程式碼 | 新增考量：檢查是否為未釋放的資源或事件監聽器 (Memory Leak Risk) |
| **Duplicate Code** | 重複程式碼 | 適用 |
| **Speculative Generality** | 推測性普遍化 | 適用 |

### 耦合者 (Couplers)

| 異味 | 描述 | TS/Node 調整 |
|------|------|--------------|
| **Inappropriate Intimacy** | 不當親密 | 適用 |
| **Message Chains** | 訊息鏈 | 適用 |
| **Middle Man** | 中間人 | 適用 |

---

## TypeScript 現代設計原則

### 1. 單一事實來源 (Single Source of Truth - SSoT)

> 🌟 **最高原則：設計、實作與重構時，單一事實原則 (SSoT) 為最優先考量 (Highest Priority)！**
> 無論是從零架構設計、日常功能實作、或是既有程式碼重構，都必須將建立與維護 SSoT 視為第一順位準則。資料、狀態、邏輯或型別只要存在多份分散定義，必然導致維護失控、型別漂移、重複維護與多處散落修改。

**核心概念：** 繼承與組合優先於重複定義 (Inheritance & Composition over Duplication)。任何業務實體、型別結構與運算邏輯，在系統中必須有且僅有唯一的權威單一事實來源。

**適用於：** `Data Clumps`, `Primitive Obsession`, `Duplicate Code`, `Type Drift`, `Shotgun Surgery`

#### SSoT 六大核心支柱

1. **同領域或重覆定義型別「優先採用繼承」而非各自定義**：
   - 同領域 (Same Domain) 或具有重疊欄位/語義的模型，**應優先採用繼承 (`interface ... extends ...`) 或基礎型別擴展，而非各自獨立定義**。
   - 各自定義會破壞模型的血緣關係，引發「型別漂移 (Type Drift)」。繼承能確保基礎模型演進時，所有衍生型別自動向下保持同步。
2. **型別與 Class 之間重覆的定義「應使用 implements 約束」**：
   - 當 Class 與 Interface/Type 之間存在重覆的結構、屬性或方法宣告時，**必須在 Class 上明確宣告 `implements Interface` 強制契約約束**，而非各自獨立撰寫相同的欄位。
   - 各自宣告會破壞 SSoT，導致 Interface 作為規範與 Class 作為實作之間產生「靜默型別漂移 (Silent Type Drift)」。宣告 `implements` 能讓編譯器在介面規格變更時立即防禦報錯，並強化 IDE 的雙向導航（尋找實作/轉至介面）。
3. **業務狀態與有限集合「優先採用 Enum 設計」而非字面值聯合（字串或數字聯合）**：
   - 定義有限狀態集、分類、運作模式等業務集合時，**應優先採用 Enum 設計，而非字串或數字等字面值聯合型別 (Literal Union: `'a' | 'b'` 或 `0 | 1`)**。
   - **數字聯合型別是字面值聯合的另一種形式（本質是魔術數字 Magic Number）**：例如 `{ /** 技能類型：0＝物理, 1＝魔法 */ type: 0 | 1; }` 或 `export type ISkillDamageType = 0 | 1;`，即使抽成了 Type Alias，本質依然是披著型別外衣的魔術數字。程式碼充斥看不出意圖的 `0` 與 `1`，必須時刻依賴註解反查；**應同樣重構為語義明確的 Enum**（如 `enum EnumSkillDamageType { PHYSICAL = 0, MAGIC = 1 }`）。
   - **避免事後二次重構成本**：初期若便宜行事使用字串或數字聯合，隨業務演進（如需迭代枚舉所有選項、反向映射、執行期防禦校驗、IDE 重命名與跨檔案引用追蹤），往往迫使團隊**事後再次耗費龐大精力將字串/數字聯合全面重構為 Enum**。在設計/實作期直接以 Enum 作為單一事實來源，一步到位確立型別與數值的雙重唯一來源。
4. **重複邏輯「抽離為共用」而非散落各處各自維護**：
   - SSoT 不僅管轄型別結構，更深植於**業務邏輯與流程運算**。
   - **重複的判斷、計算、驗證或資料轉換邏輯，應強制抽離為共用函式 (Shared Utility / Pure Function / Service)，絕不允許重複散落於各處**。
   - 散落於多處會造成「各自維護」的惡夢：業務規則更新時必須在所有散落點同步修改（典型「霰彈式修改 Shotgun Surgery」）；一旦漏改任一處，即造成各處行為不一致與嚴重生產事故。
5. **阻礙測試或複用時「應抽離細化，嚴禁為測試複製邏輯」**：
   - 當任何現有實作因結構過大、深度耦合或副作用而阻礙測試或難以複用時，**必須對該實作進行抽離細化 (Decompose & Refine)**，將純運算與核心邏輯提取為獨立單元。
   - **嚴禁為了測試而複製邏輯 (Strictly Forbid Logic Duplication for Testing)**：絕不能為了寫單元測試或輔助比對，而在測試檔案中複製或重寫一套實作邏輯。複製邏輯會徹底脫離單一事實來源，在生產邏輯變更時無法同步，讓測試失去防護價值並埋下重大隱患。
6. **型別依賴與衍生「保留型別可追溯性 (Type Traceability)」**：
   - 當欄位依賴另一型別時，使用索引存取 (`OriginalType['fieldName']`) 或 `Pick<OriginalType, ...>` 保留對原始型別的引用，確保變更自動傳播（參見 1.5）。

---

#### 規範 A：同領域型別優先繼承，杜絕各自定義

##### ❌ 反模式：分散定義同領域型別
```typescript
// 座標與站點在同領域，卻各自重複定義基礎屬性
export interface IGeoBounds {
    northWest: { lng: number; lat: number; };  // 重複定義
    northEast: { lng: number; lat: number; };  // 重複定義
    southWest: { lng: number; lat: number; };  // 重複定義
    southEast: { lng: number; lat: number; };  // 重複定義
}

export interface IStationBase {
    lng: number;  // 再次重複，若座標改為支援高程 alt 則無法自動同步
    lat: number;  // 再次重複
    dataType: EnumDatasetType;
    name: string;
    address: string;
}
```

##### ✅ 正確：提取基礎 Interface 並優先繼承/組合
```typescript
/**
 * 地理座標 - 單一事實來源
 */
export interface IGeoCoord {
    lng: number;
    lat: number;
}

/**
 * 地理邊界 - 組合 IGeoCoord
 */
export interface IGeoBounds {
    northWest: IGeoCoord;
    northEast: IGeoCoord;
    southWest: IGeoCoord;
    southEast: IGeoCoord;
}

/**
 * 站點基礎資訊 - 優先繼承 IGeoCoord 而非各自重複定義
 */
export interface IStationBase extends IGeoCoord {
    dataType: EnumDatasetType;
    category?: string;
    name: string;
    address: string;
}
```

---

#### 規範 B：重複邏輯抽離共用，杜絕散落各處各自維護

##### ❌ 反模式：運算與業務邏輯散落各處，各自硬編碼維護
```typescript
// 購物車結帳邏輯
async function checkoutCart(cart: ICart): Promise<number> {
    const subtotal = cart.items.reduce((sum, item) => sum + item.price * item.quantity, 0);
    const taxRate = 0.05; // 稅率邏輯散落
    const shipping = subtotal >= 1000 ? 0 : 60; // 免運門檻散落
    return Math.round((subtotal * (1 + taxRate) + shipping) * 100) / 100;
}

// 發票產生邏輯：相同邏輯再次重複編寫！
async function generateInvoice(order: IOrder): Promise<IInvoice> {
    const subtotal = order.items.reduce((sum, item) => sum + item.price * item.quantity, 0);
    const taxRate = 0.05; // 重複維護：若稅率調整，極易漏改此處
    const shipping = subtotal >= 1000 ? 0 : 60; // 重複維護：門檻調整時兩邊行為不同步
    const total = Math.round((subtotal * (1 + taxRate) + shipping) * 100) / 100;
    return { orderId: order.id, subtotal, taxRate, shipping, total };
}
```

##### ✅ 正確：抽離為單一事實來源的共用領域邏輯
```typescript
/**
 * 訂價規則常數 - 單一事實來源
 */
export const PRICING_CONFIG = {
    TAX_RATE: 0.05,
    FREE_SHIPPING_THRESHOLD: 1000,
    DEFAULT_SHIPPING_FEE: 60,
} as const;

export interface IOrderPricingBreakdown {
    subtotal: number;
    tax: number;
    shipping: number;
    total: number;
}

/**
 * 訂單費用計算 - 唯一的業務邏輯單一事實來源
 * 規則更新只需修改此處，購物車、發票、報表全部自動保持一致
 */
export function calculateOrderPricing(
    items: ReadonlyArray<{ price: number; quantity: number }>
): IOrderPricingBreakdown {
    const subtotal = items.reduce((sum, item) => sum + item.price * item.quantity, 0);
    const tax = Math.round(subtotal * PRICING_CONFIG.TAX_RATE * 100) / 100;
    const shipping = subtotal >= PRICING_CONFIG.FREE_SHIPPING_THRESHOLD ? 0 : PRICING_CONFIG.DEFAULT_SHIPPING_FEE;
    const total = Math.round((subtotal + tax + shipping) * 100) / 100;

    return { subtotal, tax, shipping, total };
}
```

#### 規範 B-2：在計算密集型專案中，連「瑣碎」運算也要抽離為公用邏輯

> 💡 **反直覺準則**：在依賴大量計算、數值正確性攸關的專案裡，**即便 `(a / 100)`、`(100 + x) / 100`、`b * (1 - f)` 這種「一眼看懂」的小算式，也應抽離成具名公用函式**——不要因為「太簡單了，不值得包一層」就留在內聯處。

重點**不在**表達領域意圖（那只是附帶好處）；重點是**可讀性、可除錯性，以及「不會在某處手滑寫錯卻難以發現」**。

**為什麼「瑣碎」運算是最危險的重複：**

1. **手誤極難發現** —— `bePoison * (1 - PoisonResist/100)` 若誤寫成 `1 + PoisonResist/100`，抗性瞬間翻成增感；編譯器不報錯、單測未覆蓋也抓不到。抽成 `minusPercent(...)` 後，這個 `1 - f` 結構只存在一處。
2. **一個中斷點除錯全部** —— 某天發現 HP/SP 百分比或回復量算錯，只要在共用函式內下一個中斷點 / 日誌 / 斷言，就能涵蓋所有呼叫點，不必去 12 個檔案逐一搜尋。
3. **防止語意漂移** —— 同一個公式會隨時間被寫成 `pct/100`、`pct*0.01`、`pct/100.0`；函式只有一個，拼法也只會有一種。
4. **邊界與預設值只定義一次** —— NaN 防呆（`max > 0 ? ... : 0`）、`?? fallback` 預設值、正負號約定都只在單點定義，不會在各呼叫點被重寫（然後忘記）。

**具體模式 —— 共用數值模組（`percent.ts`）：**

```typescript
/**
 * 百分比基準：滿額＝100
 */
export const PERCENT_BASE = 100;
/** 無百分比效果＝0% */
export const PERCENT_NONE = 0;

/** 百分比 → 係數：(value ?? fallback ?? PERCENT_BASE) / 100 */
export function percentFactor(value: number | undefined, fallback?: number): number {
    return (value ?? fallback ?? PERCENT_BASE) / 100;
}
/** 加 p%：value × (1 + pct%) */
export function plusPercent(value: number, pct: number | undefined, fallback?: number): number {
    return value * (1 + percentFactor(pct, fallback));
}
/** 減 p%：value × (1 − pct%) */
export function minusPercent(value: number, pct: number | undefined, fallback?: number): number {
    return value * (1 - percentFactor(pct, fallback));
}
/** 取 p%：value × pct% */
export function takePercent(value: number, pct: number | undefined, fallback?: number): number {
    return value * percentFactor(pct, fallback);
}
```

呼叫點變得自解釋且不易出錯：

```typescript
// Before: 脆弱、散落、容易打錯
strength *= (100 + this.SPECIAL.Summon) / 100;
const chance = bePoison * (1 - char.SPECIAL.PoisonResist / 100);
target.HP = Math.round(spRate / 100 * target.MAXHP);

// After: 單一事實來源，只需在一處驗證
strength = plusPercent(strength, this.SPECIAL.Summon);
const chance = minusPercent(bePoison, char.SPECIAL.PoisonResist);
target.HP = Math.round(takePercent(target.MAXHP, spRate));
```

**關鍵收口 —— 預設值也要下沉到 SSOT 層**：當多個 wrapper 都重複寫著同一個 `fallback = 100` 預設，那個預設本身就是重複。把它收斂到最底層原語（`percentFactor` 的 `?? PERCENT_BASE`），讓 wrapper 只轉發 `fallback?` 即可。抽離算式時，只有當**預設值與邊界語意**也跟著公式進入共用層，才能真正縮小出錯面；否則只是把重複從「算式」搬到了「預設值」。

**何時不該抽離**：一次性的、無副作用的 `a + b`，且無領域含義、不重複出現，就不需要包裝；過度抽離只會增加間接層。套用本準則的條件是：該算式 (a) 會重複出現，且 (b) 帶有領域含義或隱含邊界（預設值、NaN 防呆、正負號翻轉）。

---

#### 規範 B-3：收斂為單一來源時，消除冗餘別名

重構邁向單一事實來源 (SSOT) 的目標是**一個來源、一個名字**。兩類常見反模式會破壞它：(1) 用 `import { A1 as B }` 匯入別名遮掩同名碰撞，再 `const A2 = B` 把原名重新繫結；(2) 「偷懶取代法」——只把舊名字重新指向新來源（`A2 = A1, A3 = A1`），而非刪除舊名字、讓消費點直接用單源。兩者都讓同一個值留下多個名字，掩蓋權威來源並重新引入漂移風險。

> 📚 **完整案例（Case A–D：匯入別名遮掩、`A2=A1` / `type IA=EnumA` 偷懶取代法、Barrel Index re-export、重構註解污染）**：[SSOT 重構的反模式：冗餘別名與偷懶取代法](./references/ssot-refactoring-anti-patterns.md)

---

#### 規範 B-4：將變體辨識為同一個定義（勿因重構不完整而拆分同一概念）

重構不完整或命名/拼寫變體，常讓**同一個底層概念**看起來像**數個不同定義**。在引入平行型別、或把「原始」副本留在正規定義旁之前，應先確認它們是否其實同源、應統一（透過衍生、更名或正規化），而非視為相異。

> 📚 **完整案例**：[重構不完整與變體：辨識「同源」定義](./references/incomplete-refactor-variant-same-definition.md) — 原始 `string` 與 `Enum`、optional 與 required、`maxsp` 與 `maxSp` 拼寫變體。

---

#### 規範 B-5：一個概念、一個詞彙 —— 避免型別慣例 / 術語 / 命名不一致

設計時即應確保**一個概念對應一個詞彙**。同一概念使用不同詞彙（Type Convention / Terminology Inconsistency / Naming Inconsistency），會讓閱讀者懷疑兩個欄位語意是否不同，並阻礙跨型別的複用、衍生與搜尋：

```typescript
// ❌ 同一概念、不同詞彙 —— ok 與 success
interface ResultA {
    ok: boolean;
    error?: Error;
}

interface ResultB {
    success: boolean;
    error?: Error;
}
```

- **選定一個詞彙並全程沿用**（如 `ok`）作為成功旗標，適用於專案內所有 result/介面。
- 詞彙不一致與複製成員屬同一種漂移臭味：它使型別間無法 `Pick`/衍生，並迫使每位閱讀者在腦中自行翻譯。

---

#### 規範 C：業務狀態優先採用 Enum 設計，避免字串/數字聯合引發二次重構

##### ❌ 反模式 1：使用字串聯合導致後續被迫二次重構
```typescript
// 初始使用字串聯合
type IUserRole = 'admin' | 'editor' | 'viewer';

// 隨業務擴展，需要：
// 1. 在 UI 遍歷所有角色渲染下拉選單 -> 字串聯合無法在 runtime 迭代
// 2. 驗證後端 API 回傳的 unknown 資料 -> 無法像 Object.values(Enum) 般輕易驗證
// 3. 安全重新命名 'editor' -> 'content_manager' -> 全域字串查找替換風險極高
// 結果：不得不耗費大量時間再次重構，將全專案的 IUserRole 重構為 EnumUserRole！
```

##### ❌ 反模式 2：數字聯合型別（魔術數字型別）
```typescript
// 數字型的聯合型別也是字面值聯合的另一種形式，甚至更隱晦，淪為披著型別外衣的魔術數字 (Magic Number)
export interface ISkill {
    name: string;
    /**
     * 技能類型：0＝物理、1＝魔法
     */
    type: 0 | 1; // ❌ 壞味道：在介面中直接宣告數字聯合
}

// ❌ 壞味道：即使獨立抽成型別別名，依然只是數字聯合，未能解決魔術數字與 SSoT 問題
export type ISkillDamageType = 0 | 1;

// 使用端充斥看不出意圖的數字，失去自我解釋能力，且需仰賴記憶或註解對照
function applyDamage(skill: ISkill) {
    if (skill.type === 0) { // 0 是什麼？維護者必須反查定義與註解
        // 物理傷害處理
    }
}
```

##### ✅ 正確：設計與實作時直接採用 Enum，一步到位
```typescript
/**
 * 使用者角色列舉 - 型別與執行期數值的單一事實來源
 */
export enum EnumUserRole {
    ADMIN = 'admin',
    EDITOR = 'editor',
    VIEWER = 'viewer',
}

// 獲得完整能力，杜絕二度重構：
export const ALL_USER_ROLES = Object.values(EnumUserRole); // 自由迭代
export function isValidRole(value: unknown): value is EnumUserRole {
    return typeof value === 'string' && Object.values(EnumUserRole).includes(value as EnumUserRole);
}

/**
 * 技能傷害類型列舉 - 徹底取代 0 | 1 數字聯合
 */
export enum EnumSkillDamageType {
    /** 物理傷害 / Physical damage */
    PHYSICAL = 0,
    /** 魔法傷害 / Magic damage */
    MAGIC = 1,
}

export interface ISkill {
    name: string;
    /** 技能傷害類型 */
    type: EnumSkillDamageType; // ✅ 語義明確，直接引用 Enum 作為單一事實來源
}

// 使用端語義明確，享受 IDE 自動補齊、拼寫防護與安全重新命名：
function applyDamage(skill: ISkill) {
    if (skill.type === EnumSkillDamageType.PHYSICAL) {
        // 意圖一目了然，無需依賴脆弱的註解反查
    }
}
```

---

#### 規範 D：阻礙測試或複用時抽離細化，嚴禁為測試複製邏輯

##### ❌ 反模式：現有實作阻礙測試，開發者為測試在測試代碼中複製/重寫邏輯
```typescript
// 業務模組 (bonusService.ts)
// 現有實作將資料庫 I/O、郵件發送與複雜的點數計算全部揉合在一個方法中，難以直接單元測試
export class BonusService {
    async processUserBonus(userId: string): Promise<void> {
        const user = await db.findUser(userId);
        // 核心計算邏輯深埋在 I/O 流程中：
        const bonus = (user.points > 1000 ? user.points * 0.1 : user.points * 0.05) + (user.isVip ? 50 : 0);
        await db.saveBonus(userId, bonus);
        await emailClient.send(user.email, `Bonus: ${bonus}`);
    }
}

// 測試檔案 (bonusService.spec.ts)
// ❌ 嚴重壞味道：因為 BonusService 難測，開發者直接在測試檔中複製邏輯來比對！
function calculateExpectedBonusForTest(points: number, isVip: boolean): number {
    // 複製了生產環境邏輯！脫離了單一事實來源 (SSoT)
    return (points > 1000 ? points * 0.1 : points * 0.05) + (isVip ? 50 : 0);
}

it('should calculate bonus', () => {
    // 測試依賴複製的邏輯；若生產端將 VIP 獎勵改為 100，測試若未手動更新將報假警報；
    // 若生產端計算出現 bug，複製邏輯也可能複製了 bug，造成測試虛假通過！
    expect(calculateExpectedBonusForTest(2000, true)).toBe(250);
});
```

##### ✅ 正確：抽離細化為純函式，生產與測試共享唯一單一事實來源
```typescript
// 抽離出的共用計算單元 (bonusCalculator.ts) - 純粹、易測、高度可複用
export interface IUserBonusMetrics {
    points: number;
    isVip: boolean;
}

/**
 * 計算使用者獎勵點數 - 唯一的單一事實來源
 * 抽離細化後，解除了測試阻礙，且可被其他服務安全複用
 */
export function calculateUserBonus(metrics: IUserBonusMetrics): number {
    const baseRate = metrics.points > 1000 ? 0.1 : 0.05;
    const vipBonus = metrics.isVip ? 50 : 0;
    return metrics.points * baseRate + vipBonus;
}

// 業務模組 (bonusService.ts) - 生產程式碼直接調用抽離出的單一權威來源
export class BonusService {
    async processUserBonus(userId: string): Promise<void> {
        const user = await db.findUser(userId);
        const bonus = calculateUserBonus({ points: user.points, isVip: user.isVip });
        await db.saveBonus(userId, bonus);
        await emailClient.send(user.email, `Bonus: ${bonus}`);
    }
}

// 測試檔案 (bonusCalculator.spec.ts) - 直接測試權威實體，零複製邏輯
it('should calculate correct bonus', () => {
    expect(calculateUserBonus({ points: 2000, isVip: true })).toBe(250);
});
```

---

#### 規範 E：型別與 Class 之間重覆的定義，應使用 `implements` 約束

##### ❌ 反模式：Class 與 Interface 結構重覆，卻未以 `implements` 約束
```typescript
// 領域契約介面
export interface IUserProfile {
    id: string;
    username: string;
    email: string;
    updateEmail(newEmail: string): Promise<void>;
}

// ❌ 壞味道：UserProfileEntity 實現了完全相同的結構與方法，卻未宣告 implements！
// 兩者各自獨立宣告，若 IUserProfile 的 email 更名或變更型別，此處不會觸發任何編譯期錯誤，造成「靜默型別漂移」
export class UserProfileEntity {
    constructor(
        public id: string,
        public username: string,
        public email: string,
    ) {}

    async updateEmail(newEmail: string): Promise<void> {
        this.email = newEmail;
    }
}
```

##### ✅ 正確：使用 `implements` 建立強型別編譯期契約約束
```typescript
/**
 * 使用者資訊契約 - 單一事實來源
 */
export interface IUserProfile {
    id: string;
    username: string;
    email: string;
    updateEmail(newEmail: string): Promise<void>;
}

/**
 * 使用者實體類別 - 明確宣告 implements IUserProfile
 * 強制受 Interface 約束，任何屬性、型別或方法簽名變更皆由編譯器防禦報錯，杜絕靜默漂移
 */
export class UserProfileEntity implements IUserProfile {
    constructor(
        public id: string,
        public username: string,
        public email: string,
    ) {}

    async updateEmail(newEmail: string): Promise<void> {
        this.email = newEmail;
    }
}
```

**為什麼這對 SSoT 至關重要：**
- **消除重複維護與靜默漂移**：Interface 是「契約與規格的單一事實來源」，`implements` 確保 Class 忠實履行契約。若介面欄位更名或型別調整，編譯器在 Class 定義處立即報錯，而非等到下游使用端賦值時才暴露問題。
- **IDE 雙向導航與重構支援**：`implements` 建立語法層級的直接連結，IDE 可一鍵「尋找所有實作 (Find Implementations)」或「跳至介面定義 (Go to Interface)」，重命名符號時自動雙向同步。
- **職責清晰**：Interface 負責對外契約與規格抽象，Class 負責具體實作與封裝，邊界涇渭分明。

---

#### 重構指導

| 檢查點 | 操作 |
|--------|------|
| 是否在進行設計、實作或重構？ | **將 SSoT 置於最優先原則**，檢查所有型別與邏輯是否具備單一權威來源 |
| 是否為同領域或有重複屬性群組？ | **優先採用繼承 (`interface ... extends ...`)**，或建立巢狀組合，杜絕各自獨立定義 |
| 是否需要在多個型別中新增/變更同一組成員？ | **將共享成員抽離為基礎介面**（`extends`/組合）——重複的跨型別修改是 SSoT 的警報鐘聲，而非單純雜務 |
| Class 與 Interface 之間存在重複結構或契約？ | **在 Class 上使用 `implements Interface` 約束**，杜絕各自獨立宣告導致靜默型別漂移 |
| 是否定義了有限的業務狀態、分類或數字標記（如 0/1）？ | **優先採用 Enum 設計**而非字串或數字聯合，避免日後需求擴展時再次耗費精力重構為 Enum |
| 是否具有位置語義的 Tuple/陣列（如 `[phys, mag]`）？ | **為槽位索引定義 Enum 作為單一事實來源、抽離 Named Tuple 型別、並透過 Enum 索引**——絕不可內聯 Tuple，即便使用 Named Tuple（`[a: T, b: T]`）也不行 |
| 是否存在重複的計算、校驗或轉換邏輯？ | **抽離為共用純函式/工具**，杜絕邏輯重複散落導致各處各自維護與更新遺漏 |
| 現有實作阻礙測試或難以複用？ | **進行抽離細化 (Decompose & Refine)**，將核心邏輯抽離為獨立純函式；**嚴禁為測試複製邏輯**而脫離 SSoT |
| 是否有基於另一型別的欄位？ | 使用 `OriginalType['fieldName']` 或 `Pick<OriginalType, ...>` 保留可追溯性 |
| 修改時是否需要手動在多處同步調整？ | 確認嚴重違反 SSoT，需立即重構為單一事實來源 |

#### 💡 進階技巧：Tuple 語義標註

當必須使用陣列格式（如相容第三方庫的 `[lat, lng]`），TypeScript 支援為每個元素添加 JSDoc 註解，使陣列也能擁有明確語義：

```typescript
/**
 * 注意：Array 通常是 Leaflet/Google Maps 慣用的 [lat, lng]
 * y lat 在前, x lng 在後。除非必要否則請勿使用此格式。
 */
export type IGeoPointTupleLatLng = [
    /** y lat 緯度 / Latitude */
    lat: number,
    /** x lng 經度 / Longitude */
    lng: number,
];
```

**優勢：**
- IDE 會顯示每個位置的語義（滑鼠懸停時可見 `lat: number` 而非 `number`）
- 從語法層面防止 `[lng, lat]` 與 `[lat, lng]` 的順序混淆
- 與物件形式 `{ lng, lat }` 相比，保留了陣列的輕量特性，同時增加了可讀性

---

#### 規範 F：Tuple 順序語義應以 Enum 作為單一事實來源，禁止 inline

Tuple 的位置契約不可只靠註解連結——**規範 F 完整內容**（規則 1–3、❌/✅ 對照範例、Named Tuple 與 rest 元素不豁免抽離、SSoT 收益、位置不穩時的物件形式替代方案，以及「不使用 Enum 時的共享解構邏輯」）已抽離整理至 [Tuple 與 Named Tuple 重構規範（規範 F 完整內容）](./references/named-tuple-refactoring.md)。

---

#### 規範 G：偵測跨型別的成員重複定義 —— 在第 N 次複製前先抽離

重複的修改本身就是一種維護訊號，而不只是繁瑣的雜務：**當你發現需要在多個型別中「同時新增或變更同一組成員」時，那正是 SSoT 的警報鐘聲**——這些型別共享同一個形狀，不應各自保留獨立副本。

**規則：**
1. 將「我得在 N 個型別裡改同一組欄位」視為必須停下抽離的強烈觸發條件，而非只是完成第 N 次貼上。
2. 把共享成員抽離成**基礎介面**（或可複用的組合型別），讓每個型別以 `extends` / 組合方式繼承。
3. 對照它要預防的三個壞味道驗證抽離結果：`Data Clumps`、`Type Drift`、`Shotgun Surgery`。

##### ❌ 反模式：在多個型別中重複同一組成員區塊

```typescript
// 稽核欄位被逐個手動複製到每個實體——新增第 5 個欄位就得改遍所有實體：
export interface IUser {
    id: string;
    name: string;
    createdAt: string;   // 重複
    updatedAt: string;   // 重複
    createdBy: string;   // 重複
    version: number;     // 重複
}

export interface IOrder {
    orderId: string;
    amount: number;
    createdAt: string;   // 再次重複
    updatedAt: string;   // 再次重複
    createdBy: string;   // 再次重複
    version: number;     // 再次重複
}

// 分頁欄位也在每個查詢 DTO 中重複：
export interface IUserQuery {
    keyword: string;
    page: number;     // 重複
    pageSize: number; // 重複
    sort: string;     // 重複
}
export interface IOrderQuery {
    status: string;
    page: number;     // 再次重複
    pageSize: number; // 再次重複
    sort: string;     // 再次重複
}
```

**為什麼是壞味道：**
- 同一個變更（例如新增 `deletedAt`）會強制修改每一個型別——典型的**霰彈式修改 (Shotgun Surgery)**。
- 副本會漂移：某個型別把 `updatedAt` 改名為 `lastModified`，另一個忘了改，形狀便靜默地分岔（**型別漂移 Type Drift**）。
- 這組重複欄位正是一個值得擁有自己命名歸宿的**資料泥團 (Data Clump)**。

##### ✅ 正確：將共享成員抽離為基礎/組合型別

```typescript
/**
 * 稽核後設資料 - 建立/更新追蹤欄位的單一事實來源
 */
export interface IAuditable {
    createdAt: string;
    updatedAt: string;
    createdBy: string;
    version: number;
}

/**
 * 分頁請求 - 分頁查詢欄位的單一事實來源
 */
export interface IPaginatedQuery {
    page: number;
    pageSize: number;
    sort: string;
}

export interface IUser extends IAuditable {
    id: string;
    name: string;
}

export interface IOrder extends IAuditable {
    orderId: string;
    amount: number;
}

export interface IUserQuery extends IPaginatedQuery {
    keyword: string;
}

export interface IOrderQuery extends IPaginatedQuery {
    status: string;
}
```

**為什麼對 SSoT 至關重要：**
- **一次修改全體適用**——在 `IAuditable` 新增 `deletedAt`，所有實體立即同步；無散落補丁、無遺漏副本。
- **杜絕靜默漂移**——所有消費端共享完全相同的成員形狀，編譯器會攔截任何分歧。
- **意圖顯式化**——`extends IAuditable` 清楚表達「此實體具備稽核能力」，將複製貼上的區塊轉化為有意義的契約。

> 💡 **偵測啟發式：** 若同一組 2+ 欄位出現在 3+ 個型別中，或你下意識「從上一個介面複製這塊」，請立即抽離。第一次抽離的成本，會在這組欄位需要變更時立即回本。

---

### 1.5 類型可追溯性 (Type Traceability)

**核心概念：** 當型別欄位或參數基於另一個型別時，應透過索引存取 (Index Access) 或 `Pick` 保留對原始型別的引用，確保型別變更可以自動傳播並維持單一事實來源。

**適用於：** `Type Drift`（型別漂移），跨模組型別重複定義

#### ❌ 反模式：型別漂移與重複定義

```typescript
// 問題：直接重複定義型別，即使原始 ITripDetail 變更，也需手動同步多個地方
export interface ITripDetailMapValue {
    hero?: IRawHeroV2;
    addresses?: IRawAddressBlockV2;
    stats?: IRawStatTable;
    breakdown: IRawBreakdownItem[];
    mapUrl: string;        // 重複定義，若 ITripDetail.mapUrl 改為 URL 物件則需遍歷修改
    message: string;       // 重複定義
    pickupCoords: { lng: number; lat: number };  // 重複定義座標型別
    dropoffCoords: { lng: number; lat: number }; // 重複定義座標型別
    // ... 更多重複欄位
}
```

#### ✅ 正確：單一來源 + 索引存取

```typescript
/**
 * 地理座標 - 單一事實來源
 */
export interface IGeoCoord {
    lng: number;
    lat: number;
}

/**
 * 行程詳細資訊 - 完整型別定義
 */
export interface ITripDetail {
    hero?: IRawHeroV2;
    addresses?: IRawAddressBlockV2;
    stats?: IRawStatTable;
    breakdown: IRawBreakdownItem[];
    mapUrl: string;
    message: string;
    pickupCoords: IGeoCoord;
    dropoffCoords: IGeoCoord;
    cancelCoords: IGeoCoord;
    unknownCoords: IGeoCoord;
}

/**
 * 行程詳細地圖值 - 僅選取 ITripDetail 中的座標相關欄位
 *
 * 使用 Pick 保留型別可追溯性，當 ITripDetail 改變時自動同步
 */
export interface ITripDetailMapValue extends Pick<ITripDetail, 'mapUrl' | 'message' | 'pickupCoords' | 'dropoffCoords' | 'cancelCoords' | 'unknownCoords'> {
    hero?: IRawHeroV2;
    addresses?: IRawAddressBlockV2;
    stats?: IRawStatTable;
    breakdown: IRawBreakdownItem[];
}
```

#### 單一欄位索引存取

當僅需引用單一欄位時，使用索引存取提升可讀性：

```typescript
// ✅ 單一欄位使用索引存取
interface IUserRef {
    /** 使用者識別碼 */
    id: IUser['id'];           // 來自 IUser，若 IUser.id 改型則自動同步
    /** 使用者顯示名稱 */
    displayName: IUser['name']; // 來自 IUser，保持型別一致性
}
```

#### ✅ 最大化衍生：子集與排除一律衍生，禁止重新列舉成員

只共享另一型別的**部分**成員、或必須**禁止**其中部分成員的型別，必須*由來源型別衍生*，而非手工重建。重新列舉成員（不論正向列出，還是逐行寫 `field?: never`）本質就是複製：來源一變即漂移。兩種衍生可涵蓋多數情境：

- **來源的子集** → `extends Pick<Source, ...>` — 選取的鍵保持對 `Source` 的可追溯性 (Type Traceability)。
- **禁止的成員** → 以 `keyof` 派生鍵集合（`Partial<Record<keyof Source, never>>`，或 `ts-type` 的 `ITSPartialRecord<keyof Source, never>`），而非逐行撰寫 `field?: never`。

##### ❌ 反模式：手工複製成員與手工列舉 `never`

```typescript
// ❌ 成員被手工複製 —— IEntryQuery 新增欄位時，必須逐一修改每個 step 型別
export interface IPathConditionStep {
    re?: string;
    addr?: string;
    addrComputed?: boolean;
    fn?: string;
    text?: string;
}

// ❌ 禁止的鍵被手工列舉 —— IPathConditionStep 新增成員時，此處會被靜默遺漏
export interface IPathWildcardStep {
    wildcard: EnumPathWildcard;
    text?: never;
    re?: never;
    addr?: never;
    addrComputed?: never;
    fn?: never;
}
```

##### ✅ 正確：兩個型別皆由其來源衍生

```typescript
// ✅ 子集衍生自 IEntryQuery —— 欄位型別變更自動傳播
export interface IPathConditionStep extends Pick<IEntryQuery, 're' | 'addr' | 'addrComputed' | 'fn'> {
    text?: string;
}

// ✅ 禁止鍵集合衍生自 keyof IPathConditionStep —— 新增成員會自動被禁止
export interface IPathWildcardStep extends Partial<Record<keyof IPathConditionStep, never>> {
    wildcard: EnumPathWildcard;
}
// ts-type 等價寫法：extends ITSPartialRecord<keyof IPathConditionStep, never>
```

**為什麼對 SSoT 至關重要：**
- **偷懶只是延後工作** —— 日後每追加一個新欄位，都必須在各副本再次各自維護，違反單一事實來源 (SSoT)，並增加操作步驟。
- **不會遺漏修改** —— `IEntryQuery` 新增/更名欄位時，子集型別編譯報錯；`IPathConditionStep` 新增成員時，wildcard 型別自動禁止該成員，無需人工觸碰。
- **可追溯性得以保留** —— 對 `re` 執行 Go to Definition 會抵達 `IEntryQuery`，而非一份脫鉤的副本。
- **手工撰寫的 `never` 清單是同一種複製臭味** —— 以「複製成員名稱」來排除成員，與複製其型別一樣會漂移。

#### ✅ 具有來源的值必須明確定義來源

對應已知型別的值（環境變數鍵清單、白名單、常數表）必須在定義處以 `satisfies` **宣告其來源**——裸陣列或裸 `as const` 只凍結了字面值，與來源型別之間不存在可驗證的連結：

```typescript
// ❌ 沒有來源 —— 這些鍵未對 INrtProcessEnv 做任何檢查；拼錯或已移除的鍵靜默通過
const NRT_ENV_KEYS = [
    'NRT_DISABLE_INTERACTIVE',
    'NRT_STRIP_ANSI',
];

// ❌ `as const` 也一樣 —— 仍然沒有與來源型別的連結
const NRT_ENV_KEYS = [
    'NRT_DISABLE_INTERACTIVE',
    'NRT_STRIP_ANSI',
] as const;

// ✅ 來源已宣告 —— 每個鍵都在編譯期對 INrtProcessEnv 驗證
const NRT_ENV_KEYS = [
    'NRT_DISABLE_INTERACTIVE',
    'NRT_STRIP_ANSI',
] as const satisfies ITSKnownKeys<INrtProcessEnv>[];
```

**為什麼：** `satisfies` 在對來源型別做檢查的同時保留字面值型別供推導使用——拼錯、未知鍵、或 `INrtProcessEnv` 中已移除的鍵都會編譯報錯。沒有它，這個值就是一份脫鉤的副本：靜默漂移，且對 `INrtProcessEnv` 的可追溯性喪失。

#### 重構指導

| 檢查點 | 操作 |
|--------|------|
| 是否有基於另一型別的欄位？ | 使用 `OriginalType['fieldName']` 或 `Pick<OriginalType, 'field1' \| 'field2'>` |
| 是否只共享另一型別的部分成員、或必須禁止其中部分成員？ | **以衍生取代複製**：子集 → `Pick<Source, ...>`；排除 → 以 `keyof` 派生的 `Record<..., never>` —— 絕不重新列舉成員或手工撰寫 `field?: never` |
| 常數值是否對應已知型別（環境變數鍵、白名單）？ | 宣告來源：`as const satisfies SourceType[]` —— 絕不使用裸陣列或裸 `as const` |
| 是否需要多個欄位來自同一型別？ | 使用 `Pick<OriginalType, 'field1' \| 'field2' \| ...>` 取代多個索引存取 |
| 修改後是否需要遍歷多處同步？ | 確認違反 SSoT，需重構為索引存取或 Pick |

> 📚 **進階技法**：[進階型別守衛與萃取：as const satisfies 定義表實作](./references/type-guards-and-extraction.md) —— 由單一定義表推導整條型別鏈：`as const satisfies` 寫入端守衛、`typeof arr[number]` 元素推導、`I_Extract*` 條件型別抽取器（`Pick` 守衛 + `never` 吸收）、`Extract<keyof T, 白名單>` 鍵名交集，以及內／外雙層介面收斂。

#### 📦 推薦：`ts-type` —— 純型別的型別與邏輯工具集

`ts-type` 是一系列**純型別 (Pure Type-Level) 的型別與邏輯工具**：每個匯出都是型別或編譯期計算，執行期零成本。與其在各專案手寫相同的條件/映射型別，**推薦安裝使用**——本指南仰賴的原語皆已內建（`ITSPartialRecord`、`ITSTypeAndStringLiteral`、`ITSStringLiteralPrefixed`、`ITSAnyOfUnion` 等）。其姊妹套件 **`ts-type-predicates`** 則提供執行期收窄輔助（`typeNarrowed` / `typePredicates`）。

- **僅以型別方式匯入** —— `import type { ... } from 'ts-type';`，讓依賴完全停留在型別層。
- **衍生而非重建** —— 工具型別已存在時直接引用，即可保留可追溯性 (SSoT)；在本地重新實作，與重新列舉成員屬同一種複製臭味。
- **複用優於重複** —— 共用且有版本的型別層函式庫，是型別邏輯的單一事實來源，取代各檔案各自維護的變體。

> 📚 **選用性操作工具與既有引用索引**：[ts-type 便利型別：選用性操作工具與便利邏輯](./references/ts-type-optionality.md) —— 應用差異與選擇指引。

---

### 2. 職責分離（檔案層級, File-Level Separation of Responsibilities）

**核心概念：** 檔案是職責的最小單位，檔名是該職責的第一行文件。入口/編排檔（CLI 實作、`.tsx` 元件）應保持精瘦——只負責接線；可複用的定義/邏輯與環境專屬程式碼則抽離至獨立、可辨識的檔案。抽離與否的判斷依據是**職責，而非消費者數量**：「目前只有該 CLI 使用」的邏輯仍應抽離——第二個消費者總會在之後到來，而它的到來只會帶來兩種結果：複製一份（違反 SSoT）或造成職責倒置的依賴。

**為什麼重要：**
- **可測試性**——鎖在入口檔內的邏輯只能「啟動整個 CLI / 渲染整個元件」來間接測試；抽離後即是可直接單元測試的獨立單元
- **可複用性**——抽離出的定義/邏輯可被未來的呼叫端安全引用，無需複製
- **環境安全**——純邏輯一旦 import `fs`/`window`，即在另一環境（SSR、測試框架、打包器）無法載入
- **可定位性**——可辨識的檔名（`*-io.ts`、`*.browser.ts`）讓維護者無需逐檔開啟即可找到正確檔案

#### 規則

1. **入口檔保持精瘦**——CLI 專案中，非該 CLI 專屬的定義與邏輯一律抽離至獨立檔案，包含參數設定，以及各種現在或將來需要被驗證、測試的邏輯。CLI 檔案本身只做接線：解析 → 驗證 → 委派 → 輸出
2. **`.tsx` 禁止私有化囤積（無特定意圖時）**——可複用的定義（props 型別、共用常數、Enum）與非 JSX 邏輯（純計算、格式化、hooks）一律抽離至獨立的非 tsx 檔案。**子元件（純 JSX 輔助元件）是「檔案抽離」的例外**——為避免元件檔案過多造成雜訊與維護困難，允許與主元件同檔共存；但**同檔共存不等於私有化**：子元件與其他可複用符號仍**必須 `export` 公開**。私有化（不 export）必須有明確理由
3. **環境領域邏輯分離**——瀏覽器專屬邏輯（`window`、`document`、`localStorage`）、檔案系統邏輯（`node:fs`）與 Node 專屬邏輯，絕不與純邏輯/共用模組混雜。環境存取收斂於邊界檔（fs 用 `*-io.ts`、瀏覽器用 `*.browser.ts`）；依賴方向嚴格為 邊界檔 → 純核心，絕不反向
4. **檔名即職責**——優先採用專案既有命名規範；無規範時採用通用可辨識名稱（如 fs 模組命名為 `*-io.ts`）。路徑層級分離（`io/`、`browser/`、`shared/`、`cli/`）可補充或取代後綴，重點是同領域一致

> 📚 **完整規則與 ❌/✅ 對照範例（CLI、`.tsx`、環境領域、命名/路徑慣例、檢查表）**：[職責分離與檔名辨識規範](./references/separation-of-responsibilities.md)

---

### 3. 嚴格類型控制 (Strict Type Control)

**核心概念：** 當業務邏輯定義了有限的狀態集時，**優先使用 Enum 而非字串或數字等字面值聯合型別 (Literal Union)**。字面值聯合型別在編譯後會被擦除，失去 IDE 支援與運行時檢查能力；Enum 則提供完整的開發時體驗與運行時安全，是型別空間與數值空間的唯一單一事實來源 (SSoT)。

> ⚠️ **避免事後二次重構的沉重代價（字串與數字聯合皆然）**：
> 開發初期常因省事而宣告字串聯合（例如 `type Status = 'active' | 'inactive'`）或數字聯合（例如 `type: 0 | 1` 或 `type ISkillDamageType = 0 | 1`）。
> - **字串聯合**隨業務演進，面臨需遍歷選項渲染下拉選單、執行期防禦校驗、狀態對照表、安全重新命名等需求，無執行期實體的字串聯合終將難以應對；
> - **數字聯合**本質上更是「披著型別外衣的魔術數字 (Magic Number)」，不僅同樣面臨二度重構困境，還嚴重損害程式碼可讀性，迫使開發者在維護時依賴脆弱的 JSDoc 註解去猜測 `0` 與 `1` 代表什麼。
> 兩者最終都會迫使團隊**事後再次耗費龐大時間與風險，將整個程式碼庫的聯合型別重構為 Enum**。
> **在設計與實作初期即應優先採用 Enum**，一步到位確立單一事實來源，免除後續二次重構的沉重負擔。

> 🚫 **硬性規則：除非有特殊意圖，否則不得使用魔術字串與字串聯合。** 裸魔術字串與字串字面值聯合（`'a' | 'b'`）不得作為長期值契約。唯一豁免是宣告處有文件化的特殊意圖——例如對齊外部強制契約（第三方 API 資料、框架定義的字串字面值型別、磁碟設定格式），其值無法由 Enum 掌控。凡屬業務自有的有限集合（狀態、分類、模式），一律必須使用 Enum。

**適用於：** `Primitive Obsession`, 業務狀態定義

#### ❌ 反模式：字串與數字聯合型別漂移

```typescript
// 1. 字串聯合問題：維護困難，編譯後失去類型資訊，無法被 IDE 完整支援與重構，容易拼寫錯誤
type IDatasetType = 'wifi' | 'charging' | 'parking';

// 2. 數字聯合問題：本質是魔術數字，失去自我解釋能力，極易混淆
type ISkillDamageType = 0 | 1; // 0=物理? 1=魔法? 難以一眼看出

function process(type: IDatasetType, damageType: ISkillDamageType) {
    if (type === 'wfi') { /* 拼寫錯誤在編譯時無法發現，執行時才暴露 */ }
    if (damageType === 0) { /* 魔術數字 0 是什麼？維護者必須反查定義與註解 */ }
}
```

#### ✅ 正確：使用 Enum 定義業務狀態，獲得編譯期與開發期雙重保護

```typescript
/**
 * 資料集類型
 */
enum EnumDatasetType {
    /** 無線網路 */
    WIFI = "wifi",
    /** 充電站 */
    CHARGING = "charging",
    /** 停車場 */
    PARKING = "parking",
}
```

#### Enum vs Union Type 選擇指南

| 情境 | 建議使用 | 核心原因（Why） |
|------|----------|----------------|
| 業務狀態、配置類型、服務層級 | **Enum** | 業務概念需要長期維護與團隊共識，Enum 的 IDE 支援（重構、查找引用）大幅降低修改成本 |
| 狀態代碼、數值旗標（如 0/1 狀態） | **Enum** | 數字聯合如 `0 \| 1` 本質為魔術數字，Enum 能提供語義化命名、消除對註解的脆弱依賴 |
| API 臨時回傳、第三方函式參數 | Union Type | 短暫存在的類型，不需長期維護，輕量定義減少 boilerplate |
| 需要迭代所有可能值 | **Enum** | 運行時需要枚舉所有選項（如渲染下拉選單），Enum 提供結構化的迭代能力 |
| 需要反向查找 (value → key) | **Enum** | 從後端數據反查顯示名稱時，Enum 的反向映射避免硬編碼對照表 |

> 📌 **註：** 上表「Union Type」列屬於特殊意圖豁免，而非通用許可——僅適用於短暫、外部持有的值集合（API 資料、第三方參數），且必須在宣告處文件化該意圖。業務自有的狀態/分類集合一律必須使用 Enum（見上方硬性規則）。對外接受字串的核准做法，見下方「邊界字串與 Enum 互操作」豁免技法。

#### ✅ 特殊意圖豁免：邊界字串與 Enum 互操作與未知值設計

當特殊意圖確實是外部互操作——元件 prop 必須接受呼叫端傳入的裸字串、解析設定/查詢參數、或對應未公開（逆向建立）API 的資料——**不得**手寫一份平行的字串聯合。應以 Enum 作為單一事實來源，僅在**邊界**協調外部字串，並假設未知值隨時可能出現：

1. **外部字串只能經由 Enum 派生型別或邊界 cast 接受**——對外 prop 型別使用 `ITSTypeAndStringLiteral<Enum>`（原生等價：`` Enum | `${Enum}` ``）；不可信輸入先經執行期型別守衛收窄；`as Enum` 只能留在邊界（parse/adapter/props 預設值），絕不進入業務邏輯中段。兩種技法只是同一個 Enum 的不同語法視圖，可共存一起使用。
2. **設計上未知值視為 Enum，實作上為其保留相容分支**——外部持有的值集合，邊界解析函式將未知字串收進 Enum 型別；每個消費點保留未知值分支（`switch` 的 `default:`、查表 `??` fallback、最終 `else`）。絕不假設集合封閉。

> 📚 **完整規則與 ❌/✅ 對照範例、約束（可信/不可信邊界、`const enum` 執行期注意事項、窮舉 `switch` + `never` 為何僅限封閉集合）**：[邊界字串與 Enum 互操作與未知值設計](./references/enum-boundary-interop.md)

#### ⚠️ 防止原始型別聯合被吞併：以 `{}` 取交叉（`string & {}`）

當聯合型別 (Union Type) 混合了原始型別 (Primitive) 與更具體的成員 —— `string | Enum | 'x'`、`number | 1`、`boolean | true` —— 會**靜默坍縮為裸原始型別**：所有字串字面值本就包含於 `string` 之中，編譯器因此丟棄更具體的成員。型別「依然可用」，但特定值會從程式碼提示與懸浮說明中消失，宣告也比預期更寬。

**解法：** 以 `{}` 與原始型別取交叉 —— `(string & {})`、`(number & {})`、`(boolean & {})`。交叉型別仍可賦值給原始型別，但對編譯器而言已足夠不透明，使 TypeScript 得以在旁保留字面值/enum 成員。

##### ❌ 反模式：原始型別吞掉更具體的成員

```typescript
// ❌ 坍縮為裸 `string` —— EnumStatus 與其字面值從提示中消失
type IStatusInput = string | EnumStatus;
// ❌ 坍縮為裸 `number`
type ILevelInput = number | 1 | 2;
// ❌ 坍縮為裸 `boolean`
type IFlagInput = boolean | true;
```

##### ✅ 正確：`& {}` 保留更具體的成員可見

```typescript
// ✅ 仍接受任意 string，但完成清單同時顯示 EnumStatus 成員
type IStatusInput = (string & {}) | EnumStatus;
// ✅ `1 | 2` 在提示中依然可見
type ILevelInput = (number & {}) | 1 | 2;
// ✅ `true` 依然可見
type IFlagInput = (boolean & {}) | true;
```

**為什麼重要：**
- **提示得以保留** —— 編輯器會列出 enum/字面值成員，而非只剩裸 `string`，宣告得已保留完整資訊。
- **行為不變** —— `string` 仍可賦值給 `string & {}`（交叉型別亦可賦值回 `string`），既有呼叫端編譯不受影響。
- **宣告如實表達意圖** —— 型別記錄的是「任意 string，但這些特定值被識別」，而非靜默退化成「任意 string」。

#### ✅ 以守衛函式強化收窄：`is` 與 `asserts`

執行期驗證與編譯期收窄必須存在於**同一個函式**——共用守衛即單一事實來源，呼叫端不必手動重複檢查，也不得以 `as T` 硬掩型別。TypeScript 提供兩種簽章，而 **`asserts` 是更強效的一種**：`is` 只在其布林值被消費處收窄，`asserts` 則收窄**整個後續作用域**——即使一般推導放棄時，它也能重建收窄關係：

```typescript
export type IPathStepNormalizeResult =
    | { ok: true, step: INormStep }
    | { ok: false, error: string };

// ❌ 關係已被抹除 —— 即使執行期 ok 為 false，error 仍無法被推導為 string
if (obj.ok === false && obj.error) {
    obj.error; // ❌ 仍非 `string`
}

// ✅ `asserts` 重建關係：一次呼叫，其下全部收窄
function assertNotNormalized(r: IPathStepNormalizeResult): asserts r is Extract<IPathStepNormalizeResult, { ok: false }> {
    if (r.ok) throw new TypeError('expected a failed normalize result');
}
```

> 📚 **完整規則與 ❌/✅ 對照範例、約束（`is` 與 `asserts` 對照表、分支收窄範圍、無真實檢查的內部假邏輯、顯式標註要求、`ts-type-predicates`）**：[以守衛函式強化收窄：is 與 asserts](./references/guard-narrowing-is-asserts.md)

#### 🚫 硬性規則：不得濫加 `| null` —— `?:` / `| undefined` 才是預設的選用性模型

除非有確實會同時消費兩個缺席標記的**特定意圖**——例如刻意同時使用 `undefined` 與 `null` 來區別語意與邏輯（`undefined` = 從未提供、`null` = 被明確清除 / 確認為空）——否則凡 `?:` 或 `| undefined` 就能表達的定義，**不得**再刻意多加一個 `| null`。

**為什麼：** 在沒有意圖區分兩者的情況下，`| null` 只是把「缺席」的面向加倍。每個讀取端都要記得 `x === undefined` 攔不到 `null`（反之亦然——型別比對錯誤時編譯期就會報錯），迫使所有呼叫點改用 `== null`，而任何遺漏該判斷的位置就會把呼叫端視為缺席的值漏出去。多一個標記是成本而非資訊，必須以文件化的意圖來支付。

**適用於：** 可選屬性、參數、回傳值與邊界資料

```typescript
// ❌ 濫加 `| null`：沒有任何意圖區分 `null` 與「未提供」
interface ISearchForm {
    keyword?: string;
    page?: number;
    sort: string | null; // 與 `sort?: string` 意義相同，但所有消費端都要為兩個標記买单
}

function buildQuery(form: ISearchForm): string {
    if (form.sort === undefined) return DEFAULT_SORT; // ❌ `null` 從這個防線漏過
    return form.sort;
}

// ✅ 正確（預設）：單一缺席標記 —— `?:` / `| undefined` 就足夠
interface ISearchForm {
    keyword?: string;
    page?: number;
    sort?: string;
}

function buildQuery(form: ISearchForm): string {
    if (form.sort === undefined) return DEFAULT_SORT;
    return form.sort;
}

// ✅ 正確（特定意圖）：兩個標記都存在，因為程式碼確實分別消費它們
interface IProfileSetting {
    /** `undefined` = 從未儲存；`null` = 使用者主動清除 */
    displayName?: string | null;
}
```

> 📌 **豁免：** 外部持有的契約確實產出 `null`（第三方 API 資料、他處產生的 JSON）時，只有在程式碼真的消費該區別才算特定意圖；否則應在邊界正規化為 `undefined`，內部定義維持 `?:` / `| undefined`。

**值同樣遵循此規則：** 不需要無意義的 `null`——除非賦予了 `null` 特殊意圖，否則直接使用 `undefined` 即可。而且多數時候根本不需要**顯式**撰寫：省略的屬性、裸 `return`、未初始化的變數本來就是 `undefined`。唯有當「顯式」本身承載意義時才寫 `= undefined` / `return undefined`——例如標示刻意的提早退出，或是**要求必須輸入、但允許 `null` / `undefined`** 的參數（`Partial` 的變種：呼叫端「顯式傳入缺席」本身就是訊號，該標記不可省略）。

```typescript
// ❌ 沒有意圖的無意義 `null`，加上多餘的顯式 undefined
const config = { sort: null };
function find(): IFoo | null { return null; }
function reset(): void { return undefined; }

// ✅ 預設：`undefined` 隱式存在——缺席就是缺席
const config: { sort?: string } = {};
function find(): IFoo | undefined { /* 找不到就直接走過去 */ }
function reset(): void { /* 無需 return */ }
```

#### 🚫 硬性規則：falsity 語意一律用 `!` —— 不用 `!== undefined` / `!== null`

當意圖單純是**假值／真值**判斷——「沒有可用的值」——判斷式必須寫 `!x`。寫成 `x !== undefined` 或 `x !== null` 等同宣稱一個程式碼實際上並未消費的標記專屬區別，且會靜默放行**另一個**缺席標記（或 `''`、`0`、`NaN`）。

**只有**當 `undefined` 與 `null` 承載彼此不同、且該分支確實消費的文件化語意時（參見上方 `| null` 特定意圖規則），才使用 `!== undefined` / `!== null`。

```typescript
// ❌ 對本質為 falsity 測試的情境使用標記專屬判斷 —— `null` 漏過，
//    且 `''` / `0` 也從防線通過
if (value !== undefined) { /* … */ }
if (value !== null) { /* … */ }

// ✅ falsity 語意 single form
if (!value) { /* … */ }
if (value) { /* … */ }
```

**為什麼：** `!== undefined` 與 `!== null` 各自只涵蓋一個缺席標記，同一個「有沒有可用值？」的問題在各呼叫點得到不一致的答案；`!` 一次回答所有假值，且與該值的實際消費方式一致。

**物件判定同理：** 過度限縮的判斷式（精確鍵集合檢查、建構子同一性、標記專屬檢查）一旦遇到來自執行期或歷史殘留的真實資料——帶有多餘欄位的舊版 payload、子類別、跨 realm 物件——就會被**繞過**；呼叫端開始剝欄位、強轉，只為通過該嚴格檢查，而繞過是靜默的。應**優先採用標準的寬鬆過濾放行或攔截**——先以寬鬆判斷（`!value`、`typeof value === 'object' && value !== null`，或守衛函式）大範圍放行或攔截，捕捉漏洞可能性，避免資料靜默漏過；**再依實際邏輯需求判斷是否需要收緊**，以避免因判斷過於嚴苛或寬鬆而導致的潛在漏洞。同時，**不應假設值都已有合法輸入**：外部呼叫端、舊版資料與歷史殘留都可能帶來非法輸入，驗證必須在邊界執行，不得因「應該沒問題」的假設而略過。此點不限於真假值測試——**任何**比程式碼實際消費者更緊的判斷式都有相同的被繞過風險。

#### ⚠️ 完整重構：比對值必須一併更新，而非只改型別簽名

將字串型別遷移為 Enum 時，**必須同步更新所有比對值**（`switch`/`case`、`===`、`==`、物件鍵等）以引用 Enum 成員。若只修改參數/回傳值的型別簽名，而分支中仍保留字串字面值，則屬於「半吊子重構」——程式碼雖仍可編譯（因 Enum 的字串值相符），但卻失去了當初遷移所追求的 IDE 輔助、重新命名自動傳播與拼寫錯誤攔截能力。

```typescript
// ✅ 正確：目標類型的 Enum 定義
enum EnumTargetType {
    /** 敵人 */
    Enemy = 'enemy',
    /** 友方 */
    Friend = 'friend',
    /** 自身 */
    Self = 'self',
    /** 全體 */
    All = 'all',
}

// ❌ 半吊子重構：只改了簽名，比對值仍使用原始字串
function targetClass(target: EnumTargetType) {
  switch (target) {
    case 'enemy': return 'dmg';        // 字串字面值殘留 —— 無 IDE 輔助、易拼錯
    case 'friend': return 'recover';
    case 'self': return 'support';
    case 'all': return 'support';
    default: return 'support';
  }
}

// ✅ 正確：每個比對位置都使用 Enum 成員
function targetClass(target: EnumTargetType) {
  switch (target) {
    case EnumTargetType.Enemy: return 'dmg';
    case EnumTargetType.Friend: return 'recover';
    case EnumTargetType.Self: return 'support';
    case EnumTargetType.All: return 'support';
    default: return 'support';
  }
}
```

**為什麼重要：**
- **重新命名安全性**：將 `EnumTargetType.Enemy` 重新命名時，只有在 `case` 中引用成員才會自動傳播；原始字串仍需靠不安全的全局搜索替換。
- **拼寫錯誤攔截**：`case 'enemey':` 會靜默地變成不可達（落入 `default`）；`case EnumTargetType.Enemey` 則在編譯期即報錯。
- **單一事實來源**：合法值集合存在於 Enum 中，而非散落在各處字串字面值。

**遷移至 Enum 時的檢查清單：**
| 位置 | 操作 |
|------|------|
| 函式參數 / 回傳值型別 | 參數型別改為 Enum；**回傳型別不可退化標註為 `string`** —— 應由 Enum 推導精確樣板字串型別，以維護 SSoT 與型別安全 |
| `switch (x)` / `case` | 將字串或數字字面值替換為 `Enum.X` 成員 |
| `if (x === '...')` / `x !== '...'` | 替換為 `x === Enum.X` |
| 數字字面值比對 (`x === 0` / `x === 1`) | 替換為 `x === Enum.X` 成員，消除魔術數字 |
| 物件/對照表鍵 (`{ 'enemy': ... }`) | 替換為計算鍵 `[EnumTargetType.Enemy]` 或 `Enum.X` 鍵 |
| 物件/對照表 value 型別 (`Record<X, string>`、`Record<string, ...>`) | 把 value 標註為 `string` 會將字面量加寬並**使 `as const` 失效**；應保留 `as const`，並改採三者之一：移除 `Record<string>` 標註 / `as const satisfies` 精確型別 / 改為 `ITSStringLiteralPrefixedRecord` 等精確樣板字串型別 |
| 三元運算式 / 陣列 `.includes(['...'])` | 將成員替換為 Enum 引用 |
| 預設/未知處理 | 僅當輸入確實來自外部/不可信時才保留 `default` |

> 📌 **實際案例：** 參見 [狀態鍵 Enum 遷移案例](./references/status-key-enum-migration.md) —— 一份生產環境 patch，將字串字面值 `as const` 前綴（`STATUS_UP_PREFIX`、`COMP_PREFIX` 等）遷移為 `EnumStatusPrefix`，並將每個 `??` fallback 與樣板字串拼接位置都改為引用 Enum 成員。

---

## Node.js 非同步流程重構

### 4. 識別非同步瓶頸 (Asynchronous Bottleneck)

在 Node.js 環境中，「過長方法」的定義應考慮**非同步流程的時序複雜性**而非單純行數。非同步流程的本質是「時間維度的分解」，將 I/O 操作交織的邏輯混在一起，會導致錯誤難以定位、測試難以隔離、副作用難以追蹤。

**氣味特徵（這些症狀指出「時間線過長」需要被分解）：**
- 單一函式包含過多連續、不可分割的 `await` 呼叫（時間線過長）
- 錯誤處理邏輯與業務邏輯深度耦合（失敗時難以判斷是哪個 I/O 出錯）
- 難以單獨測試某個 I/O 操作（必須執行整個流程才能測試部分邏輯）

#### ❌ 反模式：非同步阻塞點

```typescript
// 問題：時序交織過長導致的維護困難
// - 測試時必須 mock 所有 5 個 I/O 才能測試最後一步
// - 第 3 步出錯時，難以判斷是資料問題還是網路問題
// - 無法單獨重用「獲取使用者資料」的邏輯
async function processUserData(userId: string) {
    const user = await db.getUser(userId);           // I/O 1
    const profile = await api.fetchProfile(user.id); // I/O 2
    const orders = await db.getOrders(user.id);      // I/O 3
    const stats = await calcStats(orders);           // I/O 4
    const result = await cache.save(stats);          // I/O 5

    // 任何一個步驟出錯都難以追蹤和處理
    return result;
}
```

#### ✅ 正確：按「時間邊界」分解為獨立函式

```typescript
/**
 * 獲取使用者完整資訊
 */
async function fetchUserWithProfile(userId: string): Promise<IUserWithProfile> {
    const user = await db.getUser(userId);
    const profile = await api.fetchProfile(user.id);
    return { ...user, profile };
}

/**
 * 計算使用者訂單統計
 */
async function calculateUserOrderStats(userId: string): Promise<IOrderStats> {
    const orders = await db.getOrders(userId);
    return calcStats(orders);
}

/**
 * 處理使用者資料流程
 */
async function processUserData(userId: string): Promise<ICacheResult> {
    // 每個步驟清晰可讀，可獨立測試
    const userWithProfile = await fetchUserWithProfile(userId);
    const stats = await calculateUserOrderStats(userWithProfile.id);
    return cache.save(userWithProfile.id, stats);
}
```

---

### 4. Node.js 執行時考量

作為長時間運行的服務，資源管理至關重要。

#### 新增氣味：Memory Leak Potential / Event Emitter Abuse

**問題：** 不正確處理事件監聽器 (`EventEmitter`) 或資源釋放（Stream/Connection）會導致記憶體洩漏。

```typescript
// ❌ 風險：事件監聽器未正確移除
class DataProcessor extends EventEmitter {
    constructor() {
        super();
        // 每次實例化都添加監聽器，但從不移除
        this.on('data', this.handleData);
    }
}

// ✅ 正確：確保資源釋放
class DataProcessor extends EventEmitter {
    protected listeners: Array<() => void> = [];

    setup(): void {
        const handler = this.handleData.bind(this);
        this.on('data', handler);
        // 記錄以便清理
        this.listeners.push(() => this.off('data', handler));
    }

    /**
     * 清理資源
     */
    teardown(): void {
        this.listeners.forEach(remove => remove());
        this.listeners = [];
    }
}

// 使用時確保釋放
const processor = new DataProcessor();
processor.setup();
// ... 使用後
processor.teardown();
```

---

## TypeScript 專用重構技法

### 6. 利用型別驅動重構

TypeScript 的類型系統不僅是檢查工具，更是重構的安全網。

#### Introduce Parameter Object with Interface

```typescript
// Before: 過長參數清單
function createUser(
    name: string,
    email: string,
    age: number,
    role: string,
    department: string
): IUser { /* ... */ }

// After: 型別化參數物件
/**
 * 建立使用者請求參數
 */
interface ICreateUserRequest {
    /** 使用者名稱 */
    name: string;
    /** 電子郵件 */
    email: string;
    /** 年齡 */
    age: number;
    /** 角色 */
    role: EnumUserRole;
    /** 部門 */
    department: EnumDepartment;
}

function createUser(request: ICreateUserRequest): IUser { /* ... */ }
```

#### 參數收斂 (Parameter Convergence)：整份 `opts` 直傳下游

**核心概念：** 下游函式只需上游 options 的部分欄位時，呼叫端**不應手動拆出、逐項轉傳**——直接轉交整份 `opts`，下游參數型別以 `ITSPickAndPartialOther` 衍生：**保留指定鍵不變（維持原本的必選／可選／唯讀屬性），其餘鍵變為可選**。

> ✅ **設計準則：適度善用物件參數 (Options Pattern)，而非堆疊參數或切斷追溯。** 設計參數時，對會成長的選項應以物件參數容納，避免不斷增長位置參數的數量（`Long Parameter List`）；參數型別須衍生自來源型別（`ITSPickAndPartialOther` / `Pick` 等），**不得手寫一份子集副本**——手抄簽名會切斷與來源的引用鏈，破壞型別可追溯性 (Type Traceability)。
>
> **「適度」的判定**：參數少且固定、不預期擴充時，位置參數仍具可讀性；僅當選項會成長、可能後續擴充、或需表達來源語意時，才轉為物件參數。

> 🚫 **硬性規則：除非有必要，否則避免拆分與再組裝參數。** 在傳遞與設計參數時，不應將整份 options **拆分為個別參數**逐項轉傳，也應避免「**拆分後再與其他參數合併／重新組裝**」的行為——拆了又組代表資料在邊界上做了一次無意義的形狀振盪，組裝邏輯散落於呼叫端與被呼叫端兩側，正是樣板與錯置／漏傳的來源。
>
> **「有必要」的判定**：僅當參數確實獨立於 options（如 callback、目標值、錯誤處理器），或該函式為對外公開的最小 API、無法要求呼叫端持有 options 時，才使用個別參數；其餘一律整份傳遞。

```typescript
// ❌ 反模式：呼叫端手動拆裝——樣板、漏傳與錯序風險隨欄位成長
copyStaticFiles(opts: ICopyStaticFilesOptionsRuntime<K>) {
    mergeIgnoreFiles(opts.cwd, opts.file_map, opts.ignoreFilesSnapshot);
}

// ✅ 正確：整份轉交；下游參數型別由來源型別衍生
copyStaticFiles(opts: ICopyStaticFilesOptionsRuntime<K>) {
    mergeIgnoreFiles(opts);
}

function mergeIgnoreFiles<K>(
    options: ITSPickAndPartialOther<ICopyStaticFilesOptionsRuntime<K>, 'cwd' | 'file_map' | 'ignoreFilesSnapshot'>,
) {
    const { cwd, file_map, ignoreFilesSnapshot } = options;
    // ...
}
```

**為什麼重要：**
- **減少多餘非必要的拆分** — 呼叫端不再逐欄位組裝參數，消除樣板與錯置／漏傳的出錯機率；欄位增刪只改動下游參數型別，呼叫端簽名不受影響。
- **增強未來維護性** — 下游日後多讀一個執行期選項（如旗標或設定），只需把它加進指定鍵集合，**所有呼叫端零改動**——這是參數物件化 (Parameter Object) 與型別可追溯性 (Type Traceability) 的共同紅利。
- **契約仍精確** — 指定鍵（`cwd`、`file_map` 維持必選，`ignoreFilesSnapshot` 維持可選）保留來源的選用性與唯讀語意，其餘鍵放寬為可選：下游只對真正消費的鍵提出要求，呼叫端直傳整份 `opts` 即可通過。

> 📚 **Options 設計與正規化規則**：[Options Normalization 與參數設計規則](./references/options-normalization.md) —— 預設保留未知屬性 (Preserve by Default)、避免非必要預設值、正確性不依賴正規化 (Correctness Without Normalization)、語意命名 (Semantic Naming)、明確過濾 (Explicit Filtering)，與 Coding Agent 實作檢查清單。

#### Replace any with Unknown + Type Guard

```typescript
// ❌ 危險：失去類型安全
function processData(data: any): void {
    data.someMethod(); // 編譯通過，執行時可能崩潰
}

// ✅ 安全：使用 unknown + type guard
function processData(data: unknown): void {
    if (isValidData(data)) {
        // TypeScript 現在知道 data 是正確的類型
        data.someMethod();
    }
}

/**
 * 資料驗證型別守衛
 */
function isValidData(data: unknown): data is IValidData {
    return (
        typeof data === 'object' &&
        data !== null &&
        'someMethod' in data &&
        typeof (data as IValidData).someMethod === 'function'
    );
}
```

#### Enforce Interface Implementation on Class (以 implements 約束類別實作)

```typescript
// Before: Class 與 Interface 各自獨立宣告相同契約，缺乏編譯期強制性，易導致型別漂移
interface IUserRepository {
    findById(id: string): Promise<IUser | null>;
    save(user: IUser): Promise<void>;
}

class SqlUserRepository { // ❌ 未宣告 implements，與 IUserRepository 脫節
    async findById(id: string): Promise<IUser | null> { /* ... */ }
    async save(user: IUser): Promise<void> { /* ... */ }
}

// After: 明確以 implements 建立契約約束，Interface 作為單一事實來源
class SqlUserRepository implements IUserRepository { // ✅ 受編譯期強制約束
    async findById(id: string): Promise<IUser | null> { /* ... */ }
    async save(user: IUser): Promise<void> { /* ... */ }
}
```

---

## 常見重構技法

### Extract Method (提取方法)

```
Before: 具有多重職責的冗長函式
After: 多個具有描述性名稱的專注函式
```

### Extract Class (提取類別)

```
Before: 執行過多任務的類別
After: 多個具有單一職責的內聚 (cohesion) 類別
```

### Replace Conditional with Polymorphism (以多型取代條件式)

```
Before: 檢查類型的 switch/if 語句
After: 多型 (polymorphism) 方法呼叫，或使用 Discriminated Unions 進行型別安全分派
```

### Introduce Parameter Object (引入參數物件)

```
Before: 多個相關參數
After: 包含相關資料的單一物件 (使用 Interface 定義)
```

### Replace Static Mapping with Flow Accumulation (以流程累積取代靜態分派)

**適用場景：** 邏輯的「深度嵌套」和「線形膨脹」，導致新增需求時必須修改整個龐大結構。包含但不限於：深層巢狀三元運算式、巨大的 `switch/case`、或複雜的 `if/else` 鏈

**判斷標準（從設計邏輯，而非語法）：**

| 模式 | 靜態分派 (Static Mapping) | 流程累積 (Flow Accumulation) |
|------|---------------------------|------------------------------|
| **狀態處理** | 每個分支獨立計算完整結果 | 共用狀態變數，逐步建構 |
| **新增需求** | 需新增獨立分支邏輯 | 只需添加累積步驟 |
| **關鍵特徵** | `return` 出現在每個分支 | 單一 `return` 在最後 |

**⚠️ 重要：** `switch-case` 或 `if/else` 只是語法工具，**關鍵在於是否共享狀態並逐步累積**。

> 💡 **語法是工具，設計邏輯才是關鍵。**

```typescript
// ❌ 靜態分派（switch-case 實作）：每個 case 獨立計算
switch (mode) {
  case A: return calculateA();  // 獨立結果
  case B: return calculateB();  // 獨立結果
}

// ✅ 流程累積（switch-case 實作）：共用 query 變數
let query = initQuery();
switch (mode) {
  case A: query = applyBaseA(query); break;  // 修改共用狀態
  case B: query = applyBaseB(query); break;  // 修改共用狀態
}
query = applyModifiers(query);  // 統一增補
return finalize(query);         // 單一輸出點
```

**核心思想：**
1. **確立基線** - 初始化基礎狀態（不依賴模式的預設值）
2. **逐步增補** - 根據條件修改共用狀態（而非獨立計算）
3. **最終輸出** - 統一格式化並返回（單一出口）

**TypeScript 優勢：**
- 狀態變數的型別可被精確追蹤（階段性型別收窄）
- 單一輸出點更容易進行結果驗證
- 每個累積步驟可獨立單元測試

---

### 7. Focus on Intent (關注意圖而非實現細節)

**核心概念：** 代碼是**寫給人看的**——這個「人」是**六個月後的你自己**，以及**被迫閱讀你程式碼的維護者**。電腦能執行任何語法正確的程式碼，但只有人類需要理解其**意圖與設計**。

> 💡 **程式碼被閱讀的次數遠達多於被編寫的次數。** 花一個小時讓程式碼更清晰，可以節省未來數十個小時的除錯與維護時間。

當程式碼描述「要做什麼」時，閱讀者能快速理解業務邏輯；當描述「如何做」時，閱讀者必須解構實現細節才能理解目的——這對未來的自己是一種時間上的債務。

```
❌ 壞味道：描述「如何做」（How）
// 閱讀者必須解析整個條件運算式，才能理解這是要「產生 URL」
return coord && name
    ? `...${coord.lat},${coord.lng}+(${encodeURIComponent(name)})`
    : name ? `...?(${encodeURIComponent(name)})` : '';

✅ 正確：描述「要做什麼」（What）
// 閱讀者立即理解：建立基礎查詢 → 添加修飾語 → 產生最終 URL
const baseQuery = buildBaseQuery(options);
const enhancedQuery = addNameModifier(baseQuery, options.name);
return buildWebSearchUrl(enhancedQuery);
```

**為什麼這很重要：**
- **認知負荷**：「如何做」的程式碼要求閱讀者同時理解業務邏輯和實現細節；「要做什麼」讓閱讀者專注於業務邏輯
- **維護者的時間**：六個月後的你自己已經忘記當初的設計細節，清晰的意圖表達能讓你在幾秒鐘內重新理解程式碼，而非幾小時
- **可維護性**：當實現方式改變（如 URL 格式調整），「要做什麼」的程式碼只需修改函式內部，呼叫端保持不變
- **可測試性**：「要做什麼」自然導向職責分離，每個函式可獨立測試

**檢查點：**
- 如果程式碼讀起來像是一串從左到右的運算式，它可能是在描述「如何做」
- 如果移除所有運算子後仍能從函式名稱理解流程，那就是「要做什麼」
- 函式名稱應該是動詞或動詞短語，表達意圖（如 `buildBaseQuery`）而非實現（如 `concatStrings`）

---

### 8. 善用註解表達意圖 (Documentation as Intent)

**核心概念：** 註解不是「解釋程式碼在做什麼」，而是「說明為什麼這樣設計」。良好的註解能讓維護者在幾秒鐘內理解設計意圖，無需反向工程。

#### 註解的兩種用途

| 用途 | 說明 | 範例 |
|------|------|------|
| **設計意圖** | 解釋「為什麼這樣設計」 | 「使用物件而非陣列，防止座標順序混淆」 |
| **邏輯說明** | 解釋複雜業務規則 | 「當用戶有活躍訂閱且最近有付款記錄，或啟用自動續訂時，授予存取權」 |

#### ❌ 無價值註解：重複程式碼內容

```typescript
// ❌ 壞味道：註解只是程式碼的重複
// 將用戶名稱設為 name
user.name = name;

// ❌ 壞味道：顯而易見的邏輯無需註解
// 如果 count 大於 0
if (count > 0) { ... }
```

#### ✅ 有價值註解：傳達設計決策

```typescript
/**
 * 使用物件而非陣列表示座標，從根源防止 [lat, lng] 與 [lng, lat] 順序混淆
 * 參見 geo-transform.md 案例
 */
interface IGeoCoord {
    lng: number;
    lat: number;
}

/**
 * 檢查用戶是否有有效訂閱且最近有付款記錄，或啟用自動續訂的使用者
 * 注意：此條件涵蓋三種邊界情況 - 見測試案例 subscription-edge-cases.spec.ts
 */
if (user.isActive && subscription.status === 'active' &&
    (payment.lastPaymentDate > thirtyDaysAgo || payment.isAutoRenew))
{
    grantAccess();
}
```

#### 註解與重構的關係

- **重構前**：註解標記複雜區塊，作為重構候選
- **重構後**：註解解釋為什麼簡化後的程式碼仍保持正確性
- **重構時**：保留原始實現為註解（參見 [typescript-unimplemented-handler](../typescript-unimplemented-handler/SKILL.md)）

---

## 向後相容策略 (Backward Compatibility)

重構公共 API (public APIs) 時：

- 新增方法，標記舊方法為已廢棄 (`@deprecated`)
- 使用轉接器模式 (adapter pattern) 處理介面變更
- 提供遷移路徑文件
- 必要時進行破壞性變更 (breaking changes) 時進行版本控制

---

## 安全重構流程 (TS/Node 強化版)

1. **驗證測試通過** - 確保有足夠的單元測試覆蓋，特別是邊界案例
2. **檢查類型安全** - 確認 `strict` 模式編譯通過
3. **進行小型變更** - 每次只改一個函式或一個 interface
4. **執行測試與編譯** - 驗證行為未變且型別正確
5. **檢查資源管理** - 確認沒有引入記憶體洩漏風險
6. **提交** - 保存工作狀態

---

## 輸出格式

提出重構建議時：

```markdown
## 目前的問題
[程式碼異味的描述，包含 TS/Node 特有考量]

## 提議的變更
[具體的重構技法，包含型別設計]

## 逐步計劃
1. [第一個安全變更]
2. [第二個安全變更]
...

## 風險評估
[可能出錯的項目，包含型別錯誤與執行時風險]

## 類型安全檢查清單
- [ ] Enum 定義涵蓋所有業務狀態
- [ ] Interface 遵循 SSoT 原則與類型可追溯性
- [ ] 非同步流程可獨立測試
- [ ] 資源釋放邏輯正確
- [ ] 每個 `| null` 都有文件化的特殊意圖以區別 `undefined`；否則定義維持 `?:` / `| undefined`
```

---

## 參考文件

### 本技能參考
- [與經典原則的對照表](./references/classic-principles-mapping.md) - 與 Martin Fowler 經典重構原則的詳細對照
- [URL 重構案例](./references/url-impl.md) - 流程累積與意圖導向的實作範例
- [座標處理案例](./references/geo-transform.md) - SSoT 原則與 Tuple 語義標註的最佳實踐
- [狀態鍵 Enum 遷移案例](./references/status-key-enum-migration.md) - 完整 Enum 遷移：連同 `??` fallback 與樣板字串使用位置一併更新，而非只改型別簽名
- [邊界字串與 Enum 互操作與未知值設計](./references/enum-boundary-interop.md) - 特殊意圖豁免完整內容：Enum 派生字串聯合（`ITSTypeAndStringLiteral`）、搭配執行期守衛的邊界 `as Enum` 轉型，以及未公開 API 必備的未知值 fallback 設計
- [TypeScript 術語對照](./references/typescript-terminology.md) - 官方 Handbook 未收錄、僅見於版本紀錄的容易忘記術語：Named Tuple（Labeled Tuple Elements）的官方出處、規則與跨語言名稱對照
- [Tuple 與 Named Tuple 重構規範（規範 F 完整內容）](./references/named-tuple-refactoring.md) - Enum 錨定位置語義、❌/✅ 對照範例、Named Tuple 與 rest 元素不豁免抽離，及「不使用 Enum 索引時的共享解構邏輯」
- [職責分離與檔名辨識規範](./references/separation-of-responsibilities.md) - 規則 2 完整內容：CLI/tsx 入口檔保持精瘦、單一消費者也應抽離（子元件可同檔共存但仍須 export 公開）、瀏覽器/檔案系統環境領域分離、檔名即職責（`*-io.ts`、`*.browser.ts`、路徑層級分離）
- [語法優化案例集](./references/syntax-optimization.md) - 不改變行為的語法優化：除非有特定意圖/用法設計，否則 `reduce` 前不應進行 `map`/`filter` 等邏輯，應將條件與轉換併入累積器（含前置步驟的正當時機）
- [進階型別守衛與萃取：as const satisfies 定義表實作](./references/type-guards-and-extraction.md) - 定義表驅動的型別鏈：`as const satisfies` 寫入端守衛、`typeof arr[number]` 元素推導、`I_Extract*` 條件型別抽取器（`Pick` 守衛 + `never` 吸收）、`Extract<keyof T, 白名單>` 鍵名交集、內／外雙層介面收斂

### 相關技能
- [analyze-code-commenter](../analyze-code-commenter/SKILL.md) - 雙語註解添加與程式碼文件化
- [js-git-friendly-coding-style](../js-git-friendly-coding-style/SKILL.md) - Git 友好的代碼風格與合併策略
- [test-snapshot-documentation](../test-snapshot-documentation/SKILL.md) - 利用快照測試進行文件化
- [typescript-unimplemented-handler](../typescript-unimplemented-handler/SKILL.md) - 處理無法實現的代碼模式
- [typescript-types-segment](../typescript-types-segment/SKILL.md) - 語意化型別別名（Semantic Type Aliases），用以取代未受約束的原始型別（string/number），建立具業務表達力的型別

### 記憶規則（系統層級）
- [comment-format-rules-js](../comment-format-rules-js/SKILL.md) - 註解格式規範（雙語、區塊註解、JSDoc）
- [typescript-naming-convention](../typescript-naming-convention/SKILL.md) - TypeScript 命名慣例（Enum、Interface、Type）
- [unimplemented-code-handling-rules](../../rules/unimplemented-code-handling-rules.md) - 無法實現代碼處理規則
- [test-file-best-practices](../test-file-best-practices/SKILL.md) - 測試檔案最佳實踐

