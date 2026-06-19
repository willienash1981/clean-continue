---
name: clean-continue
description: Distill the current session into a clean, self-contained continuation brief and launch a fresh Claude Code session seeded with it. Use when a session has gotten long/cluttered and you want a new context window that picks up seamlessly.
argument-hint: [optional focus / what the next session should prioritize]
---

You are performing a **clean continue**: capture everything the *next* session needs to take over THIS session's work with a fresh, uncluttered context window — then launch that new session and seed it with the brief.

Optional steer from the user (fold into "Pending / next" if present): $ARGUMENTS

Do these in order. Keep your own chatter minimal; the deliverable is the brief + the launched session.

## 1. Distill the session into a continuation brief
Write a tight, SELF-CONTAINED brief covering ONLY what the next session needs — not a raw history dump. Assume the reader has ZERO prior context. Sections:
- **Objective** — what we're ultimately trying to accomplish.
- **Current state** — where things stand right now: project dir, git branch, HEAD short-sha, deploy/live status, anything in-flight.
- **Done this session** — bullets of completed, *verified* work (note how each was verified).
- **Pending / next** — unfinished work, ordered; weave in the user's steer above.
- **Key paths & commands** — repo dir, important files, the exact build / test / deploy / verify commands that work here.
- **Gotchas** — the non-obvious traps a newcomer would step on (e.g. dev server hitting a prod DB, multi-session worktrees, auth-disable tricks, deploy-verification method).
- **First move** — the single concrete thing the next session should do first.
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

```bash
DIR="$PWD"; SESS="continue-${TS}"
# Make sure tmux is reachable regardless of platform / shell (Homebrew on Apple Silicon,
# Homebrew on Intel, and standard Linux locations all covered):
export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:$PATH"
command -v tmux >/dev/null || { echo "tmux not found — install it (brew install tmux / apt install tmux) and re-run"; exit 1; }
CLAUDE_BIN="$(command -v claude || echo claude)"
tmux kill-session -t "$SESS" 2>/dev/null
tmux new-session -d -s "$SESS" -x 220 -y 50 -c "$DIR" "$CLAUDE_BIN --dangerously-skip-permissions"
sleep 6                                           # wait for claude to boot
tmux send-keys -t "$SESS" '/remote-control' Enter # enable Remote Control (renders the claude.ai/code URL + bridges the session)
sleep 5
# Seed the handoff task. NOTE: the first Enter often only TYPES the text; send a 2nd Enter to actually submit.
tmux send-keys -t "$SESS" "Read the continuation brief at $BRIEF in full, then independently confirm current state (git status/log, live deploy) before doing anything. Then continue from the brief First move. Do not redo work already done." Enter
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
The URL format is `https://claude.ai/code/session_<24-char-alphanum>` (it IS the `bridgeSessionId`). A "1 MCP server failed" / "N setup issues" line in the pane is usually harmless. Use a unique `$SESS` per run so overlapping tmux targets don't collide.

## 4. Report and stand down
Tell the user, briefly:
- **the REMOTE URL** (`https://claude.ai/code/session_…`) front and center — that's what they tap to drive the new session from a phone or browser. This is the deliverable.
- the brief path (so they can read/edit it),
- the tmux session name (`continue-…`) for local attach,
- that they can safely close THIS session once the new one is up.
Do NOT end or clear the current session yourself — just hand off and stop.
