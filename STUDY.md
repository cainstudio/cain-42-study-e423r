# e423r-ranking-reliability-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The ranking is reliable; the winner is not.

| | |
|---|---|
| OMEGA seal | OMEGA-000000585 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T15:27:59Z |
| Merkle root | `407c15d25732837340af5842afb383d3bad92d344bf48905aa3891dd977707e4` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 24 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e423r-ranking-reliability-2026-11-27/`.

## Contents

- `E419M_ANALYSIS.json`
- `E419M_DEVIATIONS.json`
- `E419M_EXPLORATORY.json`
- `E419M_EXTERNAL_REVIEW_STATUS.json`
- `E419M_FINAL_REPORT.md`
- `E419M_LIMITATIONS.md`
- `E419M_MANIFEST.json`
- `E419M_MEMORY.json`
- `E419M_NEXT_PLAN.md`
- `E419M_OMEGA_SEAL.json`
- `E419M_PREREGISTRATION.json`
- `E419M_PREREGISTRATION_FREEZE.json`
- `E419M_PUBKEY.pem`
- `E419M_PUBLIC_SUMMARY.md`
- `E419M_ROWS.json`
- `E419M_RUN_REPORT.json`
- `E419M_SALTS.json`
- `E419M_SALTS_COMMITMENT.json`
- `E419M_V1_DIAGNOSTIC.json`
- `E423R_DESIGNATION.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_e419m_offline.py`
