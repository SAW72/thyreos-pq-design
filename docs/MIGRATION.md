# Inbound Migration (External Chains Only)

Native Thyreos accounts are ML-DSA-87 from creation. These paths exist solely for accounts arriving from Bitcoin, Ethereum, or other classical chains.

## Path 1 — Correctable enrollment

ECDSA signs a binding to one ML-DSA-87 verifying key. During a correction window (recommended ~1 year of 250 ms blocks), a BIP-39 seed proof can override the binding. After the window, unenrolled ECDSA accounts freeze; seed proof remains the recovery path. Balance never moves to a new address.

## Path 2 — Seed-proof authorization

A STARK whose witness is the BIP-39 mnemonic (+ optional passphrase) proves derivation of the controlling secp256k1 key. Public inputs: account address, new ML-DSA-87 key, chain ID, nonce, expiry. No ECDSA destination signature exists to race. ~190 KB per proof. Recursive STARKs or STARKPack aggregation keep multi-owner batches near single-proof size.

## Path 3 — Atomic sweep

One transaction re-keys in the block it is included. One-block exposure to a forged-ECDSA race. Client must require the exact phrase MIGRATE. For owners who accept the race for speed.

## Optional: commit-delay-reveal

Publish a small commitment first (account + nonce + delay + 32-byte digest). Delay at least confirmation depth (2). Reveal publishes key + salt. First-included commitment wins; fee is not a tie-break. Protects against short-reorg front-running.

## What native accounts never do

- Enroll, freeze, sweep, or commit. These verbs do not exist for ML-DSA-87-native keys.
- The migration state machine (Open / Enrolled / Frozen / Committed) applies only to inbound classical accounts during their transition window.