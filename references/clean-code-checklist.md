# Clean Code Checklist

Use this as a quality gate. Every refactor should improve at least one item and
break none of the others.

## Naming
- [ ] Names reveal intent (`elapsedTimeInDays`, not `d`).
- [ ] No abbreviations that aren't universally known (`i` in a tiny loop is ok).
- [ ] Functions are verbs (`calculateTotal`, `isValid`); classes are nouns.
- [ ] No misleading names (a "list" that isn't a list, a "get" that mutates).
- [ ] Consistent vocabulary (don't mix `fetch` / `get` / `retrieve` randomly).
- [ ] No type encodings in names (`strName`, `iCount`).

## Functions
- [ ] Small: do one thing, at one level of abstraction.
- [ ] Few parameters (≤3 ideal; use a parameter object beyond that).
- [ ] No boolean "flag" parameters that switch behavior — split instead.
- [ ] No side effects hidden behind innocent names.
- [ ] Return early with guard clauses instead of deep nesting.
- [ ] Avoid output arguments (mutating a passed-in parameter).

## Structure & Duplication
- [ ] DRY: no copy-pasted logic that should be shared.
- [ ] But avoid premature/over-abstraction — three repeats, then extract.
- [ ] Classes follow Single Responsibility.
- [ ] Dependencies are explicit, not global/hidden.
- [ ] No dead code, no commented-out code.
- [ ] Related code lives together; unrelated code is separated.

## Conditionals & Control Flow
- [ ] No nesting deeper than ~2 levels.
- [ ] Complex conditions extracted to well-named booleans/helpers.
- [ ] `switch`/`if`-chains that select behavior consider polymorphism or a map.
- [ ] No magic numbers/strings — extract named constants.
- [ ] No duplicated conditional logic in multiple places.

## Error Handling
- [ ] Errors are handled explicitly, never silently swallowed.
- [ ] Fail fast on invalid input (validate at boundaries).
- [ ] No generic `catch (Exception) {}` that hides bugs.
- [ ] Error messages are actionable and include context.
- [ ] Resources are closed/released (use language's scoped mechanism).

## Comments & Documentation
- [ ] Comments explain **why**, not **what**.
- [ ] No misleading or outdated comments.
- [ ] Docstrings on public APIs where useful (contract, params, returns, throws).
- [ ] Code is self-documenting; comments aren't a substitute for clarity.

## Safety & Correctness
- [ ] Behavior (inputs → outputs, side effects, errors) is unchanged.
- [ ] Public signatures and exported names are stable.
- [ ] Edge cases (empty, null/nil, zero, negative, huge) still handled.
- [ ] Thread-safety / async behavior preserved where relevant.
- [ ] No new dependency added without justification.

## Style & Consistency
- [ ] Follows the project's existing formatter / linter config.
- [ ] Consistent indentation, quotes, and line length.
- [ ] No unnecessarily clever one-liners that hurt readability.
- [ ] Imports organized and unused imports removed.
