---
kind: decision
abstract: Superseded by decisions/sparsedrive-minimal-ood-tracker.md (previous 22-knob GNN-IPDA + optimal-omega* CI + JS-discounted pooling spec).
entities:
- sparsedrive
- instance-bank
- covariance-intersection
- re-edl
- tracking
relations:
  contradicts:
  - decisions/sparsedrive-minimal-ood-tracker
tags:
- tracking
- uncertainty
- architecture
- superseded
tier: semantic
type: Decision
generated:
  by: process:ai-memory/3.6.5
  at: 2026-12-02T15:09:21Z
---
# SparseDrive Parallel Math Filter & 1-Step Unified Track Manager

**Status:** superseded by [[decisions/sparsedrive-minimal-ood-tracker]]

## Context
Stage-1 SparseDrive uncertainty models produce $3\times 3$ center covariance $\Sigma_c$, $3\times 3$ size covariance $\Sigma_s$, $(K+1)$-class Re-EDL beliefs, and point velocity `(VX, VY)` (no velocity uncertainty head). `InstanceBank.cache()` (`detection3d_uncertainty_head.py:451`) and Stage-2 `motion_plan_head.forward()` (`sparsedrive_head.py:57`) execute before `post_process()`, while `decoder.decode()` drops covariance and per-class $\alpha$.

## Decision
1. **Placement & Matching:** Run an ID-keyed Parallel Math Filter + 1-Step Unified Track Manager inside `Sparse4DUncertaintyHead.forward()` immediately before `instance_bank.cache()`. Match all active and coasting tracks jointly in a single cost matrix against gated detections + per-track coast column $\log(1 - P_D r_\tau)$, setting $\text{Score}(\tau, j) = -\infty$ when $d^2 > \tau_{\text{gate}}$. Score terms: $+\log(P_D r_\tau)$, correlation-scaled $3\times 3$ position LLR with $-\frac{1}{2}\ln|S_{\tau j}|$, dimensionless normalized velocity LLR on $v_j - R_t v_\tau$ (fitted on `train`), vacuity-shrunk OOD-neutral foreground class LLR, and continuous calibrated slot-lineage bonus $\log \Pi_{\text{lin}}$ keyed on upstream `instance_bank.instance_id`. Suppress unmatched no-NMS duplicates post-assignment.
2. **Closed-Form Adaptive Optimal-$\omega^*$ CI:** Compute exact eigenvalues of $B A^{-1}$ ($\omega^*=0 \iff \mathrm{tr}(BA^{-1})\le 3$, $\omega^*=1 \iff \mathrm{tr}(AB^{-1})\le 3$, else quadratic root—no Newton loop). Acts as exact Layer-6 pass-through on clean straight driving and physics fallback under OOD blur. Update $v_\tau$ only when $\omega^* < 1$; cap hit existence $r_\tau \le r_{\max} < 1$ (e.g., `0.98`) so miss decay $r(1-P_D)/(1-rP_D)$ never locks at `1.0`.
3. **JS-Discounted Evidential Class Pooling & Lifecycle:** Decay evidence $e = \alpha - \lambda$ on coast / $\omega^*=1$ frames; on $\omega^* < 1$ matches pool via $\kappa_{\text{eff}} = S_{\text{prev}} / (S_{\text{prev}} + S_j)$ discounted by $\exp(-\eta D_{\text{JS}}(\bar{p}_\tau \| \bar{p}_j))$. Use tentative births (`N`-of-`M`), coast-age/$\lambda_{\max}$ caps, coast-age score decay ($r_\tau \gamma_{\text{emit}}^{\text{age}}$) for emission, rank `InstanceBank.cache()` top-600 by $r_\tau$ (tracked) / raw $b_{k^*}$ (untracked) bypassing `cache()`'s built-in `max(0.6*prev, cur)` decay, and freeze `cached_feature` + propagate `cached_anchor` (`VZ=0`) whenever the detection is not used for the box (coasting or $\omega^*=1$).
4. **Data-First Gate:** Run Step 1 eval-only IDS mechanism breakdown (`slot evicted`, `lost duplicate`, `drift`, `swap`, `zombie`) inside `NuScenes3DDataset.evaluate()` and fit parameters ($\sigma_{v,\text{cls}}^2$, $p_{\text{clutter}}(v)$, $c_{\text{corr}}$, $\tau_{\text{gate}}$, $\lambda_c$, $\Pi_{\text{lin}}$) on `train`/held-out calibration split (never reported `val`) before Step 2. Keep Step 3 (Layers 2–6 lineage tie-break, factored existence vs. visibility $P_D$, optional `temp_gnn`-free appearance head) strictly data-gated.

## Consequences
- Preserves Stage-1 Pure Hungarian detection and Stage-2 `InstanceQueue.prepare_motion` compatibility (unique positive Track IDs `>= 0`).
- Rejects plain Kalman filter (overconfident under correlated temporal attention), fixed-$\omega$ CI, greedy cascade matching, and adding a velocity uncertainty head.
- Keeps `.agents/rules/sparsedrive-tracking-invariants.md` lean while preserving the full equation-level spec here.