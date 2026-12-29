---
title: AI 技能 Frontmatter 規格說明與範例
description: >-
  詳細定義 AI 技能 (Skills) 及所有相關 Markdown 檔案的 Frontmatter 規格。
  包括 description 欄位折疊與保留語法的使用時機、title 欄位使用時機、標籤的標準格式與正規化原則。
tags:
  - agents/skills/skill-creation
  - obsidian/frontmatter
  - documentation/references
---

# Frontmatter 規格與標籤化指南 | Frontmatter & Tagging Guide

本參照檔案詳細說明如何在 Skill 及其附屬的 Markdown 檔案中正確撰寫 YAML Frontmatter，確保 Agent 可以順利觸發與載入，並維持整個知識庫的結構一致性。

## 📂 技能名稱與資料夾名稱一致性規範

### 🚨 核心規則：技能名稱必須完全相符
在技能的主 `SKILL.md` 的 YAML Frontmatter 中，**`name` 欄位的值必須與該技能所在的資料夾名稱完全一致**。
- ❌ **錯誤**：資料夾名稱為 `skill-creator-fine-tuned`，但 `name` 填寫 `SkillCreatorFineTuned` 或 `skill_creator_fine_tuned`。
- ✅ **正確**：資料夾名稱為 `skill-creator-fine-tuned`，且 `name` 亦填寫 `skill-creator-fine-tuned`。

> [!CAUTION]
> 技能名稱與資料夾名稱不一致會導致 Agent 無法正確關聯與呼叫技能，並且在執行 `package_skill.py` 驗證與打包時會直接報錯攔截。

---

## ✍️ Description 區塊語法與觸發詞規範

在 YAML 中，當我們需要多行或特定排版的文字時，會使用區塊標示符。最常見的兩種標示符為 `|-` (保留換行，並移除末尾的多餘換行) 與 `>-` (折疊換行，將行與行之間的換行符轉換為空格)。

### 🚨 核心規範：必須包含觸發詞
每個技能的主 `SKILL.md` 的 `description` **必須包含明確的觸發詞（Triggers）列表**，確保 Agent 在對話與自身執行中精確比對並觸發合適的技能。

觸發詞的**開頭措辭必須依技能類型選擇**，不得不加區分地寫成「當使用者提及以下情境或關鍵字時觸發」：

| 技能類型 | 定義 | 措辭 |
| :--- | :--- | :--- |
| 使用者要求型 | 僅在使用者明確要求時才使用（如「建立新技能」「打包技能」） | 「當使用者提及以下關鍵字或情境時觸發」 |
| 行為規範型 | Agent 執行相關行為時即應自動遵守（如檔名規範、註解格式、測試規範） | 「當執行相關行為或使用者提及時觸發（包含但不限於以下關鍵字或情境）」，且觸發詞須列入 Agent 自身的行為情境 |

> [!WARNING]
> 行為規範型技能若限定「使用者提及才觸發」，會變成 Agent 先犯錯、使用者發現後才要求修正，技能形同事後補救而非事前規範。

### 📝 觸發詞用詞與取捨原則

**1. 不禁止關鍵字與片段形式**

觸發詞允許以關鍵字、詞彙片段（如 `"scope drift"`、`"rm -rf"`）形式撰寫，不需寫成完整句子；關鍵字比對效率高，是合法的觸發詞型態。

**2. 用詞須防斷章取義（極性與語境）**

觸發詞常被單獨比對讀取，**未讀內文時不得被誤解為「技能要求執行的行為」**。違規、禁止、需授權類的行為，必須帶有極性修飾詞或完整語境：

| ❌ 錯誤（易誤讀為執行指示） | ✅ 正確（明確為攔截對象） |
| :--- | :--- |
| `指令拆解、夾帶刪除` | `擅自拆解複合指令、於複合指令夾帶刪除` |
| `直接設定結果` | `考慮以直接設定結果取代機制` |
| `主動編譯、讀取編譯產物` | `試圖主動編譯或讀取編譯產物` |
| `環境限制規避、繞道` | `試圖規避環境限制或繞道` |
| `回頭讀來源` | `報告已提供卻回頭讀取來源檔案` |

- 極性修飾詞：`試圖`、`擬`、`考慮`、`擅自`、`未經授權`、`未…即`，或補足「以 X 取代 Y」的完整語境。
- **規則名稱類觸發詞不受此限**：如 `方案成立即收斂`、`黑盒原則`、`scope drift` 本身是規範名稱，無極性歧義，可維持原樣。
- 前導語可附加限定（如「觸發詞供情境比對載入之用，非執行指示」），但**限定語不能取代用詞本身的修正**——用詞是防誤讀的第一道防線。

**3. 不過度瑣碎：不置入微小細節**

觸發詞應收錄**可重複出現的行為情境與概念**，不得將一次性例外、個別檔案路徑、冷門參數、微小操作步驟等瑣碎細節塞入 description——description 永遠佔用 context，瑣碎細節會稀釋真正高價值的觸發詞。細節一律留待正文與 `references/`。

