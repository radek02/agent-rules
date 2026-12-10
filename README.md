# claude-rules

Personal Claude Code plugin. Its SessionStart hook prints `RULES.md` into every session.
Edit `RULES.md` to change the rules everywhere.

- Local: `/plugin marketplace add radek02/claude-rules`, then `/plugin install my-rules@claude-rules`
- Cloud (claude.ai/code): add this plugin to your claude.ai account
- GitHub Actions (`anthropics/claude-code-action@v1`):
  ```yaml
  with:
    plugin_marketplaces: https://github.com/radek02/claude-rules.git
    plugins: my-rules@claude-rules
  ```
