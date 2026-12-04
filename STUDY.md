# e242-ood-selectors-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000182 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T02:00:06Z |
| Merkle root | `41d9274c689f6c09acd3bdedece3fcf99d032508333d960ca54745465f2237e5` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e242-ood-selectors-2026-11-25/`.

## Contents

- `E242_ACCEPTANCE_REGISTRY.json`
- `E242_API_LEDGER.jsonl`
- `E242_FINAL_REPORT.md`
- `E242_LIMITATIONS.md`
- `E242_MANIFEST.json`
- `E242_MODEL_OUTPUTS_COMMITMENT.json`
- `E242_NEXT_RESEARCH_PLAN.md`
- `E242_OMEGA_SEAL.json`
- `E242_PREREGISTRATION.json`
- `E242_PREREGISTRATION_FREEZE.json`
- `E242_PUBLIC_SUMMARY.md`
- `E242_RUN_REPORT.json`
- `E242_SALTS_REVEALED.json`
- `E242_SELECTOR_COMMITMENTS.json`
- `E242_SELECTOR_REPORT.md`
- `E242_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_e242_offline.py`
