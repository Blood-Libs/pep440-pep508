# Third-Party Notices and Attribution

This package (`pep440_pep508`) is an independent, clean-room implementation of Python's
PEP 440 (Version Identification and Dependency Specification), PEP 503 (Simple Repository API
package name normalization), and PEP 508 (Dependency specification and Environment Markers)
written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies,
compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream References Studied

### 1. `astral-sh/uv` (`crates/uv-pep440` and `crates/uv-pep508`)
- **Repository:** <https://github.com/astral-sh/uv>
- **Commit studied:** `26bb5c78b06c26b55bf29f766eeb5ab703ad0f1d`
- **Original License:**
  - `astral-sh/uv` workspace: Dual-licensed under `Apache-2.0 OR MIT`
  - `uv-pep440` and `uv-pep508` crates: Dual-licensed under `Apache-2.0 OR BSD-2-Clause`
- **Original Copyright:**
  - Copyright (c) Astral Software Inc. and `uv` contributors
  - Earlier portions originally derived from `konstin/pep440-rs` and `konstin/pep508-rs` (Konstantin Schütze and contributors)

PEP 440 version parsing normalization rules, suffix ordering tuples, subtle exclusive `<`/`>`
post-release and pre-release exclusion edge cases, short-version wildcard prefix padding,
PEP 508 requirement/marker grammar, error diagnostics, and conformance test matrices were
studied from `uv-pep440` and `uv-pep508` and re-implemented idiomatically in pure Blood.

### 2. `pypa/packaging` & Official Python Packaging Specifications
- **Specifications:**
  - **PEP 440** — Version Identification and Dependency Specification (<https://peps.python.org/pep-0440/>)
  - **PEP 503** — Simple Repository API — Normalized Names (<https://peps.python.org/pep-0503/>)
  - **PEP 508** — Dependency specification for Python Software Packages (<https://peps.python.org/pep-0508/>)
  - **PEP 685** — Comparison of extra names for optional distribution dependencies (<https://peps.python.org/pep-0685/>)
- **Reference test vectors:** `pypa/packaging` (`Apache-2.0 OR BSD-2-Clause`, Copyright (c) Donald Stufft and individual contributors), including the 54-version total ordering chain, 27×10 operator matrix, `SpecifierSet` pre-release exclusion semantics, and `<V.postN` boundary tests.
