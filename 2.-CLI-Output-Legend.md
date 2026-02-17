This page documents the structure and labels used in GDShrapt CLI output, with a focus on `find-refs` and `rename`.

The goal is that users can read the output quickly, understand what is safe to apply, and know where manual review is required.

---

## Common structure

Most commands follow this flow:

1. **Header**: operation + target
2. **Policy**: what can be applied and what is preview-only
3. **Summary**: counts by category
4. **Warnings**: anything requiring explicit user decision
5. **Details**: per-item listing, optionally with `--explain`
6. **Diff**: shown with `--diff`

---

## `find-refs` output

### Header fields

- `Symbol`: resolved symbol name (the actual bound symbol)
- `Kind`: symbol kind (e.g. `method`)
- `Declared in`: owner type and location

Example:

- `Symbol: take_damage`
- `Kind: method`
- `Declared in: Entity (src/entities/entity.gd:54)`

### Reference groups

`find-refs` groups results into categories that map to semantics:

- **Definition**
  - `[def]` — the declaration site of the symbol
- **Overrides**
  - `[override]` — method override in a derived class
  - `[call-super]` — `super.<method>()` call bound to the base method
- **Potential references (duck-typed)**
  - `[potential]` — dynamic/duck-typed access; review-only
- **Signal connections**
  - `Code` — signal connections expressed in code (e.g. `.connect(...)`)
  - `Scene` — `.tscn` signal connections
- **Contract strings**
  - string-based API contracts (e.g. `has_method("...")`)
- **Unrelated symbols with same name**
  - same spelling, different symbol (independent hierarchy or scope)

### Location format

- `line:start..end` (0-based columns)
- Example: `54:0..16` means line 54, columns 0 through 16

### Explanations (`--explain`)

When `--explain` is used, items may include:

- `Proof`: a short list of independent reasons narrowing runtime types
- `Evidence for '<var>'`: cross-file traces showing where a value comes from

These sections are intended to justify why something is listed as Potential (or why a dynamic site can be treated as safe in rename planning).

---

## `rename` output

### Apply policy

GDShrapt prints the active policy near the top:

- `Apply policy: Strict only`
- `Lower-confidence edits are preview-only in this mode`

Interpretation:

- `--apply` changes files only for **Strict** edits
- lower-confidence categories (Potential, NameMatch) are not applied

### Summary fields

Typical summary lines:

- `Files affected`
- `Total edits`
- `Strict edits` (provably correct)
- `Potential edits` (duck-typed, dynamic)
- `Name-match edits` (heuristics)
- `Contract strings` (preview-only unless opted in)
- `Applied edits` (what would be or was applied under current policy)

### Edit categories

Each edit is listed under a category heading:

- `strict (N):`
- `potential (N):`
- `name-match (N):`
- `contract strings (N):`

#### Confidence vs category

- **Strict** is both a *category* and a *safety level* (appliable).
- **Potential** and **NameMatch** are always review-only.
- **Contract strings** are review-only by default; application requires `--include-contract-strings`.

### Per-edit annotations

For each edit, GDShrapt can print:

- `Reason:` — why this edit was classified this way
- `Promoted:` — whether the tool collected sufficient evidence to treat a dynamic site as safe
- `Proof:` — high-level constraints used
- `Evidence for '<var>':` — concrete cross-file traces

### Diffs

- `--diff` prints report + diff for default tier(s)
- `--diff-only` prints only diffs
- `--diff-all` prints diffs for all tiers

Contract-string edits are typically separated into their own diff section, labeled clearly as preview-only.

---

## Labels glossary (short)

- `[def]` — symbol definition
- `[override]` — derived override of base method
- `[call-super]` — `super.<method>()` call
- `[potential]` — dynamic/duck-typed candidate reference
- `contract strings` — string-based API contract occurrence
- `Unrelated (same name)` — same spelling, different symbol

---

## Tips for users

- Use `--diff --explain` when evaluating a rename plan.
- Apply only after reading the warnings.
- Treat contract strings as a separate decision; opt in only when you understand the runtime contract.
