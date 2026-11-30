# Graphify-Labs/graphify skill, hooks, installer and hosted MCP

Source: https://github.com/Graphify-Labs/graphify (Apache-2.0 + NOTICE, portions MIT;
v0.9.123, commit `5d962d2da8a9d8f50d632aaa8686d63dcf2450ff`, scouted 2026-11-30) —
`skills/graphify/` (SKILL.md + `references/`), `hooks/hooks.json`, `.claude-plugin/`,
`graphify install`, the hosted MCP at `api.graphify.com`, `graphify/always_on/*.md`.
Not a source in `sources.yaml`; nothing curated.

## Decision

Not curated. Two ideas were adopted with this record: the `validate` warning
for package runners without an exact version, and the advisory-hook budget in
`docs/contributing-capabilities.md`.

## Why

- **Skill:** `SKILL.md` is 51,744 bytes (ADR-0012 limit 20,000) and only works with the
  `graphify` CLI installed user-wide (`uv tool install graphifyy`); it cannot stand alone in a
  project install.
- **Hooks:** `PreToolUse` on Read/Glob/Grep/Bash runs `uvx --from graphifyy[...]==0.9.123
  graphify hook-guard` on every call (downloads the package on first use, 10 s timeout);
  `--strict` denies Read until the graph has been queried. Upstream hook scripts are excluded
  (ADR-0001 D13) and this one is a runtime, not a script.
- **Installer:** `graphify install` writes `~/.claude/skills/graphify/` and
  `~/.claude/CLAUDE.md` by default (`graphify/install.py`); Agent Forge never runs upstream
  installers or writes outside the project.
- **Hosted MCP:** sends the codebase to a SaaS account (`api.graphify.com/mcp`).
- **Always-on blocks:** about 1 KB per turn, meaningful only when the CLI and a built
  `graphify-out/graph.json` exist; never on their own.

## Revisit when

- A project asks for a code graph: a `mcp.graphify` capability for the **local** stdio server
  (`uvx --from graphifyy[mcp]==<exact> graphify-mcp`), `network: required`,
  `runtime_requirements: uv`, applicability limited to large repositories, an equivalent for
  other code-graph servers (e.g. codegraph) so only one is recommended, and the always-on block
  as a section of the same capability. The graph itself is still built by the user.
