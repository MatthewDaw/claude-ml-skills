---
name: ml-advanced-math
description: |
  Surface experimental advanced mathematical primitives from adjacent fields (geometric DL,
  functional data analysis, optimal transport, persistent homology, signal processing,
  computational neuroscience, control theory, information geometry) that could compose with
  the current pipeline. Outputs an ideation doc matching the project's existing
  `docs/ideation/` format — ranked survivors with "established technique + your twist"
  framing and explicit prior-art citations. Different from `/ml-standard-practices`: that
  one finds how others solve the same problem; this one finds mathematical machinery from
  elsewhere that could be ported in. Use when designing a new component and wanting
  non-obvious mathematical primitives, not standard ML tricks. Use when asked to "find
  advanced math", "what math could work here", "experimental math ideas", or "ideate math".
allowed-tools:
  - Agent
  - Read
  - Write
  - AskUserQuestion
---

# /ml-advanced-math

Discover advanced mathematical primitives from adjacent fields, ranked by fit to the current pipeline.

## Reference exemplars (READ THESE FIRST)
The user has already produced two canonical examples of this output:
- `docs/ideation/2026-05-21-asl-recognition-math-ideation.md`
- `docs/ideation/2026-05-22-stage2-pose-delta-math-ideation.md`

**Read at least one before writing a new ideation doc.** Match their structure: frontmatter, grounding context, topic axes, ranked survivors with formulas, "already-accepted baseline (do NOT re-propose)" block.

## Adjacent literatures to mine (default set — adapt by topic)
- **Geometric deep learning**: Lie groups, equivariant networks, gauge theory, group convolutions
- **Functional data analysis**: Karcher / Fréchet means, Procrustes, SRC/SRVF, manifold statistics, FDA on curves
- **Optimal transport**: Sinkhorn, Wasserstein gradient flows, sliced OT, unbalanced OT
- **Persistent homology / TDA**: persistence diagrams, Wasserstein on barcodes, Mapper, Reeb graphs
- **Signal processing**: wavelets, multi-resolution analysis, instantaneous frequency, EMD
- **Computational neuroscience**: minimum-jerk, Bayesian binning, motor primitives, basis fields
- **Control theory**: Lyapunov functions, contraction analysis, observability, dynamic movement primitives
- **Information geometry**: Fisher metric, natural gradient, α-divergences, Bregman divergences
- **Random matrix theory**: spectral concentration, RMT-based regularization, Marchenko-Pastur
- **Algebraic topology of data**: sheaves, simplicial neural networks, cellular complexes
- **Riemannian optimization**: retractions, parallel transport, geodesic gradient descent
- **Stochastic processes**: SDEs, score matching, diffusion-based representations

## Procedure

### 1. Capture focus + baseline
Ask once:
> "What's the focus problem the math should attack? And what's the already-accepted baseline I should NOT re-propose?"

If a related ideation doc exists in `docs/ideation/`, read its "already-accepted baseline" section and start the do-not-re-propose list from there.

### 2. Multi-shot survey via ce-web-researcher
Dispatch `Agent` with `subagent_type: compound-engineering:ce-web-researcher`. Brief should include:
- Focus problem (verbatim)
- Already-accepted baseline (explicit do-NOT-re-propose list)
- The adjacent literatures (above) to search
- Requirements per candidate: (a) closed-form or derivable formula, (b) composable with PyTorch autograd, (c) ≥1 published twist or interesting prior application
- Ask for 15+ raw candidates so ranking has signal

### 3. Filter + rank survivors
Score each candidate on:
1. **Derivability**: closed-form > closed-form-with-iterative-step > learned approximation only
2. **Composability**: stateless function > stateful module > full architecture rewrite
3. **Novelty vs ML SOTA**: prior in adjacent field but few ML adoptions = highest score
4. **Fit to pipeline**: can it consume the existing intermediate representations? (Read repo to check.)

Keep top 6–9 survivors.

### 4. Write the ideation doc
Output: `docs/ideation/<YYYY-MM-DD>-<topic>-math-ideation.md`. Mirror the existing exemplar structure:
- Frontmatter: `date`, `topic`, `focus`, `mode: repo-grounded`
- **Grounding context**: subject, use cases, already-accepted baseline (explicit do-NOT-re-propose list), repo grounding (file paths + line refs)
- **Topic axes**: 3–4 organizing axes the survivors slot under
- **Ranked survivors**, each with:
  - Established technique (with arxiv / paper citation)
  - Mathematical formulation (the actual formula, not prose)
  - Your twist (specific to this pipeline)
  - Where it would plug in (file:line of existing pipeline)
  - Test scenarios that would validate it
- **Did not survive**: one-line reason per dropped candidate (useful for next pass)

### 5. Offer to plan
If the user picks a survivor (or set), offer to draft `docs/plans/<YYYY-MM-DD>-<topic>-math-plan.md` matching the harness-plan format.

## Anti-patterns
- Re-proposing anything in the already-accepted-baseline list
- Foundation-model approaches (this user is from-scratch by policy unless R9 carve-out)
- Non-PyTorch infrastructure without explicit carve-out
- Padding with vague ideas — 6 sharp survivors beats 20 fuzzy ones
- Skipping the "where it would plug in" line — without it, the survivor isn't actually composable
