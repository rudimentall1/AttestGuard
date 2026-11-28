# AttestGuard — Agent Instructions

- Read `README.md`, protocol/contract documentation, threat model, and tests before changing proof verification, underwriting, funding, or liquidity accounting.
- Preserve the boundary: AI may analyze and recommend, but cryptographic proof and deterministic contract policy control funding authorization.
- The advisory structural scan covers discovered TypeScript/JavaScript projects only. Solidity contracts are not scanned.
- Treat diagnostics as review prompts; do not change contract interfaces or proof/funding paths just to silence structural findings.
- Do not add blanket allowlists or use `--update-allow` without a narrowly reviewed and documented exception.
- This is not a smart-contract audit and does not replace Hardhat, Solidity, or adversarial tests.
