# PHP Code Review Skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill for PHP full-stack code review, covering PHP, HTML, CSS, JavaScript, and **Phalcon framework** specifics.

## Features

### 7 Review Dimensions

| Dimension | Coverage |
|-----------|----------|
| PHP Security | SQL injection, XSS, CSRF, file upload, sensitive data, deserialization, access control |
| PHP Code Quality | PSR-12, type declarations, cyclomatic complexity, DRY |
| PHP Performance | N+1 queries, caching, memory management |
| JavaScript | XSS (eval/innerHTML), CSRF tokens, ES6+, error handling |
| HTML/CSS | Output escaping, semantic HTML, accessibility, CSS quality |
| Frontend-Backend Integration | CSRF flow, API exposure, CORS |
| **Phalcon Framework** | PHQL/ORM security, Volt templates, Security component, DI container, routing, model relations, caching, config |

### Teaching-Style Reports

Every issue includes:

- **File:Line** - exact location
- **Severity** - Critical / Important / Minor / Teaching Tip
- **Problem** - what the code does
- **Why it's risky** - explains the attack vector or quality impact
- **Fix example** - before/after code ready to use

### Two Modes

- **Self-review** - review your current changes before committing
- **PR review** - review a complete branch diff

## Installation

Copy the skill files to your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/tech-bozai/php-code-review-skill.git

# Copy to Claude Code skills directory
cp -r php-code-review-skill ~/.claude/skills/php-code-review
```

Or manually create `~/.claude/skills/php-code-review/` and copy `SKILL.md` and `php-reviewer.md` into it.

## Usage

Once installed, Claude Code will automatically detect the skill when you're working with PHP code. You can also trigger it manually:

```
> Help me review this PHP code
> Do a code review before I commit
```

## File Structure

```
~/.claude/skills/php-code-review/
├── SKILL.md          # Trigger conditions & workflow
└── php-reviewer.md   # Reviewer prompt with full checklist
```

## Severity Levels

| Level | Meaning | Action |
|-------|---------|--------|
| Critical | Security vulnerabilities, data loss/leak risk | Fix immediately, do not commit |
| Important | Functional bugs, severe performance issues | Fix before committing |
| Minor | Code style, readability, minor optimization | Note for later |
| Teaching Tip | Best practices, knowledge expansion | Learning reference |

## Phalcon Framework Support

When Phalcon code is detected (via `use Phalcon\`, controller/model inheritance, `.volt` files, or DI calls), the skill automatically runs additional checks:

- **PHQL/ORM** - bound parameters vs string concatenation
- **Volt templates** - `raw` filter abuse, inline JS escaping
- **Security component** - `checkToken()`, `hash()`, `checkHash()`
- **DI container** - proper service registration vs `new` in controllers
- **Routing** - parameter type constraints, `beforeExecuteRoute` auth
- **Model relations** - N+1 in loops, eager loading
- **Caching** - query cache, cache key isolation
- **Config** - debug mode, secrets in env vars

## License

MIT
