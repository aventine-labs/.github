# Aventine Labs Organization Security Policy

## Reporting a Vulnerability

Please report security issues privately rather than opening public GitHub issues:

1. **Preferred:** Use the private **Security -> Report a vulnerability** GitHub Security Advisory workflow on the affected repository.
2. **Email:** `security@aventinelabs.com`

Please include:
- Repository name and version / commit SHA
- Minimal proof-of-concept input (e.g., PDF, `.jmx`, lockfile, proof certificate, or source snippet)
- Compiler/OS details and any sanitizer (`ASan`/`UBSan`) or fuzzer trace

## Response Commitments

- **Acknowledgement:** Within 48 hours.
- **Triage & Fix Plan:** Within 5 business days for Critical/High findings (soundness bypasses, RCE, memory corruption, evasion bypasses).
- **Regression Permanence:** Every confirmed security finding is converted into a permanent fail-closed test/mutant in CI before disclosure.

## Supply-Chain Standards Across `@aventine-labs`

- All GitHub Actions dependencies are pinned to full 40-character commit SHAs.
- Workflows request minimum `contents: read` permissions by default.
- Release artifacts ship with verifiable `SHA256SUMS`.
- OpenSSF Scorecard runs continuously on every public code repository.
