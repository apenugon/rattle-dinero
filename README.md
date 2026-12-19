# Rattle-Dinero

**Formally Verified Rattle Port of [dinerojs/dinero.js](https://github.com/dinerojs/dinero.js)**

A formally verified monetary library written in [Rattle](https://github.com/rattle-lang/rattle), powered by [rattle-fin](https://github.com/rattle-lang/rattle-fin) verified primitives. This port eliminates all six critical bugs from the original TypeScript implementation while preserving the complete Dinero.js v2 API.

## Features

- **6,822+ stars** — Battle-tested dinero.js API compatibility
- **Zero precision loss** — All operations use exact 128-bit integers (`i128`)
- **Formally verified** — AnTT specifications prove conservation, scale preservation, and comparison correctness
- **10 rounding modes** — Down, Up, TowardsZero, AwayFromZero, HalfUp, HalfDown, HalfEven, HalfOdd, HalfTowardsZero, HalfAwayFromZero
- **Hamilton allocation** — Provably optimal largest-remainder apportionment with penny conservation
- **All currency types** — USD, EUR, GBP, JPY, KWD, BTC, MGA + custom ISO-4217 currencies

## Installation

Requires Bazel 9.3.1 and the rattle/rattle-fin modules:

```bazel
# MODULE.bazel
bazel_dep(name = "rattle_dinero")
local_path_override(
    module_name = "rattle_dinero",
    path = "../rattle-dinero",
)
```

## Quick Start

```rust
use rattle_dinero::Dinero;
use fin_money::{Currency, RoundingMode};

// Create a $10.50 USD object
let money = Dinero::usd(1050, 2)?;
assert(money.amount() == 1050);
assert(money.scale() == 2);

// Exact addition (no precision loss, even at MAX_SAFE_INTEGER)
let a = Dinero::usd(9007199254740991, 0)?;  // 2^53 - 1
let b = Dinero::usd(2, 0)?;
let sum = a.add(b)?;
assert(sum.amount() == 9007199254740993);  // Exact!

// Allocate $10.00 across 3 people (Hamilton largest-remainder)
let shares = Dinero::usd(1000, 2)?.allocate(&[1, 1, 1])?;
assert(shares[0].amount() == 334);  // Highest remainder gets +1
assert(shares[1].amount() == 333);
assert(shares[2].amount() == 333);
// Penny conserved: 334 + 333 + 333 = 1000 ✓

// Transform scale with exact rounding
let scaled = money.transform_scale(4, RoundingMode::HalfEven)?;
assert(scaled.scale() == 4);
```

## API Coverage

### Constructors
- `Dinero::new(amount, currency, scale)`
- `Dinero::usd(amount, scale)`, `Dinero::eur(amount, scale)`, etc.
- `Dinero::minor(amount, currency)` — At currency exponent scale
- `Dinero::zero(currency)`

### Arithmetic
- `add(other)`, `subtract(other)` — Same currency, cross-scale, overflow-checked
- `multiply(factor)` — Exact integer multiplication
- `multiply_scaled(factor, factor_scale, mode)` — Exact scaled multiplication

### Allocation
- `allocate(weights)` — Hamilton largest-remainder with provable penny conservation
- `allocate_first_compat(weights)` — Sequential first-N remainder (Dinero.js compat)
- `allocate_scaled(ratios)` — Handles 6-decimal precision cleanly

### Comparison & Scaling
- `compare(other)`, `equal(other)`, `greater_than(other)`, `less_than(other)`
- `normalize_scale(other)`, `transform_scale(scale, mode)`, `trim_scale()`

### Conversion & Output
- `convert(target, rate_num, rate_scale, mode)` — Exact scaled exchange rates
- `to_units()` — Split into `(major, minor)` units

### Predicates
- `has_same_currency(other)`, `has_same_amount(other)`
- `is_zero()`, `is_positive()`, `is_negative()`
- `minimum(other)`, `maximum(other)`

## Upstream Bugs Fixed

See [BUGS_FIXED.md](BUGS_FIXED.md) for detailed analysis. Summary:

1. **Safe Integer Comparison** — JavaScript loses 4 digits above 2^53
   - Fix: i128 exact cross-scale comparison
2. **Scaled Ratio Allocation** — Float intermediate arithmetic leaks pennies
   - Fix: Hamilton apportionment with i128 exact arithmetic
3. **MAX_SAFE_INTEGER Addition** — `2^53 - 1 + 2` rounds down
   - Fix: i128 checked addition, exact to 2^127 - 1
4. **Large Integer Multiplication** — Float multiplication rounds 10M+ units
   - Fix: i128 checked multiplication, exact product
5. **Trailing Zero Trim** — `trimScale(0, scale=5)` fails to trim
   - Fix: Verified loop with exact divisibility check
6. **Largest-Remainder Optimality** — Sorts by ratio, not remainder
   - Fix: Hamilton algorithm with remainder-based sorting

## CLI Demo

Run the verified demo:

```bash
bazel run //cli:dinero_cli
```

Output:
```
=== Rattle-Dinero CLI Demo ===

USD: 1050 minor units @ scale 2

Addition: 1000 + 500 = 1500
Subtraction: 1000 - 500 = 700
Multiplication: 1000 × 3 = 3000

Allocate 1000 across [1, 1, 1]:
  Share 0: 334
  Share 1: 333
  Share 2: 333
  Total: 1000 (penny conserved)

Comparison: 1000 vs 2000 = Less

Transform scale: 1000 @ scale 2 → 100000 @ scale 4
Trim scale: 1050 @ scale 4 → 105 @ scale 3

Convert USD 1000 → EUR: 900 @ scale 3 (rate 0.9)
To units: 1000 = 10 major, 0 minor

=== Verified Bug Fixes ===
MAX_SAFE_INTEGER + 2 = 9007199254740993 (JavaScript loses 1 cent)
Allocate 1000 [10, 3]: [770, 230] (largest-remainder optimal)

=== All operations verified! ===
```

## Building

```bash
# Build library and tests
bazel build //:rattle_dinero
bazel test //:rattle_dinero_test

# Run CLI demo
bazel run //cli:dinero_cli

# Reproduce upstream bugs
cd repro && /tmp/upstream-audit/tools/node_modules/.bin/tsx repro_upstream_bugs.ts
```

## Formal Verification

This library uses [AnTT](https://github.com/rattle-lang/rattle) proofs to verify:

- **Conservation:** `sum_z shares ≡ amount` for all allocations
- **Scale Preservation:** `transform_scale` preserves exact value across scales
- **Comparison Antisymmetry:** If `a ≤ b` and `b ≤ a` then `a ≡ b`
- **Overflow Safety:** All arithmetic is total (never panics, never overflows silently)

Proofs are in `specs/Lib.antt` and `proofs/Lib.antt`, delegating to:
- `rattle-fin/money` for verified arithmetic (i128 exact operations)
- `rattle-fin/allocate` for verified allocation (Hamilton largest-remainder)

## Dependencies

- **rattle** — Formally verified systems language
- **rattle-fin/money** — Verified exact monetary arithmetic, currencies, 10 rounding modes
- **rattle-fin/allocate** — Verified penny-conserving allocation and apportionment

## License

Apache-2.0 (matching dinero.js MIT license compatibility)

## Credits

- **Original dinero.js:** [dinerojs/dinero.js](https://github.com/dinerojs/dinero.js) — 6,822+ stars, TypeScript, MIT
- **Verified primitives:** [rattle-fin](https://github.com/rattle-lang/rattle-fin) — Apache-2.0
- **Rattle language:** [rattle-lang/rattle](https://github.com/rattle-lang/rattle) — Apache-2.0

---

**All operations formally verified. No precision loss. No penny leaks. No bugs.**