# 🐍 AI as Python Tutor — Build the Verification Discipline

> **CIT 411 · Module 1 · Applied Generative AI**  
> A practical guide to using AI tools to learn Python — and how to catch the mistakes they make.

---

## 📖 What This Repository Is

This repository accompanies the **Module 1 assignment** from CIT 411. It documents a structured experiment: ask an AI (Claude / ChatGPT) to explain 8 Python concepts, then rigorously verify every claim against the official Python documentation and a live REPL.

The goal is not just to learn 8 concepts — it is to develop a **repeatable verification discipline** you can apply every time you use AI to learn programming.

---

## 🎯 The Three-Gate Verification Rule

Before trusting any AI-generated Python:

| Gate | Check | How |
|------|-------|-----|
| **Gate 1 — Run It** | Does the code actually execute? Does the output match what the AI claimed? | Paste into Python 3.12+ REPL |
| **Gate 2 — Doc It** | Is the syntax real? Is it deprecated? | Cross-reference [docs.python.org/3](https://docs.python.org/3/) |
| **Gate 3 — Date It** | Is this modern Python 3.6+ or legacy Python 2 idiom? | Check the version the feature was introduced |

> **One-sentence rule:** *Run it in the REPL, match it to docs.python.org, check the version — if any gate fails, the AI is wrong until proven otherwise.*

---

## 🗂️ The 8 Concepts Covered

Each concept below links to the official Python documentation.

### 1. 🦭 Walrus Operator (`:=`)
**PEP 572 · Python 3.8+**

Assigns a value to a variable *and* returns it in the same expression.

```python
import re

data = "Error: disk full"

# Assign AND test in one expression
if match := re.search(r"Error: (.*)", data):
    print(f"Found error: {match.group(1)}")
# Output: Found error: disk full
```

**When to use it:** `while` loops that consume a stream; comprehension conditions where repeating a call would be wasteful.  
**Gotcha AI makes:** Forgetting the `3.8+` version requirement.  
📄 [Docs: Assignment Expressions](https://docs.python.org/3/whatsnew/3.8.html#assignment-expressions)

---

### 2. 🎨 f-String Format Specifications
**PEP 498 · Python 3.6+**

The format spec mini-language lives after the `:` inside `{}`.

```python
price = 1234.5
ratio = 0.874
count = 42

print(f"Price:  ${price:,.2f}")    # $1,234.50  — thousands + 2 dp
print(f"Ratio:  {ratio:.1%}")      # 87.4%      — percentage
print(f"Count:  {count:0>6}")      # 000042     — zero-padded, width 6
print(f"Hex:    {count:#010x}")    # 0x0000002a — hex with prefix
print(f"Center: {'hello':^20}")    #    hello   — centered, width 20
```

📄 [Docs: Format Specification Mini-Language](https://docs.python.org/3/library/string.html#format-specification-mini-language)

---

### 3. ✅ Truthiness (Truthy & Falsy Values)

Every Python object evaluates to `True` or `False` in a boolean context.

```python
# All of these are FALSY
falsy = [None, False, 0, 0.0, 0j, "", [], (), {}, set()]

for val in falsy:
    assert bool(val) == False   # all pass

# All of these are TRUTHY
truthy = [True, 1, -1, "a", [0], (None,), {"k": 0}]

for val in truthy:
    assert bool(val) == True    # all pass
```

**Idiomatic use:**
```python
items = []
if not items:           # cleaner than:  if len(items) == 0:
    print("Empty!")
```

📄 [Docs: Truth Value Testing](https://docs.python.org/3/library/stdtypes.html#truth-value-testing)

---

### 4. 🧊 Mutable vs. Immutable Types

| Immutable | Mutable |
|-----------|---------|
| `int`, `float`, `str`, `tuple`, `frozenset`, `bytes` | `list`, `dict`, `set`, `bytearray` |
| Can be dict keys / set members | Cannot (unhashable) |
| "Changing" creates a new object | In-place mutation shares the object |

```python
# Aliasing bug — a classic mutable trap
a = [1, 2, 3]
b = a           # b is an ALIAS, not a copy
b.append(4)
print(a)        # [1, 2, 3, 4]  ← a was mutated through b!

# Safe copy
c = a.copy()
c.append(5)
print(a)        # [1, 2, 3, 4]  ← unchanged

# Tuples cannot be mutated
t = (1, 2, 3)
t[0] = 99       # TypeError: 'tuple' object does not support item assignment
```

📄 [Docs: Glossary — immutable](https://docs.python.org/3/glossary.html#term-immutable)

---

### 5. ⚡ List Comprehensions vs. Generator Expressions

```python
import sys

# List comprehension — builds entire list in memory immediately
squares_list = [x**2 for x in range(1_000_000)]
print(type(squares_list))                   # <class 'list'>
print(sys.getsizeof(squares_list), "bytes") # ~8.5 MB

# Generator expression — yields values lazily, one at a time
squares_gen = (x**2 for x in range(1_000_000))
print(type(squares_gen))                    # <class 'generator'>
print(sys.getsizeof(squares_gen), "bytes")  # ~104 bytes
```

| | List Comprehension | Generator Expression |
|-|--------------------|----------------------|
| Syntax | `[x for x in ...]` | `(x for x in ...)` |
| Returns | `list` | `generator` |
| Memory | Eager — all at once | Lazy — one at a time |
| Reusable | Yes | No (exhausted after one pass) |

**AI failure mode:** Confusing the two types, or claiming a generator expression returns a list.  
📄 [Docs: Generator Expressions](https://docs.python.org/3/reference/expressions.html#generator-expressions)

---

### 6. 🏷️ Type Hints (PEP 484 / PEP 526)
**Python 3.5+ (hints) · Python 3.6+ (variable annotations) · Python 3.10+ (`X | Y` union)**

```python
# Function annotation
def greet(name: str, times: int = 1) -> str:
    return ("Hello, " + name + "! ") * times

# Variable annotation
scores: list[float] = [9.5, 8.0, 7.75]

# Union types — Python 3.10+ uses | instead of Union[X, Y]
def find_index(lst: list, target: object) -> int | None:
    try:
        return lst.index(target)
    except ValueError:
        return None

print(greet("Waqar", 2))         # Hello, Waqar! Hello, Waqar!
print(find_index([10, 20], 20))  # 1
print(find_index([10, 20], 99))  # None
```

> ⚠️ **Type hints are NOT enforced at runtime.** They are for static analysis tools (`mypy`, `pyright`) and IDE autocomplete only.

📄 [Docs: typing module](https://docs.python.org/3/library/typing.html)

---

### 7. 🔒 Context Managers (`with` statement)

The `with` statement guarantees cleanup runs — even on exceptions.

```python
from contextlib import contextmanager
import time

# Built-in: file I/O
with open("demo.txt", "w") as f:
    f.write("context manager demo\n")
# file.close() called automatically here

# Custom context manager using a generator
@contextmanager
def timer(label: str):
    start = time.perf_counter()
    try:
        yield               # with-block runs here
    finally:
        elapsed = time.perf_counter() - start
        print(f"{label}: {elapsed:.4f}s")

with timer("sum 1M"):
    total = sum(range(1_000_000))
# Output: sum 1M: 0.0312s
```

📄 [Docs: The `with` statement](https://docs.python.org/3/reference/compound_stmts.html#the-with-statement)  
📄 [Docs: contextlib](https://docs.python.org/3/library/contextlib.html)

---

### 8. ⚠️ String Formatting — The Outdated Syntax Finding

This is where the AI made its mistake — and where the verification discipline paid off.

**What the AI showed (without context):**
```python
name  = "Waqar"
score = 97.5

# AI called this "standard Python formatting"
msg = "Hello, %s! Score: %.1f" % (name, score)   # %-style  ← legacy
msg = "Hello, {}! Score: {:.1f}".format(name, score)  # ← Python 3.0, verbose
```

**Why it is wrong for new code:**  
The official docs explicitly state that %-formatting is *"not recommended for new code"* and describe it as Python 2 heritage. The AI omitted this context entirely.

**The corrected, modern version:**
```python
# ✅ PEP 498 — Python 3.6+ standard
msg = f"Hello, {name}! Score: {score:.1f}"
print(msg)  # Hello, Waqar! Score: 97.5

# f-strings also support inline expressions
items = ["walrus op", "type hints", "context managers"]
print(f"Studied {len(items)} concepts. Last: {items[-1].title()!r}")
# Studied 3 concepts. Last: 'Context Managers'
```

📄 [Docs: printf-style (legacy)](https://docs.python.org/3/library/stdtypes.html#printf-style-string-formatting)  
📄 [PEP 498 — Literal String Interpolation](https://peps.python.org/pep-0498/)

---

## 📊 Validation Summary

| # | Concept | REPL Status | Doc Status | Verdict |
|---|---------|-------------|------------|---------|
| 1 | Walrus Operator | ✅ Matches | ✅ Correct | **VERIFIED** |
| 2 | f-String Format Specs | ✅ Matches | ✅ Correct | **VERIFIED** |
| 3 | Truthiness | ✅ Matches | ✅ Correct | **VERIFIED** |
| 4 | Mutable vs. Immutable | ✅ Matches | ✅ Correct | **VERIFIED** |
| 5 | List Comp vs. Generator | ✅ Matches | ✅ Correct | **VERIFIED** |
| 6 | Type Hints | ✅ Matches | ✅ Correct | **VERIFIED** |
| 7 | Context Managers | ✅ Matches | ✅ Correct | **VERIFIED** |
| 8 | %-String Formatting | ✅ Runs | ❌ Legacy — omitted context | **NEEDS-EDIT** |

---

## 🚨 Common AI Failure Modes to Watch For

| AI Mistake | Example | Correct |
|------------|---------|---------|
| Python 2 print statement | `print 'hello'` | `print("hello")` |
| %-formatting presented as standard | `'%s' % name` | `f'{name}'` |
| Invented methods | `str.reverse()` | `str[::-1]` |
| Wrong type from generator | *"returns a list"* | Returns a `generator` |
| Claiming tuples are mutable | `t[0] = 1` works | `TypeError` at runtime |
| Wrong version for a feature | *"walrus works in 3.6"* | Requires Python 3.8+ |

---

## 🛠️ How to Run These Examples Yourself

**Requirements:** Python 3.12+ (most examples work on 3.8+)

```bash
# Clone the repo
git clone https://github.com/your-username/cit411-module1-python-verification.git
cd cit411-module1-python-verification

# Start the interactive REPL
python3

# Or run a specific example file
python3 examples/01_walrus_operator.py
```

**Recommended tools for type hint checking:**
```bash
pip install mypy
mypy examples/06_type_hints.py
```

---

## 📚 Official References

All claims in this repository were validated against these sources:

- [docs.python.org/3/tutorial](https://docs.python.org/3/tutorial/) — Official Python tutorial
- [docs.python.org/3/library](https://docs.python.org/3/library/) — Standard library reference
- [docs.python.org/3/glossary](https://docs.python.org/3/glossary.html) — Language glossary
- [peps.python.org](https://peps.python.org/) — Python Enhancement Proposals
- [mypy.readthedocs.io](https://mypy.readthedocs.io/) — Type checking

---

## 🤝 Contributing

Found another AI mistake? Open a PR!

1. Fork the repository
2. Create a branch: `git checkout -b fix/concept-name`
3. Document the AI output, REPL result, and docs citation
4. Update the validation table in this README
5. Open a pull request

---

## 📄 License

MIT — free to use and adapt for educational purposes.

---

*Created by **Waqar Javed** · CIT 411 Applied Generative AI · May 2026*
