---
name: clean-continue
description: Distill the current session into a clean, self-contained continuation brief and launch a fresh Claude Code session seeded with it. Use when a session has gotten long/cluttered and you want a new context window that picks up seamlessly.
argument-hint: [optional focus / what the next session should prioritize]
---

You are performing a **clean continue**: capture everything the *next* session needs to take over THIS session's work with a fresh, uncluttered context window — then launch that new session, seed it with the brief, give it a lineage name the user can recognize at a glance, and sweep for anything that arrived too late to make the brief.

Optional steer from the user (fold into "Pending / next" if present): $ARGUMENTS

Do these in order. Keep your own chatter minimal; the deliverable is the brief + the launched, named session.

## 0. Inventory still-running background work (BEFORE writing the brief)

Users typically archive the old session as soon as the new one is up, and **archiving kills every harness-tracked thing this session started** — subagents, agent-team teammates, background Bash tasks, monitors, workflows. (Detached tmux sessions and OS-level scheduled jobs survive; harness tasks do not.) A new session is blind to all of it unless you tell it.

From your own context, list EVERYTHING you started that may still be running. For each one, do exactly one of:
1. **Harvest** — if it's seconds from done and its result matters, wait for it and fold the result into the brief.
2. **Stop cleanly** — `TaskStop` anything whose output you no longer need. Orphaned agents keep waking and burning tokens on stub responses long after you've stopped reading them. NOTE: a stopped parent agent may leave live TEAMMATES — if TaskStop errors with "Running teammates: X@team", stop each by that name.
3. **Document for takeover** — if it must outlive you, it can't (archive kills it). Put a **"Running work — assume DEAD on archive"** section in the brief: what it was doing, why, its output-file path (results written so far may be salvageable), the expected outcome, and the exact re-spawn recipe (prompt/command). The new session re-launches it; it does not "resume" it.

## 1. Distill the session into a continuation brief

