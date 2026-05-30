---
name: dev-journal
description: >
  Automatically append concise dev journal entries to DEV_JOURNAL.md in the
  project root whenever a major code decision is made during a session. Trigger
  this skill after any architectural choice, library selection, pattern adopted,
  approach changed, or meaningful trade-off resolved. Also trigger when the user
  says "log this", "journal this", "note this down", or "append to journal".
  Do NOT wait to be asked if a major decision just happened — proactively log it.
---

# Dev Journal Skill

Appends brief, timestamped entries to `DEV_JOURNAL.md` in the current project
root. Entries are short bullets — signal over noise.

---

## When to trigger

Log an entry automatically after any of the following:

- A library or tool is chosen over alternatives
- An architectural pattern is adopted (e.g. "we'll use server actions not API routes")
- An approach is changed or reversed (e.g. "switched from X to Y because...")
- A non-obvious constraint is discovered (e.g. "edge runtime incompatible with SDK")
- The user explicitly asks to log something

---

## Entry format

Keep entries to **5 lines max**. Use this structure:

```
### YYYY-MM-DD HH:MM — <one-line topic>
- **Decision:** what was decided
- **Why:** the reason or constraint that drove it
- **Alt considered:** what else was on the table (omit if none)
- **Files:** files created or touched (omit if not yet known)
- **Watch out:** any gotcha or follow-up risk (omit if none)
```

Only include lines that have real content — omit blank/NA fields entirely to
stay under 5 lines.

---

## How to write the entry

1. Infer the timestamp from context or use `date` via bash if available.
2. Derive the topic from the conversation — be specific, not generic.
   - ✅ "Moved Trigger.dev calls to Rust layer"
   - ❌ "Made a decision about the backend"
3. Write the entry, then append it to `DEV_JOURNAL.md`.

---

## Appending to the file

Use bash to append. If `DEV_JOURNAL.md` does not exist, create it with a header first.

```bash
# Create file if it doesn't exist
if [ ! -f DEV_JOURNAL.md ]; then
cat > DEV_JOURNAL.md << 'HEADER'
# Dev Journal

A running log of decisions made while building this project.
Auto-maintained by Claude during development sessions.

---
HEADER
fi

# Append the entry
cat >> DEV_JOURNAL.md << 'ENTRY'

### 2026-05-30 14:32 — <topic here>
- **Decision:** ...
- **Why:** ...
- **Files:** ...
ENTRY
```

Always append — never overwrite the file.

---

## After logging

Confirm briefly inline, e.g.:

> 📓 Logged to `DEV_JOURNAL.md` — "Moved auth to Rust command layer"

Keep it one line. Don't repeat the full entry back unless asked.

---

## Example entries

```md
### 2026-05-30 10:14 — Chose Next.js over Tauri for this project
- **Decision:** Switched from Tauri/Rust to Next.js
- **Why:** Already had an existing Next.js dir; simpler deployment
- **Alt considered:** Keeping Tauri for desktop distribution

### 2026-05-30 11:02 — Trigger.dev calls moved to API route
- **Decision:** `/api/trigger/route.ts` handles all Trigger.dev calls
- **Why:** Keeps secret key off the client
- **Files:** `app/api/trigger/route.ts`

### 2026-05-30 14:45 — Dropped edge runtime for Trigger.dev route
- **Decision:** Using nodejs runtime on the Trigger.dev API route
- **Why:** Trigger.dev SDK incompatible with edge runtime
- **Watch out:** Cold starts possible on serverless — monitor latency
```

---

## Notes

- Always append to the **project root** `DEV_JOURNAL.md`, not a subfolder.
- If you don't have bash access, write the entry as a markdown block in chat
  and instruct the user to paste it in manually.
- Entries should read like notes from a senior dev to their future self —
  terse, specific, and decision-focused.
