---
name: readme-updater
description: |-
  Analyze monorepo or single projects, check and update README documentation.
  Use when users request
  (1) Update README,
  (2) Check README completeness,
  (3) "更新 README",
  (4) "檢查說明文件",
  (5) Documentation review,
  (6) "更新 package.json 描述 標籤".
  Supports docs directory references and sub-package README checks,
  and package.json (description/keywords) checks.
tags:
  - documentation/README
  - documentation
  - project-analysis
  - monorepo
  - agents/skills
---

# README Updater

Analyze project structure, check README completeness, and provide updates.

## Workflow

1. **Analyze project structure** - Determine if monorepo or single project — first try `ynpx @yarn-tool/ws-pkg-summary --workspace`, which performs this detection itself (fallback: path existence checks → read `lerna.json` → `pnpm-workspace.yaml` → `package.json`, **stop at first hit**)
2. **Collect paths only** - Record file/directory paths and existence-derived info; **no content reads**; first try `ynpx @yarn-tool/ws-pkg-summary --workspace` (no flag for single projects; on error → fallback to the original path scan); then build the **todo path list** and re-remind: **one by one**
3. **Check sub-packages** - For monorepos, process packages **one by one**; user's extra per-package tasks run in that package's turn (see Monorepo Handling). Sub-task/sub-agent groups: ONE BY ONE (analyze → update), report only at group end/stop
4. **Root README phase** - Analyze/update the root README (required: main project features/responsibilities, main sub-package intro; everything else optional) — **always runs after all paths finish**, unless the user asks to run it earlier
5. **Generate report** - List missing/outdated sections
6. **Apply updates** - After user confirmation

## Project Analysis

### Detect Monorepo

First try `ynpx @yarn-tool/ws-pkg-summary --workspace` — the command
performs this detection itself and tells you whether the project is a
monorepo (workspace) or a single project.

Fallback (command errors, or config confirmation is needed): prefer path
existence checks (`packages/`, `apps/` directories) first, then read
config files **in this order, stopping at the first hit**:

```
lerna.json → pnpm-workspace.yaml → package.json
```

- Stop as soon as monorepo path information (workspace globs/paths) is
  obtained — do **not** read all three files.
- `package.json` is only read if the first two did not yield the answer
  (e.g. `workspaces` field).
- Once detected, record only the workspace path patterns; do not carry
  other file contents forward.

### Collect Paths

Collection stage records **paths and existence-derived info only**.
Do not open, read, or scan file contents at this stage.

> Exception: the earlier **Detect Monorepo** stage may read config files,
> but only following its stop-at-first-hit rule above.

#### Fast path: structure exploration command (ws-pkg-summary)

First try collecting the package list and structure directly via command:

```bash
# monorepo (workspace)
ynpx @yarn-tool/ws-pkg-summary --workspace
# or
pnpm dlx @yarn-tool/ws-pkg-summary --workspace

# single project — no --workspace flag
ynpx @yarn-tool/ws-pkg-summary
# or
pnpm dlx @yarn-tool/ws-pkg-summary
```

- **Success** → take each package's name, path and Source/Test file distribution from the output, and fill them straight into the todo path list.
- **Error** → **fall back to the original approach**: list paths one by one from the directory structure (`packages/`, `apps/`, etc.).

```
ynpx @yarn-tool/ws-pkg-summary [--workspace]
    ├─ Success → package list (name + path) → todo list
    └─ Error   → fallback: original path scan (directory paths only, no content read)
```

- `--workspace` is **for monorepos only**; single projects run the command as-is, **without the flag**.
- The two launchers (`ynpx` / `pnpm dlx`) are equivalent — pick either, switch only if a direct call fails.
- This command only **lists packages and explores structure**; its output must not be used to decide "which package needs updating".
- Either way, the collection stage always ends with the same artifact: a **pure path todo list**.

| Source | Extract (path-level only) |
|--------|---------------------------|
| Root config files | Paths exist: `package.json`, `pyproject.toml`, lockfiles |
| `docs/` directory | Path exists; list file paths under it (names only) |
| Code structure | Top-level directory paths only |
| Sub-packages | Directory paths + package name from each dir path/manifest path, **or via `ynpx @yarn-tool/ws-pkg-summary [--workspace]`** (queue for one-by-one processing) |

