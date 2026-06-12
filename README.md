# opencode-relocate-cli

A standalone CLI tool for managing OpenCode session locations, no LLM required. Runs as a plain Bash script, directly manipulating the OpenCode SQLite database. No OpenCode
session, no Bun runtime, and no LLM round-trips needed.

## Quick Reference

| Command | What it does | When to use it |
|---|---|---|
| `opencode-relocate relocate` | Moves the project directory and updates all references | You moved or renamed a repo on disk |
| `opencode-relocate move-sessions` | Reassigns selected sessions to another project | Sessions were started in the wrong project |
| `opencode-relocate split-project` | Creates a new project and moves sessions into it | You split a repo or want to reorganize history |

## Installation

### Option 1: Symlink to PATH

```bash
ln -s "$(pwd)/opencode-relocate" /usr/local/bin/opencode-relocate
```

### Option 2: Copy to PATH

```bash
cp opencode-relocate /usr/local/bin/opencode-relocate
chmod +x /usr/local/bin/opencode-relocate
```

### Option 3: Run directly

```bash
./opencode-relocate <command> [args...]
```

### Requirements

- **sqlite3** — pre-installed on macOS and most Linux distributions
- **git** — required for `split-project` (derives project IDs from root commits)
- **jq** — optional; used for JSON updates when available, falls back to `sed`

## Commands

### `relocate` — Move a project to a new path

```bash
opencode-relocate relocate <old-path> <new-path>
```

Moves the project directory and updates all internal OpenCode references
(SQLite database and project JSON file).

```bash
# Example: rename a project directory
opencode-relocate relocate ~/Projects/my-app ~/Projects/my-app-v2
```

What happens:
1. Backs up the database (timestamped `.bak` file)
2. Moves the directory with `mv`
3. Updates `project.worktree` and `session.directory` in SQLite
4. Updates the project JSON in OpenCode's storage
5. Verifies all changes

After relocation, restart OpenCode from the new path:
```bash
cd ~/Projects/my-app-v2 && opencode
```

---

### `move-sessions` — Reassign sessions between projects

```bash
opencode-relocate move-sessions <source-path> <target-path> [options]
```

Move sessions from one OpenCode project to another. Both projects must
already exist in OpenCode (opened at least once).

The source can be a **non-git directory** — in that case, sessions are stored
under the `global` project and are filtered by directory prefix so only
sessions matching the source path are shown.

**Three modes:**

```bash
# Interactive (default) — checkbox-style session selector
opencode-relocate move-sessions ~/Projects/repo-a ~/Projects/repo-b

# List only — inspect sessions without moving
opencode-relocate move-sessions ~/Projects/repo-a ~/Projects/repo-b --list

# Scripted — provide session IDs directly
opencode-relocate move-sessions ~/Projects/repo-a ~/Projects/repo-b \
  --session-ids "ses_abc123,ses_def456"
```

**Interactive selector controls:**

| Key | Action |
|---|---|
| `↑` / `↓` (or `k` / `j`) | Navigate up / down |
| `Space` | Toggle current session |
| `a` | Toggle all sessions |
| `Enter` | Confirm selection |
| `q` / `Esc` | Cancel |

The selector shows `[x]` / `[ ]` checkboxes, highlights the current row,
scrolls automatically for long lists, and displays a live count of selected
sessions.

Child/subagent sessions are moved automatically with their parent.

---

### `split-project` — Create a new project from sessions

```bash
opencode-relocate split-project <source-path> <target-path> [options]
```

Like `move-sessions`, but the target doesn't need to exist as an OpenCode
project. If the target directory has never been opened in OpenCode, a new
project entry is created automatically.

If the target directory **doesn't exist**, `split-project` will prompt you to
create it (`mkdir -p`). If it's **not a git repository** (or has no commits),
you'll be prompted to initialize it (`git init` + initial empty commit). The
source can be either a git-backed project or a non-git directory (global
project — sessions are filtered by directory prefix).

```bash
# Interactive (checkbox selector)
opencode-relocate split-project ~/Projects/monorepo ~/Projects/new-service

# Split sessions from a non-git directory into a git-backed project
opencode-relocate split-project ~/Projects/sandbox ~/Projects/new-repo

# List only
opencode-relocate split-project ~/Projects/monorepo ~/Projects/new-service --list

# Scripted
opencode-relocate split-project ~/Projects/monorepo ~/Projects/new-service \
  --session-ids "ses_abc123,ses_def456"
```

Same interactive controls as `move-sessions` (arrow keys, Space, Enter).

**When to use `split-project` vs `move-sessions`:**

| Scenario | Command |
|---|---|
| Target project already exists in OpenCode | Either works |
| Target directory was never opened in OpenCode | `split-project` |
| Source is a non-git directory (global project) | Either works (filtered by directory) |
| Target directory is not a git repo | `split-project` (will offer to `git init`) |

## Safety

### Automatic backups

Every command backs up `opencode.db` (plus WAL/SHM files) before making
changes. Backups are timestamped:

```
~/.local/share/opencode/opencode.db.20260408_143022.bak
```

### Interactive confirmation

All destructive operations require `[y/N]` confirmation before proceeding.

### What's preserved

- All session content: messages, tool calls, parts, todos
- Session metadata: titles, timestamps, summaries
- Parent-child session relationships (subagent sessions move with their parent)

### What's NOT preserved

- **Undo/redo snapshots** — stored per-project, not per-session

### Recovery

Restore from backup:

```bash
cp ~/.local/share/opencode/opencode.db.20260408_143022.bak \
   ~/.local/share/opencode/opencode.db
```

## Limitations

- After `relocate`, the current OpenCode session breaks (restart required).
- `move-sessions` requires the target to already exist as an OpenCode project.
- Undo/redo snapshots are not moved.
- Clones of the same repository share the same project ID (same root commit),
  so you cannot move sessions between clones of the same repo.
- The `global` project cannot be used as a **target** — only as a source
  (sessions are filtered by directory prefix).
