# code-discipline-skill

[![skills.sh](https://skills.sh/b/luuhung93/code-discipline-skill)](https://www.skills.sh/luuhung93/code-discipline-skill/code-discipline-skill)

A skill for Codex, Antigravity CLI, and Claude Code that helps agents understand existing code, make focused changes, and verify behavior.

## Install

The `skills` CLI requires Node.js 22.20 or later. Run this from your project to select the agents you want to install to.

```bash
npx skills add luuhung93/code-discipline-skill
```

To install for your user account across projects, use `-g`. You can select agents explicitly with `-a`.

```bash
npx skills add luuhung93/code-discipline-skill --skill code-discipline-skill -g -a codex antigravity-cli claude-code
```

Keep only the agents you use after `-a`. If your agent does not list the skill after installation, restart it.

## Update

```bash
npx skills update code-discipline-skill -g
```

For a project installation, run the update from the project root with `-p` in place of `-g`.

## Use

All three CLIs can select the skill automatically for matching tasks. To call it explicitly, use `$code-discipline-skill` in Codex or `/code-discipline-skill` in Antigravity CLI and Claude Code.

```text
$code-discipline-skill Fix the dashboard clipping in small windows and verify the affected layout.
```

Keep project-specific naming, architecture, and tool commands in the repository's own instructions. [Read the skill](SKILL.md).

## License

[MIT](LICENSE)
