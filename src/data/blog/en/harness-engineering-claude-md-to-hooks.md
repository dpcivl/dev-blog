---
title: "Harness Engineering Notes: From CLAUDE.md to Hooks, the Constraints I Put on This Blog"
description: "After hearing a talk on harnesses and permission settings at NVIDIA AI Day Seoul, I organized harness engineering around what I had already set up in my blog repository. I lay out CLAUDE.md, settings.json, Skills, hooks, MCP, and agents in order of enforcement strength, and attach a real case where each one slipped or got bypassed."
pubDatetime: 2026-12-06T06:00:00Z
tags:
  - claude-code
  - 하네스
  - AI-agent
  - 보안
draft: false
featured: false
---

## Table of contents

## Overview

I recently attended NVIDIA AI Day Seoul. I sat in on sessions about AI Agents, and using agents and harnesses was already treated as the default.

Everyone uses a harness, and the problem is security. So I went to a talk on how to set up permissions. The more firmly the safeguards are in place, the more I can hand over to AI, and I expect the benefit from the harness to grow with it. While learning harness engineering, I realized I should focus more on **constraints** whenever I use AI.

## Harness Engineering

Harness engineering means getting work done while fitting AI with a restraint so it doesn't run wild.

We live in an age where AI can do everything, but people never wanted all of it. A harness steers AI to work in the direction people want.

With Claude Code, the tools available are instructions (CLAUDE.md), permissions (settings.json), Skills, hooks, MCP, agents, and so on. Below, I go through them one by one using what I actually set up in this blog repository.

## CLAUDE.md

- It is loaded automatically at the start of every session
- I mainly use it to write project rules
- It goes into the context every time, so it is best to keep it short
- It is controlled through prompting, so the model can miss things

### I'm told to keep it short, but it grew long

This repository's `CLAUDE.md` is now 878 lines, about 64KB. It has been edited 40 times since 2026-05-05. It grew as I added one line of rules after each incident.

### It misses things

Rules set through prompts were actually missed.

- **2026-09-06** — My home public IP was pushed in a deployment document and in a blog post. Of all documents, it was the one that said *"do not put the home IP in a public repository"*
- **2026-08-30** — I had written in the instructions to stop translating, but when the session changed it forgot that and ran the translation again. So I blocked it separately in code

Both cases ended with "I eventually blocked it in code."

### It also follows rules too faithfully

There was a failure in the opposite direction too. I wrote only *"add a 'More to study' section at the end of each post"* in the instructions, with no condition, and 84 of 90 posts got that section. 254 lines of it had no basis in my notes. The model applies a rule written without conditions to every case.

### The scope depends on where you put it

I split CLAUDE.md across three places.

| Location | Scope | What I put there |
| --- | --- | --- |
| `~/.claude/CLAUDE.md` | All projects on this PC | Name, default workspace |
| Shared rules file loaded with an `@` line | Common to all PCs | Answering in Korean, report format, secret-value rules |
| The repository's `CLAUDE.md` | This blog only | Publishing procedure, tone rules |

It is also different from per-device memory. On 2026-07-14 I moved the tone rules from memory (`~/.claude/projects/*/memory/`) to the repository `CLAUDE.md`. Memory is stored separately on each device, so the rules on Windows and Mac had diverged.

## settings.json

If CLAUDE.md is a request, settings.json is a setting. The same "don't do this" works differently: written in CLAUDE.md, the model reads it and obeys; written in settings.json, Claude Code blocks it at execution time.

Permissions are divided into three slots: allow, ask, and deny. When I first added them to this repository's `.claude/settings.json`, there were 28 allow, 10 ask, and 13 deny entries.

| Slot | Meaning | What I put there |
| --- | --- | --- |
| allow | Run without asking | Read-only git, `ls`, `pnpm build`, check commands like `pnpm check:md` |
| ask | Approval prompt every time | `git commit`, `git push`, `rm`, `mv`, `cat` · `head` · `grep`, `pnpm translate` |
| deny | Not allowed at all | Reading `.env`, deploy key files, `push --force`, `reset --hard`, `rm -rf`, `pnpm mermaid:gc` |

- `pnpm mermaid:gc` is in the deny slot because on 2026-08-30 this script deleted every diagram SVG that was in use. It is not a dangerous command made by someone else. It is my own project script, blocked after the accident
- I put `cat` · `head` · `grep` in the ask slot on purpose. If I allowed them, they could get around the `Read(.env)` block. I made files readable only through the Read tool

The file is committed to the repository, so the same settings apply on both devices.

### It prevents mistakes, not breaches

The commit title for adding the permission list was *"Permission list, but it prevents mistakes, not breaches."* Bash rules look at **only the beginning** of the command string.

- Even if you block `rm -rf`, `rm -r -f` gets through
- If you wrap it in `sh -c '...'`, the beginning is different and the rule doesn't see it

To block properly, you need a hook.

## Skills

- You call them directly with `/name`, or Claude calls them on its own when a request resembles what is in the skill's description
- Normally only a short description is loaded, and when a skill applies, it loads the body prompt and scripts
- A skill is still a prompt in the end, so to add enforcement you need a hook

### It gets called even without the keyword

