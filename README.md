# `pep440_pep508`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/pep440-pep508/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/pep440-pep508/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/pep440-pep508@v0.1.0 --name pep440_pep508`
> **Docs & Benchmarks:** [blood-libs.github.io/pep440-pep508/](https://blood-libs.github.io/pep440-pep508/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.475 ms | 2.857 ms | **Blood 6.02× faster** |
| WASM32 `Oz` gz | 34.1 KiB | 400.9 KiB | -92% |
| Native ELF / RSS | 234.5 KiB / 1864 KiB | 2081.4 KiB / 3640 KiB | -89% ELF |
| LLVM Tests | 26/26 passed (0.72s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` implementation of Python's **PEP 440** (Versions & Version Specifiers), **PEP 503** (Package Name Normalization), and **PEP 508** (Dependency Specifiers & Environment Markers), plus a `requirements.txt` parser.

- **100% Pure Blood (`caps: []`, `0 unsafe`, `0` external dependencies):** relies solely on `std`, with zero host capabilities or FFI.
- **Portable:** runs identically on native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Performance-first:** branch-minimal ASCII helpers, fast exits for plain numeric versions, and zero-allocation byte-level validators (`is_valid_package_name`, `is_valid_version`, `is_valid_version_pattern`) verified under `@budget(max_heap_allocs: 0)`.
- **Specification-faithful:** studied directly from `astral-sh/uv` (`uv-pep440` + `uv-pep508` @ `26bb5c78b06c26b55bf29f766eeb5ab703ad0f1d`) and `pypa/packaging`.

## Installation

Add `pep440_pep508` to your Blood package:

```sh
blood pkg add github:Blood-Libs/pep440-pep508@v0.1.0
```

Because the library declares `caps: []` and uses no FFI, no extra capability grants are required.

## Quick Start

### PEP 503 Package Name Normalization

```blood
let pkg: pep440_pep508.PackageName = pep440_pep508.PackageName.parse("Django_Rest.Framework")?
assert pkg.as_str() == "django-rest-framework"
assert pep440_pep508.is_valid_package_name("Django_Rest.Framework") // 0 heap allocations
```

### PEP 440 Versions & Exact Total Ordering

```blood
let v1: pep440_pep508.Version = pep440_pep508.Version.parse("v01.0-alpha1.post2.dev3+AbC-007")?
assert v1.to_canonical() == "1.0a1.post2.dev3+abc.7"
assert v1.is_prerelease() && v1.is_postrelease() && v1.is_devrelease() && v1.is_local()

// Zero-padded equality and exact PEP 440 suffix/local precedence
assert pep440_pep508.Version.parse("1.0")? == pep440_pep508.Version.parse("1.0.0")?
assert pep440_pep508.Version.parse("1.0.dev1")? < pep440_pep508.Version.parse("1.0a1.dev1")?
assert pep440_pep508.Version.parse("1.0a1.dev1")? < pep440_pep508.Version.parse("1.0a1")?
assert pep440_pep508.Version.parse("1.0+1")? > pep440_pep508.Version.parse("1.0+a")?
assert pep440_pep508.Version.parse("1.0+1")? < pep440_pep508.Version.parse("1.0.post1.dev0")?
```

### PEP 440 Version Specifiers

```blood
let specs: pep440_pep508.VersionSpecifiers = pep440_pep508.VersionSpecifiers.parse(">= 1.0, != 1.3.4.*, < 2.0")?
assert specs.contains(pep440_pep508.Version.parse("1.5.0")?)
assert !specs.contains(pep440_pep508.Version.parse("1.3.4.2")?)

// Official PEP 440 pre-release exclusion (unless explicitly opted in)
assert !specs.contains(pep440_pep508.Version.parse("1.5a1")?)
assert specs.contains_with_prereleases(pep440_pep508.Version.parse("1.5a1")?, true)

// Subtle exclusive comparisons
assert !pep440_pep508.VersionSpecifier.parse("> 1.7")?.contains(pep440_pep508.Version.parse("1.7.post1")?)
assert !pep440_pep508.VersionSpecifier.parse("< 1.7")?.contains(pep440_pep508.Version.parse("1.7a1")?)

// Arbitrary literal equality (`===`)
let arb: pep440_pep508.VersionSpecifier = pep440_pep508.VersionSpecifier.parse("=== foobar-1.0")?
assert arb.contains_str("FOOBAR-1.0")
```

### PEP 508 Requirements, Environment Markers & `requirements.txt`

```blood
let req: pep440_pep508.Requirement = pep440_pep508.Requirement.parse(
    "requests [security, tests] >= 2.8.1, == 2.8.* ; python_version >= \"3.10\" and sys_platform == \"linux\""
)?
assert req.name.as_str() == "requests"
assert req.matches_version(pep440_pep508.Version.parse("2.8.4")?)

let env: pep440_pep508.MarkerEnvironment = pep440_pep508.MarkerEnvironment.linux_x86_64_py312()
let no_extras: Vec<str> = []
assert req.evaluate_markers(env, no_extras.view_of())

// Version-aware comparison: "3.10" > "3.9"
let py310: pep440_pep508.MarkerEnvironment = env.with_python_version("3.10")?
let m: pep440_pep508.MarkerTree = pep440_pep508.MarkerTree.parse("python_version > '3.9'")?
assert m.evaluate(py310, no_extras.view_of())

// Parse requirements.txt (comments, blank lines, and `\` continuations)
let reqs: Vec<pep440_pep508.Requirement> = pep440_pep508.parse_requirements_txt(
    "# core deps\nrequests >= 2.28, \\\n  < 3.0 # inline comment\npip @ https://example.com/pip-1.0.whl#sha1=abc\n"
)?
assert reqs.len() == 2u64
```

## Module Overview

| File | Responsibility |
|---|---|
| `name.blood` | `PackageName`, `normalize_package_name`, zero-alloc `is_valid_package_name` |
| `version.blood` | `Version`, `Prerelease`, `PrereleaseKind`, `LocalSegment`, `VersionPattern`, PEP 440 `Ord`/`Eq`/`Hash`/`Show`, zero-alloc `is_valid_version` & `is_valid_version_pattern` |
| `specifier.blood` | `Operator`, `VersionSpecifier`, `VersionSpecifiers` (all 8 PEP 440 operators, pre-release exclusion, `filter_versions`, canonical `.sorted()`) |
| `marker.blood` | `MarkerTree`, `MarkerComparison`, `MarkerValue`, `MarkerOp`, `MarkerEnvironment` presets & `MarkerEnvironmentBuilder`, version-aware evaluator |
| `requirement.blood` | `Requirement`, `VersionOrUrl`, PEP 508 parser/formatter, `parse_requirements_txt` |
| `error.blood` | `Span`, `NameError`, `VersionError`, `SpecifierError`, `Pep508Error`, `RequirementsTxtError`, `format_span_diagnostic` |
| `lut.blood` | Branch-minimal ASCII classification, case-insensitive matching, bounded `u64` digit parser, FNV-1a helpers |

## Feature Parity & Coverage vs `uv-pep440` + `uv-pep508`

| Area | Status | Notes |
|---|---|---|
| PEP 503 package & extra name validation/normalization | Full | Including `@budget(max_heap_allocs: 0)` validator |
| PEP 440 version parsing & normalization | Full | Epochs, `v` prefix, all pre/post/dev synonyms, implicit post `-N`, implicit `0`, local segments, `u64.MAX - 1` bound |
| PEP 440 total ordering (`Ord`/`Eq`/`Hash`) | Full | Verified against all 54 `VERSIONS_ALL` pairs + 24-entry suffix/local chain + `std.Tape` total-order axiom checks |
| PEP 440 8 operators (`~=`, `==`, `!=`, `<=`, `>=`, `<`, `>`, `===`) | Full | Verified against 158 true/false pairs + 27×10 matrix + `<V.postN` + short-version `==2.1.*` + true literal `===` |
| PEP 440 `VersionSpecifiers` pre-release exclusion | Full | `contains`, `contains_with_prereleases`, `allows_prereleases`, `filter_versions` (with PEP 440 fallback) |
| PEP 508 requirements (extras, parens, `@ url`, `; marker`) | Full | Span-annotated errors, unnamed-URL diagnostics, canonical formatting |
| PEP 508 environment markers (all 12 vars + 6 deprecated aliases, 10 ops, `and > or`, depth 32) | Full | Version-aware evaluation (`"3.10" > "3.9"`), inverted operands, `in`/`not in`, normalized `extra`, 3 OS presets + builder |
| `requirements.txt` parser | Full | Blank lines, `#` & inline comments preserving URL `#fragment`s and quoted `#`, `\` continuations, 1-based error lines |
| Algebraic BDD/ADD marker simplification (`MarkerTree` algebra/DNF/disjointness) | Deferred (Phase 2) | `MarkerTree` currently uses a pure direct AST without global interners/mutexes |
| PEP 751 (`extras`, `dependency_groups`) & PEP 825 wheel variant markers | Deferred (Phase 2) | Standard PEP 508 markers are implemented in full |
| Local relative filesystem URL resolution (`non-pep508-extensions`) | Deferred (Phase 2) | Core stays 100% pure (`caps: []`, no filesystem I/O); direct URLs require RFC 3986 schemes |
| `requirements.txt` pip option flags (`-r`, `-c`, `-e`, `--index-url`, `--hash`) | Deferred (Phase 2) | `parse_requirements_txt` focuses on PEP 508 requirement lines, comments, and continuations |

## Verification

```sh
blood check
blood test --engine vm
blood test --engine native   # on hosts with clang/libc
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `pep440_rs` 0.7.3 + `pep508_rs` 0.9.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`14861804054441389009`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 64-pep440-pep508 Benchmark Workload (PEP 440 Versions & Specifiers + PEP 503 Normalization + PEP 508 Requirements & Environment Markers)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.475 ms/call | 2.857 ms/call | **Blood 6.02× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1864 KiB | 3640 KiB | -49% |
| **Native ELF binary** (stripped release) | 234.5 KiB | 2081.4 KiB | -89% |
| **Release build time** (cold) | 2.3s | 14.4s | 6.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.907 ms/call | 3.778 ms/call | **Blood 4.17× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 110.0 KiB / **40.9 KiB** | 1403.4 KiB / 466.4 KiB | -91% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 76.8 KiB / **34.1 KiB** | 1072.7 KiB / 400.9 KiB | -92% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=26 executed=26 passed=26 failed=0 skipped=0 refused=0` (0.72s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 6.02× faster natively** (`0.475 ms` vs `2.857 ms`) and **Blood is 4.17× faster in WASM32** (-92% `Oz` gz), with `0 unsafe`, `caps: []`, -89% native ELF, and -49% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE.md](NOTICE.md) for upstream attribution to `astral-sh/uv` (`uv-pep440`, `uv-pep508`) and `pypa/packaging`.
