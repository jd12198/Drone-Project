# HANDOFF inbound-001

- From: owner (via planning workstream)
- To: Claude Code session
- Date: 2026-12-27
- Baseline: main @ d62c8581098f6db5ef1bbeef6831958369b718ac
- Revision: r001
- Governing docs: GOVERNANCE.md, PROJECT.md (repo root)

## Objective
Evaluate PX4 SITL as the simulation environment for the aircraft
workstream. Output = a findings note. No code, no changes to existing
files.

## Scope
1. Install/verify PX4 and SITL per current official documentation
   (follow the docs, not any memo).
2. Start the standard multirotor SITL instance; confirm a scripted
   arm / takeoff / hover / land cycle completes, or document the
   blocker.
3. Record: environment (OS, tool versions, install method), what
   worked, friction points, resource requirements, and compatibility
   notes for the target stack (PX4 initially; MAVLink interfaces).
4. Alternatives: one paragraph only; do not evaluate further.

## Baseline inputs (owner supplies exact links before send)
- Platform requirements r002: [link to be supplied by owner]
- First flight plan r002: [link to be supplied by owner]
- Mass and energy budget summary: [link to be supplied by owner]

## Expected output
One findings note committed on the task branch:
docs/sim-spike-findings.md, containing three clearly separated
sections: Verified facts (commands + versions), Proposals,
Unresolved questions. Ends with a chain head line.

## Success criteria
- SITL completes the scripted cycle without manual intervention, OR
  a documented blocker with evidence.
- Findings note separates verified facts from estimates (ESTIMATE
  vs SOURCED convention).
- No changes to main except via PR merged by owner.

## Stop condition
Stop and report if: installation requires paid components, SITL
still fails after two documented fix attempts, or scope grows beyond
evaluation.

Chain head — d62c8581098f6db5ef1bbeef6831958369b718ac
