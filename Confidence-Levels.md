GDShrapt classifies every reference and refactoring edit by **confidence level**.  
This model is designed to prevent unsafe project‑wide changes while still surfacing dynamic usages.

## Levels

### Strict
**Definition:** A reference proven by semantic resolution.

Criteria:
- Symbol resolved through the type system
- Inheritance chain confirmed
- `super` calls verified
- Scene signal targets resolved
- Cross‑file symbol binding established

Behavior:
- Included in `--apply` by default
- Considered provably safe

Example:
Reason: Overrides Entity.take_damage
Reason: super.take_damage() call in derived class
Reason: Member definition in Entity

---

### Potential (Duck‑typed)
**Definition:** A reference that is type‑consistent but relies on dynamic dispatch.

Typical sources:
- obj.method() where obj is not statically typed
- Collections with inferred element types
- Signal payloads with runtime types

Promotion:
Potential references can be promoted to strict when all possible runtime types are:
1. Enumerated
2. Proven to implement the target symbol
3. Consistent with scene collision filters

Behavior:
- Previewed by default
- Auto‑applied only when promoted to strict

---

### Contract Strings
**Definition:** String‑based API contracts such as:

has_method("take_damage")

These are not code references but runtime contracts.

Behavior:
- Preview only
- Applied with:
gdshrapt rename <old> <new> --include-contract-strings

Rationale:
String edits may affect reflection‑based systems and should be explicitly opted into.

---

### Name‑Match (Heuristic)
**Definition:** Textual matches where type cannot be resolved.

Behavior:
- Preview only
- Never auto‑applied in base mode

---

## Apply Policy

Default policy:
Strict only

This guarantees that --apply performs zero heuristic edits.

---

## Summary Table

Level            | Applied by default | Requires flag | Safety
-----------------|-------------------|--------------|--------
Strict           | Yes               | No           | Proven
Potential promoted| Yes              | No           | Proven after analysis
Potential raw    | No                | N/A          | Needs review
Contract strings | No                | Yes          | Explicit opt‑in
Name‑match       | No                | N/A          | Heuristic

This model enables safe large‑scale refactoring in dynamic GDScript codebases.
