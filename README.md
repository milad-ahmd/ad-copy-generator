> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/ad-copy-generator)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/ad-copy-generator/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 📣 ad-copy-generator

**Ad copy for Meta, TikTok, Google and YouTube within each platform's limits, plus an A/B test matrix. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/ad-copy-generator)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/ad-copy-generator?style=social)](https://github.com/milad-ahmd/ad-copy-generator)
![Category](https://img.shields.io/badge/category-Marketing-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/ad-copy-generator/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- ad-copy-generator
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/ad-copy-generator /tmp/ad-copy-generator
mkdir -p ~/.claude/skills && cp -r /tmp/ad-copy-generator/skills/ad-copy-generator ~/.claude/skills/
```

**Per project:** copy `skills/ad-copy-generator` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/ad-copy-generator/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Write Meta ads for my product
Create Google RSA headlines for this landing page
```

The full workflow, rules and output format are in [`SKILL.md`](skills/ad-copy-generator/SKILL.md).

## 🔎 Sample output

`copy_limits.py` is plain Python 3 with no dependencies. Real output on a first draft of a Google Search ad, the kind of line a model writes when it counts by eye:

```text
$ python3 copy_limits.py ad.txt

OK      25/30   google-ads.headline            Payroll Done in 5 Minutes
OVER    31/30   google-ads.headline            Built for Teams Under 50 People
OK      23/30   google-ads.headline            Try It Free for 30 Days
OK      29/30   google-ads.headline            Automatic Tax Filing Included
OK      84/90   google-ads.description         Run payroll, file taxes and pay contractors from one scre...
OK      83/90   google-ads.description         Rated 4.8 by 2,000 small businesses. No setup fees, cance...
OK       7/15   google-ads.path                payroll
OVER    20/15   google-ads.path                small-business-teams
8 item(s), 2 over a limit, 0 rule error(s)
```

Every limit is cited from Google's and LinkedIn's own help pages. The agent rewrites each OVER line, runs it again, and delivers the copy with the counts. Meta and TikTok limits are not checked, and the skill says so.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