Note: **README existence is NOT checked here.** Whether a package has a
README is determined later, inside that package's own processing turn.

All content reads (config values, README text, docs contents, code
internals) happen later, inside the turn where that item is processed.

## README Standard Sections

> **Scope:** the Required/Recommended list below applies to **sub-package READMEs**.
> **The root README has different requirements** — only "main project
> features/responsibilities" and "main sub-package intro" are required;
> everything else (including the Required items below) is optional, see
> the Root README section.

### Required

- **Title & Introduction** - Clear name, one-line description, badges
- **Features** - Main functionality, advantages
- **Installation** - Requirements, steps, dependencies; CLI packages lead with executor examples (see CLI Package Usage)
- **Usage** - Basic examples, common use cases
- **API Documentation** - Main APIs or links to docs
- **Configuration** - Options, environment variables, examples

### Recommended

- **Development** - Setup, build/test commands
- **Contributing** - How to contribute, code standards, PR workflow
- **License**
- **Changelog** - Or link to CHANGELOG.md
- **FAQ**
- **Related Resources**

## CLI Package Usage (Executor-first)

For packages that ship a CLI, show how to run it via a package executor
(one-off runner, npx-style) **in preference to** an install instruction —
the executor example comes first; an install step is only added when it
is genuinely needed.

- **Executor priority** - Explain the runners in this order: `ynpx` → `pnpm dlx` → `bunx` → `npx`.
- **Vary the runner across examples** - Use a different executor in each example (do not repeat one runner everywhere), so readers see the alternatives.
- **Other languages too** - The same executor-first concept applies to non-JS ecosystems: Python → `uvx` (e.g. `uvx --from git+https://github.com/bluelovers/mcp-retroarch mcp-retroarch`), or any ecosystem's standard one-off runner (`pipx run`, `docker run`, ...). Use the ecosystem's runner instead of an install step.

```bash
# 互動模式
pnpm dlx fnm-migration

# 預演：只列印將執行的安裝指令
ynpx fnm-migration --dry-run --from v20.11.0 --to v22.14.0 --all

# 不詢問 + 全部安裝
bunx fnm-migration --no-prompt --from v20.11.0 --to v22.14.0 --all

# 指定特定套件（規格照使用者輸入使用，不詢問版本號提示）
npx fnm-migration --no-prompt --from v20.11.0 --to v22.14.0 --packages lodash@4.17.21
```

```bash
# Python — uvx 執行器優先於安裝指令
uvx --from git+https://github.com/bluelovers/mcp-retroarch mcp-retroarch
```

## Monorepo Handling

### Sequential Package Processing (One by One)

After scanning and listing all packages, process each package individually
in sequence. Do **not** pre-read or pre-detect whether a package needs
updates/fixes before starting its cycle.

```
Scan & list all packages → queue: [pkg-A, pkg-B, pkg-C, ...]
    │
    ▼ (one by one, no pre-reading)
Process pkg-A completely (analyze → package.json → README → report → update)
    │
    ▼
Process pkg-B completely
    │
    ▼
...
```

#### Todo Path List (created once path collection finishes)

When the path collection stage finishes, immediately write a **todo list
of paths** before doing anything else:

```markdown
## TODO (one by one — paths only, no content read yet)

- [ ] packages/core
- [ ] packages/utils
- [ ] packages/cli
- [ ] README.md (root, global phase)
```

Self-reminder to repeat before starting:

> **ONE BY ONE. Do not pre-read. Do not batch-analyze.**
> Finish the current path's turn completely before touching the next path.

- Tick an item only when that path's own turn is fully finished.
- The todo list is a work queue, **not** an analysis result — listing a
  path here says nothing about whether it needs updates.

#### Ordering (deciding the processing order)

The queue order can be decided by either approach — pick one, no deep
analysis needed:

- **Top-down** - Root/outer paths first, then deeper levels
  (`packages/*` → `packages/core/*`)
- **Bottom-up** - Start from the deepest / innermost sub-folder packages,
  work up toward the outer level (`packages/core/*` → `packages/*`)

