# Gitignore Templates by Project Type

## Detection → Template Mapping

Detect project type from files in directory, apply the matching template.

| Detection File | Project Type | Template |
|---|---|---|
| `package.json` | Node.js | node |
| `requirements.txt` / `setup.py` / `pyproject.toml` | Python | python |
| `Cargo.toml` | Rust | rust |
| `go.mod` | Go | go |
| `pom.xml` / `build.gradle` | Java | java |
| `*.sln` / `*.csproj` | .NET | dotnet |
| `SKILL.md` | Claude Skill | skill |
| None matched | Generic | generic |

## Templates

### Generic (always include)

```gitignore
# OS files
.DS_Store
Thumbs.db
desktop.ini

# Editor files
*.swp
*.swo
*~
.vscode/
.idea/
*.sublime-*
```

### Node.js

```gitignore
node_modules/
dist/
build/
.env
.env.local
*.log
npm-debug.log*
coverage/
.next/
.nuxt/
```

### Python

```gitignore
__pycache__/
*.py[cod]
*$py.class
*.egg-info/
dist/
build/
.env
.venv/
venv/
env/
*.egg
.pytest_cache/
.mypy_cache/
htmlcov/
.coverage
```

### Rust

```gitignore
target/
Cargo.lock
**/*.rs.bk
```

### Go

```gitignore
bin/
vendor/
*.exe
*.test
*.out
```

### Java

```gitignore
target/
*.class
*.jar
*.war
*.ear
.gradle/
build/
.settings/
.classpath
.project
```

### .NET

```gitignore
bin/
obj/
*.user
*.suo
.vs/
packages/
*.nupkg
```

### Claude Skill

```gitignore
*.skill
.DS_Store
Thumbs.db
.vscode/
.idea/
```

## Merge Rule

Always combine Generic + detected type. Deduplicate entries.
