# Contributing to Aventine Labs Open Source

We welcome clean, falsifiable, engineering-focused contributions across all `@aventine-labs` repositories.

## Universal Engineering Standards

1. **Minimal Dependencies:** Respect each repository's dependency budget (strictly `0` external crates in `pdf-veil-scan`, `0` external runtime libraries in `aegis-sca` and `aegis-js`).
2. **Falsifiable Tests:** Bug fixes and new detectors/parsers should include a regression test and a fail-closed mutant check proving the test catches regressions.
3. **Clean Builds:** All Rust repositories must pass `cargo fmt --all -- --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test --all-targets`. All C++20 repositories must compile cleanly with `-Wall -Wextra -Werror` and pass their `ASan+UBSan` test suites.
4. **License Compliance:** Contributions are licensed under the repository's existing open-source license (`Apache-2.0` or dual `Apache-2.0 OR MIT`).
