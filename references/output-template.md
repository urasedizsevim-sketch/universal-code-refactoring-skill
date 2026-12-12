# Output Template

Copy this structure for every refactoring answer. Delete sections that don't
apply. Keep it concise.

---

**Summary**
> One to three lines: what this code does and what you are changing.

**Smells found**
- `functionName` — Long Method: mixes validation, calculation and I/O.
- `data` — vague name; holds the parsed user record.
- `0.18` — magic number repeated 4 times.
- Nested `if/else` 3 levels deep in `handleRequest`.

**Refactoring plan**
1. Rename `data` → `userRecord`.
2. Extract `validateUser` from the top of `handleRequest`.
3. Replace magic number `0.18` with `TAX_RATE` constant.
4. Apply guard clauses to flatten nesting.
5. Extract `calculateTotal` from the loop body.

**Refactored code**
```<language>
// full, runnable file — not fragments
```

**What changed & why**
- Extracted `validateUser` → single responsibility, easier to test.
- Guard clauses → removed 3 levels of nesting for readability.
- `TAX_RATE` constant → single source of truth for the tax value.

**Behavior check**
- Inputs, outputs, side effects and thrown errors are unchanged.
- Empty input still returns `[]`; invalid records still raise `ValidationError`.

**Optional next steps**
- Add unit tests for `validateUser` and `calculateTotal`.
- Consider extracting `TaxCalculator` if more tax rules appear.

---

## Notes on tone
- Explain *why*, not just *what*.
- No filler, no restating the obvious.
- If behavior might change, use a **Risk** callout:
  > ⚠ Risk: this rename affects a public export used elsewhere — confirm before merging.
