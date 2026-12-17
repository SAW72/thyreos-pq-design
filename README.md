# Thyreos Chain — Post-Quantum Design

Thyreos Chain is a layer-1 blockchain designed to be quantum-safe from genesis. No classical signature scheme has ever been a native account key on this chain.

## Core principle

ML-DSA-87 (FIPS 204, NIST Category 5) is the only key type that can register a native account. ECDSA, Ed25519, and RSA are excluded at the admission layer — not deprecated later, never admitted.

## Signature primitives

| Scheme | Role | Public key | Signature |
|--------|------|-----------|-----------|
| ML-DSA-87 | Primary native key | 2,592 B | 4,627 B |
| SLH-DSA-SHA2-256s | Diversity leg (hybrid vaults) | 64 B | 29,792 B (conservative) / ~8,000 B (Bonsai-tuned) |
| secp256k1 ECDSA | Migration inbound only | 33 B | 64 B |

## Hybrid 2-of-3 vault (premium tier)

High-value accounts may opt in to a three-family vault: ECDSA + ML-DSA-87 + SLH-DSA. Spending requires any two of three families. One broken algorithm is one share — it cannot alone authorize a spend.

- **Registration:** ECDSA commits a digest of all three verifying keys first (earliest commitment wins, fee is not a tie-break). Then ECDSA + ML-DSA-87 must both sign the reveal. Until enrollment completes, every spend requires that same pair.
- **After enrollment:** any two of three. All three may raise to 3-of-3. It cannot fall back to a single signature.
- **Recovery:** a retired family is not an approver. A stolen key is replaced by a fresh key of the same family. A broken algorithm is retired, not patched with a new key of the same algorithm.
- **Composite break-glass mode:** one registered key carries both ML-DSA and SLH-DSA components. Compact mode (ML-DSA only) by default. Governance can flip to full dual-verify mode if lattice assumptions are questioned, with retroactive verification under the hash-based leg.

## Migration paths (inbound from external chains)

For accounts arriving from Bitcoin or Ethereum, three paths are specified:

1. **Correctable enrollment** — ECDSA binds a successor ML-DSA-87 key; correctable by seed proof during a window, then frozen.
2. **Seed-proof authorization** — a STARK whose witness is the BIP-39 mnemonic proves key ownership without exposing an ECDSA destination signature. ~190 KB per proof; aggregation (recursive STARKs / STARKPack) keeps density near a single proof.
3. **Atomic sweep** — one transaction re-keys the account in the block it is included. One-block race window; client-side MIGRATE confirmation required.

An optional commit-delay-reveal layer protects against fee-priority front-running.

Native accounts never use these paths. They are inbound bridges only.

## Block density

- Block body cap: 947,092 bytes. HTTP gateway body cap: 65,536 bytes.
- Pure ML-DSA-87 transfer: ~5 KB → ~129 per block.
- Hybrid enrolled spend (conservative SLH-DSA): ~34 KB → ~27 per block.
- Hybrid enrolled spend (Bonsai-tuned SLH-DSA): ~13 KB → ~70 per block.
- Registration reveal: ~37 KB → ~25 per block.
- Seed-proof (single): ~190 KB → ~4 per block; does not fit the current HTTP cap without a later raise.

Proven on testnet: 56 post-quantum transfers per block under heavy load, depth-two finality median ~829 ms.

## Side-channel policy

Signing happens server-side or in audited hardware only. Constant-time NTT and branchless rejection sampling are implementation requirements. Hedged signing is used in preference to deterministic.

## Status

- Public testnet live with ML-DSA-87-only admission.
- Design docs: hybrid multisig, migration paths, composite break-glass governance.
- Full node and wallet implementations are in private repositories pending the public design review.

## Contact

- X: @thecryptostewrd
- Demo: thyreos-chain.apps.grok.bot
- Testnet: testnet.thyreos.dev