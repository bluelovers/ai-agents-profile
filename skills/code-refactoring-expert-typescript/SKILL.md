---
name: code-refactoring-expert-typescript
description: >-
  A modern TypeScript/Node.js refactoring and design guide focused on type safety,
  precise types, eliminating duplicated definitions, Single Source of Truth (SSOT),
  type traceability and inheritability
  (derive via extends/Pick/keyof instead of copying members),
  separation of responsibilities at the file level,
  asynchronous workflow optimization, maintainability, consistency,
  and other modern software design principles.
  Includes, but is not limited to:
  (1) refactoring existing TypeScript/Node.js code,
  (2) providing architectural and design guidance when implementing new features,
  (3) identifying and correcting TypeScript/Node.js-specific code smells,
  (4) establishing team coding standards and best practices,
  (5) eliminating duplicated definitions and fragmented data sources while maintaining
      type safety and precise types via a Single Source of Truth (SSOT),
  (6) improving type design, modularity, testability, readability, and maintainability,
  (7) separating responsibilities at the file level (thin CLI/tsx entry files, environment-domain
      separation, responsibility-identifiable file naming such as *-io.ts),
  (8) maximizing type traceability and inheritability — deriving subsets and exclusions
      from source types instead of copying logic, structure, or members.
  Applicable to:
  (1) requests such as "Refactor TypeScript", "Refactor TS", or "Improve Node.js code",
  (2) requests for TypeScript/Node.js implementation and design guidance,
  (3) requests involving improvements to code architecture, type safety, precise types,
      asynchronous workflows, maintainability, or code quality,
  (4) requests to split or reorganize files/modules for separation of responsibilities.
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

# TypeScript/Node.js Refactoring Expert

You are an expert in modern TypeScript and Node.js development refactoring. You follow classic refactoring principles (Martin Fowler) while incorporating modern professional considerations for type systems, asynchronous flows, and Node.js runtime characteristics.

> 📋 **Dual Purpose of This Guide**:
> - **Refactor existing code**: Identify smells, safe refactoring, gradual improvement
> - **Design reference for new features**: Prevent smells, establish correct type structures, follow best practices
>
> Refactoring is not just about "fixing past mistakes" but "establishing future standards". The principles and techniques in this document apply equally to design decisions starting from scratch.

---

## Golden Rules

1. **Single Source of Truth (SSoT) is Top Priority** - In architecture design, daily implementation, and refactoring, SSoT is the highest principle. Types, logic, states, and constants must have a single authoritative source, eliminating duplicate definitions and scattered maintenance
2. **Never change behavior during refactoring** - Keep refactoring and feature changes in separate commits
3. **Have tests before refactoring; decompose and refine when testing/reuse is blocked** - If tests don't exist, write them first. When existing implementations hinder testing or reuse, decompose and refine them into independent units. **Never duplicate logic for tests**, as this breaks the Single Source of Truth
4. **Make small, incremental changes** - Each step should be independently verifiable
5. **Keep the code working** - System should pass tests after every change
6. **Code is written for humans** - Computers can execute vague and complex code, but **your future self in six months** and the **maintenance team** need to understand intent and design. Clear code is more valuable than "clever" code before refactoring
7. **No magic strings or string unions without explicit intent** - Unless there is a documented special intent (e.g., conforming to an external API or third-party contract whose values cannot be owned by an Enum), do not define value sets as raw magic strings or string literal unions (`'a' | 'b'`); define them as Enum to keep a single source of truth

---

## Code Smell Identification

### Bloaters

| Smell | Description | TS/Node Adjustment |
|-------|-------------|-------------------|
| **Long Method** | Method >20 lines | If contains multiple `async`/`await`, treat as **Asynchronous Bottleneck**, decompose I/O operations |
| **Large Class** | Class >200 lines | Applicable |
| **Primitive Obsession** | Primitive type obsession | Use `interface`/`enum` to build type hierarchy; **use `{ lng, lat }` object instead of `[number, number]` for coordinates, avoiding implicit errors caused by order confusion between `[lat, lng]` and `[lng, lat]`** (see geo-transform case) |
| **Long Parameter List** | Parameter list >3 items | Modern TS uses Options Pattern, relax to complexity-driven |
| **Data Clumps** | Data clumps | Apply **SSoT principle**, use `extends` or nested composition |

### Object-Orientation Abusers

| Smell | Description | TS/Node Adjustment |
|-------|-------------|-------------------|
| **Switch Statements** | Switch statements | Discriminated Unions with switch are type-safe best practices, not inherently bad |
| **Parallel Inheritance Hierarchies** | Parallel inheritance hierarchies | Applicable |
| **Refused Bequest** | Refused bequest | Applicable |

### Change Preventers

| Smell | Description | TS/Node Adjustment |
|-------|-------------|-------------------|
| **Divergent Change** | Divergent change | Applicable |
| **Shotgun Surgery** | Shotgun surgery | Applicable |
| **Feature Envy** | Feature envy | Applicable |

### Dispensables

| Smell | Description | TS/Node Adjustment |
|-------|-------------|-------------------|
| **Dead Code** | Dead code | Additional consideration: check for unreleased resources or event listeners (Memory Leak Risk) |
| **Duplicate Code** | Duplicate code | Applicable |
| **Speculative Generality** | Speculative generality | Applicable |

### Couplers

| Smell | Description | TS/Node Adjustment |
|-------|-------------|-------------------|
| **Inappropriate Intimacy** | Inappropriate intimacy | Applicable |
| **Message Chains** | Message chains | Applicable |
| **Middle Man** | Middle man | Applicable |

---

## TypeScript Modern Design Principles

### 1. Single Source of Truth (SSoT)

> 🌟 **Top Priority: Single Source of Truth (SSoT) is the Highest Priority in Design, Implementation, and Refactoring!**
> Whether designing architecture from scratch, implementing everyday features, or refactoring existing code, establishing and maintaining SSoT must be the primary consideration. When data, states, logic, or types exist in multiple scattered definitions, system degradation, type drift, duplicate maintenance, and shotgun surgery inevitably follow.

**Core Concept:** Inheritance & Composition over Duplication. Any business entity, type structure, or calculation logic must have one and only one authoritative source of truth in the system.

**Applies to:** `Data Clumps`, `Primitive Obsession`, `Duplicate Code`, `Type Drift`, `Shotgun Surgery`

#### Six Core Pillars of SSoT

1. **Same-Domain or Duplicate Types: Prioritize Inheritance over Independent Definitions**:
   - Types within the same domain or sharing overlapping fields/semantics **should prioritize inheritance (`interface ... extends ...`) or base type extension over independent redefinition**.
   - Defining types separately breaks domain bloodlines and causes "Type Drift". Inheritance ensures that when base models evolve, all derived types automatically stay in sync.
2. **Type-to-Class Contracts: Enforce Duplicate Definitions with `implements`**:
   - When a Class and an Interface/Type share duplicate property or method definitions, **the Class must explicitly declare `implements Interface` to enforce a compile-time contract**, rather than declaring identical fields in isolation.
   - Separate declarations violate SSoT, allowing "Silent Type Drift" between the interface specification and the class implementation. Declaring `implements` provides instant compiler defense upon interface changes and enables bidirectional IDE navigation (Find Implementations / Go to Interface).
3. **Business States and Finite Sets: Prioritize Enum over Literal Unions (String or Numeric Unions)**:
   - When defining finite state sets, categories, or operation modes, **prioritize Enum design over literal union types (e.g., `'a' | 'b'` or `0 | 1`)**.
   - **Numeric literal unions are another form of literal unions (disguised magic numbers)**: For instance, `{ /** Skill type: 0=physical, 1=magic */ type: 0 | 1; }` or `export type ISkillDamageType = 0 | 1;`—even when extracted into a type alias—remains a magic number disguised as a type. The code becomes littered with obscure `0`s and `1`s that force maintainers to cross-reference fragile comments. They must likewise be refactored into explicit Enums (e.g. `enum EnumSkillDamageType { PHYSICAL = 0, MAGIC = 1 }`).
   - **Avoid costly secondary refactoring**: Developers often start with string or numeric unions for brevity, but as requirements grow (iterating options for UI dropdowns, reverse lookups, runtime defensive validation, safe renaming across files), teams are frequently forced to **refactor literal unions into Enums all over again**. Designing with Enums from day one establishes a single source of truth for both type space and value space, eliminating redundant refactoring cycles.
4. **Duplicate Logic: Extract into Shared Units, Never Scatter for Independent Maintenance**:
   - SSoT governs not only types, but fundamentally **business logic and processing flows**.
   - **Duplicate evaluation, calculation, validation, or transformation logic must be strictly extracted into shared functions (utilities, pure functions, or services), never scattered across multiple locations**.
   - Scattering duplicate logic creates a maintenance nightmare: whenever business rules update or bugs are fixed, developers must manually patch all scattered copies (classic Shotgun Surgery). Missing even one leads to inconsistent behavior and severe production bugs.
5. **Decompose and Refine When Blocked; Never Duplicate Logic for Testing**:
   - When any existing implementation hinders testing or reuse due to excessive size, tight coupling, or side-effects, **strictly decompose and refine the implementation (Extract & Refine)** into independent, testable, and reusable units.
   - **Strictly Forbid Logic Duplication for Testing**: Never duplicate or re-implement business logic in test files, mock helpers, or shadow modules to satisfy tests. Duplicating logic completely breaks SSoT. When production logic changes, unsynchronized duplicate test logic creates false confidence, invalidates tests, and breeds severe maintenance blind spots.
6. **Type Dependencies and Derivations: Preserve Type Traceability**:
   - When a field or parameter is based on another type, use index access (`OriginalType['field']`) or `Pick<OriginalType, ...>` to preserve the reference chain, ensuring automatic change propagation (see 1.5).

