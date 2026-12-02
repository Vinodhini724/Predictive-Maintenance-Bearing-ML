# Stage 4 — Maintenance Decision Rules

Stage 4 is implemented as a deterministic rule-based decision layer.

## Routing

- Stage 1 aggregates window-level binary predictions per bearing.
- If the unhealthy-window fraction is at least 0.5, the bearing is classified as Unhealthy and routed to Stage 2. A 50/50 tie is conservatively routed as Unhealthy.
- Otherwise, the bearing is classified as Healthy and routed to Stage 3.
- In the integrated implementation, Stage 3 is not run for bearings routed as Unhealthy.

## Healthy branch

Stage 3 computes horizontal and vertical PCA HI values. Each axis median is ranked against its own fixed Paderborn reference distribution. The larger of the two axis-specific percentiles is used as the overall deviation percentile.

| Overall percentile | Label | Reassessment horizon |
|---:|---|---:|
| 0–50 | Low deviation | 720 operating hours |
| >50–80 | Typical deviation | 336 operating hours |
| >80–95 | Elevated deviation | 168 operating hours |
| >95 | High deviation | 24 operating hours |

## Unhealthy branch

Stage 2 fault labels drive the recommendation:
- Outer Race / Inner Race: targeted inspection.
- Combined Fault: high-priority comprehensive inspection.
- Missing/incomplete diagnosis: manual review.

## Limits

These are policy-defined intervals and recommendation rules. They are not learned thresholds, standards, failure-time predictions, or RUL estimates. The project artifacts do not establish measured downtime, cost, or maintenance lead-time improvements.
