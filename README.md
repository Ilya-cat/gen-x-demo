# gen-x-demo

A tiny math utilities library, used as a first-PR practice repo.

## What's here

`mathutils.py` provides a few basic arithmetic helpers:

- `add(a, b)`
- `subtract(a, b)`
- `multiply(a, b)`
- `divide(a, b)`

Each function takes two numbers and returns the result. `divide` raises a
`ValueError` if the the divisor is zero.

## Running tests

```bash
python -m unittest discover
```
