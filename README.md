# Claude Session Continuity

> Anti-amnesia skill for Claude Code. Auto-checkpoint your working state to survive context compaction and session restarts.

## The Problem

Claude Code loses context when conversations get long (context compaction) or between sessions. You end up repeating yourself: "We were working on X, we decided Y, the files are Z..."

## The Solution

This skill creates a `.claude/session-state.md` checkpoint file that captures decisions, progress, modified files, and next steps. When context is lost, Claude reads the checkpoint and picks up exactly where it left off.

## Installation

Copy `SKILL.md` to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/session-continuity
cp SKILL.md ~/.claude/skills/session-continuity/SKILL.md
```

## Usage

```
# Initialize session tracking
/session-continuity

# Save current state manually
> checkpoint

# Resume after restart or compaction
/session-continuity
```

## How It Works

### Three Modes

1. **Initialize** - Creates `.claude/session-state.md` with empty template when no state file exists
2. **Resume** - Reads existing state, refreshes context from tracked files, continues with next step
3. **Checkpoint** - Scans conversation for new decisions/changes, updates state file

### What Gets Tracked

- Current task description
- Architectural and implementation decisions (with rationale)
- Files modified this session
- What's working (verified)
- What's broken (known issues)
- Ordered next steps
- Environment context (branch, PR, env vars)

### Auto-Checkpoint Triggers

The skill instructs Claude to automatically checkpoint before:
- Starting a new major feature or refactor
- Running long test suites
- Any deployment
- Long conversations (>50 messages)
- Task switches

## Example

**First run:**
```
> /session-continuity
Session state initialized. I'll auto-checkpoint before any large operation.
```

**After compaction/restart:**
```
> /session-continuity
Resuming: Adding OAuth to the API. 4 decisions recorded, 6 files tracked.
Next step: Write the callback handler for Google OAuth.
```

**Mid-work save:**
```
> checkpoint
Checkpoint saved. 7 decisions, 9 files tracked, 3 next steps queued.
```

## Notes

- `.claude/session-state.md` is local working state — add it to `.gitignore`
- Completed sessions are archived to `.claude/session-history.log`
- Supports multiple parallel tasks with `[ACTIVE]` / `[PAUSED]` markers

## License

MIT
