# FlexDD

A skill that sets up how a coding agent works in your project: a web app, a
game, an app or anything else. It agrees the working rules with you point by
point and writes them into the project's files, so that later chats follow
them. It only configures; it does not run the development.

Made for a solo developer. Claude Code comes first; Codex is supported.

## What it asks about

1. The project (read from the repository)
2. Context
3. Code constraints
4. Verification
5. Step size
6. Who writes the code
7. Access
8. Stop points and attempt limit
9. Commits

## Install

Download or clone this repository and run in its folder, on Windows:

```
powershell -ExecutionPolicy Bypass -File install.ps1
```

on Linux and macOS:

```
sh install.sh
```

It copies `skills/flexdd/` into `~/.claude/skills/`. Restart Claude Code.

For Codex, copy `skills/flexdd/` into `~/.agents/skills/`.

To use it in one project only, copy the folder into `.claude/skills/`
(Claude Code) or `.agents/skills/` (Codex) of that project.

## Use

In Claude Code, type in a new or existing project:

```
/flexdd
```

In Codex, ask it to use the `flexdd` skill.

## Files

```
Agent-FlexDD-Skill/
├── README.md
├── LICENSE         MIT
├── install.ps1     installer for Windows
├── install.sh      installer for Linux and macOS
└── skills/
    └── flexdd/
        ├── SKILL.md    what the agent does when the skill runs
        └── WHY.md      why each rule is as it is
```

## License

MIT: anyone may use, change and share it, keeping the copyright notice.
