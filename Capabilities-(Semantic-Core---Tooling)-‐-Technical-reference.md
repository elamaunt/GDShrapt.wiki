This page is a **reference** of what GDShrapt can analyze and refactor today (and what the engine is designed to support).

If you’re new here, start with:
1) **Engine Overview (Semantic Core)**
2) **Rename Safety Model**
3) **CLI Output Legend**

---

## Scope

GDShrapt focuses on:
- **Project-wide semantic analysis** of GDScript (offline)
- **Confidence-aware refactoring** (safe-by-default)
- Outputs suitable for **CLI automation**, **LSP editor features**, and **in-editor workflows**

---

## Contents

- [Semantic analysis](#semantic-analysis)
- [Type inference and narrowing](#type-inference-and-narrowing)
- [Symbol resolution and indexing](#symbol-resolution-and-indexing)
- [Scene awareness](#scene-awareness)
- [Refactoring engine](#refactoring-engine)
- [Diagnostics (validate/lint/format)](#diagnostics-validatelintformat)
- [Tooling surfaces (CLI/LSP/Plugin)](#tooling-surfaces-clilspplugin)

---

## Semantic analysis

The engine builds a project model from:
- `.gd` scripts
- project configuration
- `.tscn` scenes (nodes + signal connections)
- `.tres` resource files (property references, script bindings)
- built-in Godot type metadata (TypesMap)
- C# project files (`.csproj`) for mixed-language interop detection

It then provides:
- symbol tables and cross-file resolution
- flow-sensitive type inference
- reference indexing (find refs, rename planning, etc.)
- escape analysis (locally-constructed non-escaping objects)
- static value analysis (compile-time constant resolution)
- smart reflection analysis (runtime member access pattern detection)
- provenance tracing (argument type origin through call chains)


---

## Type inference and narrowing

### Type inference engine

### Expression Type Inference

The engine infers types for every GDScript expression:

| Expression | Inferred Type |
|------------|--------------|
| Integer literal (`42`) | `int` |
| Float literal (`3.14`) | `float` |
| String literal (`"hello"`) | `String` |
| Raw string literal (`r"hello"`) | `String` |
| StringName literal (`&"name"`) | `StringName` |
| Boolean literal (`true`) | `bool` |
| Null literal (`null`) | `null` |
| String interpolation (`"Hello %s" % name`) | `String` |
| Array initializer (`[1, 2, 3]`) | `Array[int]` (element type inferred) |
| Dictionary initializer (`{"a": 1}`) | `Dictionary[String, int]` (key/value types inferred) |
| Identifier (`my_var`) | Resolved via scope chain: local > parameter > class > inherited > autoload > global |
| Member access (`obj.property`) | Resolve receiver type, then lookup member in type hierarchy |
| Method call (`obj.method()`) | Return type from method signature or inference |
| Binary operation (`a + b`) | Operator result type (`int + int` > `int`, `int + float` > `float`) |
| Unary operation (`not x`, `-y`) | `not` > `bool`, `-` > numeric type |
| Type cast (`x as Node`) | Target type |
| Type check (`x is Node`) | `bool` (+ type narrowing in subsequent code) |
| Index/subscript (`arr[i]`) | Element type from `Array[T]`, `Dictionary[K,V]`, `String` > `String` |
| Ternary (`x if cond else y`) | Union of branch types |
| Await (`await signal`) | Unwrapped signal/coroutine type |
| Preload (`preload("res://...")`) | Resolved resource type from path |
| Load (`load("res://...")`) | Resolved resource type from path |
| Node path (`$Path`, `%Unique`) | Node type from scene hierarchy |
| Match case binding (`var x:`) | Type from match subject (see Match Case Binding Inference below) |
| Assignment (`x = val`) | Assigned value type |
| Lambda (`func(x): return x`) | Body return type inference |
| Static var | Type from initializer |
| Const | Type from initializer value |

### Match Case Binding Inference

`var x` bindings in `match` patterns infer their type from the match subject expression. Inference is implemented across 4 layers (expression-level, flow analysis, symbol query, confidence resolver) with shared helpers in `GDMatchPatternHelper`.

| Pattern | Subject Type | Binding Type | Confidence |
|---------|-------------|--------------|------------|
| `var x:` | `T` (known) | `T` | High |
| `var x:` | `Variant` | `Variant` | Unknown |
| `[var x, ..]` | `Array[T]` | `T` | High |
| `[var x, ..]` | `Array` | `Variant` | Medium |
| `[var x, ..]` | `PackedInt32Array` | `int` | High |
| `{"k": var v}` | `Dictionary[K,V]` | `V` | High |
| `{"k": var v}` | `Dictionary` | `Variant` | Medium |
| `var x when x is T:` | any | `T` | High (guard narrowing, highest priority) |

Three binding contexts are detected by walking the parent chain: **Direct** (simple `var x:`), **ArrayElement** (`[var x, ..]`), **DictionaryValue** (`{"k": var v}`). Guard condition narrowing (`when x is Type`) always takes priority.

### Bidirectional Inference

- **Forward**: expression > type (standard direction)
- **Backward**: expected type > constraints (used for call site parameter inference, container element inference)

### Method Return Type Inference

- Collects all `return` statements in method body
- Computes union of return types across all branches
- Tracks branch context (if/else/for/while/match)
- Handles implicit returns (end of method without return > `null`)
- Thread-safe inference with `ConcurrentDictionary` for parallel project analysis
- Double-check pattern for race protection between threads

### Method Return Analysis (Public API)

`GDSemanticModel.AnalyzeMethodReturns(method)` and `IGDTypeSystem.AnalyzeMethodReturns(method)` expose return-path analysis:

| Property | Type | Description |
|----------|------|-------------|
| `DeclaredReturnType` | `GDSemanticType?` | Declared return type from `->` annotation |
| `ReturnPaths` | `IReadOnlyList<GDReturnPathInfo>` | All return paths with line, type, branch context |
| `HasImplicitReturn` | `bool` | Any path is a fallthrough (no explicit `return`) |
| `HasInconsistentTypes` | `bool` | 2+ paths return incompatible types |
| `ReturnUnionType` | `GDUnionType` | Union of all return types |

Used by `GDReturnConsistencyValidator` (GD3023, GD3024) and available to external consumers for custom analysis.

### Argument Provenance Tracing

`GDProvenanceTracer` traces argument type origins through call sites, signal connections, and container usage:

- Follows variable assignments through call chains (max depth = 3)
- Resolves for-loop variable types from container element types
- Tracks signal connection parameter injection
- Builds recursive `GDCallSiteProvenanceEntry` chains for add-types inference

### Generic Type Inference

- `Array[T]` — element type extraction and validation
- `Dictionary[K,V]` — key/value type extraction
- Packed arrays (`PackedVector3Array`, `PackedFloat32Array`, etc.) — element type mappings
- Generic type parameter count validation (`Array[int, String]` > error)
- Hashable key type validation for Dictionary (`Dictionary[Array, int]` > error, Array not hashable)

### Collection Method Return Type Inference

Methods on `Array` and `Dictionary` preserve or transform element types based on `TypeInferenceMetadata.json`:

| Method | Return Type Role | Inferred Result |
|--------|-----------------|-----------------|
| `filter()` | `self` | Same `Array[T]` as receiver |
| `map()` | `callable_return_array` | `Array[R]` where `R` = lambda/method return type |
| `slice()` | `self` | Same `Array[T]` as receiver |
| `duplicate()` | `self` | Same `Array[T]` as receiver |
| `front()`, `back()`, `pick_random()`, `pop_*()` | `element` | `T` from `Array[T]` |
| `Dictionary.keys()` | `keys_array` | `Array[K]` from `Dictionary[K,V]` |
| `Dictionary.values()` | `values_array` | `Array[V]` from `Dictionary[K,V]` |

**`map()` inference** supports three callable forms:
1. **Inline lambda**: `arr.map(func(x): return str(x))` — infers `String` from lambda body
2. **Local/inherited method reference**: `arr.map(my_transform)` — infers from method return type annotation or body
3. **Member access reference**: `arr.map(obj.method)` — resolves via type hierarchy

Method references use the same cross-file resolution as regular method calls (inheritance chain traversal via runtime provider). If a method has `-> Variant` annotation but its body returns a narrower type, the inferred type is preferred.

Chained calls are supported: `arr.filter(...).map(func(x): return str(x))` correctly infers `Array[String]`.

### Recursion Protection

- `MaxInferenceDepth = 50` — deep expression chains fall back to `Variant`
- Per-method inference guards (`ConcurrentDictionary`) prevent concurrent inference of same method
- Per-expression guards (`HashSet`) prevent re-entrant inference cycles
- Returns `Variant` on cycle detection

---

##  Flow-Sensitive Analysis

### SSA-Style Flow Analyzer (per method)

- Variable type tracking through assignments — type changes at each assignment point
- **If/elif/else**: creates child states per branch, merges on exit (union of branch types)
- **For/while loops**: fixed-point iteration (max 10 iterations until types stabilize)
- **Match statements**: per-case flow states with pattern-based narrowing; `_matchSubjectStack` tracks the match subject expression so bindings can infer their type from it
- **Lambdas**: captures flow state at definition time (not invocation time)

### Type Narrowing

| Pattern | Narrowing Effect |
|---------|-----------------|
| `if x is Type:` | `x` narrowed to `Type` in true branch |
| `if typeof(x) == TYPE_INT:` | `x` narrowed to `int` |
| Match pattern `Type:` | Variable narrowed to matched type |
| `assert(x is Type)` | `x` narrowed after assert |
| `if x != null:` | Eliminates `null` from type |
| `if is_instance_valid(x):` | Null elimination |
| `if has_node("Path"):` | Suppresses conditional node access warnings |

### Container Usage Profiling

- Tracks Array/Dictionary operations (`append`, `push_back`, `set`, `get`, etc.)
- Infers element/key/value types from operations
- Class-level container profiles (cross-method within same class)
- Cross-file container analysis
- Merged profiles (local + class level)

### @onready Variable Handling

- Detects `@onready` decorated variables
- Tracks `_ready()` initialization
- Lifecycle method identification (`_ready`, `_process`, `_input`, `_draw`, `_physics_process`, etc.)

---

## 3. Cross-Method Flow Analysis

### Method Safety Analysis (for @onready)

Determines if a method is safe to access @onready variables using fixed-point iteration over the class call graph:

| Safety Level | Meaning |
|-------------|---------|
| `Safe` | Lifecycle method or all callers are safe |
| `Unsafe` | May be called before `_ready()` |
| `ConditionalSafe` | Requires `is_node_ready()` guard |
| `Unknown` | Not yet analyzed |

Algorithm:
1. Lifecycle methods (`_ready`, `_process`, `_input`, `_draw`) > Safe
2. Fixed-point iteration: if all callers safe > safe; if any caller unsafe > unsafe
3. After convergence: remaining Unknown > Unsafe (circular dependencies)
4. Max 100 iterations

### Assignment Path Analysis

- Unconditional assignment detection (all branches assign the variable)
- Conditional assignment through branches (only some branches assign)
- Loop-based conditional assignment (loop may not execute)
- Branch coverage analysis (if/elif/else completeness)

### Call Graph Building

- Track method call relationships within a class
- Self-call exclusion for safety analysis
- Used for transitive caller analysis

---

## 4. Union Type Inference

- Tracks all assignment types for `Variant` variables across the method/class
- Computes union type from assignment history
- Call site parameter type accumulation — what types are actually passed at each call site
- Method return union types — union of all return paths
- Union enrichment with inherited types
- `GetUnionMemberConfidence(unionType, memberName)` — does the member exist on any type in the union?
- Variable usage profiles (read/write patterns, assignment count)
- Union type caching for performance

---

## 5. Duck-Type Inference System

### Constraint Collection

Analyzes how an untyped parameter is used to build structural constraints:

| Usage Pattern | Constraint |
|--------------|-----------|
| `param.method()` | Required method |
| `param.property` | Required property |
| `param[key]` | Indexable |
| `for x in param:` | Iterable + element type |
| `if param is Type:` | Positive type constraint |
| Match pattern | Type constraint |
| `assert(param is Type)` | Type constraint |
| `other_func(param)` | Pass-through (cross-method constraint propagation) |

### Constraint Resolution

1. Query TypesMap (built-in Godot types) for types having all required methods/properties
2. Query project types (user-defined `class_name` scripts) for matching types
3. Compute intersection — types that satisfy ALL constraints
4. `FindDuckTypeMatches(constraints)` > list of concrete matching types

### Confidence Levels

| Level | Meaning | Produces Warning |
|-------|---------|-----------------|
| **Strict** | Explicit type annotation or active type guard | No |
| **Potential** | Duck-typed, but method exists in TypesMap or project types | No |
| **NameMatch** | Method not found in any known type | Yes (GD7003) |

### How Confidence is Determined

```
1. Explicit type annotation > Strict
2. Active type guard (is check) > Strict
3. Duck-typed, method found in TypesMap/project > Potential (no warning)
4. Method not found anywhere > NameMatch > GD7003 warning
```

---

## 6. Signal Analysis

### Signal Expression Typing

| Expression | Return Type |
|-----------|------------|
| `emit_signal("name")` | `Error` |
| `signal.connect(callback)` | `Error` |
| `signal.disconnect(callback)` | `void` |
| `signal.is_connected(callback)` | `bool` |
| `await signal` | Signal parameter type (multi-param > `Array`) |

### Signal Connection Tracking

- **Code connections**: `signal.connect(callback)` calls with receiver resolution
- **Scene connections**: `[connection]` entries in `.tscn` files
- **Self-connection resolution**: when `CallbackClassName` is null, falls back to script's `TypeName`
- Signal parameter type injection for callback inference
- Connection confidence tracking

### Signal Connection Registry (project-wide)

- Query connections by source signal or target callback
- Query signal emitters and listeners
- Dead signal analysis (signals never emitted or connected)
- Used by find-refs to show signal connection sections

---

## 7. Scene & Node Analysis

### Scene Flow Service

- **Predicted runtime hierarchy**: scene tree prediction from `.tscn` files
- **CheckNodePath()**: validate `$Path`, `%Unique`, `get_node()` against scene hierarchy
- **Sub-scene analysis**: recursively resolves instantiated scenes
- **GetPossibleChildren()**: children of a node in scene
- **GetScenesThatInstantiate()**: which scenes use this scene as sub-scene
- **GetInstantiatedScenes()**: which scenes this scene instantiates

### Scene Flow Graph

| Edge Type | Description |
|----------|------------|
| `StaticSubScene` | Scene includes another scene as child node |
| `PreloadInstantiate` | Code `preload("scene.tscn").instantiate()` |
| `LoadInstantiate` | Code `load("scene.tscn").instantiate()` |
| `InstantiationReference` | Dynamic instantiation reference |

- Circular scene dependency detection
- Scene count, edge count metrics

### Node Presence Prediction

| Prediction | Meaning |
|-----------|---------|
| `Always` | Node is always present |
| `MayBeAbsent` | Node may not exist at runtime |
| `ConditionallyPresent` | Node depends on scene configuration |

- `GD7017` hint when accessing conditionally present nodes
- `has_node()` guard suppresses the warning

---

## 8. Resource Flow Analysis

### Resource Flow Service

- **FindUnusedResources()** — resources present on disk with no references in code or scenes
- **FindMissingResources()** — referenced in code/scenes but not found on disk
- **GetResourcesByCategory()** — filter by resource type
- **GetResourceUsages()** — where each resource is used (code + scenes)
- **GetResourcesUsedBy()** — what resources a given script/scene uses
- **ResolveResourceType()** — determine resource type from path

### Resource Categories

`Texture`, `Audio`, `Font`, `Material`, `Shader`, `Theme`, `StyleBox`, `SpriteFrames`, `Animation`, `TileSet`, `Mesh`, `PackedScene`, `Script`, `Other`

### .tres Resource Parsing

`GDTresParser` provides full parsing of Godot `.tres` (text resource) files:

| Method | Returns |
|--------|---------|
| `ParseResourceType()` | Resource type from `[gd_resource]` header |
| `ParseScriptClass()` | Script class name |
| `ParseExtResources()` | All `[ext_resource]` references with paths |
| `ParseResourceProperties()` | Property assignments with line numbers and string values |
| `ParseFull()` | Complete parse result (all of above) |

`GDTresResourceProvider` caches parsed results and builds a property index by class name for dead code and reference queries.

### Resource Flow Graph

- Nodes for each resource in project
- Edge sources: `CodePreload`, `CodeLoad`, `CodeResourceLoader`, `SceneReference`, `ProjectSettings`
- Orphan resource detection
- Cycle detection in resource references

---

## 8a. Project Configuration Parsing

### GDGodotProjectParser

Enhanced parsing of `project.godot` and project structure:

| Capability | Description |
|------------|-------------|
| Godot version detection | Extracts engine version from `config/features` |
| UID path resolution | `uid://` paths resolved from `.uid` sidecar files and `.tscn`/`.tres` headers (Godot 4.4+) |
| Autoload parsing | Including UID-referenced autoloads |
| C# project detection | Scans for `.csproj` files indicating mixed-language project |

---

## 9. Type Providers

Five-level provider chain, queried in order:

| Priority | Provider | Source |
|---------|---------|--------|
| 1 | `GDGodotTypesProvider` | TypesMap — built-in Godot type database (4000+ types) |
| 2 | `GDProjectTypesProvider` | Project `class_name` declarations from `.gd` files |
| 3 | `GDAutoloadsProvider` | Autoload singletons from `project.godot` |
| 4 | `GDSceneTypesProvider` | Scene node types from `.tscn` files |
| 5 | `DefaultRuntimeProvider` | Fallback |

### GDGodotTypesProvider

- Type existence and info queries
- Member lookup with inheritance chain traversal
- `FindTypesWithMethod(name)` — all types having this method (for duck-typing)
- `FindTypesWithProperty(name)` — all types having this property
- `IsAssignableTo(source, target)` — type compatibility with inheritance chain
- Numeric type unification (`int` <> `float`)
- Cyclic inheritance detection

### GDProjectTypesProvider

- Script class information from `class_name` declarations
- Method signatures with inferred return types
- Property type information
- Thread-safe concurrent inference for parallel analysis
- **Preload alias resolution**: `const Alias := preload("res://script.gd")` maps alias names to canonical type names. Three-pass resolution: direct `class_name` lookup → path-based extends → preload alias index. Type names are normalized through `NormalizeTypeName()` for consistent cross-file resolution.

---

## 10. Nullability Analysis

- Potential null detection at specific program locations
- Enum types — cannot be null
- `class_name` types — cannot be null at declaration
- Built-in value types (`int`, `float`, `bool`, `Vector2`, etc.) — cannot be null
- Inherited property tracking
- Flow state integration (null checks narrow type, eliminating null from union)
- Class variable initialization tracking (variable set to `null` and never reassigned)
- Diagnostics: GD7005-GD7009 for potentially-null access patterns

---

## 10a. Type Annotation Analysis

Leverages provenance data from the type inference engine to validate, recommend, and lint type annotations.

### Annotation Quality Diagnostics

| Diagnostic | Fires When | Uses |
|-----------|-----------|------|
| GD3022 AnnotationWiderThanInferred | `var enemy: Node = Sprite2D.new()`, `for x: Variant in range(10)` | `IsAssignableTo()` on inferred vs declared; for-loop iterator vs element type |
| GD3023 InconsistentReturnTypes | `return 5` in one branch, `return "x"` in another | `AnalyzeMethodReturns()` |
| GD3024 MissingReturnInBranch | `-> int` function has implicit fallthrough path | `AnalyzeMethodReturns()` + `HasImplicitReturn` |
| GD3025 ContainerMissingSpecialization | `var scores: Array = []` with `append(10)` usage | `GetContainerElementType()` |
| GD7019 TypeWideningAssignment | `sprite = get_node("X")` widens `Sprite2D` to `Node` | `GetFlowVariableType()` + `GetType()` |
| GD7020 CallSiteParameterTypeConsensus | All callers pass `int` for untyped `amount` param | `InferParameterType()` |
| GD7021 UntypedContainerElementAccess | For-loop over `Array` with `.position` on elements | `GetContainerElementType()` |
| GD7022 RedundantAnnotation | `var x: int = 5` — obvious from literal | Literal type matching |

### Configuration

All validators are individually toggleable via `GDSemanticValidatorOptions`:

| Option | Default | Diagnostics |
|--------|---------|-------------|
| `CheckReturnConsistency` | On | GD3023, GD3024 |
| `CheckAnnotationNarrowing` | On | GD3022 |
| `CheckContainerSpecialization` | On | GD3025 |
| `CheckTypeWidening` | On | GD7019 |
| `CheckParameterTypeHints` | Off | GD7020 |
| `CheckUntypedContainerAccess` | Off | GD7021 |
| `CheckRedundantAnnotations` | Off | GD7022 |

GD7020, GD7021, GD7022 are off by default — noisy for codebases that don't use annotations.

Severity is configurable for hint-level diagnostics:
- `AnnotationNarrowingSeverity` (default: Hint)
- `ContainerSpecializationSeverity` (default: Hint)
- `ParameterTypeHintSeverity` (default: Hint)

### False Positive Guards

- Null initializers (`var x: Node = null`) — standard pattern, not "wider than null"
- Numeric conversions (`int` ↔ `float`) — implicit in GDScript, not widening
- Variant annotations — skipped for variable assignments (no narrowing possible); for-loop `Variant` annotations produce GD3022 when element type is known
- Container types (`Array`, `Dictionary`) — handled by GD3025, not GD3022
- `_`-prefixed parameters — skipped by GD7020

---

## 11. Symbol Resolution & References

### Scope Resolution

Hierarchical scope chain with precise boundary detection for accurate symbol isolation:

| Scope Boundary | Effect |
|----------------|--------|
| Method / Lambda | Standard function scope |
| For-loop statement | Iterator variable scoped to loop body only |
| If / Elif / Else branches | Variables in branch scoped to that branch |
| While statement | Loop body scope |
| Match case | Pattern-binding scope |
| Get/Set accessor body | Accessor-local variables isolated from each other |

**Positional resolution**: when multiple symbols share the same scope (e.g., two local variables with the same name at different points), the resolver picks the closest declaration before the reference point.

**Lookup priority**: local scope is checked before built-in types, allowing local constants to shadow built-in names when needed.

**Self-reference resolution**: `self` literal resolves to the actual script type name for member access, enabling proper reference tracking for class-level members accessed via `self`.

### Symbol Kinds

`Variable`, `Constant`, `Parameter`, `Method`, `Signal`, `Class`, `Enum`, `EnumValue`, `Property`, `Iterator`, `MatchCaseBinding`, `InnerClass`

### Reference Kinds

| Kind | Description |
|------|------------|
| `Declaration` | Where the symbol is declared |
| `Read` | Variable/property read |
| `Write` | Variable/property assignment |
| `Call` | Method/function invocation |
| `Override` | Method override in derived class |
| `SuperCall` | `super.method()` call to base class |
| `ContractString` | String literal referencing symbol (`has_method("name")`, `emit_signal("name")`) |
| `SignalConnection` | `signal.connect(callback)` in code |
| `SceneSignalConnection` | Signal connection in `.tscn` file |
| `TypeUsage` | Type reference (in annotation, cast, etc.) |

### Symbol Queries

| Query | Scope |
|-------|-------|
| `FindSymbol(name)` | Single file — by name |
| `FindSymbolInScope(name, node)` | Single file — scope-aware lookup |
| `GetSymbolAtPosition(line, col)` | Single file — at editor cursor position |
| `GetSymbolForNode(node)` | Single file — for AST node |
| `GetReferencesTo(symbol)` | Single file — all references |
| `GetReferencesInProject(symbol)` | Cross-file — all references across project |
| `GetMemberAccessesInProject(typeName, memberName)` | Cross-file — member usage tracking |
| `GetCallSitesForMethod(className, methodName)` | Cross-file — find all callers |

### Symbol Enumeration (all cached)

`Symbols`, `GetMethods()`, `GetVariables()`, `GetSignals()`, `GetConstants()`, `GetEnums()`, `GetInnerClasses()`, `GetSymbolsOfKind(kind)`

---

## 12. Inheritance & Polymorphism

- Inheritance chain traversal (`extends` keyword)
- Cyclic inheritance detection (visited HashSet)
- Member resolution across full type hierarchy
- `IsAssignableTo(source, target)` — type compatibility through inheritance
- `GetBaseType(typeName)` — base class resolution
- Override detection (`GDSymbolReferenceKind.Override`)
- Super call detection (`GDSymbolReferenceKind.SuperCall`)
- Base member lookup across hierarchy
- Abstract class support (GD8xxx diagnostics)
- Static method validation (GD9xxx diagnostics)

---

## 13. Lambda & Callable Inference

### Lambda Type Service

- Lambda parameter inference from call sites (what types are passed to the lambda)
- Lambda return type inference from body (used by `map()` to determine result element type)
- Inter-procedural call site collection
- Lambda capture flow analysis (captures definition-time types, not invocation-time)
- Call site accumulation across project

### Callable Call Site Registry

- Lambda definition registration and tracking
- Method reference tracking (bound callables)
- `.call()` / `.callv()` call site tracking
- Variable-to-call-site mapping
- Argument type collection from all call sites

---

## 14. Dependency Analysis

### GDDependencyService

- Type dependency graph — which types depend on which
- Circular dependency detection (Tarjan's SCC algorithm)
- Transitive dependencies — all indirect dependencies
- `extends` / `preload` / `load` tracking
- Topological sort with cycle awareness

### Incremental Invalidation

- File-level dependency tracking
- Cascade invalidation for dependent files (when file A changes, all files depending on A are invalidated)

---

## 15. Dead Code Detection

### GDDeadCodeService

| Category | Detection Logic |
|----------|----------------|
| Unused variables | Class and local variables with no reads |
| Unused functions | Methods with no callers (cross-file) |
| Unused signals | Signals with no emits or connections |
| Unused parameters | Parameters never used in method body |
| Unreachable code | Code after `return`/`break`/`continue` |
| Unused constants | Constants with no references |
| Unused enum values | Enum members with no usage |
| Unused inner classes | Inner classes with no instantiation |

- Cross-file analysis via project model
- Autoload awareness — symbols may be referenced by autoload name externally
- Underscore prefix convention (`_var`) — intentionally unused, no warning

### Escape Analysis

Detects locally-constructed objects that never escape their scope, enabling high-confidence dead code detection:

| Condition | Check |
|-----------|-------|
| Local variable only | Not a parameter or class member |
| Constructor initializer | `Type.new()`, `[]`, `{}`, `Vector2()`, etc. |
| All writes are constructors | Reassignments are also from `.new()` or literals |
| No non-property-write reads | Only accessed as `obj.prop = val` or `obj[idx] = val` |
| No escape in AST | Not passed to calls, not returned, not assigned to other vars |

When all conditions are met, the variable is marked dead with `VPW` reason code at **Strict** confidence.

**Self-escape tracking**: `IsSelfPassedExternally()` detects when `self` is passed as an argument or stored in arrays. When self escapes, non-private members on the class are downgraded to **Potential** confidence (`VDA` reason code).

### Static Value Analyzer

Three-layer compile-time constant resolution used by reflection analysis and dead code detection:

| Layer | Resolves | Example |
|-------|----------|---------|
| 1. Literal + binary ops | String/int literals, `"a" + "b"` | `emit_signal("on_" + "hit")` → `"on_hit"` |
| 2. Cross-file constants | `const NAME := "value"` across files | `OtherClass.SIGNAL_NAME` |
| 3. Call-site parameter flow | Parameter values from callers via `GDCallSiteRegistry` | `func emit(name): emit_signal(name)` traced back to call sites |

Resolution depth is limited to 3. Returns `GDResolvedValue` with value, source node (for renames), and confidence level. Extensible via `IGDStaticValueRules` interface (currently implements `GDStringValueRules` for string operations).

### Dynamic Emit Analysis

`GDDynamicEmitAnalyzer` traces signal names through dynamic `emit_signal()` patterns where the signal name is a parameter:

- Follows string arguments through local calls and `.bind()` patterns
- Cross-file tracing via `GDCallSiteRegistry`
- Prevents false "unused signal" reports when signals are emitted dynamically

### Expression Dispatch Detection

`GDExpressionDispatchCollector` detects GDScript eval/dispatch patterns:

- `Expression.parse()` and `.execute()` calls
- String `.replace()` chains containing function names
- String literals containing embedded function references
- Parses embedded GDScript strings to find method references

### .tres Resource File Scanning

`GDTresParser` parses Godot `.tres` (text resource) files to extract property assignments:

| Extracted Data | Used For |
|----------------|----------|
| Resource type | Linking to script class |
| Script class / ext_resource paths | Mapping properties to types |
| `[resource]` section properties | Dead code suppression (`TRF` reason code) |

`GDTresResourceProvider` builds a property index by class name. Members referenced in `.tres` files are not reported as dead code.

### C# Interop Awareness

`GDCSharpInteropIndex` detects C# code in mixed-language Godot projects:

- Scans for `.csproj` and `.cs` files
- Identifies C# autoloads and scene bindings
- Public members on autoloaded classes are downgraded to **Potential** confidence (`CSI` reason code)
- Rename and find-refs commands warn about potential C# references
- No actual C# parsing — lightweight surface detection only

### Reason Codes

| Code | Meaning |
|------|---------|
| `VNR` | Variable Never Read |
| `VEX` | Variable has `@export` (engine-visible) |
| `VOR` | Variable has `@onready` (engine-managed) |
| `VPW` | Variable only used as property/indexer write on locally-constructed non-escaping object |
| `VDA` | Variable accessed via dynamic access (self passed externally) |
| `FNC` | Function has No Callers |
| `FDT` | Function may be called via Duck-Typing |
| `FPA` | Found as Public API (`class_name` visibility) |
| `SNE` | Signal Never Emitted |
| `SCB` | Signal Connected But never emitted |
| `CNU` | Constant Never Used |
| `PNU` | Parameter Never Used |
| `UCR` | Unreachable Code |
| `ENU` | Enum value Never Used |
| `ICU` | Inner Class Unused |
| `CSI` | C# Singleton Interop (public member in project with C# code) |
| `TRF` | TRES Resource reference (member referenced in .tres file) |
| `PAA` | Public API Annotation (`@public_api` suppression) |
| `DUA` | Dynamic Use Annotation (`@dynamic_use` suppression) |
| `CUA` | Custom User Annotation (`--suppress-annotation` suppression) |

### Annotation-Based Suppression

Members annotated with `@public_api` or `@dynamic_use` are completely excluded from dead code reports:

- **`@public_api`** — marks a member as part of the public API (consumed externally by plugins, mods, tooling)
- **`@dynamic_use`** — marks a member as accessed dynamically at runtime (reflection, string-based dispatch, external frameworks)

Applies to: variables, functions, signals, constants, inner classes (all `GDClassMember` subtypes).
Does **not** apply to: parameters, enum values, unreachable code blocks.

Custom annotations can be registered via `--suppress-annotation <name>` CLI option (repeatable). All annotation suppression can be disabled with `--no-suppress-annotations`.

The CLI output shows:
- Suppressed count in the header line: `(+N by annotations suppressed)`
- Suppressed count in the `Analysis scope` section (with `--explain`)
- A one-time hint: `Hint: Use @public_api or @dynamic_use to suppress intentionally unused declarations.`

### Reflection-Aware Suppression

`GDReflectionCallSiteCollector` detects reflection patterns that make symbols reachable at runtime:

| Pattern | Suppresses |
|---------|-----------|
| `get_method_list()` + `call()` / `callv()` | Unused functions |
| `get_property_list()` + `get()` / `set()` | Unused variables |
| `get_signal_list()` + `emit_signal()` | Unused signals |

### Smart Reflection Analysis

Beyond simple reflection pattern detection, the engine performs **smart reflection analysis** that resolves string arguments at compile-time:

| Reflection API | Tracked Calls |
|----------------|---------------|
| Method calls | `call`, `callv`, `call_deferred`, `rpc`, `rpc_id`, `add_do_method`, `add_undo_method`, `call_group`, `call_group_flags` |
| Property access | `set`, `get`, `set_deferred`, `get_indexed`, `set_indexed`, `add_do_property`, `add_undo_property` |
| Signal ops | `emit_signal`, `connect`, `disconnect`, `is_connected`, `has_user_signal` |

For each reflection call with typed object + string argument:
1. Resolve string value at compile-time (via `GDStaticValueAnalyzer`)
2. Check if resolved value matches a member on the typed object
3. Register as reference (suppresses dead code, enriches find-refs)

### Name Filter Extraction (Guard Conditions)

When reflection patterns iterate via `get_method_list()` / `get_property_list()` / `get_signal_list()`, the collector extracts guard conditions from surrounding `if` statements:

| Guard Pattern | Filter Kind |
|---------------|-------------|
| `method.name.begins_with("test_")` | BeginsWith |
| `method.name.ends_with("_handler")` | EndsWith |
| `method.name.contains("_")` | Contains |
| `method.name == "exact"` | Exact |
| `"text" in method.name` | Contains (alt syntax) |

Recursive filter extraction through AND/OR conditions. Items kept alive by reflection are tracked in `GDDeadCodeReport.DroppedByReflection`.

### False Positive Reduction Summary

| Strategy | What It Prevents |
|----------|-----------------|
| Escape analysis | FP on locally-constructed objects used only for property writes |
| Static value analysis | FP when signal names are stored in constants or passed as parameters |
| Dynamic emit tracing | FP on signals emitted through wrapper functions |
| Expression dispatch | FP on methods called via `Expression.parse()` |
| .tres resource scanning | FP on properties set in resource files |
| C# interop detection | FP on members accessible from C# code |
| Reflection pattern matching | FP on members accessed via `call()`/`get()`/`set()` |
| Framework method prefixes | FP on `test_*` methods in test classes |
| Self-escape tracking | FP on non-private members when `self` is passed externally |
| Variant member access | FP when Variant-typed variables access members by name |
| `emit_signal("name")` linking | FP on signals emitted via string literal |
| Public API detection | FP on `class_name` public members (downgraded, not suppressed) |

### Evidence Tracking

Each dead code item carries `GDDeadCodeEvidence`:
- Whether the symbol is virtual/entrypoint
- Reflection sites that reference it
- Call sites scanned, signal connections checked
- Duck-type match attempts
- Cross-file access checks performed
- Confidence level (Strict, Potential, NameMatch)

---

## 16. Code Metrics

### Per-File Metrics

- Total / code / comment / blank lines
- Method count, signal count, variable count, constant count

### Per-Method Metrics

| Metric | Description |
|--------|------------|
| Cyclomatic complexity | Decision points: `if`, `elif`, `while`, `for`, `and`, `or`, ternary, `match` |
| Cognitive complexity | Nesting-weighted complexity (deeper nesting = higher weight) |
| Nesting depth | Maximum nesting level in method |
| Maintainability Index | Composite: lines x complexity x cognitive |

### Project-Wide Aggregation

- Total lines of code across all files
- Method/class/signal counts
- Average complexity and maintainability
- Per-file breakdown
- Scene metrics: total scenes, sub-scenes, code instantiations
- Resource metrics: totals by category, unused count, missing count
- Signal connection counts: from code, from scenes

---

## 17. Type Coverage

### GDTypeCoverageService

- Percentage of variables with explicit type annotations per file
- Percentage of function parameters with type annotations
- Percentage of return types declared
- Missing type annotations list per file
- Type annotation recommendations
- Per-file and project-wide reports

---

## 18. Duplicate Code Detection

### GDDuplicateDetectionService

- **Granularity**: method-level or block-level
- **Similarity detection**: token-based comparison with normalization
- **Normalization options**: identifiers (rename to placeholders), literals (replace with constants)
- **Configurable thresholds**: minimum tokens, minimum lines, minimum instances
- **Similarity scores** per group
- **Suggested refactorings**: ExtractMethod, ExtractToBase, CreateUtilityFunc

---

## 19. Security Scanning

### GDSecurityScanningService

| Category | Examples |
|----------|---------|
| Hardcoded secrets | String literals matching password/key/token patterns |
| Unsafe patterns | Known dangerous code patterns |
| Path traversal | Unsafe file path operations with user input |
| Insecure network | Network operations without validation |

- Severity levels: Low, Medium, High, Critical
- File location with line number
- Message and recommendations per finding

---

## 20. Semantic Validator — Diagnostic Codes

### GD1xxx: Syntax Errors

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| GD1001 | InvalidToken | Error | Invalid token during parsing |
| GD1002 | MissingSemicolon | Error | Required semicolon missing |
| GD1003 | UnexpectedToken | Error | Unexpected token encountered |
| GD1004 | MissingColon | Error | Required colon missing |
| GD1005 | MissingBracket | Error | Required bracket missing |
| GD1006 | InvalidNotKeywordUsage | Error | `not` only valid before `in` (as `not in`) |

### GD2xxx: Scope Errors

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| GD2001 | UndefinedVariable | Error | Variable used but not defined |
| GD2002 | UndefinedFunction | Error | Function called but not defined |
| GD2003 | DuplicateDeclaration | Error | Symbol declared more than once in same scope |
| GD2004 | VariableUsedBeforeDeclaration | Error | Variable used before declaration |
| GD2005 | UndefinedSignal | Error | Signal referenced but not defined |
| GD2006 | UndefinedEnumValue | Error | Enum value referenced but not defined |

### GD3xxx: Type Errors

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| GD3001 | TypeMismatch | Warning | Types incompatible in operation |
| GD3002 | InvalidOperandType | Error | Invalid operand type for operator |
| GD3003 | InvalidAssignment | Warning | Cannot assign value of one type to another |
| GD3004 | TypeAnnotationMismatch | Warning | Type annotation doesn't match value (includes for-loop variable vs collection element type) |
| GD3005 | UnknownBaseType | Warning | Unknown type in `extends` clause |
| GD3006 | UnknownType | Warning | Unknown type in type annotation |
| GD3007 | IncompatibleReturnType | Warning | Return type doesn't match declared type |
| GD3008 | MemberNotAccessible | Error | Cannot access member on type |
| GD3009 | PropertyNotFound | Error | Property not found on type |
| GD3010 | ArgumentTypeMismatch | Warning | Argument type mismatch in function call |
| GD3011 | ImpossibleTypeAccess | Error | Member access on type excluded by flow analysis |
| GD3012 | TypeAnnotationRecommended | Hint | Recommendation to add type annotation |
| GD3013 | IndexerKeyTypeMismatch | Error | Wrong key type for indexer (`arr["str"]` where `int` expected) |
| GD3014 | NotIndexable | Error | Indexer on non-indexable type (`int[0]`) |
| GD3015 | IndexOutOfRange | Warning | Static index out of range |
| GD3016 | WrongGenericParameterCount | Error | Wrong number of generic type parameters |
| GD3017 | InvalidGenericArgument | Error | Unknown type as generic argument |
| GD3018 | DictionaryKeyNotHashable | Error | Dictionary key type not hashable (`Dictionary[Array, int]`) |
| GD3019 | ComparisonWithNull | Error | Comparison operator (`<`, `>`, `<=`, `>=`) with null |
| GD3020 | ComparisonWithPotentiallyNull | Warning | Comparison with potentially null variable |
| GD3021 | IncompatibleComparisonTypes | Error | Comparison with incompatible types (`"str" < 5`) |
| GD3022 | AnnotationWiderThanInferred | Hint | Annotation is wider than inferred type (`var enemy: Node = Sprite2D.new()`, `for x: Variant in range(10)`) |
| GD3023 | InconsistentReturnTypes | Warning | Function returns different types in different branches (`int` vs `String`) |
| GD3024 | MissingReturnInBranch | Warning | Non-void function has code paths without explicit `return` |
| GD3025 | ContainerMissingSpecialization | Hint | Bare `Array`/`Dictionary` could be specialized based on usage (`Array[int]`) |

### GD4xxx: Call Errors

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| GD4001 | WrongArgumentCount | Error | Wrong number of arguments in call |
| GD4002 | MethodNotFound | Error | Method not found on type |
| GD4003 | InvalidSignalConnection | Error | Signal connection has wrong parameters |
| GD4004 | NotCallable | Error | Calling a non-callable expression |
| GD4005 | EmitSignalWrongArgCount | Error | `emit_signal` with wrong argument count |
| GD4006 | UndefinedSignalEmit | Error | Signal not found for `emit_signal` |
| GD4007 | ConnectCallbackMismatch | Error | `connect` callback has wrong signature |
| GD4008 | ResourceNotFound | Warning | Resource path in `load`/`preload` doesn't exist |
| GD4009 | EmitSignalTypeMismatch | Warning | `emit_signal` argument type mismatch with signal parameter |
| GD4010 | ConnectCallbackTypeMismatch | Warning | `connect` callback signature doesn't match signal |
| GD4011 | InvalidNodePath | Warning | `$Path` or `get_node("Path")` not found in any scene using this script |
| GD4012 | InvalidUniqueNode | Warning | `%Name` not found as unique node in any scene using this script |

### GD5xxx: Control Flow Errors

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| GD5001 | BreakOutsideLoop | Error | `break` outside of loop |
| GD5002 | ContinueOutsideLoop | Error | `continue` outside of loop |
| GD5003 | ReturnOutsideFunction | Error | `return` outside of function |
| GD5004 | UnreachableCode | Warning | Code after `return`/`break`/`continue` |
| GD5005 | YieldOutsideFunction | Error | `yield` outside of function |
| GD5006 | AwaitOutsideFunction | Error | `await` outside of function |
| GD5007 | AwaitOnNonAwaitable | Warning | `await` on non-signal/non-coroutine |
| GD5008 | SuperOutsideMethod | Error | `super` outside of method |
| GD5009 | SuperInStaticMethod | Error | `super` in static method |
| GD5010 | ConstantReassignment | Error | Assignment to constant variable |

### GD6xxx: Indentation Errors

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| GD6001 | InconsistentIndentation | Error | Mixing tabs and spaces |
| GD6002 | UnexpectedIndent | Error | Indentation increased unexpectedly |
| GD6003 | ExpectedIndent | Error | Expected indentation but none found |
| GD6004 | UnexpectedDedent | Error | Indentation decreased unexpectedly |
| GD6005 | IndentationMismatch | Error | Indentation not consistent with previous levels |

### GD7xxx: Duck Typing / Nullable / Scene

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| GD7001 | UnguardedMethodAccess | Warning | Method on untyped variable without guard |
| GD7002 | UnguardedPropertyAccess | Warning | Property on untyped variable without guard |
| GD7003 | UnguardedMethodCall | Warning | Method call on untyped variable — method not found in TypesMap |
| GD7004 | MemberNotGuaranteed | Warning | Member not on any possible type in union |
| GD7005 | PotentiallyNullAccess | Warning | Member access on potentially null variable |
| GD7006 | PotentiallyNullIndexer | Warning | Indexer on potentially null variable |
| GD7007 | PotentiallyNullMethodCall | Warning | Method call on potentially null variable |
| GD7008 | ClassVariableMayBeNull | Warning | Class variable initialized to null, not reassigned |
| GD7009 | NullableTypeNotChecked | Warning | Union type containing null used without null check |
| GD7010 | RedundantTypeGuard | Hint | Type guard redundant — variable already has the type |
| GD7011 | RedundantNarrowedTypeGuard | Hint | Type guard redundant — already narrowed |
| GD7012 | RedundantHasMethodCheck | Hint | `has_method`/`has`/`has_signal` redundant — type is known |
| GD7013 | RedundantNullCheck | Hint | Null check redundant — type cannot be null |
| GD7014 | RedundantTruthinessCheck | Hint | Truthiness check redundant — type cannot be falsy |
| GD7015 | DynamicMethodNotFound | Warning | Method in `call()`/`callv()` not found on known type |
| GD7016 | DynamicPropertyNotFound | Warning | Property in `get()`/`set()` not found on known type |
| GD7017 | ConditionalNodeAccess | Hint | Node may be absent — access without null check |
| GD7018 | NodeAccessBeforeReady | Warning | `$Node` or `get_node()` in class initializer without `@onready` |
| GD7019 | TypeWideningAssignment | Warning | Assignment widens typed variable (`sprite = get_node("X")` widens `Sprite2D` to `Node`) |
| GD7020 | CallSiteParameterTypeConsensus | Hint | All callers pass same type for untyped parameter (off by default) |
| GD7021 | UntypedContainerElementAccess | Warning | For-loop over untyped Array, elements used as specific type (off by default) |
| GD7022 | RedundantAnnotation | Hint | Type annotation is obvious from literal (`var x: int = 5`) (off by default) |

### GD8xxx: Abstract Class Errors

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| GD8001 | AbstractMethodHasBody | Error | Abstract method has implementation body |
| GD8002 | ClassNotAbstract | Error | Class has abstract methods but not marked `@abstract` |
| GD8003 | AbstractMethodNotImplemented | Error | Non-abstract class doesn't implement inherited abstract method |
| GD8004 | SuperInAbstractMethod | Error | `super()` in abstract method |
| GD8005 | AbstractClassInstantiation | Error | Cannot instantiate abstract class |

### GD9xxx: Static Method Errors

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| GD9001 | InstanceMethodCalledAsStatic | Error | Instance method called on class name |
| GD9002 | StaticMethodCalledOnInstance | Warning | Static method called on instance |

### Validation Subsystems

| Validator | Diagnostics | Scope |
|-----------|------------|-------|
| GDSyntaxValidator | GD1xxx | Token-level syntax |
| GDScopeValidator | GD2xxx, GD3005-3006, GD5010 | Scope and declaration |
| GDControlFlowValidator | GD5001-5009 | Control flow structure |
| GDIndentationValidator | GD6xxx | Indentation |
| GDAbstractValidator | GD8xxx | Abstract classes |
| GDTypeValidator | GD3001-3004, GD3007, GD3019-3022, GD4004 | Type compatibility (includes for-loop variable type validation) |
| GDMemberAccessValidator | GD3008-3009, GD3011, GD7001-7004, GD9001-9002 | Member resolution + duck typing |
| GDArgumentTypeValidator | GD3010 | Call argument types |
| GDIndexerValidator | GD3013-3015 | Indexer key types |
| GDGenericTypeValidator | GD3016-3018 | Generic type parameters |
| GDSemanticSignalValidator | GD4009-4010 | Signal parameter types |
| GDNullableAccessValidator | GD7005-7009, GD7017 | Null access + conditional nodes |
| GDRedundantGuardValidator | GD7010-7014 | Redundant type/null guards |
| GDDynamicCallValidator | GD7015-7016 | Dynamic `call()`/`get()`/`set()` |
| GDSceneNodeValidator | GD4011-4012 | Node paths against scene data |
| GDNodeLifecycleValidator | GD7018 | Node access lifecycle |
| GDReturnConsistencyValidator | GD3023-3024 | Return type consistency + missing returns |
| GDAnnotationNarrowingValidator | GD3022, GD7022 | Annotation wider than inferred + redundant annotations |
| GDTypeWideningValidator | GD7019 | Assignment widens typed variable |
| GDContainerSpecializationValidator | GD3025, GD7021 | Container specialization + untyped element access |
| GDParameterTypeHintValidator | GD7020 | Call-site parameter type consensus |

### Validation Check Selection

The `validate` command supports granular check selection:

`Syntax`, `Scope`, `Types`, `Calls`, `ControlFlow`, `Indentation`, `MemberAccess`, `Abstract`, `Signals`, `ResourcePaths`

---

## 21. Linter Rules

### Naming Rules

| Code | Rule | Default | Severity | Description | Config |
|------|------|---------|----------|-------------|--------|
| GDL001 | ClassNameCase | On | Warning | Class names should use PascalCase | `ClassNameCase` (default: PascalCase) |
| GDL002 | FunctionNameCase | On | Warning | Function names should use snake_case (skips virtual methods) | `FunctionNameCase` (default: SnakeCase) |
| GDL003 | VariableNameCase | On | Warning | Variable names should use snake_case | `VariableNameCase` (default: SnakeCase) |
| GDL004 | ConstantNameCase | On | Warning | Constants should use SCREAMING_SNAKE_CASE | `ConstantNameCase` (default: ScreamingSnakeCase) |
| GDL005 | SignalNameCase | On | Warning | Signal names should use snake_case | `SignalNameCase` (default: SnakeCase) |
| GDL006 | EnumNameCase | On | Warning | Enum names should use PascalCase | `EnumNameCase` (default: PascalCase) |
| GDL007 | EnumValueCase | On | Warning | Enum values should use SCREAMING_SNAKE_CASE | `EnumValueCase` (default: ScreamingSnakeCase) |
| GDL008 | PrivatePrefix | Off | Info | Private members should be prefixed with `_` | `RequireUnderscoreForPrivate` (default: false) |
| GDL009 | InnerClassNameCase | On | Warning | Inner class names should use PascalCase (allows `_PrivateName`) | `InnerClassNameCase` (default: PascalCase) |

### Style Rules

| Code | Rule | Default | Severity | Description | Config |
|------|------|---------|----------|-------------|--------|
| GDL101 | LineLength | On | Warning | Maximum line length | `MaxLineLength` (default: 100) |
| GDL102 | MaxFileLines | Off | Warning | Maximum file line count | `MaxFileLines` (default: 1000) |
| GDL216 | NoElifReturn | Off | Warning | Unnecessary `elif` after `return` | — |
| GDL217 | NoElseReturn | Off | Warning | Unnecessary `else` after `return` | — |
| GDL233 | NoLonelyIf | Off | Info | `if` is the only statement in `else` — use `elif` | `WarnNoLonelyIf` (default: false) |
| GDL251 | UnnecessaryPass | Off | Info | Remove unnecessary `pass` statements | — |
| GDL301 | MemberOrdering | Off | Info | Class members should follow standard ordering | `EnforceMemberOrdering` (default: false) |
| GDL302 | TrailingComma | Off | Info | Enforce trailing comma in multiline arrays/dicts | `RequireTrailingComma` (default: false) |

### Best Practices Rules

| Code | Rule | Default | Severity | Description | Config |
|------|------|---------|----------|-------------|--------|
| GDL201 | UnusedVariable | On | Warning | Unused local variables (skip `_` prefixed) | `WarnUnusedVariables` (default: true) |
| GDL202 | UnusedParameter | On | Info | Unused function parameters (skip `_` prefixed) | `WarnUnusedParameters` (default: false) |
| GDL203 | EmptyFunction | On | Info | Empty or pass-only functions (skips virtual methods) | `WarnEmptyFunctions` (default: true) |
| GDL204 | TypeHint | Off | Hint | Suggest adding type hints | `SuggestTypeHints` (default: false) |
| GDL205 | MaxParameters | On | Warning | Too many function parameters | `MaxParameters` (default: 5) |
| GDL206 | MaxFunctionLength | On | Warning | Function too long (statement count) | `MaxFunctionLength` (default: 50) |
| GDL207 | UnusedSignal | On | Info | Signal declared but never emitted | `WarnUnusedSignals` (default: true) |
| GDL208 | CyclomaticComplexity | Off | Warning | Function complexity too high | `MaxCyclomaticComplexity` (default: 10) |
| GDL209 | MagicNumber | Off | Info | Magic numbers should be named constants | `AllowedMagicNumbers` (default: 0,1,-1,2,0.0,1.0,0.5,-1.0) |
| GDL210 | DeadCode | On | Warning | Unreachable code after return/break/continue | — |
| GDL211 | VariableShadowing | On | Warning | Local variable shadows class variable | `WarnVariableShadowing` (default: true) |
| GDL212 | AwaitInLoop | Off | Warning | `await` inside loop body | — |
| GDL213 | SelfComparison | On | Warning | Comparing value with itself (`x == x`) | — |
| GDL214 | DuplicateDictKey | On | Warning | Duplicate dictionary keys | — |
| GDL215 | StrictTyping | Off | Warning | Require explicit type hints | Per-element config |
| GDL218 | PrivateMethodCall | Off | Warning | Accessing private method from outside class | — |
| GDL219 | DuplicatedLoad | On | Warning | Same resource loaded multiple times | — |
| GDL224 | ExpressionNotAssigned | Off | Warning | Expression result not used | `WarnExpressionNotAssigned` (default: false) |
| GDL230 | NoSelfAssign | On | Warning | Self-assignment (`x = x`) | — |
| GDL231 | UselessAssignment | Off | Warning | Assigned value never read before reassignment | `WarnUselessAssignment` (default: false) |
| GDL234 | ConsistentReturn | Off | Warning | Inconsistent return statements in function | `WarnInconsistentReturn` (default: false) |
| GDL235 | MissingReturn | Off | Warning | Function with return type must return in all paths | `WarnMissingReturn` (default: false) |
| GDL237 | CommentedCode | Off | Info | Commented-out code should be removed | `WarnCommentedCode` (default: false) |
| GDL238 | DebugPrint | Off | Warning | Debug `print` statements | `WarnDebugPrint` (default: false) |
| GDL240 | AllocationInLoop | Off | Warning | Object allocation inside loop body | — |
| GDL241 | ProcessGetNode | Off | Warning | `get_node()` in `_process`/`_physics_process` | — |
| GDL242 | StringConcatLoop | Off | Warning | String concatenation in loop (use Array + join) | — |
| GDL245 | OrphanNode | Off | Warning | Nodes created but never added to tree | — |
| GDL246 | InvalidInputAction | Off | Warning | Invalid input action name | — |
| GDL250 | UninitializedVariable | Off | Warning | Variable may be used before initialization | `WarnUninitializedVariable` (default: false) |
| GDL252 | UnusedFunction | Off | Warning | Private function never called | `WarnUnusedFunctions` (default: false) |

### Complexity Rules

| Code | Rule | Default | Severity | Description | Config |
|------|------|---------|----------|-------------|--------|
| GDL222 | MaxPublicMethods | Off | Warning | Too many public methods in class | `MaxPublicMethods` (default: 20) |
| GDL223 | MaxReturns | Off | Warning | Too many return statements in function | `MaxReturns` (default: 6) |
| GDL225 | MaxNestingDepth | Off | Warning | Nesting depth too high | `MaxNestingDepth` (default: 4) |
| GDL226 | MaxLocalVariables | Off | Warning | Too many local variables in function | `MaxLocalVariables` (default: 15) |
| GDL227 | MaxClassVariables | Off | Warning | Too many class member variables | `MaxClassVariables` (default: 20) |
| GDL228 | MaxBranches | Off | Warning | Too many branches in function | `MaxBranches` (default: 12) |
| GDL229 | MaxBooleanExpressions | Off | Warning | Too many boolean operators in condition | `MaxBooleanExpressions` (default: 5) |
| GDL232 | MaxInnerClasses | Off | Warning | Too many inner classes in file | `MaxInnerClasses` (default: 5) |
| GDL236 | GodClass | Off | Warning | Class has too many responsibilities | `GodClassMaxVariables` (15), `GodClassMaxMethods` (20), `GodClassMaxLines` (500) |

### Formatting Rules

| Code | Rule | Default | Severity | Description | Config |
|------|------|---------|----------|-------------|--------|
| GDL501 | IndentationConsistency | On | Warning | Consistent tabs vs spaces | `IndentationStyle` (default: Tabs), `TabWidth` (default: 4) |
| GDL502 | TrailingWhitespace | On | Hint | Remove trailing whitespace | `CheckTrailingWhitespace` (default: true) |
| GDL503 | TrailingNewline | On | Hint | File ends with exactly one newline | `CheckTrailingNewline` (default: true) |
| GDL510 | SpaceAroundOperators | Off | Hint | Single space around binary operators | `CheckSpaceAroundOperators` (default: false) |
| GDL511 | SpaceAfterComma | Off | Hint | Space after commas | `CheckSpaceAfterComma` (default: false) |
| GDL513 | EmptyLines | Off | Hint | Consistent spacing between functions | `EmptyLinesBetweenFunctions` (default: 2), `MaxConsecutiveEmptyLines` (default: 3) |

### Naming Case Options

All naming rules accept: `PascalCase`, `snake_case`, `SCREAMING_SNAKE_CASE`, `camelCase`, `Any`

---

## 22. Refactoring Services (18)

| Service | Scope | Description |
|---------|-------|-------------|
| GDRenameService | Cross-file | Symbol rename with conflict detection, Strict/Potential confidence, reflection + C# interop warnings |
| GDFindReferencesService | Cross-file | IDE facade: symbol lookup by cursor position, single-file fallback, C# interop enrichment, context text extraction. Delegates cross-file collection to `GDSymbolReferenceCollector` |
| GDSymbolReferenceCollector | Cross-file | Core reference engine (7-step algorithm): per-file refs, cross-file duck-typing, signal connections, contract strings, reflection patterns, type usages, string warnings. Used directly by rename, find-refs handler, and find-refs service |
| GDGoToDefinitionService | Single-file | Position > declaration location |
| GDAddTypeAnnotationsService | Single-file | Add type annotations based on inference (`PlanFile()` only): variables, parameters, return types |
| GDAddTypeAnnotationService | Single-file | Add single type annotation |
| GDReorderMembersService | Single-file | Reorder class members by GDScript style guide convention (`PlanFile()` only). Handles `@export`, `@onready`, `@rpc`, `@export_group` annotations without duplication. Blank line output is idempotent with `format` (2 blank lines around functions/inner classes, 1 between different member categories) |
| GDExtractMethodService | Single-file | Extract selected statements into new method |
| GDExtractConstantService | Single-file | Extract expression into named constant |
| GDExtractVariableService | Single-file | Extract expression into local variable |
| GDGenerateGetterSetterService | Single-file | Generate get/set property accessors |
| GDGenerateOnreadyService | Single-file | Generate `@onready` variable |
| GDInvertConditionService | Single-file | Negate a condition expression |
| GDConvertForToWhileService | Single-file | Convert `for` loop to `while` loop |
| GDSurroundWithService | Single-file | Wrap selection with `if`/`for`/`while`/`try` |
| GDRemoveCommentsService | Single-file | Strip comments from code |
| GDSnippetService | Single-file | Code snippet templates |
| GDFormatCodeService | Single-file | Code formatting |

### Confidence Modes (for rename)

| Mode | Description | Available |
|------|-------------|-----------|
| Strict | Explicit type annotation — provably safe | Base (free) |
| Potential | Duck-typed, method found in TypesMap | Pro |
| NameMatch | Heuristic, name-based matching | Pro |

---

## 23. IDE Handlers

### Base Handlers (12)

| Handler | Purpose |
|---------|---------|
| RenameHandler | Symbol rename |
| CompletionHandler | Code completion suggestions |
| FindRefsHandler | Find all references |
| DiagnosticsHandler | Validation + linting diagnostics |
| SymbolsHandler | Document symbol outline |
| GoToDefHandler | Go to definition |
| FormatHandler | Code formatting |
| HoverHandler | Hover information (type, docs) |
| CodeActionHandler | Quick fixes and refactorings |
| SignatureHelpHandler | Function signature help |
| InlayHintHandler | Inline type hints |
| TypeFlowHandler | Type flow visualization |

### Pro Handlers (3)

| Handler | Purpose |
|---------|---------|
| ProRenameHandler | Rename with Potential/NameMatch confidence |
| ProBatchAddTypesHandler | Project-wide type annotation |
| ProBatchReorderHandler | Project-wide member reordering |

---

## 24. CLI Commands

### Base Commands (22)

| Command | Description |
|---------|-------------|
| `analyze` | Project-wide analysis (validate + lint), grouped diagnostics output |
| `check` | Quick diagnostic summary with `--fail-on` CI support |
| `lint` | Style checking with all linting rules |
| `validate` | Syntax/scope/type validation (GDxxxx diagnostics), with check selection |
| `format` | Code formatting (indentation, line wrapping, blank lines) |
| `symbols` | Extract document symbols (methods, variables, signals, constants) |
| `find-refs` | Find all references to a symbol (cross-file, position-based, `--explain`) |
| `rename` | Safe symbol rename (`--dry-run`, `--diff`, `--apply`) |
| `dead-code` | Detect unused code with reflection/escape/TRES/C# interop-aware suppression |
| `deps` | Dependency graph with cycle detection, scene deps, signal connections |
| `metrics` | Code metrics (complexity, maintainability, scene/resource flow, ANSI colors) |
| `type-coverage` | Type annotation coverage report (annotated, inferred, effective) |
| `reorder-code` | Reorder class members according to GDScript style guide (`--diff`, `--diff-only`). Preserves annotations (`@export`, `@onready`, `@rpc`, `@export_group`) without duplication. Output is idempotent with `format` |
| `add-types` | Add type annotations to variables based on inference |
| `stats` | Project statistics with health indicators (ANSI output) |
| `parse` | AST debug output (tree, JSON, tokens) |
| `extract-style` | Detect formatting style from existing code (TOML, JSON, text) |
| `init` | Project initialization |
| `config init` | Create `.gdshrapt.json` with preset selection (minimal, recommended, strict, relaxed, ci, local, team) |
| `config show` | Display current configuration (raw/effective, text/JSON) |
| `config validate` | Validate configuration file for errors and conflicts |
| `watch` | *[Experimental]* Real-time file monitoring with incremental reanalysis |

### Key Options

| Option | Command | Description |
|--------|---------|-------------|
| `--explain` | find-refs | Show per-reference evidence chains |
| `--dry-run` | rename | Preview changes without applying |
| `--diff` | rename | Show unified diff of changes |
| `--apply` | rename | Apply Strict edits |
| `--fail-on` | check | CI exit code control (error/warning/hint) |
| `--format text\|json` | all | Output format |
| `--file` | find-refs | Scope to specific file |
| `--line` / `--column` | find-refs, rename | Position-based symbol lookup |
| `--no-unrelated` | find-refs | Hide same-name different-symbol section |
| `--explain` | dead-code | Show evidence details per item |
| `--exclude-tests` | dead-code | Skip test files |
| `--show-suppressed` | dead-code | Show items suppressed by reflection |
| `--reflection` | dead-code | Show reflection-based reference details |
| `--kind` | dead-code | Filter by dead code kind |
| `--top-n` | dead-code | Limit output to top N items |
| `--fail-if-found` | dead-code | Exit with error if any dead code found |
| `--no-suppress-annotations` | dead-code | Disable `@public_api`/`@dynamic_use` suppression |
| `--suppress-annotation` | dead-code | Custom annotation name for suppression (repeatable) |
| `--diff` | reorder-code | Show report and code diff |
| `--diff-only` | reorder-code | Show only code diff |
| `--order` | reorder-code | Member order preset (default: style-guide) |
| `--fail-on-cycles` | deps | Exit with error if circular dependencies found |
| `--min-severity` | analyze, lint, validate | Minimum diagnostic severity to show |
| `--sort-by` | metrics | Sort metrics output |
| `--top` | metrics | Limit to top N items |
| `--fail-above-complexity` | metrics | CI gate for complexity threshold |
| `--preset` | config init | Configuration preset (minimal, recommended, strict, etc.) |
| `--force` | config init | Overwrite existing config |

### Exit Codes

| Code | Constant | Meaning |
|------|----------|---------|
| 0 | Success | No issues |
| 1 | WarningsOrHints | Warnings or hints found |
| 2 | Errors | Errors found |
| 3 | Fatal | Project not found, configuration error, unrecoverable exception |

---

## 25. Suppression Syntax

```gdscript
# Suppress single diagnostic
var x = unsafe_call()  # gd:ignore = GD7003

# Suppress multiple codes
var y = problematic()  # gd:ignore = GD3001, GD3004

# Suppress by prefix (all GD7xxx)
var z = dynamic_thing()  # gd:ignore = GD7

# Linter suppression
# gdlint:ignore-next-line
call_unknown()

# Linter block suppression
# gdlint:disable GDL001
# ... code ...
# gdlint:enable GDL001
```

---

## 26. Known Limitations

1. **Nested generics** — limited support for `Array[Array[int]]`
2. **Cyclic inheritance** — detected and reported, falls back to null
3. **MaxInferenceDepth = 50** — deep expression chains fall back to `Variant`
4. **Lambda captures** — use definition-time types, not invocation-time
5. **Self-referential methods** — get `Variant` during inference cycle
6. **Generic variance** — no covariance/contravariance support
7. **Intersection types** — no union/intersection type compatibility validation
8. **Cross-file inference** — requires project-level model (`GDProjectSemanticModel`)
9. **Lambda body type checking** — limited inside lambda bodies
10. **Duck-type heuristics** — GD7xxx warnings may have false positives for highly dynamic code

### Cycle Protection

| Component | Guard Mechanism | Limit |
|-----------|----------------|-------|
| GDSemanticModel | `_expressionTypeInProgress` HashSet | MaxDepth = 50 |
| GDSemanticReferenceCollector | `_recordingTypes` HashSet | — |
| GDFlowAnalyzer | Fixed-point iteration | 10 iterations |
| GDCrossMethodFlowAnalyzer | Fixed-point iteration | 100 iterations |
| GDInferenceCycleDetector | Tarjan's SCC algorithm | — |
| GDGodotTypesProvider | `visited` HashSet per query | — |
| GDProjectTypesProvider | ConcurrentDictionary + lock | — |

---

## Summary

| Category | Count |
|----------|-------|
| Diagnostic codes (GDxxxx) | 93 |
| Linting rules (GDLxxx) | 57 |
| Refactoring services | 18 |
| IDE handlers (base) | 12 |
| IDE handlers (pro) | 3 |
| CLI commands (base) | 22 |
| Type providers | 5 |
| Dead code categories | 8 |
| Dead code reason codes | 17 |
| Dead code FP reduction strategies | 12 |
| Resource categories | 14 |
| Verified diagnostics (TDD) | 1,122 |
| Automated tests | 6,200+ |


## Symbol resolution and indexing

GDShrapt maintains a cross-file index that supports:
- Definitions and declarations (functions, methods, variables, signals, constants)
- Reads/writes and call sites
- Inheritance overrides and `super.*` calls
- Scene references (e.g. `.tscn` signal connections)
- Contract strings (e.g. `has_method("...")`) as a separate category

This is the foundation for:
- `find-refs` output grouping (definition / overrides / potential / signals / contract strings / unrelated)
- `rename` planning and confidence classification

## Scene awareness

Scene parsing contributes semantic facts that are hard to recover from scripts alone:
- `method="..."` in `.tscn` signal connections (rename-relevant)
- Node types when resolvable
- Runtime constraints that improve proofs (e.g., collision layer/mask filtering in the demo project)

## Refactoring engine

Refactorings are planned before they are applied:
- Produces a report + diff (`--diff`) prior to changing any files
- Classifies edits by confidence:
  - Strict (auto-applied with `--apply`)
  - Potential / Name-match (preview-only unless explicitly requested)
  - Contract strings (preview-only by default; apply with `--include-contract-strings`)
- Can emit **per-edit proof** with `--explain`

Primary refactoring today:
- **Project-wide rename** (core alpha focus)

Additional refactoring capabilities may exist behind commands but can be considered experimental until documented in releases.

## Diagnostics (validate/lint/format)

- `validate`: syntax + semantic validation
- `lint`: style rules and naming conventions (preset/rules/categories)
- `format`: automatic formatting aligned with extracted style

## Tooling surfaces (CLI/LSP/Plugin)

All surfaces consume the same semantic engine:

- **CLI**: automation / CI workflows (`analyze`, `check`, `rename`, `find-refs`, ...)
- **LSP**: editor navigation + rename + diagnostics using the same semantics
- **Godot Plugin**: the same capabilities inside the editor UX
