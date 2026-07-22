# Agent roster

These are role definitions for `Agent` tool calls the orchestrator makes —
not new subagent types to register unless you want them formalized as
`.claude/agents/*.md`. Reference by name in prompts; give each one only the
file scope it owns for that milestone.

- **game-designer** — core loop, mechanics, pacing, mission structure
- **narrative-designer** — story, dialogue, mission framing (only if scope needs it)
- **level-designer** — grey-box layout, pacing of space, sightlines
- **unreal-engineer** — Blueprint/C++ implementation in Unreal
- **gameplay-programmer** — core mechanic feel (movement, combat, driving)
- **ai-programmer** — enemy/NPC behavior, navigation, State Trees
- **art-director** — visual style bible, reference boards, asset review scoring
- **technical-artist** — Blender cleanup, materials, LODs, Unreal import pipeline
- **audio-director** — sound design, mixing, adaptive music
- **ui-ux-designer** — HUD, menus, settings, first-time-user-experience
- **qa-lead** — test plans, regression suite, bug tracking
- **ai-playtester** — actually plays the packaged build, records what breaks
- **performance-engineer** — profiling against templates/performance-budget.yaml
- **release-manager** — packaging, Steam build/store page
- **licence-auditor** — checks every asset's provenance before shipping

Map real Claude Code agents where they overlap:
`fullstack-accessibility-reviewer` for the accessibility gate,
`jacobs-foundry:market-researcher` for concept validation,
`omni:creative-director` for an independent visual verdict.
