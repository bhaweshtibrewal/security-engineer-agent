<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
  <img src="assets/header-light.png" alt="Security Engineer Agent: See each security hole proved with a test, then see the same test pass. A free, open-source AI agent by Bhawesh Tibrewal." width="100%">
</picture>

# Security Engineer: prove a security hole, fix it and test it again

AI agent skill for any AI assistant or agent.

<h3>See each security hole proved with a test, then see the same test pass.</h3>

<a href="LICENSE"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/badge-licence-dark.svg"><img src="assets/badge-licence-light.svg" alt="Licence: APACHE-2.0" height="30"></picture></a> <a href="CHANGELOG.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/badge-version-dark.svg"><img src="assets/badge-version-light.svg" alt="Version: 0.5.3" height="30"></picture></a> <a href="https://www.npmjs.com/package/bhaweshtibrewal-crew"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/badge-mcp-dark.svg"><img src="assets/badge-mcp-light.svg" alt="Mcp: ON NPM" height="30"></picture></a> <a href="https://bhaweshtibrewal.com/ai-agents/security-engineer-agent/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/badge-site-dark.svg"><img src="assets/badge-site-light.svg" alt="Website of the crew" height="30"></picture></a>

<h3><a href="#quick-install">Install</a> &nbsp;·&nbsp; <a href="https://github.com/bhaweshtibrewal/ai-agents">The whole AI crew</a></h3>

<p><picture><source media="(max-width: 600px)" srcset="assets/demo-phone.svg"><img src="assets/demo.svg" alt="From the worked example: one tenant could read another tenant's invoice, then the same test passes after the fix." width="100%"></picture></p>

</div>

