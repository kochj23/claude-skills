# Claude Skills

A collection of custom skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## Skills

| Skill | Command | What it does |
|-------|---------|--------------|
| [make-it-rain](skills/make-it-rain/SKILL.md) | `/make-it-rain` | Celebration/hype skill — a short victory lap over what the session accomplished. |
| [post-dev](skills/post-dev/SKILL.md) | `/post-dev` | Post-development quality gate — parallel code review, refactor scan, doc updates, and test verification. |

### `/make-it-rain`

A celebration skill. When you've crushed a coding session, run `/make-it-rain` and Claude will reflect on what was accomplished and hype up the work with a short, punchy victory lap.

![make-it-rain in action](make-it-rain.png)

### `/post-dev`

A post-development quality gate. Spawns four parallel agents to run comprehensive checks before handing code back:

1. **Code Review** - Reviews all new/modified code for bugs, security issues, performance concerns
2. **Refactoring Opportunities** - Scans entire touched files for broader improvements (report only)
3. **Documentation Updates** - Walks up the directory tree checking for stale docs
4. **Test Verification** - Runs relevant test suites and fixes failures

## Installation

Copy the skills you want into your Claude Code skills directory:

```bash
# Copy a single skill
cp -r skills/make-it-rain ~/.claude/skills/

# Copy all skills
cp -r skills/* ~/.claude/skills/
```

## Usage

Once installed, invoke skills by typing their name as a slash command in Claude Code:

```
/make-it-rain
/post-dev
```

## Contributing

New skills are welcome. Each skill lives in its own directory under `skills/`
with a `SKILL.md` file:

```
skills/
  your-skill/SKILL.md
```

`SKILL.md` starts with YAML frontmatter (at minimum a `description`; optionally
`name` and `disable-model-invocation`) followed by the skill instructions in
markdown. See the existing [make-it-rain](skills/make-it-rain/SKILL.md) and
[post-dev](skills/post-dev/SKILL.md) skills for reference.

When adding a skill, please also add a row to the [Skills](#skills) table above
so it stays discoverable.

## License

MIT
