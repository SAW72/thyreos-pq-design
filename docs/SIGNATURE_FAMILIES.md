# Signature Families

## Why three families

A quantum-safe claim dies in exactly three ways: the algorithm breaks, the algorithm family breaks, or the implementation leaks. Each family in the design addresses one.

### ML-DSA-87 (lattice)

- FIPS 204, Module-LWE based, NIST Category 5.
- Fast verification, moderate size.
- Vulnerable in principle to advances in lattice cryptanalysis (e.g., the late-2025 Anthropic Module-LWE attack, estimated billions of logical qubits — outside practical reach, but a credibility event for structured lattices).
- Primary workhorse for native accounts.

### SLH-DSA (hash-based)

- FIPS 205, SPHINCS+ family. Security rests solely on hash function preimage resistance.
- No algebraic structure to attack. Conservative.
- Large signatures (7,856–49,856 B depending on parameter set).
- Bonsai tuning (Zcash NU8) reduces to ~7,812 B with a 2-million-signature lifetime budget.
- Diversity leg: if lattices break, hash-based verification still holds.

### ECDSA (classical, inbound only)

- 64-byte signatures, universal today.
- Quantum-exposed via Shor's algorithm on the discrete log.
- Never a native Thyreos key. Appears only in migration and hybrid-vault contexts as a transitional or diversity share.

## Parameter selection guidance

- Native accounts: ML-DSA-87 only. Non-negotiable.
- Hybrid vaults: SLH-DSA-SHA2-256s conservative set for maximum margin, or Bonsai-tuned ~8 KB set for density. Decision documented per deployment.
- Do not mix parameter sets within one account's signer families.

## What is explicitly out of scope for native accounts

- Falcon / FN-DSA: compact (666 B at Cat 1) but FIPS 206 unfinished, floating-point signing hard to constant-time, HAWK withdrawn after the Anthropic attack.
- Stateful hash signatures (BIP-360/361): smaller but key-reuse catastrophic; rejected for account keys.
- Pairing-based or SNARK-wrapped signatures on the native path: unnecessary; the chain verifies ML-DSA directly.