---
kind: decision
abstract: Minimal 6-knob, zero-offline-table closed-loop OOD temporal filter replacing the 22-knob GNN-IPDA + optimal-omega* CI + Split FG/BG + Section 4.2 Sure/Unsure design.
entities:
- sparsedrive
- tracking
- re-edl
- covariance-intersection
- ood
tags:
- tracking
- uncertainty
- architecture
- ood
pinned: true
tier: semantic
type: Decision
generated:
  by: process:ai-memory/3.6.5
  at: 2026-12-02T15:08:58Z
---
# Minimal OOD Closed-Loop Temporal Filter & Track Manager

**Status:** accepted

## Context
Stage-1 SparseDrive uncertainty models produce $3\times 3$ center covariance $\Sigma_c$, $3\times 3$ size covariance $\Sigma_s$, $(K+1)$-class Re-EDL beliefs/vacuity ($b, u$), and 2D horizontal point velocity `(VX, VY)` (no velocity uncertainty head). In real-world OOD closed-loop driving (`nuScenes-C`, zero-shot `FZI-AURA`), five failure modes occur simultaneously: hallucinations (phantom braking), jumping centers/sizes (`exp(log_size)` blowups), flickering dropouts, ID switches/duplicate stealing, and split-class confidence drops below Stage 2's `0.5` cutoff. The previous 22-knob GNN-IPDA + eigenvalue CI + Split FG/BG design relied on 7 nuScenes-fitted tables that break under domain shift, inflated the spatial gate to 5–6 m via $u\,\Sigma_{\text{prior}}$, and suppressed coasted tracks from planning.

## Decision
Replace Sections 4.2 and 5 of `uncertainty_aware_sparsedrive_v3.md` with a **6-knob, zero-offline-table, zero-learned-parameter** inference filter that stays strictly read-only on the 600-slot `InstanceBank` and reads raw 900-slot Layer-6 outputs (`600` cached + `300` fresh) directly:

1. **Predict ($t-k \to t$):** Project directly from the track's frozen last-matched posterior $(m_\tau^{(t-k\mid t-k)}, P_{c,\tau}^{(t-k\mid t-k)})$ with total elapsed time $T$: $P_{c,\tau}^{(t)} = R_{t-k\to t} P_{c,\tau}^{(t-k\mid t-k)} R_{t-k\to t}^\top + T^2 \sigma_v^2\,\mathrm{diag}(1,1,0.1)$ (`VZ=0`, $\sigma_v = 1.5\text{ m/s}$), rotating velocity $v_\tau$ and yaw $\psi_\tau$ into frame $t$.
2. **Match (Confirmed-First 2-Stage ByteTrack Cascade):** Compute total foreground belief $B_{\text{fg},j} = \sum_{k=1}^K b_{j,k}$ and **uninflated** $S_{c,\tau j} = P_{c,\tau}^{(t)} + \Sigma_{c,j}^{(t)}$ (never put $u\,\Sigma_{\text{prior}}$ in the spatial gate). Hard gate on center only ($d_c^2 \le 11.34$ and horizontal $\le d_{\max} = 3.5\text{ m}$). Soft Hungarian cost combines center and size: $(d_c^2 + \ln|S_c|) + (d_s^2 + \ln|S_s|)$. Match confirmed tracks Pass 1 ($B_{\text{fg}} \ge \theta_{\text{high}} = 0.30$) $\to$ confirmed Pass 2 ($B_{\text{fg}} \ge \theta_{\text{low}} = 0.10$) $\to$ tentative tracks on leftovers ($B_{\text{fg}} \ge \theta_{\text{low}}$).
3. **Update Matched Tracks:** 1-line Trace-CI for center ($\omega_c = \mathrm{tr}(\Sigma_c)/(\mathrm{tr}(P_c)+\mathrm{tr}(\Sigma_c))$), blending rotated $v$ and $(\sin\psi,\cos\psi)$ with $\omega_c$; $\Sigma_s$ Mahalanobis spike veto ($d_s^2 > 11.34$) + Trace-CI for rigid size ($+0.01\,I_3$ floor); vacuity-neutral belief EMA ($\beta = (1-u_j)/((1-u_\tau)+(1-u_j)+10^{-6})$); pass 256-d query features straight through unchanged (never averaged; last-seen feature reused only while coasting).
4. **Lifecycle & Two Streams:** Drop unmatched boxes overlapping live tracks (`3D IoU > 0.1`), then run intra-birth greedy `3D IoU > 0.1` NMS sorted by $B_{\text{fg}}$ for $B_{\text{fg}} \ge \theta_{\text{high}}$. Tentative tracks confirm at `>= 2` frames spanning `>= 0.5 s` and survive misses up to `0.5 s` (2 Hz & 10 Hz safe). Confirmed tracks coast up to $T_{\max} = 2.0\text{ s}$ with $\gamma_{\text{miss}}^{\Delta t/0.5}$ ($\gamma_{\text{miss}}=0.5$) foreground belief decay. Emit **Eval Stream** (matched confirmed only, score $B_{\text{fg}}$, offline birth backfill) and **Planner Stream** (confirmed including coasted behind an A/B toggle, with $B_{\text{fg}}$ and $P_c + P_s$ collision margins).

## Consequences
- Eliminates all 7 nuScenes-fitted tables, GNN-IPDA, 3D eigendecomposition CI, Split FG/BG JS-divergence, and the Section 4.2 Sure/Unsure rubric (~75% reduction in math/knobs).
- Verified codebase contracts: `det_head.forward()` exposes raw 900-slot tensors before `uncertainty_decoder.py` truncates/drops `b_bg`; tracker must cache its own previous ego pose/timestamp (since `InstanceBank.cache()` overwrites `bank.metas`); `anchor_projection` subtracts `vel*dt` (pass `-dt`, zero `VZ`); Stage-2 `motion/decoder.py:161,258` and `instance_queue.py:204` call `.sigmoid().max(-1)` over all columns and cut at `0.5`.
- Honest inference-only limits: cannot fix persistent multi-frame OOD hallucinations, systematic depth bias, tiny-$\Sigma_c$ sure jumps inside the gate, or $\varnothing$-absorbed OOD obstacles.
- Rejected alternatives: GNN-IPDA (domain-shift brittle), eigenvalue CI (unneeded solver), $u\,\Sigma_{\text{prior}}$ in spatial gate (5–6 m radius under OOD), raw pass-through in closed loop (fails size/center spikes & flicker), single-class $b_{k^*}$ cutoff (drops split-class cars), and Section 4.2 Sure/Unsure rubric.