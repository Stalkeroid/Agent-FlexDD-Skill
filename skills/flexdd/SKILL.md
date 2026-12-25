---
name: flexdd
description: Sets up how a coding agent works in a solo developer's project. Agrees the working rules with the user point by point and writes them into the project's instruction files, so that later chats follow them. Use when attaching the method to a new or existing project, or when changing its rules.
---

# FlexDD: project working rules setup

## Scope

- Configures only; it does not run the development.
- The result is text: instructions and settings for the agent. The skill
  ships and creates no scripts; the rules may tell the agent in the project
  to create one when needed.
- For a solo developer, also inside a shared project.
- Claude comes first, Codex is supported; Claude-only features are marked.

## Where the rules live

In files, so that later chats see them.

- `AGENTS.md`: the shared rules. Codex reads it, and so does Claude Code
  (2.1.277 or later) when there is no `CLAUDE.md` or `CLAUDE.local.md`.
- `CLAUDE.md`: only for what is specific to Claude. Its first line is
  `@AGENTS.md`.
- `.claude/`: what only Claude Code supports.

Existing files are never overwritten.

## Always in force

Written into the rules of every project.

- Rules files (`AGENTS.md`, `CLAUDE.md`, the settings in `.claude/`) change
  only after the user's yes to the proposed change.
- Tests may be changed or deleted with a stated reason: which test and why.
  A test is never bent or removed to let broken code pass.
- "Done" comes with the output of the check, or with "not verified".
- An irreversible action (deleting, `git reset`, rewriting history) waits
  for the user's yes.
- Attempts on one error are limited; at the limit the agent stops and says
  what it tried.
- Push only on the user's word.

## The conversation

Take the points one at a time. For each, recommend what fits this project
and say why; the user agrees or changes it. Record the choice in plain
words, with no numbered levels.

### 1. The project

Skim the repository and its documents to see what the project is and how
things are done. Ask only what they do not show.

### 2. Context

- **Rules:** one short `AGENTS.md`, or also files by topic.
- **Content:** only what the agent cannot learn from the code.
- **Specs:** none, one for the task at hand, or living specs kept after it.
- **New rules:** proposed after the first mistake or only a repeated one.

### 3. Code constraints

- **Types:** as in the project, or strict (enums, no `any` or untyped
  values).
- **Contracts:** none, PRE / POST / INVARIANT comments in stubs, or formal
  data schemas.
- **Structure:** free, or logic apart from the engine or framework.
- **Skeleton first:** whether types and signatures are shown before the
  implementation.

For a small game, for example, recommend strict types, contracts in stubs
and separate logic; for a throwaway prototype, none of these.

### 4. Verification

- **Check:** by eye, compiler and linter, smoke tests or replay, tests of
  the key logic, or TDD.
- **Tests:** none, written after the code, or written before it and
  approved by the user.
- **Review:** the user only, or first a separate agent with fresh context.
- **By hand:** what no test can catch, such as looks or game feel.
- **Test changes:** only reported (fits a prototype), or waiting for the
  user's yes (fits a mature project).

### 5. Step size

- **Size:** a whole feature (vibe), an end-to-end slice then widened
  (tracer bullet), or micro-steps after a spec. If the user wants it, also
  an agentic loop: plan, execute, test, validate.
- **Plan:** none, a short one in the chat, or one the user approves. A
  one-line fix needs none.
- **Per task:** one way for all, or different ones (recommended): at the
  start of a task the agent names its way, and the user can change it.

### 6. Who writes the code

- **Writer:** the main chat (default), or a subagent while the main chat
  writes specs and tests. A subagent costs more tokens and fits large tasks
  with a spec. Small fixes stay with the main chat.
- **The subagent sees:** the spec and tests, or tests only, which shows the
  holes in the tests better and costs more.
- **Supervision:** the main chat checks the result, that the subagent read
  nothing extra and did not touch the tests. When needed, the agent creates
  a supervisor script; the rules tell it so.

Set up subagents for Claude and for Codex.

### 7. Access

- **May change:** the whole project, or named folders.
- **Do not touch:** from what the repository shows, such as game scenes and
  prefabs, migrations, CI, production configs.
- **Do not read:** secrets (`.env`, keys).
- **The user only:** commands such as a deploy, changes to a real database,
  starting or stopping services.

For Claude Code, also put "do not touch" and "do not read" into deny rules
in `.claude/settings.json`, so that the harness enforces them.

### 8. Stop points and attempt limit

- **Wait for a yes:** only before an irreversible action, also after the
  plan, or at every stage (plan, interfaces, implementation).
- **Attempt limit:** 2, 3 or another number.
- **User away:** wait, or do what does not depend on the user's decision.

### 9. Commits

- **Who:** the agent on the user's word (default), or by itself after a
  passed check, into a separate branch.
- **When:** before the code (a point to return to), after the check, or
  both.
- **Split:** one per task (default), or spec, tests and code apart.
- **Format:** the repository's way (default) or Conventional Commits, and
  the language.

## Finishing

Show which files will be created or changed and what each will say. Write
only after the user's yes.

## Running it again

Show the current agreements and change only what the user asks.