```
paths: [packages, packages/core, packages/core/deep, apps]

Bottom-up → packages/core/deep → packages/core → packages → apps
Top-down  → packages → packages/core → packages/core/deep → apps
```

- Bottom-up is a valid default when inner packages are the building
  blocks that outer levels depend on.
- Order only defines **sequence** — it does not imply analysis, and no
  path may be read just to decide the order.
- Root README stays last regardless of the chosen direction (unless the
  user asks to run it earlier).

Rules:

- **Collection = paths only** - The scan/list phase only records paths
  (directories, file locations) and what is directly known from their
  existence (e.g. "this package directory is empty"). No file contents
  are read during collection, and **README existence is not checked** —
  that is determined in the package's own processing turn.
- **No pre-detection** - Do not open a package's README or files in advance
  to decide if it "probably needs updating". Detection (including whether
  its README exists at all) happens only inside that package's own
  processing turn.
- **Complete one before the next** - Finish the full turn (analyze →
  package.json `description`/`keywords` → README → report → update) for
  the current package before moving to the next one.
- **User's extra instructions wait for their package's turn** - If the
  user gave additional per-package tasks (e.g. "rename X in utils",
  "add badges to cli"), do not execute them early or batch them elsewhere.
  Execute them **only inside that package's own processing turn**, after
  its analysis — as part of the same turn cycle (package.json → README →
  report → update).
  Instructions that target the root README or the whole repo follow the
  root/global phase instead.
- **Shallow cross-package reads only** - When a package references another
  package, read only the necessary content (e.g. package name, version,
  exported API surface). Do **not** dig into that package's internals,
  history, or full README; the referenced package will be processed on its
  own turn anyway.

#### Per-package Turn Order (within a package's turn)

Each package's own turn runs in this fixed order:

```
1. Analyze        - Read this package's files (first time it is read)
2. package.json   - Check / update `description` and `keywords`
3. README         - Check / update README sections  ← comes after package.json
4. Report         - List findings for this package
5. Update         - Apply changes after user confirmation
```

- **Checking/updating `description` / `keywords` is part of the package's
  turn** - Verify they exist, are non-empty, match the package's actual
  purpose, and stay consistent with the README intro (same terminology,
  same one-line pitch).
- **The README step runs after package.json** - Do not touch the README
  before `description` / `keywords` are checked; the README intro should
  be aligned with the final package.json wording, not the other way around.
- Both steps live in the same turn — no separate pre-pass over package.json
  files, and no deferring the README to a later batch.
- Root-level `package.json` fields follow the root/global phase, same as
  the root README.

#### Keywords Update Policy

**Never delete existing tags** - Existing keywords are only ever added to,
never removed.

**Exceptions to rewriting/removing existing tags** - The never-delete /
never-rewrite rule holds **unless** the tag meets one of these:

1. **A tag you added during this task** - It is not "existing" yet, so you
   may revise or drop it in the same run, or
2. **User-permitted** - The user explicitly permitted rewriting/removing it.

No other case allows touching an existing tag.

Merge procedure (when an update is warranted):

```
1. Assume no keywords exist yet → first draft the tag list `mine` you think
   best represents this package
2. Merge → final = mine (placed first) + original existing
3. Dedupe (keep first occurrence) → no alphabetical sorting needed
```

```
existing: ["create-by-tsdx", "parser", "cli"]
mine:     ["markdown", "parser"]

final = ["markdown", "parser", "create-by-tsdx", "cli"]
         └─ mine first ─┘ └── existing tags after dedup ──┘
```

**Special scaffolding tags (never delete)** - Scaffolding-tool markers
written when the package was created must be preserved verbatim, e.g.:

- `"create-by-yarn-tool"`
- `"create-by-tsdx"`

Treat this list as non-exhaustive: any `create-by-*` or similar
generator/scaffold marker gets the same protection.

**When to update (not every run)** - Prefer leaving `keywords` untouched,
but adding is still allowed:

