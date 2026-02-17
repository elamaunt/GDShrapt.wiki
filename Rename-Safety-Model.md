# Rename Safety Model

This page explains how `gdshrapt rename` stays safe on real-world GDScript codebases that mix typed code, dynamic dispatch, and scene metadata.

GDShrapt’s primary feature is **safe project-wide rename with confidence levels**. The tool is conservative by default: it **applies only Strict edits**, while still surfacing lower-confidence candidates for review.

---

## Quick mental model

A rename plan is split into **tiers**:

- **Strict** — proven semantic reference to the target symbol (safe to apply)
- **Potential** — likely reference in dynamic/duck-typed code (review-only by default)
- **NameMatch** — name-only heuristic (review-only)

Additionally, there is a special category:

- **Contract strings** — string-based API “contracts” (e.g., `has_method("...")`) that affect runtime behavior but are not true symbol references. They are **preview-only by default** and can be applied explicitly.

---

## Apply policy (default)

`gdshrapt rename` runs with:

- **Apply policy: Strict only**
- **Lower-confidence edits are preview-only**

That means `--apply` will modify files **only for Strict edits** unless you explicitly opt into additional categories.

Example (from CLI output):

- Strict edits: applied
- Contract strings: preview-only with a warning explaining how to opt in

---

## Confidence tiers

### Strict

A Strict edit is a **provably correct** reference to the symbol you are renaming. Typical Strict cases:

- Method definitions (the declaration site)
- Overrides across inheritance chains
- `super.method()` calls bound to a base symbol
- Typed call sites where the receiver type is resolved to a type that contains the symbol
- Scene signal connections resolved to a concrete method target (e.g. `.tscn` connections bound to `EnemyTank.take_damage`)

Strict edits are eligible for `--apply`.

### Potential

Potential edits happen in dynamic code where the tool can’t prove the target symbol, but can still provide useful candidates.

Typical Potential cases:

- Duck-typed calls like `obj.take_damage(...)` where `obj` is dynamic
- Calls through `Variant`, dynamic containers, or untyped parameters

Potential edits are **preview-only** by default. They become actionable when the user reviews `--explain` output and decides whether to rename manually or adjust code.

You can request the tool to *show* these edits with:

```bash
gdshrapt rename <old> <new> --diff --diff-all
# or explicitly:
gdshrapt rename <old> <new> --confidence Potential --diff
```

But by design they are not applied unless the tool can elevate them to Strict via proofs (see below) or you choose to apply a wider policy in the future (if/when such a mode is added).

### NameMatch

NameMatch is a **name-only heuristic**. It answers: “this identifier has the same spelling, but the tool cannot bind it to the same symbol.”

It exists to avoid silent misses, but it is not safe to apply automatically. Like Potential, NameMatch is preview-only.

---

## Contract strings

Contract strings are places where symbol names appear inside strings and are used as runtime contracts:

- `has_method("take_damage")`
- reflection / dispatch helpers
- string-based signal emission / calls
- other string-driven APIs

These are **not** semantic references in the compiler sense; they are runtime behaviors.

GDShrapt therefore treats them as their own category:

- listed under **Contract strings**
- **preview-only** by default
- apply requires explicit opt-in:

```bash
gdshrapt rename <old> <new> --apply --include-contract-strings
```

The CLI output should always warn when contract string edits are present, so the user is forced to make an explicit decision.

---

## Evidence, provenance, and promotion

With `--explain`, GDShrapt prints *why* a candidate edit exists and *what the tool knows* about the receiver types or call paths.

For example, a duck-typed call site might show:

- **Proof**: a set of independent evidence paths that all point to a small set of concrete types
- **Evidence**: the actual cross-file paths (signals, fields, locals, container elements) that connect an unknown variable to known types

When the tool states:

> `Promoted: all evidence types covered`

it means: the tool collected evidence about possible runtime types, and **all discovered runtime types are within the rename target set**, so the edit can be treated as Strict for application (while still labeled as coming from duck-typed code).

This is the key safety idea: dynamic code can be safely refactored only when the runtime type set is sufficiently constrained by proofs.

---

## Options that matter for safety

### Show a preview diff

```bash
gdshrapt rename <old> <new> --diff
```

### Apply only Strict edits (default)

```bash
gdshrapt rename <old> <new> --apply
```

### Include contract strings (explicit opt-in)

```bash
gdshrapt rename <old> <new> --apply --include-contract-strings
```

### Explain why each edit exists

```bash
gdshrapt rename <old> <new> --diff --explain
```

### Limit scope (safer iteration)

```bash
gdshrapt rename <old> <new> --file path/to/file.gd --diff --explain
```

---

## Recommended workflow

1. Preview Strict plan:
   ```bash
   gdshrapt rename <old> <new> --diff
   ```
2. Inspect reasons:
   ```bash
   gdshrapt rename <old> <new> --diff --explain
   ```
3. Apply Strict only:
   ```bash
   gdshrapt rename <old> <new> --apply
   ```
4. Review contract strings and opt in only if correct:
   ```bash
   gdshrapt rename <old> <new> --diff --explain
   gdshrapt rename <old> <new> --apply --include-contract-strings
   ```

---

## FAQ

### Why not auto-apply Potential or NameMatch?

Because dynamic dispatch and name-only matching can cause silent breakage. GDShrapt aims to be safe-by-default, so anything not proven stays in preview.

### Why are contract strings special?

They are not semantic references. Renaming them can change runtime behavior, and the correct change is often domain-specific. Therefore, the user must opt in.

