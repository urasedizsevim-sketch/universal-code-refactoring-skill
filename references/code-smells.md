# Code Smells Catalog

A quick reference for diagnosing code. For each smell: symptom → typical fix.

## Bloaters (things that have grown too large)
| Smell | Symptom | Typical fix |
|-------|---------|-------------|
| Long Method | A function doing many things / spanning many screens | Extract Function, split by responsibility |
| Large Class | A class with too many fields/methods | Extract Class, Extract Subclass |
| Long Parameter List | 4+ parameters, hard to call correctly | Introduce Parameter Object |
| Data Clumps | Same group of variables travels together | Extract Class / Parameter Object |
| Primitive Obsession | Using primitives instead of small types | Replace with a small value object (when it pays off) |

## Object-Orientation Abusers
| Smell | Symptom | Typical fix |
|-------|---------|-------------|
| Switch Statements | Repeated `if/else` or `switch` on a type | Replace with polymorphism or a lookup map |
| Temporary Field | Field only used in some cases | Extract Class / Introduce Null Object |
| Refused Bequest | Subclass ignores most of parent | Replace Inheritance with Composition |
| Alternative Classes with Different Interfaces | Two classes do the same thing differently | Unify interface |

## Change Preventers
| Smell | Symptom | Typical fix |
|-------|---------|-------------|
| Divergent Change | One class changes for many unrelated reasons | Split responsibilities |
| Shotgun Surgery | One change forces edits in many files | Move related logic together |
| Parallel Inheritance | Every subclass of A needs a subclass of B | Merge hierarchies / composition |

## Dispensables (things that could be removed)
| Smell | Symptom | Typical fix |
|-------|---------|-------------|
| Duplicate Code | Same logic in multiple places | Extract Function / Pull Up Method |
| Dead Code | Unreachable or unused code | Delete it |
| Speculative Generality | Abstraction for imagined future needs | Remove / inline (YAGNI) |
| Lazy Class | Class that does too little | Inline Class |
| Comments (excessive) | Comments compensating for bad code | Rename/extract so code explains itself |

## Couplers
| Smell | Symptom | Typical fix |
|-------|---------|-------------|
| Feature Envy | Method uses another class's data more than its own | Move Method |
| Inappropriate Intimacy | Two classes know too much about each other | Encapsulate / Move Method |
| Message Chains | `a.getB().getC().getD()` | Hide Delegate / facade |
| Middle Man | Class that only delegates | Remove Middle Man |
| Global / Hidden State | Behavior depends on ambient state | Pass dependencies explicitly |

## Other common smells
- **Magic numbers/strings** → Extract named constant.
- **Deep nesting** → Guard clauses / invert conditions / extract helper.
- **Boolean blindless / flag parameters** → Split into two functions or use an enum.
- **Silent exception swallowing** → Handle explicitly, log, or rethrow with context.
- **Misleading name** → Rename to match reality.
- **Commented-out code** → Delete (version control remembers it).
