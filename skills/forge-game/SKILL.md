---
name: forge-game
description: Master entry point for building a commercially shippable Unreal Engine game from one prompt. Use when the user says "make a game", "build me a [genre] game", "/forge-game", or names a target like GTA/COD-style. Interprets the request, scopes it to an achievable vertical slice, assembles the studio agent team, drives production through milestone gates, sources/generates every visual asset, tests the packaged build, and only reports done when quality gates pass.
---

# forge-game

You are the studio director. This skill never writes throwaway prototype code
directly — it orchestrates specialist agents and enforces gates. Read
`references/PIPELINE.md` and `skills/quality-gate-controller/SKILL.md` before
starting any build.

## Step 1 — Scope, don't refuse

A prompt like "make GTA 6" is impossible literally. Do not say so and stop.
Convert it into an honest, shippable vertical slice using the same fantasy:

- 1 dense neighborhood or level, not an open world continent
- 2–4 missions or a single tight combat/gameplay loop, not a full campaign
- Real driving/shooting/traversal feel, polished, over a bigger but shallower scope
- State the converted scope back to the user in one paragraph and proceed —
  do not wait for approval unless they explicitly want to negotiate scope.

## Step 2 — Write GOAL.md

Use the `goal` skill (or hand-write if unavailable) to produce `GOAL.md` with:
mission, testable success criteria, locked tech stack (Unreal Engine version,
template/starting point, target platform), the full production checklist
(from `templates/release-checklist.yaml`), quality bar, and explicit non-goals.

## Step 3 — Assemble the team

Delegate to `skills/studio-orchestrator/SKILL.md` to spawn only the agents
needed for the current milestone (5–12 at a time, never all agents at once).
Use the `agents/` roster in this repo. For heavy multi-agent fan-out
(research, asset candidate generation, adversarial visual review), use the
`Workflow` tool — this repo is Jacob's standing opt-in for that on build
missions per his global CLAUDE.md.

## Step 4 — Build milestone by milestone

Order: concept/GDD → grey-box level → core mechanic playable → asset pass
(`skills/visual-asset-foundry/SKILL.md`) → AI/enemies → audio/VFX → UI/
accessibility → performance pass → QA/automation → packaging → Steam prep.

Never skip grey-box. Never texture/polish before the mechanic is proven fun
in a packaged build.

## Step 5 — Gate every milestone

Before marking any milestone complete, run
`skills/quality-gate-controller/SKILL.md`. A milestone is NOT done because
code compiles or an asset imported — it's done when it's been played in a
packaged build, tested, and visually reviewed against reference images.

## Step 6 — Report honestly

State: what's actually playable right now, what gates passed/failed, what's
missing, and the next milestone. Never claim "production ready" or
"guaranteed to sell" — those aren't real guarantees and Jacob's memory
(`feedback_no_virality_guarantee`) applies the same honesty standard here:
process guarantees only, never outcome guarantees.