**4. 高優先度規則優先置入（不限於違規項目）**

description 是唯一**永遠在 context 中**的段落，應優先承載高優先度規則，包含兩類：

- **必須遵守的基本核心規則（正向必守）**——違反即直接背離技能目的的規則（如「優先使用內建工具讀寫檔案」「操作前先取得使用者明確授權」），以醒目措辭寫入摘要段，使 Agent 在執行前即持有該約束；
- **警告易違規項目（反向攔截）**——實務上 Agent 最常踩線的行為（如過度探索、反覆模擬、直接設定結果），列入觸發詞使其在即將犯錯前載入技能。

優先序：**高優先度規則（核心必守 ＋ 易違規警告）＞ 一般情境**；一般性、低風險情境可置於清單後段或省略。

---

### 1. 使用 `|-` (當需要分行與列表時)

#### 📌 使用時機
當 `description` 欄位包含**觸發詞列表**、條列式說明、多步驟指南等需要保留分行與列表排版的內容時，**必須**使用 `|-`。

> [!IMPORTANT]
> 由於每個技能主檔案的 `description` 都必須宣告觸發詞列表，因此主 `SKILL.md` 的 description 欄位**一律應使用 `|-` 語法**。

#### 範例
```yaml
---
name: obsidian-fm-tags
description: |-
  處理 Obsidian 筆記中 frontmatter 標籤（tags）的技能，包括新增、驗證、格式化與提取。

  當使用者提及以下關鍵字時觸發：
  - "添加 Obsidian 標籤"
  - "管理 Obsidian tags"
  - "驗證 Obsidian 標籤"
tags:
  - obsidian
  - tags
---
```

> [!NOTE]
> 此範例為**使用者要求型**技能，故可用「當使用者提及…時觸發」。行為規範型技能的範例請見 [file-naming-convention](../../file-naming-convention/SKILL.md)。

---

### 2. 使用 `>-` (不需要分行但原始碼需換行排版)

#### 📌 使用時機
當 Markdown 附屬檔案（例如 `references/` 底下的參照文件）的 `description` 是一段純段落的文字，不需要實際的分行與列表，但為了讓原始碼美觀、易讀，不希望單行文字過長時，使用 `>-`。

`>-` 會將程式碼中的換行符轉換成空格，並剔除結尾的多餘換行，使最終解析出的 metadata 呈現為單一長字串。

#### 範例
```yaml
---
title: AI 技能 Frontmatter 規格說明與範例
description: >-
  詳細定義 AI 技能 (Skills) 及所有相關 Markdown 檔案的 Frontmatter 規格。
  包括 description 欄位折疊與保留語法的使用時機、title 欄位使用時機、標籤的標準格式與正規化原則。
tags:
  - agents/skills/skill-creation
  - obsidian/frontmatter
---
```

> [!NOTE]
> 在現代 IDE 或 Git 版本控制中，避免單行字元超過 80 或 100 個字元是良好的程式碼習慣。
> 使用 `>-` 既可達到原始碼在編輯器中有分行折返的效果，又可確保最終 API 解析時是一條流暢的單行字串。


---

## 📌 Frontmatter `title` 欄位使用時機

### 使用時機
當以下三者不一致時，在 frontmatter 中使用 `title` 欄位記錄實際標題：
1. **檔案名稱**（如 `hook-experimental-compaction-autocontinue.md`）
2. **內文第一個 Heading**（如 `# Hook: experimental.compaction.autocontinue`）
3. **實際上想要表達的紀錄標題**

### 範例
```yaml
---
title: 深入分析 experimental.compaction.autocontinue 機制
tags:
  - opencode/plugin-system
  - opencode/hooks/autocontinue
---

# Hook: experimental.compaction.autocontinue

本文件深入剖析此實驗性機制的運作細節...
```

### 原則
- 🚫 **不要濫用**：當檔名與第一個 heading 已能清晰表達內容時，**不需要**加 `title`。
- 💡 **精準使用**：`title` 僅用於需要**不同於檔名與 heading 的自然語言表述**時。

---

## 🏷️ Markdown 檔案標籤化原則

所有 Markdown 檔案（無論是 Main SKILL.md 或是 `references/` 底下的 `.md` 檔案）都必須加上 `tags` 欄位。

### 正規化規則 (依據 `obsidian-fm-tags` 規範)

1. **一律使用小寫字母**：
   - ❌ `TypeScript`, `Node.js`
   - ✅ `typescript`, `nodejs`
2. **使用連字號分隔多詞**：
   - ❌ `code review`, `code_review`
   - ✅ `code-review`
3. **移除特殊字元**：
   - ❌ `c#`, `c++`
   - ✅ `csharp`, `cpp`
4. **使用斜線建立巢狀標籤**：
   - 用於分類與標記階層結構，如 `agents/skills` 或 `documentation/references`。
