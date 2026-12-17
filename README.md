# ONITRO

**Optimized Numerical Infrastructure for Trading, Risk and Options**

A fast, modern, SIMD-vectorized C++20 library for quantitative finance. ONITRO
covers the everyday computational primitives quant teams use: option pricing,
implied volatility solving, futures/bond pricing, Monte Carlo simulation, risk
metrics, and streaming statistics. Python bindings (deferred to the final phase)
will expose the whole library to the Jupyter-first quant workflow.

ONITRO is a **calculator, not a forecaster** — it computes fair values and
sensitivities given inputs. It does not predict prices.

## Modules

| # | Module        | Directory                  | 
|---|---------------|----------------------------|
| 1 | Pricing core  | `pricing/` + `greeks/`     |
| 2 | Implied vol   | `iv/`                      | 
| 3 | Instruments   | `instruments/`             | 
| 4 | Monte Carlo   | `montecarlo/`              |
| 5 | Risk          | `risk/`                    |
| 6 | Stats         | `stats/`                   | 
| 7 | Python bindings | _(deferred to final phase)_ |      

```


<div class="parthead" data-task="s2.t2" data-p="2" data-n="2" data-file="README.md" data-lines="26–30" data-cont="0"></div>

````markdown
The shared numerical primitive (cumulative normal, etc.) lives in `math/`, which
every module may depend on and which depends on nothing else.

## Layout

```

include/onitro/<module>/   public headers (you create these per module)
src/<module>/              implementation, compiled into the onitro static lib
tests/unit/                fast C++ unit tests, no Python — run on every build
tests/validation/          cross-language ground-truth sweep vs py_vollib/QuantLib
reference/                 trusted py_vollib/QuantLib reference (the "right answer")
benchmarks/                latency/throughput benchmarks (the chain-pricing target)
examples/                  minimal end-to-end usage programs
docs/                      architecture and API-convention decisions
```

The eight `include`/`src` subdirectories map to the six modules: `math/` is the
shared primitive (depends on nothing); `pricing/`+`greeks/` are Module 1; `iv/`
is Module 2; `instruments/` is Module 3; `montecarlo/` is Module 4; `risk/` is
Module 5; `stats/` is Module 6. Module 7 (Python bindings) is deferred and will
arrive as a new top-level `bindings/` directory.

All six compute modules are integrated and build as one library, and Module 7
(the nanobind Python layer) wraps them. See [`INTEGRATION.md`](INTEGRATION.md)
for what moved where and what changed.

```bash
pip install .            # Python: NumPy in, NumPy out, nothing copied on the way in
```

See [`docs/python.md`](docs/python.md) for the zero-copy contract.

**The intended data path is NumPy, not a file.** pandas parses the CSV with its
own C parser, the array is already contiguous float64 in memory, and the binding
views it in place — the C++ side never opens a file. `onitro/io/csv_handler.hpp`
exists for the examples and the benchmark harnesses; see
[`docs/io.md`](docs/io.md) for what it is and is not worth.

**Before you benchmark anything, read [`docs/io.md`](docs/io.md) §"Where this
sits".** A harness shaped `read CSV → compute → write CSV` reports a number in
which the arithmetic is ~3% of wall time, and it will tell you the kernels are
slow when they are not.

Greeks are returned as **raw partial derivatives** — theta per year, vega per
1.00 of volatility, rho per 1.00 of rate. Nothing is rescaled on the way out, so
comparisons against `py_vollib` should show ratios of exactly 365, 100 and 100
respectively. [`docs/api_conventions.md`](docs/api_conventions.md) has the table.

The library is **single-threaded by design**: the performance story is SIMD
(AVX2) over struct-of-arrays data, and no source file in `src/` spawns, joins or
schedules anything. `ONITRO_THREADS` exists as a build option, defaults to
`OFF`, and no module depends on it being `ON`.

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DONITRO_BUILD_BENCHMARKS=ON -DONITRO_BUILD_VALIDATION=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

## Architecture (read before contributing)

Two decisions are mandatory and established on day one. See
[`docs/architecture.md`](docs/architecture.md):

1. **Struct-of-arrays (SoA) layout** for all chain data — required for SIMD.
2. **Three-layer separation** per module — scalar kernel, SIMD kernel, chain
   driver — as sectioned functions within each module's files.

Cross-module boundaries are explicit and stable; modules do not reach into each
other's internals. See [`docs/api_conventions.md`](docs/api_conventions.md).

## Build

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Requires a C++20 compiler (GCC 12+ or Clang 15+), CMake 3.20+, and a CPU with
AVX2 for the vectorized paths. The library target stays dormant until the first
source file is listed in `ONITRO_SOURCES` (top of `CMakeLists.txt`) — the
natural first file is the shared `math/` primitive. Once sources exist,
`ctest --test-dir build` runs the C++ unit tests.

## License

MIT. See [`LICENSE`](LICENSE).
