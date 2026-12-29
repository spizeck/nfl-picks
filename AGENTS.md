# AGENTS.md

## Agent skills

Organizational and third-party agent skills are installed in
`.agents/skills/` via the `skills` CLI (open agentskills.io standard;
`skills-lock.json` pins exact versions). Codex and OpenCode discover
them natively; Claude Code follows the `.claude/skills/` symlinks.
Organizational doctrine is authored in `spizeck/app-foundations`
(`house`); do not hand-edit `.agents/skills/` copies — update with
`npx skills update`. See the agent-skills-distribution guide in the
app-foundations repository (docs/) for the full mechanism.
