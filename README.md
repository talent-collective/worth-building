# To Build or Not to Build

A Claude Code skill that runs a guided interview to help you decide whether an idea is worth building with AI — before you spend time building it.

It does two jobs: sharpen a vague idea into a crisp problem statement, and deliver an honest verdict on whether it's worth pursuing.

## How it works

Type `/to-build-or-not-to-build` in Claude Code with your idea. The skill runs a short guided interview — two questions, one at a time — then synthesizes what it heard into a cost/value picture and asks you to confirm it before giving a verdict.

The interview:

1. **Tell me about the problem — who's feeling it, how often does it come up, and what do they do about it today?**
2. **Do you have the data and access needed to build this?**
3. Synthesis — the skill drafts the expected value, effort, risk, and a proposed success metric from your answers, then asks if it's right
4. Verdict — Build it / Don't build it / Validate first, with a short explanation

## What you walk away with

A **Problem Statement** and **Context** — a written artifact you can hand off, drop into a brief, or use to kick off a build.

**Problem Statement:** who is struggling, the job they can't complete, what success looks like, and what's out of scope — backed by a concrete signal from the conversation.

**Context:** who has the problem and how often, what the current workaround looks like, what existing solutions were considered and why they fall short, and what data/access is available.

## Installation

Copy the skill to your global Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/to-build-or-not-to-build
cp .claude/skills/to-build-or-not-to-build/SKILL.md ~/.claude/skills/to-build-or-not-to-build/SKILL.md
```

Then use `/to-build-or-not-to-build` in any project.

## Background

The questions are distilled from established product management frameworks — Marty Cagan's Product Opportunity Assessment, Julie Zhuo's problem-validation questions, and Amazon's Working Backwards — adapted for the specific context of deciding whether to build something with AI.
