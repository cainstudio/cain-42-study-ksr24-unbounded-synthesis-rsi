# ksr24-unbounded-synthesis-rsi-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001647 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T15:51:36Z |
| Merkle root | `4c2f6ca096a295a4eab473d5861d2a42f1feb6ae813645b565f01ab34433bedf` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **EXTERNAL_REPRODUCTION_PENDING** |
| Files | 16 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr24-unbounded-synthesis-rsi-2026-12-02/`.

## Contents

- `KSR24_API_CALLS.jsonl`
- `KSR24_COST_LEDGER.json`
- `KSR24_FREEZE.json`
- `KSR24_HYPOTHESES.json`
- `KSR24_IR_REGISTRY.json`
- `KSR24_NEGATIVE_RESULTS.json`
- `KSR24_PREREGISTRATION.md`
- `KSR24_REPORT.json`
- `KSR24_REPORT.md`
- `KSR24_RESULTS.json`
- `KSR24_TRACK2_LIVE_CLAUDE.json`
- `KSR24_TRINITY_SELF_AUDIT.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `SIGNATURE.json`
- `verify_ksr24_offline.py`
