---
kind: decision
abstract: "Primary temporal baseline in uncertainty_aware_sparsedrive_v3.md: per-slot Kalman information form + conflict inflation and Yager's rule (independence assumed first, dependence measured directly), plus 3-bucket failure triage gated on <35 m."
entities:
- sparsedrive
- kalman-filter
- yager-rule
- re-edl
- tracking
tags:
- tracking
- uncertainty
- architecture
- baseline
pinned: true
tier: semantic
type: Decision
generated:
  by: process:ai-memory/3.6.5
  at: 2026-12-03T19:06:31Z
---
# SparseDrive Kalman + Yager Baseline & 3-Bucket Failure Triage

**Status:** accepted

## Context
Real-world long-horizon SparseDrive evaluations show two dominant temporal failures: (1) class switches on the same object and (2) missed detections of objects already detected in previous frames (blinking/dropouts), alongside physically impossible center/size jumps. Although SparseDrive's `temp_gnn` and cached features correlate consecutive frames, supervisor guidance favors starting with a simple, interpretable independence-assumed baseline (Kalman information form + Yager's rule) and measuring whether correlation actually degrades fused calibration before adopting heavier Covariance Intersection (CI) or Track Manager machinery.

## Decision
1. **Primary Baseline (`uncertainty_aware_sparsedrive_v3.md` §5):** Run a zero-learned-parameter per-slot Correction Filter under stop-gradient after Layer 6:
   - **Predict:** Class discounting ($\gamma = 0.6$, removed mass $\to u$), constant-velocity ego-compensated center prediction ($v_z = 0$) + training-estimated $Q_c$, and size process noise $Q_s$.
   - **Conflict:** Class conflict $C_{\text{cls}} = \sum_{k \neq l} b_k^{(t-1)} b_l^{(t)}$ over all $K+1$ classes (incl. $\varnothing$), and box conflict $C_x = 1 - \exp(-\max(0, d_x^2 - 3)/2)$ for $x \in \{c, s\}$.
   - **Fuse:** Yager's rule for class beliefs/vacuity ($b_k^f = b_k^{(t-1)}b_k^{(t)} + b_k^{(t-1)}u^{(t)} + b_k^{(t)}u^{(t-1)}$, $u^f = u^{(t-1)}u^{(t)} + C_{\text{cls}}$), and Kalman information form ($H = I$) with $(1 + C_x)$ covariance inflation for 3D center and log-size.
   - **Deferred upgrades:** Isolated the optimal-$\omega^*$ CI + Split FG/BG + 1-Step GNN-IPDA Track Manager in `parallel_math_filter_ci_proposal.md` (and minimal 6-knob OOD tracker in `concepts_brief.md`); activate only if baseline diagnostics prove double-counting or cross-slot failures.
2. **3-Bucket Failure Triage & `<35 m` Range Gate (`v3.md` §4):** Stratify all temporal diagnostics by `<20 m`, `20–35 m`, `>35 m` and gate upgrades on `<35 m` (3.0 s ego planning horizon; far detections add noise).
   - **Handle now:** long-horizon class switches, missed detections / blinking (incl. Stage-2 `InstanceQueue` wipeouts), center/size jumps, and uncertainty inconsistency (tiny $\Sigma_c$ jumps, occlusion $\to b_\varnothing$ absorption, untrained FP $\Sigma_c$).
   - **Measure first (`<35 m`):** 1-frame hallucinations/ghosts, 180° yaw flips & velocity spikes, fresh-query ID takeover, prior–raw error correlation & fused vs. raw calibration (`ECE`, `NLL`, `cov95`).
   - **Deprioritized / held:** raw 256-d feature smoothing (recompute `anchor_embed` from filtered boxes at eval), same-class ID switches, `>35 m` far detections, full long-term occlusion (dataset-bound); no-NMS duplicates held for later.
3. **Stage-2 Eval Wiring:** At eval, recompute `anchor_embed` from filtered boxes (`motion_planning_head.py:219`) and feed fused $b_{k^*}^f$ into top-50 selection and `InstanceQueue.cache_motion` (`instance_queue.py:204-208`) so 1-frame blinks do not wipe motion history.

## Consequences
- Establishes an interpretable, parameter-free baseline aligned with supervisor expectations before introducing CI or cross-slot track management.
- Keeps `.agents/rules/sparsedrive-tracking-invariants.md` lean while documenting exact `<35 m` upgrade triggers and Stage-2 blink-protection contracts.