- Existing tags no longer represent the package well (too few / too vague /
  missing the package's actual purpose), or
- This turn is already updating `description` — update keywords along with it
- Otherwise: **a better tag may be added** (append via the merge procedure
  above), but **never proactively rewrite or remove existing tags**
  (exceptions listed above)

- **No alphabetical sorting needed** - Order is not meaningful; keep `mine`
  first as defined above.
- **New tags must be in English** - Any tag you introduce must be in English
  (e.g. `markdown`, `cli`). The only exception: a non-English tag may stay
  **if it already exists in `keywords`** — those are preserved as-is under
  the never-delete rule, never re-added by you.
- New tags must match the English wording used in description/README.

### Grouped Dispatch (10+ packages / sub-tasks / sub-agents)

When the todo path list has **10 or more packages**, or when you plan to
hand work to **sub-tasks / sub-agents**, split the path list into groups
instead of dispatching everything at once.

Grouping rules:

- **Group size: 1~5 paths per group** - Paths only; no pre-read contents.
- **Max 3 groups per dispatch round** - Dispatch at most 3 groups at a
  time; wait for their results before dispatching the next round.
- **Still one by one inside each group** - Every group repeats the same
  self-reminder and processes its paths sequentially, never in parallel
  within the group.

#### Grouping Strategy

Preferred: group by **rough path-based association** — a simple, low-effort
guess based on the path strings alone. **No deep thinking, no file reads,
no dependency analysis.**

Signals usable from paths only (path strings are already collected):

- Shared parent directory — `packages/core-a`, `packages/core-b`
- Name prefix / scope — `@scope/utils-*`, `*-adapter`
- Directory area — `apps/*` vs `packages/*`, `plugins/*` vs `libs/*`
- Obvious keyword in the name — `auth`, `cli`, `docs`

```
paths: [packages/auth-core, packages/auth-jwt, packages/ui, packages/cli,
        libs/parser, packages/auth/core/deep]

Rough grouping (path strings only, no deep thinking):
  Group A [packages/auth-core, packages/auth-jwt, packages/auth/core/deep]  ← auth keyword (cross-level)
  Group B [packages/ui, packages/cli]                                       ← both under packages/
  Group C [libs/parser]                                                     ← libs/ area
```

Rules:

- **Cross-level grouping allowed** - A group does **not** have to keep paths
  at the same hierarchy level; paths from different depths or different
  parent directories may share a group if they associate roughly
  (e.g. `packages/auth` + `packages/auth/core/deep` + `libs/auth-utils`).
- **Rough is enough** - The guess only needs to be plausible; wrong grouping
  is harmless (it does not change correctness, only batching convenience).
- **Never read files for grouping** - Grouping must never trigger content
  reads; it happens right after path collection, before any package turn.
- Fallback: if paths give no signal, group sequentially in todo order
  (1~5 per group), regardless of level.

#### Sub-task / Sub-agent Turn Cycle

A group dispatched to a **sub-task / sub-agent** uses a different cycle
than the main task:

```
Main task (direct execution):  ONE BY ONE (analyze → update → report)
Sub-task / Sub-agent group:    ONE BY ONE (analyze → update)  →  report only at group end/stop
```

- Inside the group, each path runs **analyze → update only** — no
  per-package reporting between paths.
- The group **reports once** when it either:
  - **finishes** all its paths, or
  - **stops** (abandon rule triggered).
- Report content: results of every path processed + the list of abandoned
  (unprocessed) paths.

Abandon-and-report rule:

- If, during a group's sequential processing, a path turns out to need
  **large-scale or complex handling**, that group **automatically abandons
  its remaining paths** (do not attempt them) and **stops**.
- The group then reports **once**: what it completed + the list of
  abandoned paths.
- The main task collects all abandoned paths and **re-dispatches** them
  in a later round (again max 3 groups, 1~5 paths each).

```
todo: 12 paths
  ├─ Round 1 → Group A [1-5] + Group B [6-10] + Group C [11-12]   (max 3 groups)
  │     └─ Group B hits a complex pkg at path 8
  │           → abandon 9, 10 → report: [9, 10] unprocessed
  ├─ Round 2 → main task re-dispatches abandoned paths (grouped again)
  └─ ... until todo list is fully ticked (or user is consulted)
```

- Abandoned ≠ skipped: every path must eventually be either processed or
  explicitly reported as unprocessed to the user.

### Root README

**Core responsibility (required):**

- **Describe what this project does** - Its main features, responsibilities
  and scope
- **Introduce the main sub-packages** - List the main sub-packages with
  purposes

**Everything else is optional (not mandatory):**

The following items **do not have to be written**; add them only when needed:

- Overall project architecture
- Monorepo development guide
- Package dependency relationships
- Plus every item outside Required in the README Standard Sections

```
Root README responsibilities:
    ├─ Required → main project features/responsibilities, main sub-package intro
    └─ Optional → architecture, dev guide, dependencies, other sections (as needed)
```

#### When to run (always last)

- **Root README analysis/update always runs after every path (all packages
  in the todo list) has finished** — including its root-level `package.json`
  fields.
- **Exception: only when the user explicitly asks to run it earlier.**
- When building the todo list during collection, put the root README at the
  **very end** of the list (tagged `root, global phase`) to visualize this
  order.

### Sub-package README

Each should include:
- Package name and purpose
- Installation (from monorepo or standalone)
- Usage examples
- API docs or links
- Relationships with other packages

## docs Directory Integration

If `docs/` exists:

1. README should contain **overview & quick start**
2. Link to detailed docs for in-depth content
3. Avoid duplication

Example documentation section:
```markdown
## Documentation

- [Architecture](./docs/architecture.md)
- [API Reference](./docs/api.md)
- [Configuration Guide](./docs/configuration.md)
```

## Output Format

Generate analysis report:

```markdown
# README Analysis Report

## Project Type
- [x] Monorepo / [ ] Single Project

## Root README Status

### Required
#### ✓ Complete
- Main project features/responsibilities
- Main sub-package intro

#### ✗ Missing or Outdated
- Main sub-package intro (missing)

### Optional (only list items that exist but are outdated; absent items are not missing)
- Installation (version outdated)
- Architecture (not written → not listed as missing)

## Sub-Packages Status

| Package | package.json (description/keywords) | README Exists | Completeness | Issues |
|---------|--------------------------------------|---------------|--------------|--------|
| @scope/core | ✓ / ✓ | ✓ | 90% | Missing config section |
| @scope/utils | ✗ / outdated | ✓ | 60% | description empty; keywords missing |
| @scope/cli | ✓ / ✗ | ✗ | 0% | README not found |

## Suggested Updates

### 1. Add Sub-packages Introduction (required)
[Example content...]

### 2. (optional, only when the user asks) Add Architecture Section
[Example content...]

## docs Directory

- `docs/architecture.md` - Architecture overview
- `docs/api.md` - API documentation

Recommend adding documentation index to README.
```

## Critical Constraints

- **Consistency** - All READMEs use same format style
- **Traditional Chinese** - Use Taiwan terminology for descriptions
- **Key terms** - Add English in parentheses for clarity: `快取 (Cache)`
- **Code examples** - Keep original language, add bilingual comments; **read** [bilingual-standardization-rule](../bilingual-standardization-rule/SKILL.md) (SSoT) before writing bilingual content — "Chinese + English" is not the rules
- **Link validity** - Ensure internal links point to correct files
- **Version info** - Match version numbers with package.json
- **Avoid duplication** - Link to docs instead of repeating content

## Generic Sections Constraint

### Sections not to add proactively

When the following concepts **do not exist** in the README, **unless the
user explicitly asks**, do not write them in:

- `## author` - Author info
- `## 相容性` - Compatibility (e.g. Node.js version requirement)
- `## 貢獻` - Contributing (e.g. "歡迎提交 Issue 和 Pull Request!")
- `## 授權` - License (e.g. "ISC License")

### Decision logic

```
Check the existing README
    │
    ▼
Does the section exist?
    │
    ├─ Yes → keep the original content, optionally update it
    │
    └─ No → do not add it proactively, unless the user explicitly asks
```

### Examples

```markdown
# Bad example (should not be added proactively)

## author
John Doe

## 相容性
- Node.js >= 12

## 貢獻
歡迎提交 Issue 和 Pull Request！

## 授權
ISC License
```

```markdown
# Correct approach

If the user asks to update the README:
- Analyze the existing content first
- Only fill in missing core sections (e.g. Installation, Usage)
- Do not add the generic sections above unless explicitly asked
```

## Negative Examples (what not to do)

The following behaviors **violate the one by one / no-pre-read principle**,
even when they seem "more efficient".

### Parallel pre-read / scan first, confirm later

> **Wrong example:**
> "Analyzing this single project is expensive (xx sub-packages), so I will
> first collect every package's README and source status in parallel,
> compile a report, and then confirm the update scope with you."

Why it is wrong:

- **Parallel collection** = pre-reading all package contents, skipping the
  one by one turn cycle
- **Compile a report before confirming** = making analysis judgments during
  the collection stage, violating "collection = paths only"
- The whole batch of package contents gets read at once, turning this run
  into pre-read + batch analysis

Correct approach:

```markdown
1. Collection stage → record paths only, todo list + self-reminder ONE BY ONE
2. Process the first package in order → analyze → report (may confirm this
   package's scope with the user first)
3. Move to the next package only after the current one is done
4. (10+ packages) grouped dispatch: max 3 groups per round, 1~5 paths each,
   still one by one inside each group
```

### Other prohibited behaviors

- ❌ **Batch pre-read** - Opening many packages' README/source files at once for status comparison
- ❌ **Judging during collection** - Marking "this package is outdated / needs updating" on the path list
- ❌ **Executing the user's extra instructions early** - Starting them before the package's turn begins
- ❌ **Cross-package deep digging** - Reading a referenced package's full README, git history, or internals
- ❌ **Parallel processing within a group** - Handling multiple paths in the same group simultaneously during grouped dispatch
- ❌ **Silent skipping** - Abandoned paths not reported, disappearing from the list
- ❌ **Processing the root README early** - Analyzing/updating the root README before all package paths finish (unless the user asks to run it earlier)
- ❌ **Per-package reporting from sub-tasks** - A sub-task/sub-agent group reporting after each package inside the group (it should report once, at group end or stop)
- ❌ **Reading files / deep thinking for grouping** - The grouping strategy only makes a rough guess from path strings; do not read file contents or run dependency analysis for it
- ❌ **Deleting existing keywords** - Keywords only grow, never shrink; especially `create-by-yarn-tool`, `create-by-tsdx` and other creation-time markers must never be removed. Only two exceptions: the tag was added by you during this task, or the user explicitly permitted it
- ❌ **Rewriting keywords every run** - No need to update every run; a better tag may be "added" (English only), but existing tags must never be rewritten or removed

## Example Workflow

```
User: Update README, and in utils add a bencharks section, in cli fix the version badge

1. Analyze structure → Monorepo detected (packages/ exists)
2. Collect paths only → try `ynpx @yarn-tool/ws-pkg-summary --workspace` → queue: [core, utils, cli]
   (on error → fallback: record paths of configs, docs/, package dirs; no file contents read; README existence NOT checked yet; extra user tasks held, not started)
3. Process core → read files now → check package.json description/keywords ✓ → README ✓ → next
4. Process utils → package.json: description empty, keywords outdated → update (after confirmation)
   → then README (after package.json): missing usage examples → report + update
   → then execute user's extra task for utils (add bencharks section)
5. Process cli → package.json: keywords missing → update
   → then README: path missing → report + create (after confirmation)
   → then execute user's extra task for cli (fix version badge)
   (cross-package references read shallowly only, e.g. names/versions)
6. Root README phase (runs after ALL paths finish) → Analyze root README →
   project feature intro insufficient, main sub-package intro missing (required);
   architecture section is optional, not listed as missing
7. Generate combined report → Root + per-package status table
8. Execute updates → After user confirmation
```

Sub-agent group variant (same run, groups dispatched):

```
Group B (sub-agent): ONE BY ONE (analyze → update) for [utils, cli]
  → no per-package reporting inside the group
  → report once at group end: completed results + abandoned path list
  → if a complex package appears mid-way → abandon remaining paths and stop → report
Root README phase → still runs after every path (including re-dispatched paths) finishes
```