Write a tight, SELF-CONTAINED brief covering ONLY what the next session needs — not a raw history dump. Assume the reader has ZERO prior context. Sections:
- **Objective** — what we're ultimately trying to accomplish.
- **Session lineage** — the lineage name you'll assign in step 3a (e.g. `api-17`), its predecessor (this session's name), and one line on what this track IS vs. any sibling tracks (e.g. "api = backend/API work; ui = frontend track"). Successors increment the same track.
- **Current state** — where things stand right now: project dir, git branch, HEAD short-sha, deploy/live status, anything in-flight. **Check for sibling sessions/worktrees** (`git worktree list`, recent origin commits you didn't make) — never write "no other active session" unless you verified it seconds ago; a wrong claim here breaks push safety.
- **Done this session** — bullets of completed, *verified* work (note how each was verified).
- **Pending / next** — unfinished work, ordered; weave in the user's steer above. Include any user decisions given this session VERBATIM (they are final — successors must not re-ask).
- **Running work — assume DEAD on archive** — from step 0, if anything was documented for takeover. Omit the section if empty.
- **Key paths & commands** — repo dir, important files, the exact build / test / deploy / verify commands that work here.
- **Gotchas** — the non-obvious traps a newcomer would step on (e.g. dev server hitting a prod DB, multi-session worktrees, auth-disable tricks, deploy-verification method).
- **First move** — the single concrete thing the next session should do first. Always include: "independently confirm current state before acting — origin may have moved past this brief."
Make it skimmable (bullets, short lines).

## 2. Save the brief
```bash
mkdir -p ~/.claude/continuations
TS=$(date +%Y%m%d-%H%M%S)
SLUG=$(basename "$PWD")            # project dir name, or "session"
BRIEF="$HOME/.claude/continuations/${SLUG}-${TS}.md"
```
Write the brief to `$BRIEF` (use the Write tool). Echo the absolute path.

## 3. Launch a fresh remote-controllable session (DETACHED TMUX)
**Do NOT use osascript / Terminal.app / a GUI terminal.** A detached tmux session needs no GUI and no OS Automation permission, so it never hangs waiting on a desktop. The new session runs `--dangerously-skip-permissions` (so it never stalls on a permission prompt while you're away) with `/remote-control` active, so you can drive it from your phone or any browser at **claude.ai/code** — that's the whole point: keep going on the same work in a fresh context, controllable remotely.

> Requirements: `tmux` and `python3` on PATH, and a `claude` binary. Install tmux with `brew install tmux` (macOS) or `apt install tmux` / your distro's package manager (Linux).

### 3a. Pick the lineage name FIRST
Users often run several sessions per project and identify them by name in the claude.ai/code session list. Random auto-names force them to open each session just to see what it is. Fix that:

1. **Find this session's own name.** You know your own bridge session id (it appears in your instructions as a `claude.ai/code/session_…` URL, e.g. in the commit-trailer block). Look it up:
```bash
MY_BRIDGE="session_XXXX"   # ← your own id, from the claude.ai/code URL in your instructions
python3 - "$MY_BRIDGE" <<'PY'
import json, glob, os, sys
want = sys.argv[1]
for f in glob.glob(os.path.expanduser("~/.claude/sessions/*.json")):
    try: d = json.load(open(f))
    except Exception: continue
    if d.get("bridgeSessionId") == want:
        print(d.get("name", "")); break
PY
```
2. **Derive the new name `<track>-<n>`. The PRIMARY rule is: take the predecessor's name and add one.** The track word is NEVER hardcoded or picked from a menu — whatever the predecessor is called, keep it verbatim: `elephant-22` → `elephant-23`, `main-18` → `main-19`. Predecessor's name, in order of authority:
   1. **The stored session name**, if it's a lineage name (short track word + number where the track is NOT just the repo/directory slug) → increment it.
   2. **What the user has CALLED this session in conversation** ("the API session", "API 16"), even when the stored name is a random auto-name → lowercase it and increment ("API 16" → `api-17`). Check the conversation for this BEFORE falling through — a session the user knows by name must not spawn a `-1` successor.
   3. **Only if neither exists** (random stored name AND the user never named it): start a NEW lineage — derive one lowercase word (two max, hyphenated) for the workstream, scan all `~/.claude/sessions/*.json` names for `^<track>-(\d+)$`, use max+1. A brand-new track correctly starts at 1.
   Never reset an existing lineage back to 1. Record the chosen name in the brief's **Session lineage** section (you wrote a placeholder in step 1 — fill in the real name now if it changed).

### 3b. Launch, name, and seed
```bash
DIR="$PWD"; SESS="continue-${TS}"; NEWNAME="<track>-<n>"   # from 3a
# Make sure tmux is reachable regardless of platform / shell (Homebrew on Apple Silicon,
# Homebrew on Intel, and standard Linux locations all covered):
export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:$PATH"
command -v tmux >/dev/null || { echo "tmux not found — install it (brew install tmux / apt install tmux) and re-run"; exit 1; }
CLAUDE_BIN="$(command -v claude || echo claude)"
tmux kill-session -t "$SESS" 2>/dev/null
tmux new-session -d -s "$SESS" -x 220 -y 50 -c "$DIR" "$CLAUDE_BIN --dangerously-skip-permissions"
sleep 6                                           # wait for claude to boot
tmux send-keys -t "$SESS" "/rename $NEWNAME" Enter
sleep 2
tmux send-keys -t "$SESS" '/remote-control' Enter # enable Remote Control (renders the claude.ai/code URL + bridges the session)
sleep 5
# Seed the handoff task. NOTE: the first Enter often only TYPES the text; send a 2nd Enter to actually submit.
tmux send-keys -t "$SESS" "Read the continuation brief at $BRIEF in full, then independently confirm current state (git status/log, live deploy, sibling sessions) before doing anything — origin may have moved past the brief. Your FIRST line of output to the user must be a one-line identity tag: your lineage name plus a 2-4 word task summary (e.g. '[$NEWNAME] auth refactor + test cleanup') so the user can identify this session at a glance. Then continue from the brief First move. Do not redo work already done." Enter
sleep 1; tmux send-keys -t "$SESS" Enter
# Build the tappable URL from the session's bridgeSessionId (steadier than grepping the transient pane line)
sleep 2
URL=$(python3 - "$DIR" <<'PY'
import json, glob, os, sys
want = sys.argv[1]; best = None
for f in glob.glob(os.path.expanduser("~/.claude/sessions/*.json")):
    try: d = json.load(open(f))
    except Exception: continue
    if d.get("cwd") == want and d.get("bridgeSessionId"):
        if best is None or d.get("startedAt", 0) > best[0]:
            best = (d.get("startedAt", 0), d["bridgeSessionId"])
print("https://claude.ai/code/" + best[1] if best else "")
PY
)
echo "REMOTE URL: ${URL:-'(bridge not registered yet — wait 3s and re-run the python block)'}"
echo "tmux session: $SESS   (attach locally with: tmux attach -t $SESS)"
```
**Verify the rename took** (the `name` field of the newest session json for this cwd should equal `$NEWNAME`); if `/rename` failed, don't retry forever — the seeded identity-tag line is the fallback.

The URL format is `https://claude.ai/code/session_<24-char-alphanum>` (it IS the `bridgeSessionId`). A "1 MCP server failed" / "N setup issues" line in the pane is usually harmless. Use a unique `$SESS` per run so overlapping tmux targets don't collide.

## 4. Post-launch late-info sweep (MANDATORY — do not skip)

The brief captures what you knew when you wrote it. Users often send more messages **with** the /clean-continue invocation or **immediately after** it — those must not be lost (a recurring real failure mode of session handoffs). Now that the new session exists:

1. **Re-scan your own recent context** for anything not yet in the brief:
   - user messages that arrived alongside or after the /clean-continue command (including mid-turn "sent while you were working" notes),
   - decisions, corrections, or new asks in them,
   - state that drifted while you were writing (re-run `git fetch && git log --oneline -3 origin/<default-branch>`; a sibling session may have merged something),
   - late task-notifications from background work.
2. If ANYTHING surfaced: **append a dated `⚠️ ADDENDUM` section to the bottom of `$BRIEF`** (never rewrite the body — the new session may already be reading it) **AND** push the same content straight into the live session:
```bash
tmux send-keys -t "$SESS" "ADDENDUM from the outgoing session (also appended to the brief — re-read its bottom section): <the new info, compressed but complete>" Enter
sleep 1; tmux send-keys -t "$SESS" Enter
```
3. **Watch for ~60 more seconds** (capture-pane) that the new session acknowledged the seed prompt and is moving. If the user sends yet more messages to YOU after this point, relay each the same way (append + send-keys) — you are a relay until archived, not a worker.

## 5. Report and stand down
Tell the user, briefly:
- **the REMOTE URL** (`https://claude.ai/code/session_…`) front and center — that's what they tap to drive the new session from a phone or browser. This is the deliverable.
- **the lineage name** you assigned (`<track>-<n>`) — that's how the session appears in their session list.
- the brief path (so they can read/edit it),
- the tmux session name (`continue-…`) for local attach,
- whether any background work was stopped or documented in step 0, and whether the step-4 sweep relayed anything,
- that they can safely archive THIS session once the new one is up (anything left running dies with it — which is why step 0 mattered).
Do NOT end or clear the current session yourself — just hand off and stop. If more user messages arrive before archive, keep relaying them (step 4.3).
