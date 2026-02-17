GDShrapt builds a semantic type system for GDScript that goes beyond annotations.

## Sources of Type Information

### Explicit Annotations
var x: EnemyBase
func f(a: int) -> void

### Inferred Types
var x := get_enemy()

Type is inferred from the return type.

---

### Flow‑Sensitive Narrowing
if obj is EnemyBase:
    obj.take_damage(1)

Inside the branch, obj is EnemyBase.

---

### Scene Types
Scene files contribute runtime types:
- Node inheritance
- Signal targets
- Instanced scenes

This enables:
- .tscn rename support
- Signal resolution
- Collision‑based filtering

---

### Duck Typing Model
Duck‑typed calls:
obj.take_damage()

They become strict only when the runtime type set is fully known.

---

## Cross‑File Resolution

Semantic types are project‑wide:
- Inheritance chains
- Autoload singletons
- Resource scripts
- Scene‑script bindings

---

## Method Flow

Method calls propagate types through:
- Arguments
- Returns
- Property access
- Signal callbacks

This enables accurate:
- Find‑references
- Rename
- Dead‑code detection

---

## Nullability

GDShrapt tracks:
- get_node_or_null
- Optional returns
- Validity checks

This prevents false positives in method resolution.

---

## Summary

Semantic types are built from:
1. Annotations
2. Inference
3. Flow analysis
4. Scene metadata
5. Signal propagation

This unified model enables:
- Confidence‑aware refactoring
- Provenance explanations
- Safe cross‑file analysis
