# Hybrid 2-of-3 Vault

Premium tier for high-value accounts. Normal users never pay this cost.

## Structure

Three signer families, two-of-three threshold:

1. secp256k1 ECDSA — 33 B key, 64 B sig
2. ML-DSA-87 — 2,592 B key, 4,627 B sig
3. SLH-DSA-SHA2-256s — 64 B key, 29,792 B sig (or ~8,000 B Bonsai-tuned)

## Registration (two-step, race-free)

**Step 1 — Commitment.** The ECDSA key signs a digest binding all three verifying keys, chain ID, address, and nonce. The earliest commitment in the chain wins. A higher fee does not replace it.

**Step 2 — Reveal.** Valid only when ECDSA and ML-DSA-87 both sign the same bytes under a consent context. SPHINCS+ cannot substitute for either during this window. On success the account is enrolled.

Until enrollment completes, every spend requires the ECDSA + ML-DSA-87 pair.

## Spending policy

- After enrollment: any two of three families.
- All three families may collectively raise to 3-of-3.
- The policy cannot fall back to a single signature under any condition.

## Recovery

- Name one retired family; that family is not an approver.
- A stolen key is replaced by a fresh key of the same family.
- A broken algorithm is not repaired by a new key of that algorithm — it is retired, leaving the two surviving families on 2-of-2.
- No fourth family is defined in this version.

## Composite break-glass mode

One registered key carries both an ML-DSA component and an SLH-DSA component:

- **Compact mode (default):** ML-DSA only. Fast, small.
- **Full mode (governance-activated):** every signature must verify under both components. Triggered if lattice assumptions are publicly questioned.
- **Retroactive verification:** applies only to full-mode spends that already contain the hash-based signature. Compact-mode spends do not sign the hash-based component and carry no hash-based signature to verify retroactively; turning full mode on does not add a hash-based witness to spends already included. A vault that wants retroactive hash-based verification on a spend before full mode activates must sign that spend in full mode.

## Block-space model (947 KB body cap)

| Transaction | Size | Per block |
|-------------|------|----------|
| Pure ML-DSA-87 transfer | ~5 KB | ~129 |
| Hybrid spend (conservative SLH-DSA) | ~34 KB | ~27 |
| Hybrid spend (Bonsai-tuned) | ~13 KB | ~70 |
| Registration reveal | ~37 KB | ~25 |

Both hybrid variants fit the 65 KB HTTP gateway cap. Seed proofs (~190 KB) do not — aggregation or a cap raise is required for path 2 volume.

## Why this is not the default

Pure ML-DSA-87 is sufficient for the security claim and costs 7x less block space. The hybrid tier exists for accounts where the cost of a single-algorithm failure is unacceptable — treasury, custody, bridge reserves.