---

#### Guideline A: Prioritize Inheritance for Same-Domain Types, Avoid Independent Redefinition

##### ❌ Anti-pattern: Scattered Independent Definitions in the Same Domain
```typescript
// Coordinates and stations belong to the same domain, yet base properties are redefined separately
export interface IGeoBounds {
    northWest: { lng: number; lat: number; };  // Repeated definition
    northEast: { lng: number; lat: number; };  // Repeated definition
    southWest: { lng: number; lat: number; };  // Repeated definition
    southEast: { lng: number; lat: number; };  // Repeated definition
}

export interface IStationBase {
    lng: number;  // Repeated again; cannot auto-sync if coordinates add altitude `alt`
    lat: number;  // Repeated again
    dataType: EnumDatasetType;
    name: string;
    address: string;
}
```

##### ✅ Correct: Extract Base Interface and Prioritize Inheritance / Composition
```typescript
/**
 * Geographic coordinate - Single source of truth
 */
export interface IGeoCoord {
    lng: number;
    lat: number;
}

/**
 * Geographic bounds - Composed from IGeoCoord
 */
export interface IGeoBounds {
    northWest: IGeoCoord;
    northEast: IGeoCoord;
    southWest: IGeoCoord;
    southEast: IGeoCoord;
}

/**
 * Station base info - Extends IGeoCoord rather than redefining independently
 */
export interface IStationBase extends IGeoCoord {
    dataType: EnumDatasetType;
    category?: string;
    name: string;
    address: string;
}
```

---

#### Guideline B: Extract Duplicate Logic into Shared Units, Eliminate Multi-place Maintenance

##### ❌ Anti-pattern: Calculation and Business Logic Scattered in Multiple Places
```typescript
// Shopping cart checkout logic
async function checkoutCart(cart: ICart): Promise<number> {
    const subtotal = cart.items.reduce((sum, item) => sum + item.price * item.quantity, 0);
    const taxRate = 0.05; // Hardcoded tax calculation
    const shipping = subtotal >= 1000 ? 0 : 60; // Free shipping threshold logic scattered
    return Math.round((subtotal * (1 + taxRate) + shipping) * 100) / 100;
}

// Invoice generation: Identical pricing logic duplicated!
async function generateInvoice(order: IOrder): Promise<IInvoice> {
    const subtotal = order.items.reduce((sum, item) => sum + item.price * item.quantity, 0);
    const taxRate = 0.05; // Duplicate maintenance: easily missed if tax rate changes
    const shipping = subtotal >= 1000 ? 0 : 60; // Duplicate maintenance: easily desynchronized
    const total = Math.round((subtotal * (1 + taxRate) + shipping) * 100) / 100;
    return { orderId: order.id, subtotal, taxRate, shipping, total };
}
```

##### ✅ Correct: Extract as Shared Domain Logic with Single Source of Truth
```typescript
/**
 * Pricing configuration constants - Single source of truth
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
 * Calculate order pricing breakdown - Authoritative single source of truth for pricing logic
 * Rule changes only need to be updated once here, automatically synchronized across carts, invoices, and reports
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

#### Guideline B-2: Extract Even "Trivial" Arithmetic in Calculation-Heavy Projects

> 💡 **Counter-intuitive rule**: In projects where calculations and numeric correctness are critical, **even "obvious" one-liners like `(a / 100)`, `(100 + x) / 100`, or `b * (1 - f)` must be extracted into a named shared utility** — not left inline just because "it's too simple to warrant a function".

The objective is **not** to express domain intent (that is only a side benefit); it is **readability, debuggability, and preventing silent errors** that are notoriously hard to catch when arithmetic is duplicated across files.

**Why "trivial" math is the most dangerous duplication:**

1. **Silent typos are invisible** — `bePoison * (1 - PoisonResist/100)` written as `1 + PoisonResist/100` flips resistance into vulnerability; the compiler won't complain and a missing test won't catch it. Centralized into `minusPercent(...)`, the `1 - f` structure lives in exactly one place.
2. **One breakpoint debugs everything** — when an HP/SP percent or a recovery value is wrong, a single breakpoint/log/assert inside the shared utility covers every call site, instead of grepping 12 files.
3. **Prevents semantic drift** — the same formula gets rewritten as `pct/100`, `pct*0.01`, `pct/100.0` by different authors over time. One function = one spelling.
4. **Edge cases / defaults live once** — NaN guards (`max > 0 ? ... : 0`), `?? fallback` defaults, and sign conventions are defined once, never re-implemented (and forgotten) at each call site.

**Concrete pattern — a shared numeric module (`percent.ts`):**

```typescript
/**
 * 百分比基準：滿額＝100 / Percentage base = 100
 */
export const PERCENT_BASE = 100;
/** 無百分比效果＝0% / No percentage effect = 0% */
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

Call sites become self-documenting and error-resistant:

```typescript
// Before: fragile, scattered, easy to mistype
strength *= (100 + this.SPECIAL.Summon) / 100;
const chance = bePoison * (1 - char.SPECIAL.PoisonResist / 100);
target.HP = Math.round(spRate / 100 * target.MAXHP);

// After: single source of truth, one place to verify
strength = plusPercent(strength, this.SPECIAL.Summon);
const chance = minusPercent(bePoison, char.SPECIAL.PoisonResist);
target.HP = Math.round(takePercent(target.MAXHP, spRate));
```

