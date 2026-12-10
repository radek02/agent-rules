# claude-rules

Personal Claude Code plugin. Its SessionStart hook prints `RULES.md` into every session.
A UserPromptSubmit hook re-injects a one-line style reminder on every prompt, against drift in long sessions.
A SubagentStart hook gives each subagent `RULES.md` (needs `jq`).
Edit `RULES.md` to change the rules everywhere.

- Local: `/plugin marketplace add radek02/claude-rules`, then `/plugin install my-rules@claude-rules`
- Cloud (claude.ai/code): add this plugin to your claude.ai account
- GitHub Actions (`anthropics/claude-code-action@v1`):
  ```yaml
  with:
    plugin_marketplaces: https://github.com/radek02/claude-rules.git
    plugins: my-rules@claude-rules
  ```

## Upstream tracking

`RULES.md`'s communication style is adapted from caveman's `skills/ultracave/SKILL.md`.
`upstream/ultracave-SKILL.md` (+ `.sha`) is the copy it was adapted from.
`.github/workflows/upstream-check.yaml` runs monthly and opens an issue with the diff if upstream changed.
To accept: port wanted changes into `RULES.md`, then replace the baseline file and its `.sha`.
