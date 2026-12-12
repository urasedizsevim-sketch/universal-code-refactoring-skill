# Before / After Walkthroughs

Two compact examples showing the full workflow. Use them as style references.

---

## Example 1 — JavaScript: nested logic + magic numbers + vague names

### Before
```js
function d(a, b) {
  let t = 0;
  for (let i = 0; i < a.length; i++) {
    if (a[i].active) {
      if (a[i].price > 0) {
        t = t + a[i].price * a[i].qty;
        if (t > 100) {
          t = t - t * 0.1;
        }
      }
    }
  }
  return t;
}
```

### Smells found
- `d`, `a`, `b`, `t` — vague names.
- `b` — unused parameter (dead code).
- `0.1` — magic number.
- 3-level nested `if` — deep nesting.
- Calculation and filtering mixed in one function.

### Refactored
```js
const BULK_THRESHOLD = 100;
const BULK_DISCOUNT = 0.10;

function isBillable(item) {
  return item.active && item.price > 0;
}

function lineTotal(item) {
  return item.price * item.qty;
}

function applyBulkDiscount(total) {
  return total > BULK_THRESHOLD ? total * (1 - BULK_DISCOUNT) : total;
}

function calculateOrderTotal(items) {
  const total = items
    .filter(isBillable)
    .reduce((sum, item) => sum + lineTotal(item), 0);
  return applyBulkDiscount(total);
}
```

### What changed & why
- Named constants replace magic values → single source of truth.
- `isBillable`, `lineTotal`, `applyBulkDiscount` extracted → each does one thing.
- Unused parameter removed.
- Pipeline replaces the nested loop → reads top-to-bottom.

### Behavior check
- Same filter (`active && price > 0`), same sum, same discount rule.
- Empty array → `0`; all inactive → `0`.

---

## Example 2 — Python: guard clauses + dead code + primitive obsession

### Before
```python
def save(d):
    if d != None:
        if "name" in d:
            if d["name"] != "":
                f = open("users.txt", "a")
                f.write(d["name"] + "," + d["age"] + "\n")
                f.close()
                return True
    return False
```

### Smells found
- `d` — vague name.
- `d != None` — unidiomatic comparison.
- Deep nesting — guard clauses missing.
- Manual file handling — resource leak risk.
- No error handling for missing `age`.
- `open`/`close` — should use context manager.

### Refactored
```python
NAME_MAX_LEN = 100

class ValidationError(ValueError):
    """Raised when a user record is invalid."""

def save_user(user: dict, path: str = "users.txt") -> None:
    name = user.get("name", "").strip()
    age = user.get("age")

    if not name:
        raise ValidationError("name is required")
    if len(name) > NAME_MAX_LEN:
        raise ValidationError(f"name exceeds {NAME_MAX_LEN} chars")
    if age is None:
        raise ValidationError("age is required")

    with open(path, "a", encoding="utf-8") as file:
        file.write(f"{name},{age}\n")
```

### What changed & why
- Guard clauses flatten nesting; invalid input fails fast.
- `with open(...)` guarantees the file is closed.
- `encoding="utf-8"` avoids platform-dependent bugs.
- Named constant + explicit `ValidationError` replace silent failures.

### Behavior check
> ⚠ Risk: the original returned `False` on invalid input and `True` on success.
> The refactor raises `ValidationError`. If callers depend on the boolean,
> either keep the return contract or update the callers — confirm with the user.

---

## Rule of thumb
A good refactor makes the diff *obvious* and the behavior *boringly identical*.
If you can't explain a change in one sentence, it's probably too big.
