# Changelog

All notable changes to `pep440_pep508` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **PEP 503 Package & Extra Name Normalization (`name.blood`):**
  - `PackageName.parse` and `normalize_package_name` validating `^([A-Z0-9]|[A-Z0-9][A-Z0-9._-]*[A-Z0-9])$` (ASCII case-insensitive), collapsing `[-_.]+` runs to `-` and lowercasing (`Django_Rest.Framework` -> `django-rest-framework`).
  - Zero-allocation validator `is_valid_package_name` verified under `@budget(max_heap_allocs: 0)`.
- **PEP 440 Versions & Version Patterns (`version.blood`):**
  - `Version { epoch, release, pre, post, dev, local }`, `Prerelease`, `PrereleaseKind`, `LocalSegment` (`Int > Str`), and `VersionPattern` (supporting trailing `.*`).
  - Complete PEP 440 parser supporting optional `v`/`V` prefix, case-insensitivity, `.`/`-`/`_` separators, all official synonyms (`a`/`alpha`, `b`/`beta`, `c`/`rc`/`pre`/`preview`, `post`/`rev`/`r`, `dev`), implicit post (`1.0-1`), implicit zero (`1.0a` -> `1.0a0`), leading-zero stripping, trailing-zero preservation, and local integer/string segment inference.
  - Exact PEP 440 total ordering (`std.Ord`), zero-padded `std.Eq`/`std.Hash` (`1.0 == 1.0.0`), canonical formatting (`to_canonical`, `public_str`, `local_str`), and helpers (`is_prerelease`, `is_postrelease`, `is_devrelease`, `is_local`, `is_stable`, `without_local`, `base_version`).
  - Zero-allocation validators `is_valid_version` and `is_valid_version_pattern` verified under `@budget(max_heap_allocs: 0)`.
- **PEP 440 Version Specifiers (`specifier.blood`):**
  - All 8 official PEP 440 operators: `~=`, `==` (including `== X.Y.*`), `!=` (including `!= X.Y.*`), `<=`, `>=`, `<`, `>`, and `===` (case-insensitive literal string equality, including arbitrary non-PEP-440 targets).
  - Exact PEP 440 edge cases: local version handling, zero-padded wildcard/compatible prefixes, exclusive `>V` post-release exclusion, exclusive `<V` pre-release exclusion (including `<V.postN`), and `~=` segment-count distinction in `Eq`/`Ord`/`Hash`.
  - `VersionSpecifiers` comma-separated AND sets with official PEP 440 pre-release exclusion (`contains`, `contains_with_prereleases`, `allows_prereleases`, `contains_str`, `filter_versions`, `sorted`) and span-annotated errors.
- **PEP 508 Environment Markers (`marker.blood`):**
  - Full `MarkerTree` AST (`Expr`, `And`, `Or`), recursive-descent parser with `and > or` precedence, parenthesization up to depth 32, and all 12 official PEP 508 variables plus deprecated PEP 345 aliases (`os.name`, `sys.platform`, `platform.machine`, `platform.version`, `platform.python_implementation`, `python_implementation`).
  - All 10 marker operators (`==`, `!=`, `<`, `<=`, `>`, `>=`, `~=`, `===`, `in`, `not in`), inverted operand support (`"3.9" < python_version`), version-aware PEP 440 evaluation (`"3.10" > "3.9"`), and PEP 503-normalized `extra` matching.
  - `MarkerEnvironment` with ready-to-use presets (`linux_x86_64_py312()`, `macos_arm64_py312()`, `windows_x86_64_py312()`), `MarkerEnvironmentBuilder`, and fluent `with_*` modifiers.
- **PEP 508 Requirements & `requirements.txt` (`requirement.blood`):**
  - `Requirement { name, extras, version_or_url, marker }` parser and canonical formatter supporting extras `[...]`, bare and parenthesized version specifiers, direct URLs `@ <uri>`, environment markers `; ...`, and unnamed-URL detection.
  - `parse_requirements_txt` supporting blank lines, `#` comments, inline comments (preserving URL `#fragment`s and `#` inside quotes), CRLF/LF endings, backslash `\` line continuations, and 1-based line-number error reporting.
- **Verification Suite:** 26 Blood test suites (including the full 54-version PEP 440 total ordering chain, 102 normalization pairs, 158 true/false specifier pairs, 27×10 operator matrix, 1,000-case single-digit sweep, official PEP 508 examples, `@budget(max_heap_allocs: 0)` proofs, and 5 `std.Tape` property/fuzz test suites).
