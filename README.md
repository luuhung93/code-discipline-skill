# code-discipline-skill

A skill for Codex and Antigravity CLI that helps agents understand existing code, make focused changes, and verify behavior.

## Install in Codex

Clone the skill into your user skills directory.

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/luuhung93/code-discipline-skill.git ~/.agents/skills/code-discipline-skill
```

To install it for just one project, put the skill folder under that project's `.agents/skills/` directory. If Codex does not list the skill after installation, restart the session.

## Install in Antigravity CLI

```bash
mkdir -p ~/.gemini/config/skills
git clone https://github.com/luuhung93/code-discipline-skill.git ~/.gemini/config/skills/code-discipline-skill
```

## Use

Both CLIs can select the skill automatically for matching tasks. To call it explicitly, use `$code-discipline-skill` in Codex or `/code-discipline-skill` in the Antigravity CLI prompt.

```text
$code-discipline-skill Fix the dashboard clipping in small windows and verify the affected layout.
```

Keep project-specific naming, architecture, and tool commands in the repository's own instructions. [Read the skill](SKILL.md).

## License

[MIT](LICENSE)
