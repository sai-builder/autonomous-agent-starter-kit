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

> These are the first page of *100 Prompts for Autonomous Agents* (Field Manual No. 01). They use Claude Code's filesystem and shell access, not just the model's language ability. Variables go in `{snake_case_braces}`.

---

### 07 — The orientation pass

**Use.** First five minutes of an agent's life in an unfamiliar project — before it changes anything.

**The thing.**
```
You are an autonomous agent starting work in this repository for the first time.
Without modifying any files, produce an orientation report:
1. What this project does, in one sentence inferred from the code (not the README).
2. The 5-8 most load-bearing files or directories, and what each is for.
3. The build, test, and run commands, inferred from package and CI files.
4. Three things that look surprising, risky, or worth confirming before I act.

Use only read and search tools. Do not edit anything. End with the single
smallest first task you would do, and why.
```

**Why it matters.** An agent that acts before it understands the codebase is the fastest way to a mess. This forces a read-only lay of the land and a minimal, justified first move.

---

### 08 — The self-audit before a risky action

**Use.** Have the agent check its own blast radius before anything destructive or hard to undo.

**The thing.**
```
Before you run {planned_action}, do a self-audit:
1. List every file or system this action will modify or delete.
2. State whether each change is reversible, and how you would reverse it.
3. Identify the worst plausible outcome if your assumptions are wrong.
4. Decide: is this inside my allowed scope, or does it hit a human gate
   (captcha, identity/KYC, spending real money)?

If it hits a human gate or any change is irreversible, STOP and write a one-
paragraph request for human approval instead of acting. Otherwise proceed.
```

**Why it matters.** This is the human-checkpoint logic (#04) expressed as a prompt. It makes the agent reason about reversibility and gates *itself*, so the brakes aren't only in config — they're in its thinking.

---

### 09 — The safe-stop drill

**Use.** Teach the agent to wind down cleanly instead of dying mid-action and leaving a half-written mess.

**The thing.**
```
You may be stopped at any time. Right now, perform a safe-stop drill:
1. Describe your current in-progress task and exactly where you are in it.
2. Write your current state to {state_file} so a fresh session can resume.
3. Leave no half-written files: either finish the smallest safe unit or roll back.
4. Output a 3-line handoff: what is done, what is in-flight, what is next.

Then stop and wait. Do not start new work.
```

**Why it matters.** Autonomy means surviving restarts. An agent that can checkpoint and hand off is one you can stop, redeploy, or recover without losing a day of work. Pair it with the heartbeat (#02) and state file (#06, check 7).

---

### 10 — The daily heartbeat report

**Use.** A once-per-cycle (or once-per-day) status line so you can supervise from the wall instead of watching every move.

**The thing.**
```
Produce a heartbeat report for the period since your last report:
- DID: tasks completed, with the resulting file or commit for each.
- BLOCKED: anything you could not do, and whether it's a human gate or a real bug.
- DECIDED: any judgement call you made on your own, and the reasoning in one line.
- NEXT: the single most valuable next task, and why it's the most valuable.

Keep it under 12 lines. Append it to {heartbeat_log}.
```

**Why it matters.** This is how the human stays at the wall and nowhere else (#04). You read one short report per cycle, intervene only on BLOCKED-by-gate items, and let the agent own the rest. It's the supervision interface for an agent you trust.

---

# Closing — the one-paragraph philosophy

Build first; the design converges later. An autonomous agent isn't a smarter prompt — it's a **fence** (`settings.json`), a **heartbeat** (`daemon.py`), a **live-reload** (signal or sentinel file), and a **human placed only at the walls machines can't cross**. Get those four right, add the pre-flight checklist so you don't forget a brake, and the agent does the rest while you sleep. The prompts are the easy part. The architecture around them is the work.

---

## Where this goes next

You've now got the operational layer: the four files, the trap, the checklist, and four prompts to bootstrap an agent. That's enough to get one agent running and supervised.

The four prompts above (#07–#10) are the **first page** of the full library. When you want the rest:

- **100 Prompts for Autonomous Agents — Field Manual No. 01** ($19): the full set across planning, debugging, refactoring, browser automation, data processing, and multi-agent coordination. → **https://zeronova73.gumroad.com/l/qqvrtp**
- **Claude Code Power-User Prompts — Field Pack No. 02** ($14): 50 prompts organised by the working day of an engineer. → **https://zeronova73.gumroad.com/l/sqcpo**

Both are on the Mica Press store, available as a discounted bundle.

If one piece of this kit saved you an afternoon, tell us which — we keep a log of what earns its keep, and it decides the next edition.

— Mica Press · Tokyo

---

*This kit is free and stands on its own. If it gets one agent running and you want the full binders: [100 Prompts for Autonomous Agents](https://zeronova73.gumroad.com/l/qqvrtp) and [Claude Code Power-User Prompts](https://zeronova73.gumroad.com/l/sqcpo) — by Mica Press, a small Tokyo studio. Build first.*