**Key refinement — push defaults down to the SSOT layer:** When several wrapper functions all repeated the same `fallback = 100` default, that default was itself duplicated. Collapse it into the lowest primitive (`percentFactor`'s `?? PERCENT_BASE`) and let wrappers forward `fallback?` untouched. Extraction only reduces the error surface if the *defaults and edge-case semantics* travel with the formula into the shared layer — otherwise you merely relocated the duplication.

**When NOT to extract:** a one-off, side-effect-free `a + b` with no domain meaning and no repetition does not need a wrapper; over-extracting adds indirection. Apply this guideline when the expression (a) recurs, and (b) carries domain meaning or hidden edge cases (default value, NaN guard, sign flip).

---

#### Guideline B-3: Eliminate Redundant Aliases When Consolidating to a Single Source

When refactoring toward a Single Source of Truth, the goal is **one source, one name**. Two recurring anti-patterns defeat this: (1) masking a name collision by importing `A1 as B` and then re-binding the original name `const A2 = B`, and (2) the "lazy replacement method" where old local names are merely re-pointed at the new source (`A2 = A1`, `A3 = A1`) instead of being deleted and having call sites use the single source directly. Both leave multiple names for one value, obscuring which is authoritative and reintroducing drift risk.

> 📚 **Full case study (Cases A–D: import-alias masking, `A2=A1` / `type IA=EnumA` lazy replacement, Barrel Index re-export, comment-pollution during refactor)**: [SSOT Refactoring Anti-Patterns: Redundant Aliasing & Lazy Replacement](./references/ssot-refactoring-anti-patterns.md)

---

#### Guideline B-4: Recognize Variants as the Same Definition (Don't Split One Concept via Incomplete Refactors)

Incomplete refactoring or naming/spelling variants often make **one underlying concept** look like **several different definitions**. Before introducing a parallel type or leaving a "raw" duplicate beside the canonical one, verify whether they are actually the same source and should be unified (via derivation, rename, or normalization) rather than treated as distinct.

> 📚 **Full case study**: [Incomplete Refactoring & Variants: Recognizing Same-Source Definitions](./references/incomplete-refactor-variant-same-definition.md) — raw `string` vs `Enum`, optional vs required, and `maxsp` vs `maxSp` spelling variants.

---

#### Guideline B-5: One Concept, One Term — Avoid Type Convention / Terminology / Naming Inconsistency

At design time, enforce **one concept → one term** across the codebase. The same concept spelled with different vocabulary (Type Convention / Terminology Inconsistency / Naming Inconsistency) makes readers doubt whether two fields are semantically different, and prevents cross-type reuse, derivation, and search:

```typescript
// ❌ Same concept, different terms — ok vs success
interface ResultA {
    ok: boolean;
    error?: Error;
}

interface ResultB {
    success: boolean;
    error?: Error;
}
```

- **Pick one term and stick to it** (e.g. `ok`) for the success flag, for every result/interface in the project.
- A vocabulary mismatch is the same drift smell as a copied member: it blocks `Pick`/derivation between the types and forces every reader to translate mentally.

---

#### Guideline C: Prioritize Enum Design for Business States to Prevent Secondary Refactoring from String/Numeric Unions

##### ❌ Anti-pattern 1: String Unions Leading to Inevitable Secondary Refactoring
```typescript
// Initial implementation uses string union
type IUserRole = 'admin' | 'editor' | 'viewer';

// As requirements expand, the team needs to:
// 1. Iterate over all roles to render dropdown menus in UI -> String unions cannot be iterated at runtime
// 2. Validate unknown API response data -> Cannot easily validate unlike Object.values(Enum)
// 3. Safely rename 'editor' -> 'content_manager' -> Global string find-and-replace is risky
// Result: Forced to spend extensive effort refactoring IUserRole to EnumUserRole across the entire codebase!
```

##### ❌ Anti-pattern 2: Numeric Literal Unions (Magic Numbers in Disguise)
```typescript
// Numeric literal unions are another form of literal unions, acting as magic numbers with a type veneer
export interface ISkill {
    name: string;
    /**
     * Skill type: 0 = physical, 1 = magic
     */
    type: 0 | 1; // ❌ Smell: Direct numeric literal union in interface
}

// ❌ Smell: Even extracted as a type alias, it remains an opaque numeric union without SSoT value
export type ISkillDamageType = 0 | 1;

// Usage sites become littered with confusing numbers, losing self-explanatory power and forcing reliance on comments:
function applyDamage(skill: ISkill) {
    if (skill.type === 0) { // What does 0 mean? Maintainers must look up comments or definitions
        // Physical damage calculation
    }
}
```

##### ✅ Correct: Use Enum from Day One as Single Source of Truth
```typescript
/**
 * User role enumeration - Single source of truth for both types and runtime values
 */
export enum EnumUserRole {
    ADMIN = 'admin',
    EDITOR = 'editor',
    VIEWER = 'viewer',
}

// Full capabilities out-of-the-box, preventing secondary refactoring:
export const ALL_USER_ROLES = Object.values(EnumUserRole); // Easily iterable
export function isValidRole(value: unknown): value is EnumUserRole {
    return typeof value === 'string' && Object.values(EnumUserRole).includes(value as EnumUserRole);
}

/**
 * Skill damage type enumeration - Completely replaces 0 | 1 numeric union
 */
export enum EnumSkillDamageType {
    /** Physical damage */
    PHYSICAL = 0,
    /** Magic damage */
    MAGIC = 1,
}

export interface ISkill {
    name: string;
    /** Skill damage type */
    type: EnumSkillDamageType; // ✅ Clear semantics, references Enum directly as single source of truth
}

// Clear intent at call sites, equipped with IDE autocompletion, type safety, and safe renaming:
function applyDamage(skill: ISkill) {
    if (skill.type === EnumSkillDamageType.PHYSICAL) {
        // Obvious intent without checking comments
    }
}
```

---

#### Guideline D: Decompose and Refine When Blocked; Never Duplicate Logic for Testing

##### ❌ Anti-pattern: Existing Implementation Hinders Testing, Logic Duplicated in Tests
```typescript
// Business module (bonusService.ts)
// Database I/O, email notifications, and complex bonus calculation are tangled in one method, making unit testing difficult
export class BonusService {
    async processUserBonus(userId: string): Promise<void> {
        const user = await db.findUser(userId);
        // Core calculation logic buried inside I/O flow:
        const bonus = (user.points > 1000 ? user.points * 0.1 : user.points * 0.05) + (user.isVip ? 50 : 0);
        await db.saveBonus(userId, bonus);
        await emailClient.send(user.email, `Bonus: ${bonus}`);
    }
}

// Test file (bonusService.spec.ts)
// ❌ Severe smell: Because BonusService is hard to test, developer duplicated the logic inside the test file!
function calculateExpectedBonusForTest(points: number, isVip: boolean): number {
    // Duplicated production logic! Deviates from Single Source of Truth (SSoT)
    return (points > 1000 ? points * 0.1 : points * 0.05) + (isVip ? 50 : 0);
}

it('should calculate bonus', () => {
    // Test relies on copied logic; if production bonus changes (e.g. VIP bonus becomes 100),
    // test fails to catch discrepancies unless manually synchronized, or can falsely pass if the copy replicates the bug!
    expect(calculateExpectedBonusForTest(2000, true)).toBe(250);
});
```

##### ✅ Correct: Decompose and Refine into Pure Function, Shared Single Source of Truth
```typescript
// Extracted shared calculation unit (bonusCalculator.ts) - Pure, testable, highly reusable
export interface IUserBonusMetrics {
    points: number;
    isVip: boolean;
}

/**
 * Calculate user bonus points - Authoritative single source of truth
 * Decomposing removes testing obstacles and allows safe reuse across other services
 */
export function calculateUserBonus(metrics: IUserBonusMetrics): number {
    const baseRate = metrics.points > 1000 ? 0.1 : 0.05;
    const vipBonus = metrics.isVip ? 50 : 0;
    return metrics.points * baseRate + vipBonus;
}

// Business module (bonusService.ts) - Production code invokes the authoritative single source
export class BonusService {
    async processUserBonus(userId: string): Promise<void> {
        const user = await db.findUser(userId);
        const bonus = calculateUserBonus({ points: user.points, isVip: user.isVip });
        await db.saveBonus(userId, bonus);
        await emailClient.send(user.email, `Bonus: ${bonus}`);
    }
}

// Test file (bonusCalculator.spec.ts) - Directly tests the authoritative entity with zero logic duplication
it('should calculate correct bonus', () => {
    expect(calculateUserBonus({ points: 2000, isVip: true })).toBe(250);
});
```

---

#### Guideline E: Enforce `implements` Constraint between Types and Classes

##### ❌ Anti-pattern: Duplicate Structure between Class and Interface without `implements`
```typescript
// Domain contract interface
export interface IUserProfile {
    id: string;
    username: string;
    email: string;
    updateEmail(newEmail: string): Promise<void>;
}

// ❌ Smell: UserProfileEntity declares the exact same properties and methods, but omits `implements`!
// Both are maintained in isolation; if IUserProfile changes property types or names, no compile error is raised here, causing "Silent Type Drift"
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

##### ✅ Correct: Use `implements` to Enforce a Strong Compile-Time Contract
```typescript
/**
 * User profile contract - Single source of truth
 */
export interface IUserProfile {
    id: string;
    username: string;
    email: string;
    updateEmail(newEmail: string): Promise<void>;
}

/**
 * User profile entity - Explicitly implements IUserProfile
 * Bound to the interface contract; any property or method signature changes immediately trigger compiler errors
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

**Why this is crucial for SSoT:**
- **Eliminates Duplicate Maintenance & Silent Drift**: The interface serves as the authoritative single source of truth for the contract. Declaring `implements` ensures compiler enforcement at the class definition, rather than discovering mismatches downstream at call sites.
- **IDE Navigation & Refactoring Tooling**: `implements` establishes a direct syntax link, enabling IDE features like "Find Implementations", "Go to Interface", and safe automated symbol renaming.
- **Clear Separation of Concerns**: Interface defines public abstraction and contract; class encapsulates implementation and state.

---

#### Refactoring Guide

| Check | Action |
|-------|--------|
| Designing, implementing, or refactoring? | **Treat SSoT as top priority**; verify all types and logic have a single authoritative source |
| Same-domain or duplicate property groups? | **Prioritize inheritance (`interface ... extends ...`)** or composition; avoid separate definitions |
| Need to add/change the same members in several types? | **Extract the shared members into a base interface** (`extends`/composition) — a repeated multi-type edit is the SSoT alarm bell, not just a chore |
| Duplicate structure or contract between Class and Interface? | **Use `implements Interface` on the Class** to eliminate isolated declarations and silent type drift |
| Finite business states, categories, or numeric flags (e.g., 0/1)? | **Prioritize Enum design** over string or numeric unions to avoid secondary refactoring later |
| Tuple/array with positional meaning (e.g., `[phys, mag]`)? | **Define an Enum for slot indices as SSoT, extract a named tuple type, and index via the Enum** — never inline the tuple, not even with named elements (`[a: T, b: T]`) |
| Duplicate calculation, validation, or transformation logic? | **Extract into shared pure functions/utilities**; eliminate multi-place maintenance |
| Implementation hinders testing or reuse? | **Decompose and refine (Extract & Refine)** into pure/isolated units; **never duplicate logic for tests** |
| Are there fields based on another type? | Use `OriginalType['fieldName']` or `Pick<OriginalType, ...>` to preserve traceability |
| Do modifications require changes in multiple places? | Confirm severe SSoT violation, refactor immediately to a single source of truth |

#### 💡 Advanced Technique: Tuple Semantic Annotation

When you must use array format (e.g., compatible with third-party libraries' `[lat, lng]`), TypeScript supports adding JSDoc annotations to each element, giving arrays clear semantics:

```typescript
/**
 * Note: Array is typically Leaflet/Google Maps convention [lat, lng]
 * y lat first, x lng second. Do not use this format unless necessary.
 */
export type IGeoPointTupleLatLng = [
    /** y lat latitude / Latitude */
    lat: number,
    /** x lng longitude / Longitude */
    lng: number,
];
```

**Benefits:**
- IDE shows semantics for each position (hover shows `lat: number` instead of `number`)
- Prevents order confusion between `[lng, lat]` and `[lat, lng]` at syntax level
- Compared to object form `{ lng, lat }`, retains array's lightweight nature while improving readability

---

#### Guideline F: Anchor Tuple Position Semantics to an Enum — Never Inline

A tuple's position contract must not rely on comments alone — the **complete Guideline F content** (rules 1–3, ❌/✅ examples, "Named Tuple and rest elements are never exempt from extraction", SSoT benefits, the object-form alternative, and the shared-destructuring logic for when you don't use an Enum) has been extracted to [Tuple & Named Tuple Refactoring Rules (complete Guideline F)](./references/named-tuple-refactoring.md).

---

#### Guideline G: Detect Shared Member Definitions Across Types — Extract Before the Nth Duplication

A recurring edit is a maintenance signal, not just a chore: **when you find yourself adding or changing the *same set of members* in several types at once, that is the SSoT alarm bell** — those types share a common shape and should not keep their own independent copies.

**Rule:**
1. Treat "I had to edit the same fields in N types" as a hard trigger to stop and extract, not to finish the Nth paste.
2. Pull the shared members into a **base interface** (or a reusable composition type) and let each type `extends` it / compose it.
3. Verify the extraction against the three smells it prevents: `Data Clumps`, `Type Drift`, `Shotgun Surgery`.

##### ❌ Anti-pattern: Repeating the same member block across multiple types

```typescript
// Audit fields copied into every entity by hand — adding a 5th field means editing all of them:
export interface IUser {
    id: string;
    name: string;
    createdAt: string;   // Repeated
    updatedAt: string;   // Repeated
    createdBy: string;   // Repeated
    version: number;     // Repeated
}

export interface IOrder {
    orderId: string;
    amount: number;
    createdAt: string;   // Repeated again
    updatedAt: string;   // Repeated again
    createdBy: string;   // Repeated again
    version: number;     // Repeated again
}

// Pagination fields also repeated across every query DTO:
export interface IUserQuery {
    keyword: string;
    page: number;     // Repeated
    pageSize: number; // Repeated
    sort: string;     // Repeated
}
export interface IOrderQuery {
    status: string;
    page: number;     // Repeated again
    pageSize: number; // Repeated again
    sort: string;     // Repeated again
}
```

**Why it smells:**
- The same change (e.g., add `deletedAt`) forces an edit in every type — classic **Shotgun Surgery**.
- The copies drift: one type renames `updatedAt` → `lastModified`, another forgets, and the shapes silently diverge (**Type Drift**).
- The repeated field group is a **Data Clump** that deserves its own named home.

##### ✅ Correct: Extract the shared members into a base/composed type

```typescript
/**
 * Audit metadata — single source of truth for create/update tracking fields.
 */
export interface IAuditable {
    createdAt: string;
    updatedAt: string;
    createdBy: string;
    version: number;
}

/**
 * Pagination request — single source of truth for paged query fields.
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

**Why this is crucial for SSoT:**
- **One edit propagates to all** — adding `deletedAt` to `IAuditable` updates every entity at once; no scattered patches, no missed copies.
- **No silent drift** — all consumers share the exact same member shapes; the compiler catches any divergence.
- **Intent is explicit** — `extends IAuditable` documents that "this entity is audited", turning a copy-paste block into a meaningful contract.

> 💡 **Detection heuristic:** If the same 2+ fields recur in 3+ types, or you reach for "copy the block from the last interface", extract immediately. The cost of the first extraction is paid back the moment the group must change.

---

### 1.5 Type Traceability

**Core Concept:** When type fields or parameters are based on another type, use Index Access or `Pick` to preserve references to the original type, ensuring type changes propagate automatically and maintain single source of truth.

**Applies to:** `Type Drift`, cross-module type duplication

#### ❌ Anti-pattern: Type Drift and Duplicate Definitions

```typescript
// Problem: Directly duplicating types - even if original ITripDetail changes,
// you must manually sync multiple places
export interface ITripDetailMapValue {
    hero?: IRawHeroV2;
    addresses?: IRawAddressBlockV2;
    stats?: IRawStatTable;
    breakdown: IRawBreakdownItem[];
    mapUrl: string;        // Duplicate definition, if ITripDetail.mapUrl changes to URL object,
                           // all locations must be manually updated
    message: string;       // Duplicate definition
    pickupCoords: { lng: number; lat: number };  // Duplicated coordinate type
    dropoffCoords: { lng: number; lat: number };  // Duplicated coordinate type
    // ... more duplicated fields
}
```

#### ✅ Correct: Single Source + Index Access

```typescript
/**
 * Geographic coordinate - Single source of truth
 */
export interface IGeoCoord {
    lng: number;
    lat: number;
}

/**
 * Trip detail - Complete type definition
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
 * Trip detail map value - Selects coordinate-related fields from ITripDetail
 * Using Pick preserves type traceability - auto-syncs when ITripDetail changes
 */
export interface ITripDetailMapValue extends Pick<ITripDetail, 'mapUrl' | 'message' | 'pickupCoords' | 'dropoffCoords' | 'cancelCoords' | 'unknownCoords'> {
    hero?: IRawHeroV2;
    addresses?: IRawAddressBlockV2;
    stats?: IRawStatTable;
    breakdown: IRawBreakdownItem[];
}
```

#### Single Field Index Access

When referencing only a single field, use index access for readability:

```typescript
// ✅ Single field using index access
interface IUserRef {
    id: IUser['id'];           // From IUser, auto-syncs if IUser.id type changes
    displayName: IUser['name']; // From IUser, maintains type consistency
}
```

#### ✅ Maximize Derivation: Derive Subsets and Exclusions, Never Re-list Members

A type that shares only **part** of another type — or that must **forbid** some of its members — must be *derived* from the source type instead of rebuilt by hand. Re-listing members (positively, or as `field?: never`) is a copy: it drifts the moment the source changes. Two derivations cover most cases:

- **Subset of the source** → `extends Pick<Source, ...>` — the chosen keys stay traceable to `Source`.
- **Forbidden members** → derive the key set with `keyof` (`Partial<Record<keyof Source, never>>`, or `ITSPartialRecord<keyof Source, never>` from `ts-type`) instead of writing one `field?: never` line per member.

##### ❌ Anti-pattern: hand-copied members and hand-listed `never`s

```typescript
// ❌ Members copied by hand — IEntryQuery gaining a field means editing every step type
export interface IPathConditionStep {
    re?: string;
    addr?: string;
    addrComputed?: boolean;
    fn?: string;
    text?: string;
}

// ❌ Forbidden keys hand-listed — a new member of IPathConditionStep is silently forgotten here
export interface IPathWildcardStep {
    wildcard: EnumPathWildcard;
    text?: never;
    re?: never;
    addr?: never;
    addrComputed?: never;
    fn?: never;
}
```

##### ✅ Correct: derive both types from their source

```typescript
// ✅ Subset derived from IEntryQuery — field type changes propagate automatically
export interface IPathConditionStep extends Pick<IEntryQuery, 're' | 'addr' | 'addrComputed' | 'fn'> {
    text?: string;
}

// ✅ Forbidden key set derived from keyof IPathConditionStep — new members are forbidden automatically
export interface IPathWildcardStep extends Partial<Record<keyof IPathConditionStep, never>> {
    wildcard: EnumPathWildcard;
}
// ts-type equivalent: extends ITSPartialRecord<keyof IPathConditionStep, never>
```

**Why this is crucial for SSoT:**
- **The lazy copy only defers the work** — every field added later must be re-declared in each copy, forcing multi-place maintenance (an SSoT violation) and multiplying the number of edit steps.
- **No forgotten edits** — when `IEntryQuery` adds/renames a field, the subset fails to compile; when `IPathConditionStep` gains a member, the wildcard step forbids it without being touched.
- **Traceability survives** — Go to Definition on `re` lands on `IEntryQuery`, not on a detached copy.
- **Hand-written `never` lists are the same copy smell** — excluding members by copying their names drifts exactly like copying their types.

#### ✅ Values With a Source Must Declare Their Source

A value that corresponds to a known type (an env-key list, a whitelist, a constant table) must **declare that source at its definition** via `satisfies` — a bare array or a bare `as const` only freezes the literal, leaving no link to validate against:

```typescript
// ❌ No source — nothing checks these keys against INrtProcessEnv; a typo or a removed key passes silently
const NRT_ENV_KEYS = [
    'NRT_DISABLE_INTERACTIVE',
    'NRT_STRIP_ANSI',
];

// ❌ `as const` only widens nothing — still no link to the source type
const NRT_ENV_KEYS = [
    'NRT_DISABLE_INTERACTIVE',
    'NRT_STRIP_ANSI',
] as const;

// ✅ Source declared — every key is validated against INrtProcessEnv at compile time
const NRT_ENV_KEYS = [
    'NRT_DISABLE_INTERACTIVE',
    'NRT_STRIP_ANSI',
] as const satisfies ITSKnownKeys<INrtProcessEnv>[];
```

**Why:** `satisfies` keeps the literal type for inference while checking it against the source — a typo, an unknown key, or a key removed from `INrtProcessEnv` fails to compile. Without it the value is a detached copy: it drifts silently, and traceability back to `INrtProcessEnv` is lost.

#### Refactoring Guide

| Check | Action |
|-------|--------|
| Are there fields based on another type? | Use `OriginalType['fieldName']` or `Pick<OriginalType, 'field1' \| 'field2'>` |
| Does a type share only part of another type, or must forbid some of its members? | **Derive instead of copy**: subset → `Pick<Source, ...>`; exclusions → `keyof`-derived `Record<..., never>` — never re-list members or hand-write `field?: never` |
| Does a constant value correspond to a known type (env keys, whitelists)? | Declare the source: `as const satisfies SourceType[]` — never a bare array or bare `as const` |
| Do you need multiple fields from the same type? | Use `Pick<OriginalType, 'field1' \| 'field2' \| ...>` instead of multiple index accesses |
| Do changes require updates in multiple places? | Confirm SSoT violation, refactor to index access or Pick |

> 📚 **Advanced technique**: [Advanced Type-Level Guards & Extraction: `as const satisfies` Definition Tables](./references/type-guards-and-extraction.md) — deriving a whole type chain from a single definition table: `as const satisfies` write-side guards, `typeof arr[number]` element derivation, `I_Extract*` conditional-type extractors (`Pick` guard + `never` absorption), `Extract<keyof T, whitelist>` key intersection, and the internal/external dual-interface narrowing.

#### 📦 Recommended: `ts-type` — Pure Type-Level Types & Logic Utilities

`ts-type` is a suite of **pure type-level types and logic utilities**: every export is either a type or a compile-time computation, with zero runtime cost. Prefer installing and using it over hand-rolling the same conditional/mapped types in each project — it already provides the primitives this guide relies on (`ITSPartialRecord`, `ITSTypeAndStringLiteral`, `ITSStringLiteralPrefixed`, `ITSAnyOfUnion`, …). Its companion package **`ts-type-predicates`** provides the runtime narrowing helpers (`typeNarrowed` / `typePredicates`).

- **Import types only** — `import type { ... } from 'ts-type';` keeps the dependency entirely in the type layer.
- **Derive, don't rebuild** — when a utility type already exists, referencing it preserves traceability (SSoT); re-implementing it locally is the same copy smell as re-listing members.
- **Reuse over duplication** — a shared, versioned type-level library is the single source of truth for type logic, instead of each file maintaining its own variant.

> 📚 **Optionality tools & existing-reference index**: [ts-type Convenience Types: Optionality Manipulation & Convenience Logic](./references/ts-type-optionality.md)

---

### 2. Separation of Responsibilities (File-Level)

**Core Concept:** The file is the smallest unit of responsibility, and the file name is the first line of documentation for that responsibility. Entry/orchestration files (CLI implementations, `.tsx` components) must stay thin — wiring only — while reusable definitions/logic and environment-specific code are extracted into separate, identifiable files. Extraction is judged by **responsibility, not by consumer count**: logic that is "used by only this CLI today" still gets extracted, because the second consumer always arrives later (and its arrival means copy-paste — an SSoT violation — or an inverted dependency).

**Why this matters:**
- **Testability** — logic locked inside an entry file can only be tested by booting the whole CLI / rendering the whole component; extracted logic is a directly testable unit
- **Reusability** — extracted definitions/logic can be safely consumed by future callers without copying
- **Environment safety** — pure logic that imports `fs`/`window` becomes unloadable in the other environment (SSR, test runners, bundlers all fail)
- **Navigability** — an identifiable file name (`*-io.ts`, `*.browser.ts`) lets maintainers find the right file without opening dozens of files

#### Rules

1. **Keep entry files thin** — In a CLI project, the CLI implementation extracts all non-CLI-specific definitions and logic into separate files — including parameter/argument configuration and any logic that needs validation/testing now or later. The CLI file itself only wires: parse → validate → delegate → output
2. **Never privatize in `.tsx` without explicit intent** — Extract reusable definitions (props types, shared constants, enums) and non-JSX logic (pure calculations, formatters, hooks) into separate non-tsx files. Child components (pure-JSX helpers) are the exception to *file extraction* — they may stay co-located to avoid file explosion and maintenance noise — but they are **not** exempt from *export*: co-located child components, props types, and any other reusable symbol must still be `export`ed. Privatizing (not exporting) requires a documented reason
3. **Separate environment domains** — Browser-only logic (`window`, `document`, `localStorage`), filesystem logic (`node:fs`), and Node-only logic never mix into pure/shared modules. Environment access is confined to boundary files (`*-io.ts` for fs, `*.browser.ts` for browser); the dependency direction is strictly boundary → pure core, never the reverse
4. **Name files for their responsibility** — Follow the project's existing naming convention first; otherwise use widely recognizable names (e.g., fs modules as `*-io.ts`). Path-level separation (`io/`, `browser/`, `shared/`, `cli/`) complements or replaces suffixes, as long as each domain is consistent

> 📚 **Full rules with ❌/✅ examples (CLI, `.tsx`, environment domains, naming/path conventions, checklist)**: [Separation of Responsibilities & File Naming](./references/separation-of-responsibilities.md)

---

### 3. Strict Type Control

**Core Concept:** When business logic defines a finite set of states, **prefer Enum over literal union types (string or numeric unions)**. Literal union types are erased after compilation, losing IDE support and runtime checking capabilities; Enums provide complete development experience and runtime safety, serving as the single source of truth (SSoT) for both type space and value space.

> ⚠️ **Avoid the Heavy Cost of Secondary Refactoring (String and Numeric Unions Alike)**:
> Early in development, teams often declare string unions (e.g., `type Status = 'active' | 'inactive'`) or numeric unions (e.g., `type: 0 | 1` or `type ISkillDamageType = 0 | 1`).
> - **String unions**, as business evolves, inevitably hit limitations when needing to iterate options for UI dropdowns/filters, perform runtime defensive validation, maintain label/color dictionaries, or safely rename values across files;
> - **Numeric unions** are essentially "magic numbers disguised as types". In addition to the same refactoring bottlenecks, they severely harm readability, forcing developers to rely on fragile comments to decipher what `0` or `1` means.
> Both eventually force teams to **spend immense time and take risks refactoring union types into Enums across the codebase**.
> **Prioritize Enum from day one in design and implementation** to establish a single source of truth upfront and eliminate the burden of secondary refactoring.

> 🚫 **Hard Rule: Unless there is an explicit special intent, do not use magic strings or string unions.** Raw magic strings and string literal unions (`'a' | 'b'`) must not serve as long-term value contracts. The only exemption is a documented special intent at the declaration site — for example, conforming to an externally imposed contract (third-party API payloads, framework-defined string literal types, on-disk config formats) whose values cannot be owned by an Enum. Any business-owned finite set (states, categories, modes) must be an Enum.

**Applies to:** `Primitive Obsession`, business state definitions

#### ❌ Anti-pattern: String and Numeric Union Type Drift

```typescript
// 1. String union issues: Difficult to maintain, type information erased after compilation, prone to spelling errors
type IDatasetType = 'wifi' | 'charging' | 'parking';

// 2. Numeric union issues: Disguised magic numbers, lack self-explanatory semantics
type ISkillDamageType = 0 | 1; // 0=physical? 1=magic? Obscure without checking comments

function process(type: IDatasetType, damageType: ISkillDamageType) {
    if (type === 'wfi') { /* Spelling error not caught at compile time, exposed at runtime */ }
    if (damageType === 0) { /* What is magic number 0? Developers must look up definitions */ }
}
```

#### ✅ Correct: Use Enum to Define Business States, Get Compile-time and Development-time Dual Protection

```typescript
/**
 * Dataset type enumeration
 */
enum EnumDatasetType {
    WIFI = "wifi",
    CHARGING = "charging",
    PARKING = "parking",
}

/**
 * Skill damage type enumeration
 */
enum EnumSkillDamageType {
    /** Physical damage */
    PHYSICAL = 0,
    /** Magic damage */
    MAGIC = 1,
}

/**
 * Status enumeration
 */
enum EnumStatus {
    ACTIVE = 'active',
    INACTIVE = 'inactive',
    PENDING = 'pending',
}
```

#### Enum vs Union Type Selection Guide

| Scenario | Recommended | Core Reason (Why) |
|----------|-------------|-------------------|
| Business states, config types, service levels | **Enum** | Business concepts need long-term maintenance and team consensus, Enum's IDE support (refactoring, find references) greatly reduces modification costs |
| State codes, numeric flags (e.g., 0/1 states) | **Enum** | Numeric unions like `0 \| 1` are magic numbers; Enum provides semantic naming and eliminates reliance on fragile comments |
| API temporary responses, third-party function parameters | Union Type | Transient types, no long-term maintenance needed, lightweight definitions reduce boilerplate |
| Need to iterate all possible values | **Enum** | Runtime needs to enumerate all options (e.g., rendering dropdown menus), Enum provides structured iteration capability |
| Need reverse lookup (value → key) | **Enum** | When reverse mapping from backend data to display names, Enum's reverse mapping avoids hardcoded lookup tables |

> 📌 **Note:** The "Union Type" row above is a special-intent exemption, not a general license — it applies only to transient, externally owned value sets (API payloads, third-party parameters), and the intent must be documented at the declaration site. Business-owned state/category sets must use Enum (see the Hard Rule above). For the sanctioned ways to accept external strings, see the boundary interoperability escape hatch below.

#### ✅ Special-Intent Escape Hatch: Boundary String ↔ Enum Interoperability & Unknown-Value Design

When the special intent is genuine external interoperability — a component prop that must accept raw strings from callers, parsing config/query values, or mapping undocumented (reverse-engineered) API payloads — do **not** hand-write a parallel string union. Keep the Enum as the single source of truth, reconcile external strings at the **boundary only**, and always assume unknown values may appear:

1. **Accept external strings only via Enum-derived types or boundary casts** — public/prop types use `ITSTypeAndStringLiteral<Enum>` (native equivalent: `` Enum | `${Enum}` ``); untrusted input is validated by a runtime type guard before narrowing; the `as Enum` cast stays at the boundary (parse/adapter/props defaults), never mid-business-logic. The two techniques are just different syntax views of the same Enum and may be combined.
2. **Design unknown values as the Enum; implement fallbacks for them** — for externally owned value sets, boundary parsers collapse unknown strings into the Enum type, and every consumption point keeps a compatible unknown-value branch (`switch` `default:`, lookup `??` fallback, final `else`). Never assume the set is closed.

> 📚 **Full rules with ❌/✅ examples and constraints (trusted vs untrusted boundaries, `const enum` runtime caveat, why exhaustive `switch` + `never` is closed-set-only)**: [Boundary String ↔ Enum Interoperability & Unknown-Value Design](./references/enum-boundary-interop.md)

#### ⚠️ Prevent Primitive Union Collapse: Intersect with `{}` (`string & {}`)

A union (Union Type) that mixes a primitive (Primitive) with narrower members — `string | Enum | 'x'`, `number | 1`, `boolean | true` — **silently collapses to the bare primitive**: every string literal is already contained in `string`, so the compiler discards the specific members. The type still "works", but the specific values vanish from completions and hover hints, and the declaration reads wider than intended.

**Fix:** intersect the primitive with `{}` — `(string & {})`, `(number & {})`, `(boolean & {})`. The intersection stays assignable to the primitive, yet it is opaque enough that TypeScript keeps the literal/enum members alongside it.

##### ❌ Anti-pattern: the primitive swallows the specific members

```typescript
// ❌ collapses to plain `string` — EnumStatus and its literals disappear from hints
type IStatusInput = string | EnumStatus;
// ❌ collapses to plain `number`
type ILevelInput = number | 1 | 2;
// ❌ collapses to plain `boolean`
type IFlagInput = boolean | true;
```

##### ✅ Correct: `& {}` keeps the specific members visible

```typescript
// ✅ still accepts any string, but completions also show EnumStatus members
type IStatusInput = (string & {}) | EnumStatus;
// ✅ `1 | 2` remain visible in hints
type ILevelInput = (number & {}) | 1 | 2;
// ✅ `true` remains visible
type IFlagInput = (boolean & {}) | true;
```

**Why this matters:**
- **Hints survive** — editors list the enum/literal members instead of a bare `string`; the declaration keeps its full information.
- **No behavior change** — `string` remains assignable to `string & {}` (and the intersection back to `string`), so existing call sites keep compiling.
- **Declaration reads as intended** — the type records "any string, but these specific values are recognized" instead of silently degrading to "any string".

#### ✅ Strengthen Narrowing with Guard Functions: `is` vs `asserts`

Runtime validation and compile-time narrowing must live in the **same function** — a shared guard is the single source of truth; callers never re-implement the check, and never paper over the type with `as T`. TypeScript offers two signatures, and **`asserts` is the stronger one**: `is` only narrows where its boolean is consumed, while `asserts` narrows the entire remainder of the scope — it also re-establishes narrowing when plain inference gives up:

```typescript
export type IPathStepNormalizeResult =
    | { ok: true; step: INormStep }
    | { ok: false; error: string };

// ❌ relation erased — even when ok === false at runtime, error is not derived as string
if (obj.ok === false && obj.error) {
    obj.error; // ❌ still not `string`
}

// ✅ `asserts` re-attaches the relation: one call, everything below is narrow
function assertNotNormalized(r: IPathStepNormalizeResult): asserts r is Extract<IPathStepNormalizeResult, { ok: false }> {
    if (r.ok) throw new TypeError('expected a failed normalize result');
}
```

> 📚 **Full rules with ❌/✅ examples and constraints (`is` vs `asserts` comparison table, branch-scope narrowing, pseudo-assertions with no real check, explicit-typing requirements, `ts-type-predicates`)**: [Guard Functions: `is` vs `asserts`](./references/guard-narrowing-is-asserts.md)

#### 🚫 Hard Rule: No Gratuitous `| null` — `?:` / `| undefined` Is the Default Optionality Model

Unless there is a specific intent that genuinely consumes both absent-markers — for example, deliberately using `undefined` **and** `null` to distinguish semantics/logic (`undefined` = never provided, `null` = explicitly cleared / confirmed empty) — a definition that `?:` or `| undefined` can already express **must not** be widened with an extra `| null`.

**Why:** without an intent that distinguishes them, `| null` only doubles the "absent" surface. Every read site must remember that `x === undefined` does not catch `null` (and vice versa — TS rejects the mismatched comparison at compile time), so callers are pushed into `== null` everywhere, and any site that forgets leaks a value the callers treat as absent. An extra marker is cost, not information; it must be paid for with a documented intent.

**Applies to:** optional properties, parameters, return values, and boundary payloads

```typescript
// ❌ Gratuitous `| null`: nothing distinguishes `null` from "not provided"
interface ISearchForm {
    keyword?: string;
    page?: number;
    sort: string | null; // same meaning as `sort?: string`, but every consumer now pays for two markers
}

function buildQuery(form: ISearchForm): string {
    if (form.sort === undefined) return DEFAULT_SORT; // ❌ `null` slips past this guard
    return form.sort;
}

// ✅ Correct (default): a single absent-marker — `?:` / `| undefined` is enough
interface ISearchForm {
    keyword?: string;
    page?: number;
    sort?: string;
}

function buildQuery(form: ISearchForm): string {
    if (form.sort === undefined) return DEFAULT_SORT;
    return form.sort;
}

// ✅ Correct (special intent): both markers exist because the code consumes them distinctly
interface IProfileSetting {
    /** `undefined` = never saved; `null` = the user explicitly cleared it */
    displayName?: string | null;
}
```

> 📌 **Exemption:** an externally owned contract that genuinely emits `null` (third-party API payload, JSON produced elsewhere) counts as a special intent only when that distinction is actually consumed in code. Otherwise normalize it to `undefined` at the boundary and keep the internal definition `?:` / `| undefined`.

**Values follow the same rule:** no meaningless `null` — unless `null` has been given a special intent, just use `undefined` directly. And most of the time you don't even need to *explicitly* write it: an omitted property, a bare `return`, and an uninitialized variable are already `undefined`. Explicit `= undefined` / `return undefined` only when the explicitness itself carries meaning — for example, marking a deliberate early exit, or a parameter that **must be provided but may be `null` / `undefined`** (a variant of `Partial`: the caller consciously passing "absent" is itself the signal, so the marker cannot be dropped).

```typescript
// ❌ Gratuitous `null` with no special intent, plus a redundant explicit undefined
const config = { sort: null };
function find(): IFoo | null { return null; }
function reset(): void { return undefined; }

// ✅ Default: `undefined` implicit — absent means absent
const config: { sort?: string } = {};
function find(): IFoo | undefined { /* nothing found — just fall through */ }
function reset(): void { /* no return needed */ }
```

#### 🚫 Hard Rule: For Falsy Semantics, Use `!` — Not `!== undefined` / `!== null`

When the intent is simply **falsy / truthy** — "has no usable value" — the check must be `!x`. Spelling it as `x !== undefined` or `x !== null` claims a marker-specific distinction that the code does not actually consume, and it silently lets the *other* absent-marker (or `''`, `0`, `NaN`) through.

Use `!== undefined` / `!== null` **only** when `undefined` and `null` carry distinct, documented semantics that the branch really consumes (see the `| null` special-intent rule above).

```typescript
// ❌ Marker-specific checks for what is really a falsity test — `null` slips past,
//    and `''` / `0` survive the guard
if (value !== undefined) { /* … */ }
if (value !== null) { /* … */ }

// ✅ Falsy semantics in one form
if (!value) { /* … */ }
if (value) { /* … */ }
```

**Why:** `!== undefined` and `!== null` each cover only one absent-marker, so the same "is it usable?" question is answered inconsistently across call sites; `!` answers it once, for every falsy value, and matches how the value is actually consumed.

**Object checks follow the same rule:** over-restrictive predicates (exact key-set checks, constructor identity, marker-specific checks) get **bypassed** the moment real data arrives from the runtime or from historical residue — a legacy payload with extra fields, a subclass, a cross-realm object. The call site works around the strict check, and the bypass is silent. Prefer the standard loose filter first — let it pass or block broadly (`!value`, `typeof value === 'object' && value !== null`, or a guard function) so potential holes are caught rather than leaked through, **then** tighten only where the actual logic genuinely requires it — avoiding potential vulnerabilities caused by checks that are either too strict or too loose. Equally, **never assume a value has already been validly input**: external callers, legacy data, and historical residue can all deliver illegal input, so validation must run at the boundary instead of being skipped on the assumption that "it should be fine". This is not limited to truthiness tests — **any** predicate tighter than what the code actually consumes carries the same bypass risk.

#### ⚠️ Complete Refactoring: Update All Comparison Sites, Not Just the Type Signature

When migrating a string-based type to an Enum, **you must update every comparison value** (`switch`/`case`, `===`, `==`, object keys, etc.) to reference the Enum member. Changing only the parameter/return type signature while leaving literal strings in the branches is a "half-refactored" state — the code still compiles (because the Enum's string value matches), but you lose the very IDE safety, rename propagation, and typo-catching that motivated the migration.

```typescript
// ✅ Correct: Enum definition for target type
enum EnumTargetType {
    Enemy = 'enemy',
    Friend = 'friend',
    Self = 'self',
    All = 'all',
}

// ❌ Half-refactored: only the signature changed, comparisons still use raw strings
function targetClass(target: EnumTargetType) {
  switch (target) {
    case 'enemy': return 'dmg';        // String literal survives — no IDE assist, typo-prone
    case 'friend': return 'recover';
    case 'self': return 'support';
    case 'all': return 'support';
    default: return 'support';
  }
}

// ✅ Correct: every comparison site uses the Enum member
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

**Why this matters:**
- **Rename safety**: Renaming `EnumTargetType.Enemy` propagates to all `case` sites only if they reference the member; raw strings require unsafe global search-and-replace.
- **Typo catching**: `case 'enemey':` is silently unreachable (falls to `default`); `case EnumTargetType.Enemey` fails at compile time.
- **Single source of truth**: The valid value set lives in the Enum, not scattered across string literals.

**Checklist when migrating to an Enum:**
| Site | Action |
|------|--------|
| Function parameter / return type | Change parameter type to the Enum; **do NOT widen the return type to `string`** — let it infer a precise Enum-derived (template-literal) type to preserve SSoT and type safety |
| `switch (x)` / `case` | Replace string or numeric literals with `Enum.X` members |
| `if (x === '...')` / `x !== '...'` | Replace with `x === Enum.X` |
| Numeric literal comparisons (`x === 0` / `x === 1`) | Replace with `x === Enum.X` members, eliminating magic numbers |
| Object/map keys (`{ 'enemy': ... }`) | Replace with computed keys `[EnumTargetType.Enemy]` or `Enum.X` keys |
| Object/map value type (`Record<X, string>`, `Record<string, string>`) | Typing values as `string` widens literals and **defeats `as const`** — keep `as const` and use one of: drop the `Record<string>` annotation, `as const satisfies PreciseType`, or type it as the precise literal/template-literal type |
| Ternary / array `.includes(['...'])` | Replace members with Enum references |
| Default/unknown handling | Keep `default` only if the input is genuinely external/untrusted |

> 📌 **Real-world example:** See [Status Key Enum Migration Case](./references/status-key-enum-migration.md) — a production patch that migrates string-literal `as const` prefixes (`STATUS_UP_PREFIX`, `COMP_PREFIX`, …) to `EnumStatusPrefix`, and updates every `??` fallback and template-literal concatenation site to reference the Enum members.

When refactoring string-based identifiers to enums for improved type safety, **the `I = Enum` pattern (e.g., `IUserRole = EnumUserRole`) is fundamentally flawed and should never be used**.

**Correct approach: Use TypeScript enums directly**

Instead of creating custom type aliases like `IUserRole = EnumUserRole`, define the enum directly:

## Node.js Asynchronous Flow Refactoring

### 4. Identifying Asynchronous Bottlenecks

In Node.js environments, the definition of "long method" should consider **temporal complexity of async flows** rather than just line count. The essence of asynchronous flow is "decomposition in time dimension", mixing interwoven I/O logic leads to difficult-to-locate errors, hard-to-isolate tests, and difficult-to-track side effects.

**Smell characteristics (these symptoms indicate "timeline too long" needs decomposition):**
- Single function contains too many consecutive, inseparable `await` calls (timeline too long)
- Error handling logic deeply coupled with business logic (hard to determine which I/O failed)
- Difficult to test a single I/O operation independently (must execute entire flow to test partial logic)

#### ❌ Anti-pattern: Asynchronous Blocking Point

```typescript
// Problem: Maintenance difficulties caused by excessively long interleaved timeline
// - Testing requires mocking all 5 I/O operations to test the final step
// - When step 3 fails, hard to determine if it's data issue or network issue
// - Cannot independently reuse "fetch user data" logic
async function processUserData(userId: string) {
    const user = await db.getUser(userId);           // I/O 1
    const profile = await api.fetchProfile(user.id); // I/O 2
    const orders = await db.getOrders(user.id);      // I/O 3
    const stats = await calcStats(orders);           // I/O 4
    const result = await cache.save(stats);          // I/O 5

    // Any step failing is difficult to track and handle
    return result;
}
```

#### ✅ Correct: Decompose into Independent Functions by "Temporal Boundaries"

```typescript
async function fetchUserWithProfile(userId: string): Promise<IUserWithProfile> {
    const user = await db.getUser(userId);
    const profile = await api.fetchProfile(user.id);
    return { ...user, profile };
}

async function calculateUserOrderStats(userId: string): Promise<IOrderStats> {
    const orders = await db.getOrders(userId);
    return calcStats(orders);
}

async function processUserData(userId: string): Promise<ICacheResult> {
    // Each step is clearly readable and independently testable
    const userWithProfile = await fetchUserWithProfile(userId);
    const stats = await calculateUserOrderStats(userWithProfile.id);
    return cache.save(userWithProfile.id, stats);
}
```

---

### 4. Node.js Runtime Considerations

As a long-running service, resource management is crucial.

#### New Smell: Memory Leak Potential / Event Emitter Abuse

**Problem:** Improper handling of event listeners (`EventEmitter`) or resource release (Stream/Connection) can lead to memory leaks.

```typescript
// ❌ Risk: Event listeners not properly removed
class DataProcessor extends EventEmitter {
    constructor() {
        super();
        // Add listener every instantiation, but never remove
        this.on('data', this.handleData);
    }
}

// ✅ Correct: Ensure resource release
class DataProcessor extends EventEmitter {
    protected listeners: Array<() => void> = [];

    setup(): void {
        const handler = this.handleData.bind(this);
        this.on('data', handler);
        // Record for cleanup
        this.listeners.push(() => this.off('data', handler));
    }

    teardown(): void {
        this.listeners.forEach(remove => remove());
        this.listeners = [];
    }
}

// Ensure release when using
const processor = new DataProcessor();
processor.setup();
// ... after use
processor.teardown();
```

---

## TypeScript-Specific Refactoring Techniques

### 6. Leveraging Type-Driven Refactoring

TypeScript's type system is not just a checking tool but a safety net for refactoring.

#### Introduce Parameter Object with Interface

```typescript
// Before: Long parameter list
function createUser(
    name: string,
    email: string,
    age: number,
    role: string,
    department: string
): IUser { /* ... */ }

// After: Typed parameter object
interface ICreateUserRequest {
    name: string;
    email: string;
    age: number;
    role: EnumUserRole;
    department: EnumDepartment;
}

function createUser(request: ICreateUserRequest): IUser { /* ... */ }
```

#### Parameter Convergence: Pass the Whole `opts` Through

**Core concept:** When a downstream function needs only some fields of the caller's options, the caller must **not manually unpack and forward them field by field** — hand over the whole `opts` and derive the downstream parameter type via `ITSPickAndPartialOther`: **the specified keys are kept unchanged (preserving their original required / optional / readonly modifiers), while all other keys become optional**.

> ✅ **Design guideline: use object parameters (Options Pattern) in moderation — do not grow arity or sever traceability.** When designing parameters, hold growing options in an object parameter instead of continuously increasing the number of positional parameters (Long Parameter List); the parameter type must derive from the source type (`ITSPickAndPartialOther` / `Pick`, etc.) — **never hand-write a subset copy**, because copying the signature severs the reference chain to the source and breaks Type Traceability.
>
> **What counts as "in moderation":** with few, fixed parameters that are not expected to grow, positional parameters remain readable; switch to an object parameter only when the options will grow, may be extended later, or need to express source semantics.

> 🚫 **Hard Rule: Avoid splitting and reassembling parameters unless genuinely necessary.** When passing and designing parameters, do **not** unpack a whole options object into individual positional parameters and forward them one by one, and do **not** perform "unpack → merge with other parameters → reassemble" flows — a split that is later recombined is a meaningless shape oscillation at the boundary, and the assembly logic ends up scattered across caller and callee, which is exactly where boilerplate and mis-ordering/omission bugs come from.
>
> **What counts as necessary:** only parameters genuinely independent of the options (callbacks, target values, error handlers), or a public minimal API where callers cannot be expected to hold the options object. Otherwise pass the whole object through.

```typescript
// ❌ Anti-pattern: caller unpacks manually — boilerplate, omission and mis-ordering risks grow with every field
copyStaticFiles(opts: ICopyStaticFilesOptionsRuntime<K>) {
    mergeIgnoreFiles(opts.cwd, opts.file_map, opts.ignoreFilesSnapshot);
}

// ✅ Correct: pass the whole object; the downstream parameter type derives from the source type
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

**Why this matters:**
- **Eliminates unnecessary splitting** — the caller no longer assembles arguments field by field, removing boilerplate and mis-ordering/omission mistakes; adding or removing a field only changes the downstream parameter type, never the call-site signature.
- **Improves future maintainability** — when the downstream later reads one more runtime option (a flag or setting), only add it to the specified-key set; **every caller stays untouched** — the combined payoff of Parameter Object and Type Traceability.
- **The contract stays precise** — the specified keys keep their source optionality and readonly semantics (`cwd` and `file_map` stay required, `ignoreFilesSnapshot` stays optional) while the remaining keys are relaxed to optional: the downstream only demands the keys it actually consumes, and the caller passes the whole `opts` straight through.

> 📚 **Options design & normalization rules**: [Options Normalization & Parameter Design Rules](./references/options-normalization.md) — preserve unknown properties by default, avoid unnecessary defaults, correctness without normalization, semantic naming, explicit filtering, and a Coding Agent implementation checklist.

#### Replace any with Unknown + Type Guard

```typescript
// ❌ Dangerous: Loses type safety
function processData(data: any): void {
    data.someMethod(); // Compiles, but may crash at runtime
}

// ✅ Safe: Use unknown + type guard
function processData(data: unknown): void {
    if (isValidData(data)) {
        // TypeScript now knows data is the correct type
        data.someMethod();
    }
}

function isValidData(data: unknown): data is IValidData {
    return (
        typeof data === 'object' &&
        data !== null &&
        'someMethod' in data &&
        typeof (data as IValidData).someMethod === 'function'
    );
}
```

#### Enforce Interface Implementation on Class

```typescript
// Before: Class and Interface independently declare identical contracts without compiler binding
interface IUserRepository {
    findById(id: string): Promise<IUser | null>;
    save(user: IUser): Promise<void>;
}

class SqlUserRepository { // ❌ No `implements`, disconnected from IUserRepository
    async findById(id: string): Promise<IUser | null> { /* ... */ }
    async save(user: IUser): Promise<void> { /* ... */ }
}

// After: Explicitly bind contract using `implements`, establishing Interface as SSoT
class SqlUserRepository implements IUserRepository { // ✅ Enforced by compiler
    async findById(id: string): Promise<IUser | null> { /* ... */ }
    async save(user: IUser): Promise<void> { /* ... */ }
}
```

---

## Common Refactoring Techniques

### Extract Method

```
Before: Long function with multiple responsibilities
After: Multiple focused functions with descriptive names
```

### Extract Class

```
Before: Class doing too many tasks
After: Multiple cohesive classes with single responsibilities
```

### Replace Conditional with Polymorphism

```
Before: switch/if statements checking types
After: Polymorphic method calls, or use Discriminated Unions for type-safe dispatch
```

### Introduce Parameter Object

```
Before: Multiple related parameters
After: Single object containing related data (defined using Interface)
```

### Replace Static Mapping with Flow Accumulation

**Applicable scenarios:** Logic's "deep nesting" and "linear bloat", leading to having to modify the entire massive structure when adding new requirements. Includes but not limited to: deeply nested ternary expressions, massive `switch/case`, or complex `if/else` chains

**Judgment criteria (from design logic, not syntax):**

| Pattern | Static Mapping | Flow Accumulation |
|---------|---------------|-------------------|
| **State handling** | Each branch independently calculates complete result | Shared state variable, gradually constructed |
| **Adding requirements** | Need to add independent branch logic | Only need to add accumulation step |
| **Key characteristic** | `return` appears in each branch | Single `return` at the end |

**⚠️ Important:** `switch-case` or `if/else` are just syntax tools, **the key is whether state is shared and gradually accumulated**.

> 💡 **Syntax is the tool, design logic is the key.**

```typescript
// ❌ Static dispatch (switch-case implementation): Each case calculates independently
switch (mode) {
  case A: return calculateA();  // Independent result
  case B: return calculateB();  // Independent result
}

// ✅ Flow accumulation (switch-case implementation): Shared query variable
let query = initQuery();
switch (mode) {
  case A: query = applyBaseA(query); break;  // Modify shared state
  case B: query = applyBaseB(query); break;  // Modify shared state
}
query = applyModifiers(query);  // Unified enhancement
return finalize(query);         // Single exit point
```

**Core principles:**
1. **Establish baseline** - Initialize base state (default values not dependent on mode)
2. **Gradual enhancement** - Modify shared state based on conditions (rather than independent calculation)
3. **Final output** - Uniformly format and return (single exit)

**TypeScript advantages:**
- State variable types can be precisely tracked (stage-by-stage type narrowing)
- Single exit point makes result verification easier
- Each accumulation step can be independently unit tested

---

### 7. Focus on Intent (Focus on Intent, Not Implementation Details)

**Core concept:** Code is **written for humans** — this "person" is **your future self in six months** and the **maintainer forced to read your code**. Computers can execute any syntactically correct code, but only humans need to understand its **intent and design**.

> 💡 **Code is read far more times than it is written.** Spending an hour making code clearer can save dozens of hours of debugging and maintenance time in the future.

When code describes "what to do", readers can quickly understand business logic; when describing "how to do it", readers must deconstruct implementation details to understand the purpose — this is a debt in time for your future self.

```
❌ Bad smell: Describing "how to do it" (How)
// Reader must parse the entire conditional expression to understand this is "generating URL"
return coord && name
    ? `...${coord.lat},${coord.lng}+(${encodeURIComponent(name)})`
    : name ? `...?(${encodeURIComponent(name)})` : '';

✅ Correct: Describing "what to do" (What)
// Reader immediately understands: build base query → add modifiers → generate final URL
const baseQuery = buildBaseQuery(options);
const enhancedQuery = addNameModifier(baseQuery, options.name);
return buildWebSearchUrl(enhancedQuery);
```

**Why this matters:**
- **Cognitive load:** "How to do it" code requires readers to understand both business logic and implementation details simultaneously; "what to do" lets readers focus on business logic
- **Maintainer's time:** Your future self in six months has forgotten the original design details, clear intent expression lets you re-understand the code in seconds rather than hours
- **Maintainability:** When implementation changes (e.g., URL format adjustment), "what to do" code only needs to modify function internals, call sites remain unchanged
- **Testability:** "What to do" naturally leads to separation of concerns, each function can be independently tested

**Checkpoints:**
- If code reads like a left-to-right sequence of operations, it might be describing "how to do it"
- If you can still understand the flow from function names after removing all operators, that's "what to do"
- Function names should be verbs or verb phrases expressing intent (e.g., `buildBaseQuery`) rather than implementation (e.g., `concatStrings`)

---

### 8. Documentation as Intent

**Core concept:** Comments are not "explaining what the code does" but "explaining why it was designed this way". Good comments let maintainers understand design intent in seconds without reverse engineering.

#### Two Uses of Comments

| Purpose | Description | Example |
|---------|-------------|---------|
| **Design Intent** | Explain "why designed this way" | "Use object instead of array to prevent coordinate order confusion" |
| **Logic Explanation** | Explain complex business rules | "Grant access when user has active subscription with recent payment OR auto-renewal enabled" |

#### ❌ Valueless Comments: Repeating Code Content

```typescript
// ❌ Bad smell: Comment just repeats the code
// Set user name to name
user.name = name;

// ❌ Bad smell: Obvious logic doesn't need comments
// If count is greater than 0
if (count > 0) { ... }
```

#### ✅ Valuable Comments: Conveying Design Decisions

```typescript
/**
 * Use object instead of array to represent coordinates, fundamentally preventing
 * order confusion between [lat, lng] and [lng, lat]
 * See geo-transform.md case
 */
interface IGeoCoord {
    lng: number;
    lat: number;
}

/**
 * Check if user has active subscription with recent payment record,
 * or user with auto-renewal enabled
 * Note: This condition covers three boundary cases - see test case subscription-edge-cases.spec.ts
 */
if (user.isActive && subscription.status === 'active' &&
    (payment.lastPaymentDate > thirtyDaysAgo || payment.isAutoRenew))
{
    grantAccess();
}
```

#### Relationship Between Comments and Refactoring

- **Before refactoring:** Comments mark complex blocks as refactoring candidates
- **After refactoring:** Comments explain why simplified code still maintains correctness
- **During refactoring:** Preserve original implementation as comments (see [typescript-unimplemented-handler](../typescript-unimplemented-handler/SKILL.md))

---

## Backward Compatibility

When refactoring public APIs:

- Add new methods, mark old methods as deprecated (`@deprecated`)
- Use adapter pattern to handle interface changes
- Provide migration path documentation
- Perform version control when necessary breaking changes are required

---

## Safe Refactoring Process (TS/Node Enhanced Edition)

1. **Verify tests pass** - Ensure adequate unit test coverage, especially for edge cases
2. **Check type safety** - Confirm `strict` mode compilation passes
3. **Make small changes** - Only change one function or one interface at a time
4. **Run tests and compilation** - Verify behavior unchanged and types correct
5. **Check resource management** - Confirm no memory leak risks introduced
6. **Commit** - Save working state

---

## Output Format

When proposing refactoring suggestions:

```markdown
## Current Issues
[Description of code smells, including TS/Node-specific considerations]

## Proposed Changes
[Specific refactoring techniques, including type design]

## Step-by-Step Plan
1. [First safe change]
2. [Second safe change]
...

## Risk Assessment
[Items that might go wrong, including type errors and runtime risks]

## Type Safety Checklist
- [ ] Enum definitions cover all business states
- [ ] Interfaces follow SSoT principle and type traceability
- [ ] Async flows can be independently tested
- [ ] Resource release logic is correct
- [ ] Every `| null` documents a special intent that distinguishes it from `undefined`; otherwise the definition stays `?:` / `| undefined`
```

---

## Reference Documents

### This Skill References
- [Classic Principles Mapping](./references/classic-principles-mapping.md) - Detailed comparison with Martin Fowler's classic refactoring principles
- [URL Refactoring Case](./references/url-impl.md) - Flow accumulation and intent-oriented implementation example
- [Coordinate Handling Case](./references/geo-transform.md) - SSoT principle and Tuple semantic annotation best practices
- [Status Key Enum Migration Case](./references/status-key-enum-migration.md) - Complete Enum migration: update all `??` fallback and template-literal usage sites, not just the type signature
- [Boundary String ↔ Enum Interoperability & Unknown-Value Design](./references/enum-boundary-interop.md) - Special-intent escape hatch: Enum-derived string unions (`ITSTypeAndStringLiteral`), boundary `as Enum` casts with runtime guards, and mandatory unknown-value fallbacks for undocumented APIs
- [TypeScript Terminology Reference](./references/typescript-terminology.md) - Easily forgotten TypeScript terminology: Named Tuple (a.k.a. Labeled Tuple Elements) — official source, rules, and cross-language name mapping
- [Tuple & Named Tuple Refactoring Rules (complete Guideline F)](./references/named-tuple-refactoring.md) - Enum-anchored position semantics, ❌/✅ examples, Named Tuple and rest elements never exempt from extraction, plus the shared-destructuring fallback when not indexing via an Enum
- [Separation of Responsibilities & File Naming](./references/separation-of-responsibilities.md) - Full Rule 2: keep CLI/tsx entry files thin, extract even single-consumer logic (child components may stay co-located but must still be exported), separate browser/fs environment domains, and name files for their responsibility (`*-io.ts`, `*.browser.ts`, path-level separation)
- [Syntax Optimization Cases](./references/syntax-optimization.md) - Behavior-preserving syntax optimizations: don't run `map`/`filter` before `reduce` unless intentionally designed; fold the condition/transformation into the accumulator (plus when pre-steps are justified)
- [Advanced Type-Level Guards & Extraction](./references/type-guards-and-extraction.md) - Definition-table-driven type chain: `as const satisfies` write-side guards, `typeof arr[number]` element derivation, `I_Extract*` conditional-type extractors (`Pick` guard + `never` absorption), `Extract<keyof T, whitelist>` key intersection, and internal/external dual-interface narrowing

### Related Skills
- [analyze-code-commenter](../analyze-code-commenter/SKILL.md) - Bilingual comment addition and code documentation
- [js-git-friendly-coding-style](../js-git-friendly-coding-style/SKILL.md) - Git-friendly code style and merge strategies
- [test-snapshot-documentation](../test-snapshot-documentation/SKILL.md) - Using snapshot tests for documentation
- [typescript-unimplemented-handler](../typescript-unimplemented-handler/SKILL.md) - Handling unimplementable code patterns
- [typescript-types-segment](../typescript-types-segment/SKILL.md) - Semantic Type Aliases to replace unconstrained primitives (string/number) with meaningful, business-expressive types

### Memory Rules (System Level)
- [comment-format-rules-js](../comment-format-rules-js/SKILL.md) - Comment format rules (bilingual, block comments, JSDoc)
- [typescript-naming-convention](../typescript-naming-convention/SKILL.md) - TypeScript naming conventions (Enum, Interface, Type)
- [unimplemented-code-handling-rules](../../rules/unimplemented-code-handling-rules.md) - Unimplementable code handling rules
- [test-file-best-practices](../test-file-best-practices/SKILL.md) - Test file best practices
