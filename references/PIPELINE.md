# Dependencies to install for this to actually work

This skill orchestrates Unreal Engine + Blender production. It cannot touch
those tools without:

1. **Unreal Engine 5.8**, `ModelContextProtocol` + `AllToolsets` plugins
   enabled, `ModelContextProtocol.StartServer` run in the Unreal console.
2. **EpicGames/unreal-engine-skills-for-claude-code-plugin** — clone it,
   add as a Claude Code plugin marketplace, install it. This gives Claude
   the actual `unreal-mcp` tools to control the editor.
3. **BlenderMCP** (`ahujasid/blender-mcp`) — already reflected in this
   session's tool list as `mcp__blender__*`. Confirm Blender is running with
   the MCP addon active before a build session starts.
4. Optional but recommended: `quodsoler/unreal-engine-skills` (27 skills on
   Unreal C++ systems, source-checked APIs) via
   `npx skills add quodsoler/unreal-engine-skills`, and Meshy
   (`npx skills add meshy-dev/meshy-3d-agent`) if you want a second
   generation backend besides Hyper3D/Blender.

None of this repo's skills fabricate access to tools that aren't installed —
if `mcp__blender__*` or Unreal MCP tools aren't reachable, say so and give
the install steps above instead of pretending the build happened.

# Honest limits

- This does not guarantee a "perfect" or commercially successful game every
  time. It guarantees a *process*: nothing gets called done without passing
  real gates against a packaged, tested build.
- It cannot bypass Steam's human review, cannot guarantee Steam approval,
  and cannot spend money (asset purchases, Steam fees) without your explicit
  approval — see `quality-gate-controller` gate 13 and the approval rules in
  global CLAUDE.md.
- Scope control matters more than agent count. A tight, polished vertical
  slice beats a huge, shallow, broken open world every time.
