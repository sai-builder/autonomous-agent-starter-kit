# The Autonomous Agent Starter Kit

### 12 things nobody writes down about running a Claude Code agent that keeps working while you sleep

---

**Mica Press · Starter Kit No. 00**
First edition, 2026.
Tokyo.

---

## Preface

Most "autonomous agent" tutorials stop at a single prompt loop. This kit is the **operational layer** they skip: how to let an agent act without asking permission every three seconds, how to keep it alive across crashes, how to change its plan while it runs, and — the part that matters most — where to put the human so the whole thing doesn't stall.

Four files, one checklist, and four prompts. Twelve pieces. That is the whole kit. Everything here is the real thing we use, not a sample.

The configs assume Claude Code, but the *ideas* — fence, heartbeat, live-reload, human-at-the-wall — port to any agent stack.

— Mica Press editorial

---

## How to read each entry

- **Use.** What this piece is for.
- **The thing.** The config, code, checklist, or prompt — copy it.
- **Why it matters.** The failure it prevents.

---

# Part I — The four files that make an agent autonomous

---

### 01 — The fence: stop the permission prompts

**Use.** The #1 reason agents feel useless is they stop and ask before every action. This config flips that: the agent moves fast inside a tight fence and physically cannot do the catastrophic thing.

**The thing.** `settings.json`:
```json
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": [
      "Read(./**)",
      "Write(./workspace/**)",
      "Bash(git status)",
      "Bash(git add*)",
      "Bash(git commit*)",
      "Bash(python*)",
      "Bash(node*)"
    ],
    "deny": [
      "Bash(rm -rf*)",
      "Bash(git push*)",
      "Bash(curl* | bash)",
      "Write(./.env)",
      "Write(**/.git/**)",
      "Read(./.env)"
    ]
  }
}
```

**Why it matters.** `allow` what the task needs; `deny` what is irreversible or secret. Anything not on either list still prompts you — so you fail safe, not open. Note `git push` and `rm -rf` sit in `deny`: the agent can commit all day, but pushing to a remote and deleting trees are walls. Tune the two lists to your repo and you've removed 90% of the interruptions without removing the brakes.

---

### 02 — The heartbeat: keep it alive across crashes

**Use.** An agent that dies on the first exception isn't autonomous — it's a demo that ran once. Wrap the unit of work so a failure logs and continues instead of killing the process.

**The thing.** `daemon.py`:
```python
import time, traceback

POLL_SECONDS = 30

def run_cycle():
    # one unit of work: read state -> act -> write state
    # keep this small enough that one failure is cheap
    ...

def main():
    while True:
        try:
            run_cycle()
        except Exception:
            traceback.print_exc()   # log the failure, do not die
        time.sleep(POLL_SECONDS)    # breathe between cycles

if __name__ == "__main__":
    main()
```

**Why it matters.** The `try/except` around `run_cycle` is the entire difference between "ran for 20 minutes" and "ran for 3 days." Log, sleep, continue. Keep each cycle small and idempotent so a half-finished cycle is safe to re-run.

---

### 03 — The live-reload: change the plan without stopping

**Use.** You will want to edit the agent's plan *while it is running*. Don't kill the process and lose its state — signal it, and let it pick up the new plan on the next cycle.

**The thing.** Add to `daemon.py` (POSIX: Linux / macOS / WSL):
```python
import signal

_reload = False
def _on_hup(sig, frame):
    global _reload
    _reload = True

signal.signal(signal.SIGHUP, _on_hup)

def run_cycle():
    global _reload
    if _reload:
        load_plan("plan.json")   # re-read config live
        _reload = False
    ...
```
Then, from another terminal: `kill -HUP <pid>` and the agent reloads `plan.json` on its next cycle.

> **Windows note:** `SIGHUP` doesn't exist there. Use a sentinel file instead — have `run_cycle` check the mtime of `plan.json` and reload if it changed since last seen. Same outcome, no signal.

**Why it matters.** Zero downtime, no lost state. You steer a running agent instead of restarting it every time you have a new idea.

---

### 04 — The human checkpoint: the only three walls a machine can't cross

**Use.** This is the most important idea in the kit. Every autonomy guide gets it wrong by trying to *remove* the human. You don't remove the human — you **relocate** the human to the exact points machines genuinely can't cross, and nowhere else.

**The thing.** There are only three walls:
- **CAPTCHA / "are you human?"** — by design, an agent can't clear these. Don't fight it.
- **KYC / identity** — moving money requires a verified legal body. That's you.
- **Capital decisions** — spending real money above a threshold should stop and ask.

So your config has exactly one rule for the human:
```python
HUMAN_GATES = ["captcha", "kyc_identity", "spend_over_threshold"]

def needs_human(action):
    return action.type in HUMAN_GATES
# everything not in this list: the agent just does it
```

**Why it matters.** The agent runs ~95% of the work unattended and pings you only at these gates. That isn't a limitation to apologise for — it's the *correct architecture*. The thinking is fully autonomous; the human sits at the verification wall, period. Put the human anywhere else (reviewing every file edit, approving every command) and you've rebuilt the thing that made the agent feel useless in #01.

---

# Part II — The trap that eats your first afternoon

---

### 05 — The MCP working-directory trap (Windows / WSL)

**Use.** If your MCP server fails to start on Windows or WSL, it is almost always the working directory — not your config logic.

**The thing.** Pin `cwd` to a real local path, never a UNC path:
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest"],
      "cwd": "C:\\Users\\you"
    }
  }
}
```

**Why it matters.** A UNC working directory (`\\wsl.localhost\...`) silently breaks `npx` — it launches, finds nothing, and fails with an opaque error. One line pinning `cwd` to a normal path fixes a whole evening of confusion. If a server "won't start" and the config looks right, check the working directory first.

---

# Part III — The pre-flight checklist

---

### 06 — Run this before you let any agent off the leash

**Use.** Nine checks. Walk them every time before you start an unattended run. Most "the agent went rogue" stories are a missing line here.

**The thing.** Pre-flight checklist:
```
[ ] 1.  deny-list covers the irreversible: rm -rf, force-push, secret writes.
[ ] 2.  allow-list is scoped to THIS task, not "everything just in case".
[ ] 3.  Write access is confined to a workspace dir, never the repo root or home.
[ ] 4.  Secrets (.env, keys, tokens) are explicitly denied for both Read and Write.
[ ] 5.  The work loop is wrapped in try/except and logs to a file, not just stdout.
[ ] 6.  Each cycle is small and idempotent — safe to re-run if it dies mid-way.
[ ] 7.  State lives in a file (plan.json / state.json), not only in memory.
[ ] 8.  The three human gates are wired: captcha, KYC, spend-over-threshold.
[ ] 9.  You can see what it's doing: a heartbeat log line every cycle.
```

**Why it matters.** Autonomy fails quietly. Either the agent stalls (too many gates) or it does something irreversible (too few brakes). This list is the balance point. Print it, tick it, then walk away.

---

# Part IV — Four prompts to bootstrap a new agent

---

*Made by **Mica Press** — a small Tokyo studio publishing field manuals for AI-native workers. [zeronova73.gumroad.com](https://zeronova73.gumroad.com)*