I made and use a skill for handling work cards. Just saying "I'm done" or "31 done" runs the wrap-up skill. That is because those phrases are listed directly in the description at the top of the skill. In practice, the description decides what triggers it.

### Unlike CLAUDE.md, only one line is loaded normally

In a session, each skill brings only its name and a one-line description. The moment I call the start skill, its 120-line body comes in. My six skill bodies add up to 505 lines. If I had put them in CLAUDE.md, they would have been loaded every time, even in sessions that don't touch cards.

So I set the criterion like this. **Rules that must always be followed go in CLAUDE.md, and procedures done only at specific moments go in a skill.** In CLAUDE.md I kept only a short list of "say this, get this skill" and moved the procedures into skills.

Skills don't hold only prompts. The start skill doesn't calculate checkpoint dates itself. It runs `scripts/checkpoints.py`.

### A hook helps when the skill isn't called

A skill is also a prompt, so it may not be called. So a hook that runs on every message (`UserPromptSubmit`) attaches a note to Claude's side: *"there is no card, use the new-card mode of the start skill."* On 2026-11-18 I moved the list of secret-value files, which I had been writing inside the wrap-up skill, into a single hook (`secret_guard.py`). The commit title is *"Move restrictions that were only prompt-based to a hook."*

## hook

- It is more forceful than skills
- It imposes constraints with code, not prompts
- Sometimes it blocks the wrong thing
- Hooks can also be bypassed, so it is better to layer them
- It is different from the permission list (settings.json)

### It does more than block

A hook runs code at a set point in time. Divided by what they do, the hooks in my harness fall into three kinds.

| What it does | Hook | When it runs |
| --- | --- | --- |
| Block | Block reading `.env`, warn on force push | Right before a tool runs (`PreToolUse`) |
| Attach a note for Claude | A note telling it to suggest a new card if there is none | When a message is sent (`UserPromptSubmit`) |
| Notify the person | PC · phone notification when approval waits too long | When an approval prompt appears (`Notification`) |

### How it differs from the permission list

The permission list looks only at the beginning of a command. This repository's `scripts/hooks/guard-bash.mjs` looks at the **entire command string** before a Bash command runs. It catches commands wrapped in other commands and files read in other languages.

### It blocks the wrong things too

This is the price of enforcement. When I tried to write a paragraph containing secret file names **as examples** using a Bash command, `guard-bash.mjs` blocked that command. I got around it by writing the document with the Write · Edit tools instead of Bash.

### Hooks get bypassed too, so layer them

Separate from Claude Code hooks, this repository has git hooks (`.githooks/pre-commit`, `pre-push`) that git runs right before a commit and a push. These were bypassed too.

- The first pre-commit secret scan looked only at the `+` lines of the diff. It was bypassed in three cases: when the body started with `++`, when `git mv` and an edit were in the same commit, and when `.gitattributes` had `-diff`. I reproduced all of them with real commits, and it now reads the contents of the staged files
- It can be skipped with `--no-verify`, and if `node` is not in PATH it simply passes

So as a backstop, CI on the GitHub side runs the same checks again after the push.

<img src="/assets/mermaid/e859b6ed5e42c3fc.svg" alt="Four layers of checks a change made by Claude passes through before going public. The two git hook layers can be skipped with --no-verify" width="1863" height="328" style="max-width:min(100%, 1863px);height:auto;" />

## MCP

It uses a protocol to connect to external servers and extend functionality, like an add-on.

The more you extend, the more channels data has to flow through. I read and write my work board with the Notion MCP, and I put a two-layer rule in place that content read from Notion is not sent outside. One layer is an instruction in the shared rules, and the other is a hook (`notion_guard.py`). In a session that has read Notion, if I use a tool that can send data outside, such as web search or pushing to a public repository, it asks for confirmation.

MCP tools get names of the form `mcp__<server>__<tool>`. So in a hook or permission rule, I can select them by name pattern, such as `mcp__.*__notion-.*`.

## agents

- A separate session that takes charge of its own specialty and can run in parallel
  - I use them not only for parallelism but also when independent verification is needed or when a session needs to be separated
- Each agent can use a different model and be given different permissions

The implementation procedure document in this repository (`.claude/orchestration.md`) has three criteria for splitting subagents.

1. **Independent verification** — The review agent reads only the diff, without the implementation context
2. **Context separation** — The exploration agent doesn't leave traces of reading dozens of files in the main session
3. **Parallelism** — The implementation agent and the test-writing agent run at the same time

I don't split by role name. Splitting into backend and frontend is the same as the same model passing work back and forth with itself.

### Reducing tools is also a harness

The review and security agents don't have the Edit tool. I blocked them from editing with code. On the other hand, the test-writing agent's "do not read the implementation code" is enforced only by instructions, while it still has the Read tool. The "block with instructions vs. block with code" trade-off from earlier shows up again at the agent level. I also split the models: Opus for review and security, Sonnet for implementation, and Haiku for document updates.

### When not to use them

In my own test (9 valid runs), the fixed cost of calling a subagent once was about 8,000 tokens, and about 92% of the tokens went to re-reading the context. So I decided not to use them for publishing a post, fixing a typo, or editing a single file.