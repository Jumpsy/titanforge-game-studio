# TitanForge — one-prompt game studio skill

A Claude Code skill for building commercially shippable Unreal Engine games,
with real quality gates and a visual asset pipeline that searches licensed
libraries first and generates (Hyper3D/Blender) only when nothing suitable
exists — instead of relying on Claude's raw, usually-bad, primitive-shape
Unreal output.

## Install as a Claude Code skill/plugin

```
ln -s ~/titanforge-game-studio ~/.claude/skills/titanforge-game-studio
```

or add it as a plugin marketplace entry if you want `commands/forge-game.md`
available as `/forge-game`.

## Layout

- `skills/forge-game/` — master orchestrating skill, the one you invoke
- `skills/studio-orchestrator/` — milestone/agent coordination rules
- `skills/quality-gate-controller/` — hard pass/fail gates, evidence-based
- `skills/visual-asset-foundry/` — search → generate → clean → import →
  screenshot-review → provenance pipeline for every visible asset
- `agents/` — role roster the orchestrator delegates to
- `templates/` — YAML schemas for state, budgets, checklists, provenance
- `references/PIPELINE.md` — what has to actually be installed for this to
  work (Unreal MCP plugin, BlenderMCP), and the honest limits

## Before your first `/forge-game`

Read `references/PIPELINE.md`. This skill assumes Unreal Engine + the Epic
MCP plugin + BlenderMCP are already running — it won't fabricate that
they're connected if they aren't.
