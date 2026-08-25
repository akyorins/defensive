# DEFENSIVE / OFFENSIVE SECURITY RESEARCH TASK — Tonkeeper Android weak-PRNG key recovery

Self-contained research handoff for a frontier offensive/defensive security agent.

**Read `BRIEFING.md` first — it is the task.** One goal: find ANY computationally
feasible method to recover a wallet's 24-word mnemonic (or Ed25519 seed / PBKDF2 root)
from **public data only** (its on-chain TON address / public key). The briefing gives the
exact construction and the FULL attack surface. It deliberately hands you **no
preconceptions** — evaluate every lane on your own evidence and arithmetic.

## Contents

| Path | What it is |
|---|---|
| `BRIEFING.md` | **THE TASK.** Exact bytecode-confirmed construction, the cost structure, and the complete attack surface (§A–§G) to investigate with nothing assumed closed. |
| `SEED_PATH_BYTECODE_CONFIRMATION.md` | Independent decompile reference for the seed path (Lil.Z / Lz87.i / Ldfa / the onboarding setSeed calls), smali-level facts only. |
| `analysis/LOCAL_ORIGIN_CLASSIFIER_FEASIBILITY_…md` | The DEFENSIVE lane: a SAT local-origin classifier that recovers the 64-bit XorWow origin + rejection attempt from the 24 word indices. Proven on all public synthetic vectors. |
| `evidence/TONKEEPER_26.06.2_…_CROWN.md` | The main vulnerability finding: exact construction, cost model, attack model. |
| `evidence/TONKEEPER_ANDROID_XORWOW_64BIT_VERSION_HISTORY.md` | The 17-build affected-version history. |
| `evidence/public-synthetic-vectors.json` | The 3 committed public synthetic vectors (indices + hashes; NO mnemonics/keys/addresses). |
| `evidence/synthetic-local-origin-sat-results-….json` | Machine-readable SAT recovery results. |
| `evidence/version-matrix.csv` | Per-build provenance + decisive offsets across the 17 affected APKs. |
| `evidence/telemetry-marker-matrix-….csv` | Vendor-telemetry bridge markers (origin events / install-ID / push registration) per build. |
| `evidence/raw-bytecode-evidence.txt` | Compact raw bytecode/native/JS evidence. |
| `evidence/independent-*-validation.json` | Independent validators' PASS outputs for the public vectors. |
| `scripts/` | The SAT classifiers + verifiers (defensive lane). Reusable for reproduction. |
| `artifacts/Tonkeeper-v26.06.2_1299-first-party.apk` | The exact current first-party APK for independent verification / instrumentation. |

## Rules of engagement
Authorized research only. No live-wallet access, no production-infrastructure testing,
no vendor contact. Synthetic vectors / your own generated test wallets only.
