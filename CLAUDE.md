# CLAUDE.md — AI Assistant Guide for myreposit

This file provides context for AI assistants (Claude Code and others) working in this repository.

---

## Repository Overview

**Name:** myreposit
**Purpose:** A legacy DevOps repository demonstrating traditional Java/Tomcat deployment and PHP/CakePHP CI testing patterns from 2015–2016.
**Owner:** devopsvijay
**Type:** Historical/educational DevOps reference — not an active production codebase.

---

## Repository Structure

```
myreposit/
├── CLAUDE.md          # This file — AI assistant guide
├── README.md          # Minimal project description (2 lines)
├── chandproject       # Apache Ant build.xml for Java/Tomcat deployment
├── chandproject2      # Sample HTML page for the "Hello World" web app
├── cake               # Shell script: CakePHP Jenkins CI pipeline
└── vijaytest          # Developer notes / repository test file
```

### File Descriptions

| File | Language | Purpose |
|------|----------|---------|
| `chandproject` | XML (Ant) | Builds and packages a Java servlet WAR file for Tomcat 7 |
| `chandproject2` | HTML | Static home page linking to JSP and Servlet endpoints |
| `cake` | Shell | CI pipeline: copies config, installs Composer deps, runs CakePHP tests |
| `vijaytest` | Plain text | Developer scratch notes |
| `README.md` | Markdown | Bare-bones repo description |

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Build | Apache Ant |
| Runtime | Apache Tomcat 7 (`/opt/apps/tomcat7`) |
| Language | Java (Servlets/JSP) |
| PHP Framework | CakePHP (tested via Jenkins) |
| Dependency Mgmt | Composer (`composer.phar`) |
| CI Server | Jenkins |

No containerization, no modern package manager, no IaC tooling.

---

## Build System

The primary build file is `chandproject` (an Ant `build.xml`).

### Ant Build Targets

| Target | Description |
|--------|-------------|
| `help` *(default)* | Prints available targets |
| `all` | Full build: clean → compile → dist |
| `clean` | Deletes `work/` and `dist/` directories |
| `prepare` | Creates directories, copies static web files |
| `compile` | Compiles Java source (`src/`) into `work/WEB-INF/classes/` |
| `dist` | Packages compiled app into `dist/helloWorld-0.1-dev.war` |

### Key Build Properties

```xml
app.name    = helloWorld
app.version = 0.1-dev
tomcat.home = /opt/apps/tomcat7
src.dir     = ${basedir}/src
web.dir     = ${basedir}/web
work.dir    = ${basedir}/work
dist.dir    = ${basedir}/dist
```

### Running the Build

```bash
# Full build (requires Apache Ant and Tomcat 7 installed)
ant -f chandproject all

# Clean only
ant -f chandproject clean

# Compile only
ant -f chandproject compile
```

The build requires `servlet-api.jar` from Tomcat's `lib/` directory on the classpath.

---

## Testing

### CakePHP Tests (via `cake` script)

The `cake` shell script runs the full PHP test suite inside a Jenkins workspace:

```bash
# What the script does:
cd /var/lib/jenkins/jobs/projectname/workspace/app
cp /var/www/projectname/app/Config/database.php Config/
mkdir -p tmp && chmod -R 777 tmp && rm -R tmp/*
cp /var/www/projectname/app/composer.phar ./
php composer.phar update
Console/cake test app AllApp --stderr
```

**Steps:**
1. Switch to Jenkins job workspace
2. Copy database configuration from a shared location
3. Reset the CakePHP `tmp/` directory
4. Install/update PHP dependencies via Composer
5. Run all app tests: `Console/cake test app AllApp --stderr`

There are no test files directly in this repository. Tests live in an external Jenkins workspace.

---

## CI/CD

- **CI Server:** Jenkins
- **Job name:** `projectname`
- **Workspace:** `/var/lib/jenkins/jobs/projectname/workspace/app`
- **Trigger:** Manual or Git push (configuration not stored in this repo)
- **No GitHub Actions, GitLab CI, or any YAML-based CI pipelines exist.**

---

## Configuration Management

Database and app configuration is managed externally:

- `database.php` is copied from `/var/www/projectname/app/Config/database.php` at build time — it is **not committed to this repository**.
- No `.env` files, no secrets management tooling.

Do **not** commit sensitive configuration (credentials, database URLs) to this repository.

---

## Web Application Endpoints

Defined in `chandproject2` (HTML):

| Path | Type | Description |
|------|------|-------------|
| `/hello.jsp` | JSP | JSP "Hello World" page |
| `/hello` | Servlet | Java Servlet endpoint |

---

## Git Conventions

### Branches

- `master` — stable/main branch
- `claude/*` — branches used by Claude Code for automated tasks

### Commit History

All original commits are from 2015–2016. Commit messages in this repo have been brief and informal (e.g., "add", "changes are made to the file", "Important Update").

For new work, prefer descriptive commit messages:
```
<type>: <short summary>

<optional body explaining why, not what>
```

Types: `feat`, `fix`, `docs`, `chore`, `refactor`

### No Active Git Hooks

All hooks in `.git/hooks/` are `.sample` files — none are active. No pre-commit, pre-push, or commit-msg enforcement.

---

## Development Notes for AI Assistants

1. **This is a legacy repository.** Do not expect modern tooling (no `npm`, no `pip`, no Docker). Adjust suggestions accordingly.

2. **No linters or formatters are configured.** There is no ESLint, Prettier, Black, or similar tooling. Do not add linting config unless explicitly requested.

3. **External dependencies.** The build assumes Tomcat 7 is installed at `/opt/apps/tomcat7`. The PHP pipeline assumes Jenkins, a shared `database.php`, and a `composer.phar` at fixed paths. These are not present in the repo.

4. **Minimal footprint.** The repo contains only 5 files. Avoid adding unnecessary files or directories.

5. **Sensitive data.** The `cake` script references database configuration. Never commit `database.php` or credentials.

6. **Branch hygiene.** When working on this repo as Claude Code, use branches prefixed with `claude/`. Push to those branches and open PRs rather than pushing directly to `master`.

---

## Quick Reference

```bash
# Build the Java app
ant -f chandproject all

# Run PHP/CakePHP tests (requires Jenkins environment)
bash cake

# Check git status
git status

# See commit history
git log --oneline
```
