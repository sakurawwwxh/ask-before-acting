# Ask Before Acting

A Claude Code skill that enforces "ask before acting" behavior — never guess, always clarify.

## What it does

When activated, this skill makes Claude:
- Ask clarifying questions instead of making assumptions
- Present options when multiple valid approaches exist
- Show a plan and wait for approval before implementing
- Say "I don't know" instead of guessing
- Ask one question at a time to avoid overwhelming

## Installation

### As a Slash Command (project-level)

Copy `.claude/commands/ask-before-acting.md` to your project's `.claude/commands/` directory.

Then use `/ask-before-acting` in any conversation to activate the rules.

### As a standalone Skill

Copy `SKILL.md` to your Claude Code skills directory.

## Usage

```
/ask-before-acting
```

Or tell Claude naturally:
- "don't guess"
- "ask me first"
- "别猜"
- "先问我"
- "不确定就问"

## License

MIT
