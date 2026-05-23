---
name: ml-standard-practices
description: |
  Find how others solve an ML focus problem, filtered to ideas compatible with this user's
  stack (PyTorch + uv + EC2 g4dn + in-browser CPU inference target). Wraps ce-web-researcher
  with a stack-tuned prompt and synthesizes findings into Adopt / Skip / Maybe buckets.
  Use when starting a new model component and you want to know how comparable practitioners
  solved it before writing code. Use when asked to "find standard practices", "how do
  people solve X", or "what's the standard approach".
allowed-tools:
  - Agent
  - Read
  - Write
  - AskUserQuestion
---

# /ml-standard-practices

Surface standard practices for an ML focus problem, filtered against the user's stack.

## Stack signature (this user)
- PyTorch (`pose_model/`), uv-managed Python, EC2 g4dn for training, Mac for dev
- MLflow tracking with `file://` URI; no W&B
- Targets: in-browser CPU / WebGPU inference, real-time latency budget
- Style: from-scratch (R9 in `docs/brainstorms/asl-learning-pilot-requirements.md` permits parametric models but not foundation models without carve-out), test-first, no premature abstractions
- Existing skill chain: `/ce-web-researcher`, `/compound-engineering:ce-framework-docs-researcher`

## Procedure

### 1. Capture the focus problem
If the user didn't state one, ask once:
> "What problem do you want standard practices for? (e.g. 'training a hand keypoint detector', 'designing a sign classifier head', 'preventing detector overfit on small datasets')"

### 2. Dispatch ce-web-researcher
Use the `Agent` tool with `subagent_type: compound-engineering:ce-web-researcher`. Brief should include:
- Focus problem verbatim
- The Stack signature above — agent must filter against this
- Output framing: **Adopt** / **Skip (incompatible)** / **Maybe (needs experiment)**
- Ask explicitly for: citations, common pitfalls, cross-domain analogies

### 3. Synthesize
Write `docs/research/<YYYY-MM-DD>-<topic>-practices.md`:
- Focus problem (verbatim)
- **Adopt** — concrete techniques with citation + where in the repo to apply
- **Skip** — incompatible techniques with one-line reason
- **Maybe** — worth a small experiment; estimated budget
- Next steps: the single action to take first

### 4. Surface conflicts
If a finding conflicts with an existing decision in `docs/ideation/` or `docs/plans/`, flag it. Don't silently override.

## When NOT to use
- Framework-specific docs → `/compound-engineering:ce-framework-docs-researcher`
- Internal/historical context → `/compound-engineering:ce-slack-research`
- Adjacent-field math primitives (not standard practices) → `/ml-advanced-math`
- Raw external research without stack filtering → `/ce-web-researcher` directly
