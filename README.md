# lms-audit

A Claude Code skill and one agent that audit the LMS against the book *The Day Four Problem*: why students quit online courses, and how to build ones they finish.

The book is for people. This repo is the same content for an agent: 53 numbered checks in 11 groups, each with what to check, how to tell pass from fail, a severity, its source in the book and the original study, and the React or NestJS fix.

## What's inside

```
lms-audit/
├── README.md
├── .claude/agents/
│   └── lms-audit.md              the one audit agent: loads the skills, checks every rule, reports
└── skill/lms-audit/              the Claude Code skill
    ├── SKILL.md                  how to audit, in what order, and what to deliver
    └── references/
        └── rules.md              the 53 checks (L01.1 to L11.4), with sources
```

One agent, one skill, no sub-agents. The agent also loads the `ui-auditing` skill from [picky-client](https://github.com/Thirukaalathessvarar-S/picky-client) for browser testing and red-box screenshots.

## The 11 groups

| ID | Rule | Chapter |
|---|---|---|
| L01 | Protect week one | 1 |
| L02 | Write the first screen for a skimmer | 2 |
| L03 | Show real proof | 2 |
| L04 | Land them in lesson one | 3 |
| L05 | Cut lessons into short pieces | 4 |
| L06 | Make them do something | 5 |
| L07 | Quiz to teach | 6 |
| L08 | Show the near finish line, end on a success | 7 |
| L09 | Make people visible | 8 |
| L10 | Prompt with something new | 9 |
| L11 | Measure every step | 10 |

Each check says whether it rests on a **Study** or on the author's **Judgement**, so the report never passes off advice as research.

## Install in Claude Code

Install picky-client's `ui-auditing` skill first (see its README). Then:

```bash
git clone https://github.com/Thirukaalathessvarar-S/lms-audit.git
cp -r lms-audit/skill/lms-audit ~/.claude/skills/
mkdir -p ~/.claude/agents && cp lms-audit/.claude/agents/lms-audit.md ~/.claude/agents/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/Thirukaalathessvarar-S/lms-audit.git
Copy-Item -Recurse -Force lms-audit\skill\lms-audit $HOME\.claude\skills\
New-Item -ItemType Directory -Force $HOME\.claude\agents | Out-Null
Copy-Item -Force lms-audit\.claude\agents\lms-audit.md $HOME\.claude\agents\
```

To update, `git pull` and copy again.

## Use

Start lms-backend, lms-public (port 5173) and lms-admin (port 5174), then ask Claude Code:

> Use the lms-audit agent to audit the LMS.

The report lands in `lms-audit-report/<date>/REPORT.md` with one red-box screenshot per finding.

## Adding a check

Give it the next number in its group, keep the format in `rules.md`, and link its source. A check with no source is marked Judgement.
