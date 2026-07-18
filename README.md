# clean-continue

**Beat the long-session context wall in Claude Code — without losing your place.**

`/clean-continue` is a Claude Code slash command that takes a session which has gotten long and cluttered (200k–300k tokens of accumulated context), distills it into a tight, self-contained continuation brief, and **launches a brand-new session seeded with that brief** — running detached and remote-controllable so you can keep driving the same work from your phone or any browser at [claude.ai/code](https://claude.ai/code).

You get a fresh, clean context window that picks up exactly where you left off. No copy-pasting, no "where were we?", no babysitting a terminal.

---

## The problem it solves

Long Claude Code sessions accumulate context. The longer a session runs, the more tokens get spent re-reading history, and the more cluttered the model's working memory becomes. Eventually you want a fresh start — but starting fresh normally means losing everything the session figured out.

`/clean-continue` gives you the best of both: **a clean context window AND continuity.** It writes down only what the *next* session needs (objective, current state, what's done, what's pending, key commands, gotchas, first move), then boots a new session and hands it that brief.

And because the new session launches with Remote Control enabled, you get a tappable `claude.ai/code` URL — so you can keep going from your phone while you're away from your desk.

---

## What it does, step by step

1. **Inventories background work first.** Archiving the old session kills its subagents, background tasks, and monitors — so before anything else, the command harvests what's about to finish, stops what's no longer needed, and documents anything the new session must re-launch (in a "Running work — assume DEAD on archive" brief section).
2. **Distills** the current session into a self-contained brief (saved to `~/.claude/continuations/<project>-<timestamp>.md`), including any decisions you gave verbatim so the next session never re-asks them.
3. **Launches** a fresh Claude Code session in a detached `tmux` session — no GUI terminal, no OS automation permissions required.
4. **Names the new session** with an incrementing lineage name (`api-16` → `api-17`) via `/rename`, so you can tell your sessions apart in the claude.ai/code list without opening them. Its first output line is an identity tag (`[api-17] auth refactor + test cleanup`) as a belt-and-suspenders fallback.
5. **Enables Remote Control** (`/remote-control`) in the new session and prints a `https://claude.ai/code/session_…` URL you can open anywhere.
6. **Seeds** the new session with a task: read the brief, independently re-verify current state (git may have moved past the brief — sibling sessions happen), then continue from the "First move" — without redoing finished work.
7. **Sweeps for late info.** Messages you sent along with (or right after) `/clean-continue` are re-scanned and relayed into the new session — appended to the brief as a dated ADDENDUM *and* injected directly. The old session keeps relaying anything further you send until you archive it.
8. **Hands off** and stops. The old session stays intact until you choose to archive it.

---

## Install

```
/plugin marketplace add willienash1981/clean-continue
/plugin install clean-continue@clean-continue
```

Then run it in any session:

```
/clean-continue
```

Optionally pass a focus for what the next session should prioritize:

```
/clean-continue finish the migration and deploy, skip the docs for now
```

### Manual install (no plugin)

If you'd rather not use the plugin system, just copy the command file into your personal commands directory:

```bash
curl -fsSL https://raw.githubusercontent.com/willienash1981/clean-continue/main/plugins/clean-continue/commands/clean-continue.md \
  -o ~/.claude/commands/clean-continue.md
```

It will be available as `/clean-continue` immediately.

---

## Requirements

- **Claude Code** with the Remote Control feature (the `/remote-control` command).
- **tmux** on your `PATH` — `brew install tmux` (macOS) or `apt install tmux` (Linux).
- **python3** on your `PATH` (used to resolve the remote-control URL; ships with macOS and most Linux distros).
- A `claude` binary on your `PATH`.

Works on macOS (Apple Silicon and Intel) and Linux. The launch logic auto-detects common `tmux`/`claude` locations.

> **Note:** the new session runs with `--dangerously-skip-permissions` so it never stalls on a permission prompt while you're away. Only use this on work you trust to run unattended — that's the design tradeoff that makes remote, hands-off continuation possible.

---

## How the remote URL works

The launched session registers a `bridgeSessionId` in `~/.claude/sessions/*.json`. The command reads the newest session matching your current directory and builds the URL `https://claude.ai/code/<bridgeSessionId>`. Open it on your phone or in a browser and you're driving the fresh session live.

If the URL prints as "(bridge not registered yet…)", wait a few seconds and re-run the small Python block at the end of the command — the bridge just hadn't finished registering.

---

## Gotchas

- **First Enter sometimes only types.** When seeding the handoff task via `tmux send-keys`, the first Enter occasionally just inserts the text without submitting — the command sends a second Enter to be safe.
- **"1 MCP server failed" / "N setup issues"** in the new pane is usually harmless startup noise.
- **Use a unique tmux session name per run** (the command does this with a timestamp) so overlapping launches don't collide.
- **Don't use osascript / Terminal.app.** Detached tmux is deliberate — it needs no GUI and no macOS Automation permission, so it never hangs waiting on the desktop.

---

## License

MIT © Bill Nishanian. See [LICENSE](LICENSE).