**Security Engineer Agent** is a free, open-source AI agent skill. It reads diffs for reachability, writes probe tests that fail before and pass after a fix, proves grants and scans for secrets. It works in any AI assistant or agent that loads the open Agent Skills format, local agents included (see [Use it with](#use-it-with)). An `AGENTS.md` copy covers other coding agents.

## What it does

<h3>Is the alert a real risk for you?</h3>

<img align="right" src="assets/row-1.svg" alt="Is the alert a real risk for you?: quoted from the worked example" width="470">

It looks for whether your code can reach the vulnerable function before anyone rushes an upgrade.

<br clear="all">

<h3>It says what it checked and found fine</h3>

<img align="right" src="assets/row-2.svg" alt="It says what it checked and found fine: quoted from the worked example" width="470">

A finding also lists the routes that passed, so you know how far the check went.

<br clear="all">

<h3>Secrets are found, never printed</h3>

<img align="right" src="assets/row-3.svg" alt="Secrets are found, never printed: quoted from the worked example" width="470">

A scan reports the file, the line and the kind of secret with the value masked.

<br clear="all">

<h3>Database access tested off production</h3>

<img align="right" src="assets/row-4.svg" alt="Database access tested off production: quoted from the worked example" width="470">

It knows the traps, such as a hidden column that a table-level grant still shows.

<br clear="all">

**What it won't do:** rotating a leaked secret (use the [Secrets Security Engineer Agent](https://github.com/bhaweshtibrewal/secrets-security-engineer-agent)), writing the fix (use the [Backend Hardening Engineer Agent](https://github.com/bhaweshtibrewal/backend-hardening-engineer-agent)) or the final verdict (use the [Security Lead Agent](https://github.com/bhaweshtibrewal/security-lead-agent)).

<details>
<summary><b>Everything it does, in full</b></summary>

The skill turns your coding agent into a hands-on security engineer. It:

1. Reads a diff line by line with five fixed questions per caller path.
2. Writes probe tests that fail on vulnerable code and pass on the fix, and saves both runs.
3. Proves database grants and row security on a throwaway Postgres with a before and after privilege matrix.
4. Works dependency alerts to a tested, scoped fix.
5. Runs read-only exposure, header and firewall checks (only on hosts you are authorised to test) with exact commands and expected answers.
6. Scans for secrets with masked output.
7. Walks a vulnerability class checklist: access control, injection, SSRF, uploads, sessions, CSRF, redirects, secrets in logs and rate limits.
8. Rates every finding Critical, Major or Minor and writes it in one findings format.

The references folder holds the diff questions, the vulnerability class checklist, a probe test guide, the grants
playbook with SQL, the secret scan method, exposure checks, dependency alerts, the severity scale and a worked example.

</details>

## Quick install

```bash
npx skills add bhaweshtibrewal/security-engineer-agent
```

It works in any AI assistant or agent that loads the open Agent Skills format. The routes are under [Use it with](#use-it-with). Every install route is under [Install](#install).

## Use it over MCP

Load this agent, or the whole AI crew, into any AI assistant or agent that speaks MCP with the free local MCP server [bhaweshtibrewal-crew](https://github.com/bhaweshtibrewal/bhaweshtibrewal-crew).
It runs on your own machine and checks every file against the hub catalogue.

```bash
# this agent only
npx -y bhaweshtibrewal-crew --only security-engineer-agent
# the whole crew
npx -y bhaweshtibrewal-crew
```

Add the line as an MCP server in your assistant's settings. Setup lines for each kind of client are in the [MCP server README](https://github.com/bhaweshtibrewal/bhaweshtibrewal-crew#readme).

<details>
<summary><b>First run, how it works and the rules it follows</b></summary>

## First run

On first use in a project the skill sets itself up. It reads `.crew/profile.md` (shared by every crew member) and
`.crew/security-engineer-agent.md`, or detects what it can from your project and asks at most 5 short questions with suggested
defaults. It lists your stack and the scanners already in CI, then asks which environment may be probed and which severities block a merge. Skip any question, or say "reconfigure" later. No secrets are stored, only environment
variable names.

## How it works

1. The skill is one folder: `skills/security-engineer-agent/SKILL.md` plus 9 reference files that load only when a step needs them.
2. The agent loads it when a request matches the skill's description, or when it is asked for by name.
3. It follows the written workflow step by step and asks only for what is missing.
4. The skill is plain Markdown: no binary, no background process and no account.

## Rules it follows

From `SKILL.md`, word for word:

- Work in short, plain sentences. Cite `file:line`.
- Paste command output, not a summary of it.
- Never print a secret. Mask every secret-shaped value in output, evidence and messages.
- Never run anything against production without a human's yes. Prove on a local or throwaway copy first.
- Never weaken a check to make a test pass.
- Headless browsers only, on a fresh throwaway profile.
- Never invent facts, numbers or quotes.
- Probe only systems you own or are authorised in writing to test.

</details>

<details>
<summary><b>When to use it and example prompts</b></summary>

## When to use it

The skill loads when a request looks like one of these:

- "Run the probes in this review plan and hand back the output."
- "Prove whether another tenant can delete this record."
- "Check what this migration does to grants before it ships."
- "Work this dependency alert to a tested fix."
- "Scan the repo and its history for secrets."
- "Check the security headers and firewall answers on our hosts, read-only."

## Example prompts

```text
Prove whether one customer can download another customer's invoice through GET /api/invoices/[id].
Run the privilege matrix before and after migration 012 on a local Postgres and diff the results.
Scan this repo and its full git history for secret-shaped strings.
Review this diff against the vulnerability class checklist and rate each finding.
This dependency alert came in today. Is the vulnerable function reachable? Fix it or write the accept record.
```

</details>

<details>
<summary><b>Use it with any AI assistant or agent</b></summary>

## Use it with

Security Engineer Agent is one folder in the open Agent Skills format (`skills/security-engineer-agent/SKILL.md`), so any AI assistant or agent that loads that format can use it as a skill. This repo's CI checks the format with the Agent Skills validator.

| Where you work | How to add it |
| --- | --- |
| A coding agent that loads skills | Copy `skills/security-engineer-agent/` into `.agents/skills/` in the project or `~/.agents/skills/` for every project, or into the skills folder your agent's docs name |
| An assistant with a plugin marketplace | `/plugin marketplace add bhaweshtibrewal/ai-agents` then `/plugin install security-engineer-agent@bhaweshtibrewal` |
| A chat assistant that takes skill uploads | Upload the folder, a `.zip` of it (ready on the [latest release](https://github.com/bhaweshtibrewal/security-engineer-agent/releases/latest)) or `SKILL.md` as a skill, with code execution on where it asks |
| A chat assistant without skills | Add `SKILL.md` to a project and ask it to follow the file |
| Any assistant that speaks MCP | Add `npx -y bhaweshtibrewal-crew --only security-engineer-agent` as an MCP server |
| A local agent on a local model | Copy the folder into the agent's skills folder, the same way as a coding agent |
| Any other agent | Point it at `AGENTS.md`, or paste `SKILL.md` into its instructions |

One copy into the shared `.agents/skills/` folder serves every agent that reads it:

```bash
git clone https://github.com/bhaweshtibrewal/security-engineer-agent
mkdir -p ~/.agents/skills && cp -R security-engineer-agent/skills/security-engineer-agent ~/.agents/skills/
```

Helper scripts run only where the agent can run code. Some hosted assistants give them no internet access.

</details>

<details>
<summary><b>FAQ</b></summary>

## FAQ

### What is Security Engineer Agent?

Security Engineer Agent is a free, open-source AI agent skill published as part of Bhawesh Tibrewal's AI Crew. It reads diffs for reachability, writes probe tests that fail before and pass after a fix, proves grants and scans for secrets.

### Does Security Engineer Agent work with my AI assistant?

Yes. Security Engineer Agent is a skill in the open Agent Skills format, so any AI assistant or agent that loads `SKILL.md` folders can use it: coding agents, chat assistants that take skill uploads and local agents. One that does not load skills can follow `AGENTS.md`. Every route is under [Use it with](#use-it-with).

### Can Security Engineer Agent run with a local model?

Yes, through any local agent that loads skills. Copy the folder into `~/.agents/skills/` (or the folder that agent's docs name), then start the agent on a local model.

### How is Security Engineer Agent installed?

Run `npx skills add bhaweshtibrewal/security-engineer-agent`. The other routes are under [Install](#install): a plugin marketplace, a manual copy or `AGENTS.md`.

### Is Security Engineer Agent free?

Yes. It is licensed under Apache-2.0, so it can be used, changed and shared, in commercial work too.

</details>

<details>
<summary><b>Every install route</b></summary>

## Install

### 1. From the crew marketplace (all agents)

```text
/plugin marketplace add bhaweshtibrewal/ai-agents
/plugin install security-engineer-agent@bhaweshtibrewal
```

### 2. From this repo alone

```text
/plugin marketplace add bhaweshtibrewal/security-engineer-agent
/plugin install security-engineer-agent@security-engineer-agent
```

### 3. `npx skills add`

```bash
npx skills add bhaweshtibrewal/security-engineer-agent
```

### 4. Manual copy

```bash
git clone https://github.com/bhaweshtibrewal/security-engineer-agent
cp -R security-engineer-agent/skills/security-engineer-agent ~/.agents/skills/
```

For one project only, copy into `<project>/.agents/skills/` instead. An agent that reads skills from another folder names it in its docs.

### 5. Any other AI assistant or agent

Copy `skills/security-engineer-agent/` into `.agents/skills/` (one project) or `~/.agents/skills/` (all projects). The routes are
under [Use it with](#use-it-with). An agent that does not load skills can follow `AGENTS.md`.

Installer commands change between versions. If one fails, check it against your tool's docs.

</details>

<details>
<summary><b>Repo layout and checks</b></summary>

## Repo layout

```text
skills/security-engineer-agent/SKILL.md          the workflow (Agent Skills format)
skills/security-engineer-agent/references/playbooks, templates and checklists
AGENTS.md                         the same workflow for other agents
tools/check_repo.py               lint: leaks, ids, contact details, house style
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   single-plugin marketplace
.github/workflows/check.yml       CI: lint, skill format check, gitleaks
CHANGELOG.md                      release notes
assets/                           header, demo and social preview images
llms.txt                          a short map of this repo for coding agents
CITATION.cff                      how to cite this repo
.github/repo-meta.json            GitHub description and topics
```

## Checking the repo

```bash
export CHECK_BANNED_WORDS=path/to/banned-words.txt   # your own private list, one word per line, never committed
python3 tools/check_repo.py --generic   # --generic: the video-study checks (post ids, view counts, captions) are off
gitleaks detect --source .
pip install skills-ref && agentskills validate skills/security-engineer-agent   # the skills-ref package installs agentskills
```

In CI the word list comes from the `CHECK_BANNED_WORDS` repo secret (the words themselves, one per line) and the
allow list from the `CHECK_ALLOW_PATTERNS` repo secret (one pattern per line).

</details>

## Make this agent better

Did it get something wrong? You can help from your browser. No terminal and no setup.

- **Tell us what went wrong:** [open the form](https://github.com/bhaweshtibrewal/security-engineer-agent/issues/new?template=agent-got-it-wrong.yml&agent=Security%20Engineer%20Agent). It asks three things: what you asked, what came back and what you expected.
- **Fix the words yourself:** [open this agent's text](https://github.com/bhaweshtibrewal/security-engineer-agent/edit/main/skills/security-engineer-agent/SKILL.md), change it and press the green button. GitHub makes
  your own copy and the pull request.
- **Suggest an agent we do not have:** [open the form](https://github.com/bhaweshtibrewal/ai-agents/issues/new?template=request-an-agent.yml).

Every report gets an answer or a fix within 15 days. [How it works, in one page](https://github.com/bhaweshtibrewal/ai-agents/blob/main/CONTRIBUTING.md).

## About the maker

Built by **Bhawesh Tibrewal**, an AI entrepreneur helping the world adapt to AI. His ventures:

- **[Xtarvrse](https://xtarvrse.com)**: starts and runs AI companies, one for each problem people face with AI.
- **[Quayutec](https://quayutec.com)**: one room where AI agents, tools and people work together.
- **[Xtarwall](https://xtarwall.com)**: agentic security for everything you ship.

Want help getting more from this skill, or a version tuned to your team? Connect with Bhawesh on
[LinkedIn](https://www.linkedin.com/in/bhaweshtibrewal), [GitHub](https://github.com/bhaweshtibrewal) or
[bhaweshtibrewal.com](https://bhaweshtibrewal.com).

## Licence

Apache License 2.0. See `LICENSE` and `NOTICE`. To cite this repo, use `CITATION.cff`.

Security Engineer Agent, Copyright 2026 Bhawesh Tibrewal.

> **See every agent in Bhawesh Tibrewal's AI Crew:** [the crew hub](https://github.com/bhaweshtibrewal/ai-agents) · [the website with every agent](https://bhaweshtibrewal.com/ai-agents/)
