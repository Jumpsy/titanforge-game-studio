---
name: quality-gate-controller
description: Hard pass/fail gates a game milestone or release candidate must clear before being called done. Use before marking any forge-game milestone complete, and always before claiming a build is "release-ready" or "Steam-ready". Rejects claims that aren't backed by evidence (compiled build, test run, screenshot).
---

# quality-gate-controller

Never mark something done from source code alone. Every gate below requires
**evidence** stored under `production/reports/` or `production/screenshots/`
— a log, a test result file, or a screenshot. No evidence = gate fails.

## Milestone-level gates (run every milestone)

- [ ] Project compiles with zero errors (paste/attach build log)
- [ ] Feature is playable in-editor AND in a packaged Development build
- [ ] No placeholder meshes (default cube/capsule/mannequin/starter material)
      remain visible in the milestone's scope
- [ ] Automated tests exist for the milestone's critical behavior and pass
- [ ] Screenshot captured from actual gameplay camera, not just the editor
      viewport, and visually compared against the art bible reference

## Release-candidate gates (run once, before "done")

1. Concept is original (no uncleared copying of protected IP)
2. Scope matches what GOAL.md actually committed to
3. GDD and technical design agree with what's built
4. Zero build errors, Development AND Shipping configs both package
5. Every mission/core loop is completable start to finish
6. No known blocker/critical bugs in `production/reports/bugs.md`
7. Automated regression suite passes
8. Save/load and progression tested across at least 2 full playthroughs
9. Performance budget met on declared minimum hardware (see
   `templates/performance-budget.yaml`)
10. Controller navigation + accessibility audit passes
    (delegate to `fullstack-accessibility-reviewer` or `omni:accessibility-design`)
11. Clean-machine install test passes on the packaged Shipping build
12. Every shipped asset has a provenance record
    (`templates/asset-provenance.yaml`) with a valid commercial license —
    zero unknown-source assets
13. Steam build + store page requirements complete (if targeting Steam)
14. Final playtest report exists (AI playtester + at minimum a described
    human-equivalent pass) with no unresolved progression blockers

## The central rule

A feature is finished only when it (1) exists, (2) compiles, (3) is playable
in a packaged build, (4) has test coverage, (5) passes regression, (6) meets
performance budget, (7) matches the approved design, (8) has cleared asset
provenance, (9) doesn't break saving/input/accessibility, and (10) has
evidence in the production report.

If even one release-candidate gate fails or is untested: the game is **not**
done. Say so plainly, list what's missing, and route back to the relevant
agent — don't soften it into "mostly ready."
