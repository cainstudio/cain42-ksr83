# KSR-83 — certified invention and the measured limits of recursive meta-improvement

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

**Overall PARTIAL · Breakthrough NOT ESTABLISHED · External novelty PENDING · Independent reproduction PENDING**

This repository is the sealed KSR-83 record. Every number is computed from
`ksr83/confirm/confirm.jsonl` (raw per-seed lineages) by `ksr83/verify_ksr83_offline.py`,
which needs only the Python standard library.

## Headline results

| objective | verdict | evidence |
|---|---|---|
| autonomous primitive invention | **PASS** | 16/16 seeds admitted an exactly certified out-of-closure primitive |
| new object-level capability | **PASS** | FULL 0.441 vs no-inheritance 0.043 (+0.398, p=3.2e-08) |
| failure-directed invention | **PARTIAL** | vs no-diagnosis +0.435 (p=2.5e-09); vs shuffled memory +0.016 (n.s.) |
| research efficiency | **FAIL** | cost per admitted primitive ratio 1.143 (rule ≤ 0.8) |
| second-order meta-improvement | **FAIL** | headroom +0.0069 < 0.10 over two procedure spaces → preregistered BLOCKED |
| knowledge inheritance | **PASS** | same contrast as capability |
| cross-domain transfer | **FAIL** | S3 far transfer -0.089 vs frozen |
| generational compounding | **FAIL** | late − early -0.225; not better than reset (+0.020) |
| anti-plateau effectiveness | **PARTIAL** | detector + new probe axis implemented; the axis produced no headroom |
| reliability | **PASS** | 16×10 lineages, no seed dropped, exact admission checks |
| independent novelty | **PENDING** | no blinded external judge |
| independent reproduction | **PENDING** | offline record verifier only |

## Verify

```bash
cd ksr83 && python3 -I verify_ksr83_offline.py .
# 22/22 checks passed
```

Integrity: Merkle `68a153f6dae6d6755a848162526758b07088fee85c2649111c9f5385e9a6a0c4` · seal OMEGA-000002016.

Integrity is not scientific truth. Read `ksr83/KSR83_CLAIMS_AND_LIMITATIONS.md` and
`ksr83/KSR83_FAILURES_AND_NULLS.md` before citing anything here.

MIT-licensed code, CC-BY-4.0 evidence.
