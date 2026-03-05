# github-push

> Claude Code Skill for one-step GitHub publishing

## What is this?

A [Claude Code Skill](https://docs.anthropic.com/en/docs/claude-code/skills) that automates publishing any local directory to GitHub as a new repository. Handles the entire workflow:

- **Git init** — initializes a repo if not already one
- **README / .gitignore / LICENSE generation** — auto-detects project type
- **GitHub repo creation** — via `gh` CLI or GitHub REST API (works without `gh` installed)
- **Push** — sets up remote and pushes to `main`

## Installation

```bash
git clone https://github.com/sunjixin2023/github-push.git ~/.claude/skills/github-push
```

Restart Claude Code — the skill will be auto-detected.

## Trigger Keywords

The skill activates when you mention:

| Language | Keywords |
|----------|----------|
| Chinese | 推到GitHub, 上传到GitHub, 创建GitHub仓库, 发布到GitHub, github一下 |
| English | push to GitHub, create GitHub repo, publish to GitHub, open source this |

## File Structure

```
github-push/
├── SKILL.md                         # Main skill definition
├── README.md                        # This file
└── references/
    └── gitignore-templates.md       # Language-specific .gitignore templates
```

## License

MIT
