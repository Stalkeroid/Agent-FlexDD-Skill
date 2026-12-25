---
name: flexdd
description: Sets up how a coding agent works in a solo developer's project. Agrees the working rules with the user point by point and writes them into the project's instruction files, so that later chats follow them. Use when attaching the method to a new or existing project, or when changing its rules.
---

# FlexDD: project working rules setup

## Scope

- This skill only configures. It does not run the development itself.
- The result is text only: instructions and settings for the agent. The
  skill itself ships and creates no scripts. The rules it writes may tell
  the agent in the project to create one when needed.
- Made for a solo developer, also one working inside a shared project.
- Claude comes first; Codex is supported. A feature only Claude has is
  written down as such.

## Where the rules live

The rules go into files, so that later chats see them. A verbal agreement
in one chat is not enough.

- `AGENTS.md`: the shared rules. Codex reads it. Claude Code (2.1.277 or
  later) reads it when there is no `CLAUDE.md` or `CLAUDE.local.md`.
- `CLAUDE.md`: only when something is specific to Claude. Its first line
  is `@AGENTS.md`, the additions follow.
- `.claude/`: what only Claude Code supports.

Existing files are never overwritten.

## Always in force

These hold in every project, however light, and are written into its
rules.

- **Rules files change only under the user's supervision.** This covers
  `AGENTS.md`, `CLAUDE.md` and the settings in `.claude/`. The agent
  proposes a change and makes it only after the user's yes.
- **Tests may be changed or deleted, with a stated reason.** The agent
  says which test and why. A test is never bent or removed to let broken
  code pass.
- **"Done" comes with proof.** The agent shows the output of the check, or
  says that it has not verified the result.
- **An irreversible action waits for the user's yes.** Deleting,
  `git reset`, rewriting history and the like.
- **Attempts on one error are limited.** At the limit the agent stops and
  says what it tried.
- **Push only on the user's word.**

## The conversation

Go through the points one at a time. For each, say what you recommend for
this project and why; the user agrees or changes it. Record the choice in
plain words. There are no numbered levels.

### 1. The project

Skim the repository and its documents, enough to understand what the
project is and how things are done in it. Ask only what they do not show.
Base the recommendations for the other points on this.

### 2. Context

- **Rules:** one short `AGENTS.md`, or also separate files by topic.
- **Specs:** none, one for the task at hand, or living specs that are kept
  after the task.
- **What goes into the rules:** only what the agent cannot learn from the
  code. This keeps the rules files from growing.
- **New rules:** whether the agent proposes a new rule after the first
  mistake or only after a repeated one. The user approves every rule.

### 3. Code constraints

- **Types:** as the project has them, or strict (enums, no `any`, no
  untyped values).
- **Contracts:** none, short PRE / POST / INVARIANT comments in stubs, or
  formal data schemas.
- **Structure:** free, or logic kept apart from the engine or framework.
- **Skeleton first:** whether the agent shows types and signatures before
  the implementation.

Example: for a small game recommend strict types, contracts in stubs and
separate logic; for a throwaway prototype, none of these.

### 4. Verification

- **The check:** by eye; compiler and linter; smoke tests or replay; tests
  of the key logic; TDD.
- **Tests:** none, written by the agent after the code, or written before
  the code and approved by the user.
- **Review:** the user only, or first a separate agent with a fresh
  context.
- **Checks by hand:** what no test can catch, such as looks or game feel.
- **Test changes:** whether the agent only reports a changed or deleted
  test, or waits for the user's yes. Reporting fits a prototype, waiting
  fits a mature project.

### 5. Step size

- **Size:** a whole feature at once (vibe), an end-to-end slice that is
  then widened (tracer bullet), or micro-steps that follow a spec.
- **Plan:** none, a short plan in the chat, or a plan the user approves. A
  one-line fix needs no plan.
- **Per task:** one way for everything, or different ones, such as vibe
  for experiments and micro-steps for key mechanics. Recommend different
  ones: at the start of a task the agent says which way it takes, and the
  user can change it.

### 6. Who writes the code

- **Writer:** the main chat, or a separate subagent while the main chat
  writes the specs and tests.
- **What the subagent sees:** the spec and the tests, or the tests only.
  Tests only shows the holes in the tests better and costs more.
- **Supervision:** the main chat checks the result, including that the
  subagent read nothing extra and did not touch the tests. When needed,
  the agent also creates a supervisor script for the subagent; the rules
  tell it so.
- **Small fixes:** always written by the main chat.

Recommend the main chat by default and a subagent for large tasks with a
spec, since it costs more tokens. Set up subagents for Claude and for
Codex.

### 7. Access

- **May change:** the whole project, or only named folders.
- **Do not touch:** for example scenes and prefabs in games, migrations,
  CI, production configs. Propose the list from what the repository shows.
- **Do not read:** secrets (`.env`, keys).
- **The user only:** commands the agent never runs, such as a deploy,
  changes to a real database, starting or stopping services.

For Claude Code, also write "do not touch" and "do not read" as deny rules
in `.claude/settings.json`, so that the harness enforces them. Like every
change there, it needs the user's yes.

### 8. Stop points and attempt limit

- **Where to wait for the user's yes:** only before an irreversible action,
  also after the plan, or at every stage (plan, interfaces,
  implementation).
- **Attempt limit on one error:** 2, 3 or another number.
- **While the user is away:** wait, or do all the work that does not depend
  on the user's decision.

### 9. Commits

- **Who commits:** the agent only on the user's word, or by itself after a
  passed check, into a separate branch.
- **When:** before the code (a point to return to), after the check, or
  both.
- **How to split:** one commit per task, or the spec, tests and code apart.
- **Format:** Conventional Commits or the way of the repository, and in
  which language.

By default recommend: commit on the user's word, one commit per task, the
style of the repository.

## Finishing

Show which files will be created or changed and what each will say. Wait
for the user's yes, and only then write.

## Running it again

When the rules are already laid out, show the current agreements and change
only what the user asks to change.
