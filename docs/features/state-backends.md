# State Backends

State backends in Squad manage the persistence of team state—such as agent charters, decision logs, and session histories—ensuring they survive Git operations like branch switching without polluting your diffs or requiring manual intervention.

## Overview

By default, Squad stores state in the `.squad/` directory within your working tree. However, this can lead to issues when switching branches, as state might not carry over or could accidentally be committed. State backends solve this by leveraging Git's native storage mechanisms, keeping state isolated and persistent.

### Key Benefits
- **Branch-Safe Persistence:** State remains accessible across `git checkout` or `git switch`.
- **Clean Diffs:** No accidental inclusion of state files in commits.
- **Git Integration:** Uses refs, notes, or branches for reliability and auditability.

## Available Backends

### worktree (Default)
- **Description:** Stores state files directly in `.squad/` (e.g., `agents/history.md`).
- **Pros:** Simple, no extra Git setup, immediate visibility.
- **Cons:** Lost on branch switches; may appear in diffs if not ignored.
- **Use Case:** Small projects or when persistence isn't critical.

### git-notes
- **Description:** Serializes all state as a JSON blob attached to the current commit via `git notes` (ref: `refs/notes/squad`).
- **Pros:** Survives branch switches; lightweight and Git-native.
- **Cons:** Potential conflicts if notes are edited manually; requires a clean commit history.
- **Use Case:** Teams needing persistence without new branches.

### orphan
- **Description:** Maintains state in an isolated orphan branch (`squad-state`), with no shared history to the main repo.
- **Pros:** Fully isolated; easy to prune or reset; survives all Git operations.
- **Cons:** Creates a new branch; slightly more complex Git interactions.
- **Use Case:** Large teams or long-term projects where state isolation is key.

## Configuration

### Via .squad/config.json
Add or update the `stateBackend` field:
```json
{
  "version": 1,
  "stateBackend": "git-notes"
}