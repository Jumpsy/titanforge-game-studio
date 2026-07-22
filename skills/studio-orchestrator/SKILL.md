---
name: studio-orchestrator
description: Coordinates the game-dev agent roster for one milestone at a time — assigns file ownership, prevents concurrent-edit collisions, decides what runs in parallel, and tracks milestone state in production/state.json. Use internally from forge-game; do not invoke directly for small edits.
---

# studio-orchestrator

## Rules

1. **One milestone at a time.** Read `GOAL.md` and `production/state.json`
   (create it from `templates/milestone.yaml` if missing) to find the next
   unchecked item.
2. **Spawn 5–12 agents max per milestone**, matched to that milestone's needs
   from `agents/`. Never spawn the full roster speculatively.
3. **No two agents touch the same file in the same fan-out.** Partition work
   by directory/system (e.g. one agent owns `Source/Weapons/`, another owns
   `Content/Environments/`).
4. **Prefer Workflow's `pipeline()` over `parallel()`** unless a stage
   genuinely needs every prior result before continuing (e.g. dedup asset
   candidates before expensive Blender cleanup).
5. **Record every decision** to `production/decisions/` — one short file per
   milestone: what was built, which agents ran, what gates passed/failed.
6. **Update state.json after every milestone**, not mid-milestone, so a
   resumed session has a clean checkpoint.

## Milestone → agent mapping

| Milestone | Agents |
|---|---|
| Concept/GDD | game-designer, narrative-designer, market-researcher (jacobs-foundry) |
| Grey-box level | level-designer, unreal-engineer |
| Core mechanic | gameplay-programmer, unreal-engineer, ai-playtester |
| Asset pass | art-director, technical-artist, visual-asset-foundry pipeline |
| AI/enemies | ai-programmer, unreal-engineer |
| Audio/VFX | audio-director, technical-artist |
| UI/accessibility | ui-ux-designer, fullstack-accessibility-reviewer |
| Performance | performance-engineer |
| QA/automation | qa-lead, ai-playtester |
| Packaging/Steam | release-manager, licence-auditor |

Escalate blockers via `notify-jacob` only for real approval gates (spend,
deploy, destructive ops) — never for "what should I build next".
