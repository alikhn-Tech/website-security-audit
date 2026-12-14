# Website Security Audit: Passive OWASP Top 10 Check

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-D97757) ![claude.ai](https://img.shields.io/badge/claude.ai-skill-D97757) ![Skills](https://img.shields.io/badge/skills-1-blue) ![Version](https://img.shields.io/badge/version-1.0.0-green)

**Website security audit for Claude: a safe, passive OWASP Top 10 check of a site you own, covering exposed files, HTTPS and HSTS, security headers, CORS, cookies and error pages, with plain-English fixes.**

> Part of **[ai-agent-skills](https://github.com/alikhn-Tech/ai-agent-skills)**: 31 free skills for freelancers and small businesses, one install.

## Quick start

```bash
git clone https://github.com/alikhn-Tech/website-security-audit.git && mkdir -p ~/.claude/skills && cp -r website-security-audit/skills/* ~/.claude/skills/
```

Then open Claude Code and ask: "Run a security check on https://my-site.com before launch"

**Who it's for:** Freelancers and site owners who want a quick, safe check before and after a launch.

## What it does

- Checks for exposed .git, .env, lockfiles, backups and source maps.
- Checks HTTPS redirects, HSTS, CSP and other security headers, CORS and cookie flags.
- Looks for leaky error pages and a security.txt.
- Uses only small, safe curl requests: no attacks, no scanners, no installs.
- Gives fix snippets for Apache/.htaccess and Next.js.

## Skills in this repo

| Skill | What it does |
|---|---|
| `website-security-check` | Run a safe, passive, non-destructive security check of a live website you own (OWASP Top 10:2025 perimeter): exposed files, HTTPS/HSTS, security headers, CORS, cookies, error pages, security.txt, with plain-English fixes. |

## Install

### Claude Code

```bash
git clone https://github.com/alikhn-Tech/website-security-audit.git
mkdir -p ~/.claude/skills
cp -r website-security-audit/skills/* ~/.claude/skills/
```

On Windows, copy each folder inside `skills/` into `%USERPROFILE%\.claude\skills\`. To use the skills in one project only, copy them into that project's `.claude/skills/` folder instead. Start a new Claude Code session and the skills load on their own.

### claude.ai

1. Download this repo (Code → Download ZIP) and unzip it.
2. Zip each folder inside `skills/` on its own (the folder that holds `SKILL.md`).
3. In claude.ai, open Settings, find the Skills section, and upload each zip.

## Example prompts

- "Run a security check on https://my-site.com before launch"
- "Recheck my site's headers after I added the .htaccess fixes"

## Safety by design

These skills draft and check. They never send, post, pay, apply or sign on their own: every output waits for your written approval.

## Credits

Adapted from web-perimeter-owasp-2025-audit in affaan-m/everything-claude-code ([source](https://github.com/affaan-m/everything-claude-code)) by Affaan Mustafa, MIT License. Rewritten and extended for this repo.

## Contributing

Found a bug or have an idea? Open an issue, or read [CONTRIBUTING.md](CONTRIBUTING.md) and send a pull request. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Licence

MIT. See [LICENSE](LICENSE).

---

If this skill saves you time, a ⭐ star helps other freelancers find it.

Built by **Ali Khan** · [alikhn.com](https://alikhn.com) · AI automation, web development and growth marketing for small businesses.
