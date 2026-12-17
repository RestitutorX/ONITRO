# ONITRO Internal API Conventions

The contract module owners code against. Tentative until ratified in Week 2, but
this is the direction. The point is that the Module 1 and Module 2 owners (and
the Module 5 owner consuming Module 1's Greeks) are not guessing at boundaries.

## Numeric types

- `double` throughout. Optional `float` templating only in proven-hot SIMD paths.

## Array interfaces

- Inputs: `std::span<const double>`. Outputs: `std::span<double>`.
- **No `std::vector` in interfaces** — allocation is the caller's business and
  stays hidden from the hot path.
- Chain functions take parallel equal-length spans (SoA), one per field.

## Greeks

- `greeks::Greeks` is an aggregate of `delta, gamma, vega, theta, rho`.
- Chain Greeks are returned struct-of-arrays (`GreeksChain`, a struct of output
  spans), never array-of-structs.

### Units

Every Greek in this library is the **raw partial derivative, in the model's own
units**. Nothing is rescaled on the way out.

| Greek | Definition | Per |
|-------|------------|-----|
| delta | dV/dS      | 1.00 of spot |
| gamma | d²V/dS²    | 1.00 of spot, squared |
| vega  | dV/dσ      | 1.00 of volatility (i.e. 100 vol points) |
| theta | dV/dt      | **year**, calendar time moving forward |
| rho   | dV/dr      | 1.00 of rate (i.e. 100 bp) |

Trader-facing libraries usually rescale. Against `py_vollib` you should expect
these ratios **exactly**, and a mismatch of one of these factors is almost
always the explanation when a cross-library comparison "disagrees":

Also note that `py_vollib.black_scholes` carries **no dividend yield**; the
module that corresponds to ONITRO's pricer is `py_vollib.black_scholes_merton`.

Rescaling is left to the caller deliberately. "Per day" is 365 on one desk and
252 on another, and a library that silently picks one is a library you then have
to un-pick. `tests/unit/test_pricing.cpp` asserts the convention so it cannot
drift.

### Legs

Functions that produce both legs (`price_chain_bsm_parallel`) write two output
arrays. Functions that produce one leg per contract take a
`const uint8_t* is_call_flags` argument, non-zero for a call, and accept
`nullptr` to mean "all calls".

Put quantities are **never** recovered from call quantities by subtraction —
not by put-call parity, and not as `1 - N(d)`. Both are exact in algebra and
catastrophic in double precision on the out-of-the-money wing, where the two
terms agree to more digits than a double has. They are evaluated on the upper
tails that `onitro/math/normal.hpp` already computes. See `docs/io.md`'s
companion note in `include/onitro/math/normal.hpp` for the argument in full.

## Option type / call-put dispatch

- `pricing::OptionType` is an enum whose underlying value **is** the sign factor
  (`Call = +1`, `Put = -1`), so the branch-free formulas multiply by it
  directly.

## File I/O

- One handler, `onitro/io/csv_handler.hpp`, for every module's ingest and emit.
- Parsing is correctly rounded and **reports failure**. A field that is not a
  number never becomes `0.0` silently — a zero volatility or a zero maturity
  divides by zero several call frames later with no diagnostic attached to it.
- Loaders count rows before parsing and `reserve()` the SoA exactly. Growing a
  `Vector64` is an aligned allocation plus a copy plus a free, **per column**.
- Writers length-check every result column against the batch before emitting a
  byte. `Vector64::operator[]` is unchecked, so a short column is otherwise a
  silent out-of-bounds read.
- Text is for deliverables. Anything that is a stage boundary inside a pipeline
  uses the binary column format (`dump_columns_bin` / `map_columns_bin`), which
  is roughly 30x cheaper end to end and hands back 64-byte-aligned pointers that
  go straight into a kernel. See `docs/io.md`.

## Error reporting

- **No exceptions in hot paths.** Numerical failures use sentinel `NaN` (e.g.
  IV below intrinsic, above arbitrage bound). A `std::expected`-style result
  type is acceptable for non-hot, configuration-level errors.

## Module dependency rules

- `math/` depends on nothing; everyone may depend on it.
- `pricing/` + `greeks/` (Module 1) depend only on `math/`.
- `iv/` (Module 2) depends only on `math/`. It computes price and vega itself,
  because the solver needs them from the same `d1`/`d2` pair it already has.
- `pricing/` (Module 1) depends on `iv/` for its implied-volatility entry point,
  which forwards to Module 2. The arrow points this way round deliberately: two
  implementations of one inverse problem is one too many, and Module 2's is the
  bracketed, dividend-aware one.
- `montecarlo/` (Module 4) depends on `math/` (and `pricing/` only for
  cross-checking, not at runtime).
- `risk/` (Module 5) depends on `greeks/` for portfolio Greeks aggregation —
  the main cross-module boundary on the co-mentor's side. Integrate ~Week 8+.
- `stats/` (Module 6) depends on nothing outside `math/`.
- No module reaches into another module's `src/` internals; only public headers.
