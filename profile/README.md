<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/aventine_logo_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="../assets/aventine_logo_light.png">
    <img alt="Aventine Labs LLC" src="../assets/aventine_logo_light.png" width="280">
  </picture>
</p>

<h1 align="center">Aventine Labs LLC</h1>

<p align="center">
  <strong>Deterministic, zero-dependency, formally verified systems engineering for sovereign infrastructure, developer security, and post-quantum performance.</strong>
</p>

<p align="center">
  <a href="https://www.aventinelabs.com">Website</a>
  &nbsp;&bull;&nbsp;
  <a href="https://github.com/aventine-labs/.github/blob/main/SECURITY.md">Security Policy</a>
  &nbsp;&bull;&nbsp;
  <a href="https://github.com/aventine-labs/.github/blob/main/CONTRIBUTING.md">Contributing</a>
</p>

---

### Core Engineering Invariants

Every open-source tool we publish follows four engineering invariants:

1. **Zero Bloat & Minimal Trusted Computing Base:** Pure safe Rust (`#![forbid(unsafe_code)]`, `0` external crates) or ISO C++20 with minimal/zero runtime dependencies.
2. **Zero Telemetry & Air-Gap Safe:** Zero phone-home analytics, zero cloud API keys required to scan, verify, or benchmark on your own machine.
3. **Fail-Closed Formal & Adversarial Verification:** Every repository ships with sanitizer-instrumented (`ASan+UBSan`), zero-shared-code mutant oracles, fuzzers, or axiom-free Rocq 9.1.1 proofs proving the checker fails closed on forged or mutated inputs.
4. **Reproducible Benchmarks & Honest Boundaries:** Every speed or accuracy claim is paired with a local reproduction command and an explicit scope boundary.

---

### Open-Source Engineering Portfolio

| Repository | Language | What It Does | Key Verified Metric | License |
| :--- | :---: | :--- | :--- | :---: |
| **[`pdf-veil-scan`](https://github.com/aventine-labs/pdf-veil-scan)** | Safe Rust (`0` deps) | Static X-Ray scanner, WASM browser dropzone & GitHub Action catching hidden PDF prompt injections (`3 Tr` invisible text, white-on-white, CMap spoofing, empty-password PDF 2.0 AES-256, `%%EOF` shadows, Unicode tags) | `159.3 MB/s` across `49` real public PDFs (`158 MiB`), `1,000,000` libFuzzer runs (`0` faults), `0` external crates | `Apache-2.0 OR MIT` |
| **[`testudo-jmx`](https://github.com/aventine-labs/testudo-jmx)** | Native C++20 | Zero-JVM, drop-in native execution engine for unmodified Apache JMeter (`.jmx`) load plans with 64-byte cache-aligned arenas and saturation-knee detection | `968 KiB` binary, `5.6 MB` vs `183.4 MB` JVM RSS (`-96.9%`), `46.8x` lower `p99`, `0 B/op` hot-path alloc, `20/20` mutants killed | `Apache-2.0` |
| **[`specula-flame`](https://github.com/aventine-labs/specula-flame)** | Native C++20 (`0` deps) | Linux `perf_event_open(2)` PMU hardware-counter profiler, live 8B/64B/128B false-sharing crucible, and zero-JS Red/Blue differential flamegraph PR regression gate + SARIF 2.1.0 | `772 KiB` binary (`libc`+`libm` only), live `hw_perf` PMU + `2.67x` 128B false-sharing speedup, `6/6` `ASan+UBSan`/`-O3` mutants + `5,000` Z3 differential vectors | `Apache-2.0` |
| **[`aegis-sca`](https://github.com/aventine-labs/aegis-sca)** | Native C++20 (`0` deps) | Zero-telemetry local-first OSV + OpenSSF `MAL-*` malware + CISA KEV + FIRST EPSS SHA-256 binary `mmap` SCA scanner (`PyPI`, `npm`, `crates.io`, `Go`, `Packagist`) + SARIF 2.1.0 | `< 10 us` lookup across `21,362` canonical upstream advisories (`12,283` `MAL-*`), `0` external runtime libs | `Apache-2.0` |
| **[`aegiscert`](https://github.com/aventine-labs/aegiscert)** | C++20 + Rocq 9.1.1 | Standalone offline proof verifier for `.acert`, DIMACS+LRAT, VIPR 1.0 MILP, Metamath `.mm`, in-toto DSSE v1.0 Ed25519 attestations, Lean 4 axiom audits, and locked `.aeg.spec` + plain-English spec readback (`v1.2.0`) | `< 1,000`-LOC zero-I/O mathematical TCB, `21/21` axiom-free closed Rocq 9.1.1 theorems verified by `rocq check -o`, `7/7` Lean 4 + `6/6` locked-spec mutants killed | `Apache-2.0` |
| **[`a3-ct`](https://github.com/aventine-labs/a3-ct)** | Native C++20 (`0` deps) | Compiled-binary constant-time crypto verifier auditing emitted x86-64/ARM64 machine code (branches, `div`/`idiv`, indirect jumps, S-box loads) + empirical Welch's t-test (`dudect`) + SARIF 2.1.0 | `832 KiB` binary, `0` external runtime libs, `4/4` GCC & Clang `-O3` CWE-208 crucible, `6/6` `ASan+UBSan` mutants killed | `Apache-2.0` |
| **[`aegis-js`](https://github.com/aventine-labs/aegis-js)** | TypeScript / JS (`0` deps) | Silicon-speed, 64-byte aligned zero-GC flat memory arenas, `SharedArrayBuffer` lock-free rings, and deterministic fixed-point domain types for Node.js & browsers | `118.8M` ops/s (`34.4x` faster than JS objects), `0.00 ms` GC pauses, `0` runtime deps | `Apache-2.0` |
| **[`testudo`](https://github.com/aventine-labs/testudo)** | TypeScript / Multi-Pkg | Zero-dependency testing suite for deterministic financial math, framework-safe typing, in-browser forensics, and load test conversion | Deterministic fixed-point assertions & browser forensics | `Apache-2.0` |
| **[`homebrew-tap`](https://github.com/aventine-labs/homebrew-tap)** | Ruby / Homebrew | Unified Homebrew formulae for Aventine Labs CLI binaries (`brew tap aventine-labs/tap`) | One-command install on macOS & Linux | `Apache-2.0` |

---

### Quick Install via Homebrew

```bash
brew tap aventine-labs/tap
brew install pdf-veil-scan testudo-jmx specula-flame aegis-sca aegiscert a3-ct
```

---

### Security & Responsible Disclosure

We treat parser crashes, verifier soundness bugs, and bypasses as top-priority security issues. Every repository runs SHA-pinned GitHub Actions, sanitizer-hardened tests, and OpenSSF Scorecard. Report vulnerabilities privately via GitHub Security Advisories on the affected repository or email `security@aventinelabs.com`.

---

<p align="center">
  <sub>Aventine Labs LLC &middot; Verified Domain: <a href="https://www.aventinelabs.com">aventinelabs.com</a></sub>
</p>
