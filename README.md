# code-discipline-skill

A skill for Codex, Antigravity CLI, and Claude Code that helps agents understand existing code, make focused changes, and verify behavior.

## Install in Codex

Install it for your user account with Node.js and `npx`:

```bash
npx skills add luuhung93/code-discipline-skill --skill code-discipline-skill -g -a codex
```

To install for one project, run the same command from the project root and omit `-g`. If Codex does not list the skill after installation, restart Codex.

To update a global installation managed by `npx skills`:

```bash
npx skills update code-discipline-skill -g
```

### Manual installation

Clone the skill into your user skills directory.

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/luuhung93/code-discipline-skill.git ~/.agents/skills/code-discipline-skill
```

For a manual project installation, put the skill folder under that project's `.agents/skills/` directory.

## Install in Antigravity CLI

```bash
mkdir -p ~/.gemini/config/skills
git clone https://github.com/luuhung93/code-discipline-skill.git ~/.gemini/config/skills/code-discipline-skill
```

## Install in Claude Code

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/luuhung93/code-discipline-skill.git ~/.claude/skills/code-discipline-skill
```

To install it for just one project, put the skill folder under that project's `.claude/skills/` directory.

## Use

All three CLIs can select the skill automatically for matching tasks. To call it explicitly, use `$code-discipline-skill` in Codex or `/code-discipline-skill` in Antigravity CLI and Claude Code.

```text
$code-discipline-skill Fix the dashboard clipping in small windows and verify the affected layout.
```

Keep project-specific naming, architecture, and tool commands in the repository's own instructions. [Read the skill](SKILL.md).

## License

[MIT](LICENSE)
