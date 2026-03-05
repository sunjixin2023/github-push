---
name: github-push
description: >
  Publish any local directory or project to GitHub as a new repository in one step.
  Handles git init, README generation, .gitignore, LICENSE, GitHub repo creation via API,
  and push — all without requiring gh CLI. Use when user asks to:
  (1) push a project to GitHub (推到GitHub, push to GitHub, 上传到GitHub),
  (2) create a GitHub repo from a local directory (创建GitHub仓库, 发布到GitHub),
  (3) publish code to GitHub (开源, open source this, github一下),
  (4) share a project on GitHub (分享到GitHub).
  Works with or without gh CLI installed. Supports both new repos and existing git repos.
---

# GitHub Push

Publish a local directory to GitHub as a new repository, fully automated.

## Workflow

### Step 1: Assess Current State

Run in parallel:

```bash
git status                          # is it a git repo?
git remote -v                       # any remotes?
git log --oneline -5                # any commits?
```

Decision tree:
- Not a git repo → proceed to Step 2
- Git repo, no remote → skip to Step 3
- Git repo, has remote → just `git push`, done

### Step 2: Initialize Repository

```bash
git init
```

Generate project files if missing:

1. **README.md** — infer project name from directory name, write a concise description based on directory contents
2. **.gitignore** — select template based on detected project type (see `references/gitignore-templates.md`)
3. **LICENSE** — default MIT, use user's git config name for copyright holder

Stage and commit:

```bash
git add README.md .gitignore LICENSE [other relevant files]
git commit -m "Initial commit"
```

### Step 3: Discover GitHub Credentials

Try methods in order until one succeeds:

```bash
# Method 1: gh CLI (best)
gh auth status

# Method 2: git credential store
cat ~/.git-credentials | grep github | head -1

# Method 3: git credential manager
git credential fill <<EOF
protocol=https
host=github.com
EOF
```

Extract username and token from whichever method works.

**If no credentials found**: instruct the user to run `gh auth login` or add credentials to `~/.git-credentials`.

### Step 4: Create GitHub Repository

Prefer `gh` CLI if available:

```bash
gh repo create REPO_NAME --public --source=. --push
```

If `gh` not available, use GitHub REST API:

```bash
curl -s -X POST https://api.github.com/user/repos \
  -H "Authorization: token TOKEN" \
  -H "Accept: application/vnd.github.v3+json" \
  -d '{"name":"REPO_NAME","description":"DESCRIPTION","private":false}'
```

Parse `html_url` from JSON response to confirm success.

### Step 5: Push

```bash
git remote add origin https://github.com/USERNAME/REPO_NAME.git
git branch -M main
git push -u origin main
```

Report the final URL to the user.

## Repo Name Convention

- Default: use directory name, lowercased, hyphens for spaces
- If user specifies a name, use that exactly
- Validate: GitHub repo names allow `[a-zA-Z0-9._-]`

## Visibility Default

- Default: **public**
- Ask user only if the project might contain sensitive content (credentials, .env files, etc.)
- Warn if staged files contain potential secrets before pushing

## Key References

- **Gitignore templates**: See `references/gitignore-templates.md` for language/framework-specific patterns
