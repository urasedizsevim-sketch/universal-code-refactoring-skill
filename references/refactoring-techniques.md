# Refactoring Techniques Catalog

Each technique is a small, behavior-preserving transformation. Apply them in
combination. Snippets are language-agnostic pseudo-code unless noted.

## Composing Methods
### Extract Function
Move a block of code into a named function whose name explains its intent.
```
# before
price = base * qty
if price > 100: price *= 0.9
# after
price = applyDiscount(base * qty)
```

### Inline Function / Variable
Opposite of extract — remove an indirection that isn't pulling its weight.

### Replace Temp with Query
Replace a temporary variable with a function call so the logic is reusable.

## Moving Features
### Move Method / Field
Put logic next to the data it mostly uses (kill Feature Envy).

### Extract Class
Split a bloated class into cohesive classes.

### Hide Delegate
Wrap a chain `a.b().c()` behind a single method on `a`.

## Organizing Data
### Replace Magic Number with Constant
```
TAX_RATE = 0.20   # instead of 0.20 sprinkled everywhere
```

### Replace Primitive with Object
When a primitive carries rules (currency, phone, range), give it a small type.

### Encapsulate Field / Collection
Expose behavior, not raw mutable state.

## Simplifying Conditionals
### Guard Clauses (Replace Nested Conditional with Guard Clauses)
```
# before
if user:
    if user.active:
        return doWork(user)
return None

# after
if not user or not user.active:
    return None
return doWork(user)
```

### Decompose Conditional
Extract the condition, the `then` branch and the `else` branch into named functions.

### Consolidate Conditional Expression
Combine conditions that produce the same result into one named boolean.

### Replace Nested Conditional with Polymorphism / Lookup
Map a type to a handler instead of growing an `if/switch` chain.
```
handlers = { "pdf": renderPdf, "png": renderPng }
handlers[kind]()
```

## Simplifying Method Calls
### Rename Method / Variable
The highest-value, cheapest refactor. Do it aggressively.

### Introduce Parameter Object
Group related params into one cohesive object.

### Remove Flag Argument
Split a function that takes a boolean that changes behavior into two functions.

### Preserve Whole Object
Pass the object instead of plucking several of its fields.

## Dealing with Generalization
### Pull Up / Push Down Method & Field
Move members to where they belong in the hierarchy.

### Replace Inheritance with Delegation
Prefer composition when a subclass only reuses part of the parent.

### Extract Interface / Superclass
Name shared contract when multiple types fulfill it.

## Classic one-liners worth knowing
- **Remove Dead Code** — delete unreachable/unused code.
- **Remove Duplicate Code (DRY)** — extract shared helper.
- **Introduce Null Object** — remove `if x is null` checks with a safe default object.
- **Replace Loop with Pipeline** — `map/filter/reduce` when clearer (don't overuse).

## Golden rules while refactoring
1. One transformation at a time; verify after each.
2. Run tests after every meaningful change.
3. Commit often with a clear message.
4. Stop when it's clean enough — perfection is not the goal (YAGNI).
