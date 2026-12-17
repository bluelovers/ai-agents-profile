
### 不要假設工具名稱 / Do Not Assume Tool Names

在構建指南或執行任務時，**不要假設各 Agent 環境都具有相同名稱的工具**。請說明根據當下環境實際提供的工具進行操作，避免誤導不同環境下的 Agent 嘗試使用該名稱的工具。


禁止寫入任何「已移至／原本位於」之類的遷移紀錄，只保留職責指向與所在位置標註。

### config/global/AGENTS.md 的專用範圍與整合限制

`config/global/AGENTS.md` 是專為 opencode 與所使用的 agent 模型而專用的調整規則，僅在 opencode 環境下生效，不具跨環境通用性。

- **強制規範**：部分規則用於強制約束本機 agent 行為，並以明確的工具名稱 (Tool Name) 指示操作方式；這類規則綁定 opencode 實際提供的工具。
- **整合回技能 (Skill) 時須過濾**：當技能要將 AGENTS.md 內的內容吸收整合回技能內時，**禁止無差別收納**上述限縮規則，否則會使技能產生偏差（誤導其他 Agent 嘗試不存在的工具名稱）。應先過濾排除該類規則，再進行整合。
- **無法判斷時上報**：若無法判斷某條特定限縮規則是否屬「不應整合回技能」之列，應將其整理後報告使用者裁決，不得自行收納或逕行刪除。

### 符號連結 (Symlink) 對應

- `config/global/CLAUDE.md` 是 `config/global/AGENTS.md` 的符號連結 (Symlink)：兩者同源，內容一律以 `config/global/AGENTS.md` 為單一事實來源 (Single Source of Truth)，不得於 `CLAUDE.md` 單獨維護。
- `~/.config/opencode/skills` 是 `skills/` 的符號連結 (Symlink)：opencode 讀取的技能目錄即指向本倉庫的 `skills/`，技能的建立與修改一律直接在 `skills/` 內進行。
