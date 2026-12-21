# COOK_SKILLS.md

> Reference doc for the **Cook** skill — an autonomous visual-build loop
> for agentic coding tools (Claude Code, Kilo Code, Cursor).
>
> Read this when:
> - You are about to do a visual build (3D, motion, polished UI)
> - You need a structured approach to match references
> - You want to learn the reusable patterns (zero-context critics,
>   calibration offset, numeric bar, state files, anti-premature-done)
>
> Not for: backend work, API work, database work.

---

## What is Cook?

A skill that turns an AI agent into a **long-running visual builder**.
Give it a target, a numeric bar, and time. It loops autonomously:
build -> render -> compare -> critique -> fix -> repeat, until the
work holds up next to the references.

Runs of 10-40 hours or more. Made for 3D worlds in code (three.js,
WebGL, shaders), code-rendered films, launch and motion videos,
games, and polished UI that must hold up next to references.

Philosophy: *"Give your agent a target, a bar, and time, then let
it cook."*

---

## Trigger Words

- `/cook`, `$cook`
- "cook", "go cook", "let it cook"
- "iterate until it matches"
- "match the references"
- "99%", "99.9%", "9/10 minimum", "at least 8h"
- Attaching reference images and asking for a recreation in code

---

## The Cook Loop (8 steps)

1. **Intake (once)** — Ask all open questions in one message, each
   with a default. After this, never ask another question.
2. **Target** — Study every reference at full size. Write SHOTS.md.
   Motion refs analyzed frame by frame. Never copy one element 1:1.
3. **Bar** — A number per dimension (composition, light, color,
   materials, detail density, motion). Stills: 99.9% similarity.
   Video: out of 10. Calibrate for model overconfidence.
4. **Rules** — Zero external assets (code only, when point is the
   flex). Slop ban list. Color matches references. Weak GPU: cheap
   realtime, quality from offline rendering.
5. **Time** — Minimum 8h for demos. Log start time. Pace usage
   (~20% per hour, ~99% per window, never 100%). Depth over breadth.
6. **Loop** — Build harness first. Each round: focus, fix, render,
   compare, measure, score with fresh-context critics, log, send
   stills to user, run stop check.
7. **Gate** — Send stills after every round. User feedback beats
   critic priorities. Never start final render before approval.
8. **Ship** — After approval: render final, check file, publish
   (only if BRIEF.md allows).

---

## State Files

All state lives in `cook/` at project root.

| Path | Holds |
|---|---|
| `cook/BRIEF.md` | Target, bar, rules, time, deliverable, permissions |
| `cook/SHOTS.md` | One shot per reference, with what to take from it |
| `cook/ROUNDS.md` | Ledger, one entry per round |
| `cook/refs/` | References, numbered R01/R02 (images), V01/V02 (videos) |
| `cook/stills/rNN/` | Renders for round NN |
| `cook/compare/rNN/` | Side-by-side images for round NN |

**Resume logic:**
- BRIEF.md exists, not shipped -> resume (read BRIEF, SHOTS, 2 ROUNDS
  entries, start next round)
- After context compaction -> do the same before next action
- `cook/` holds shipped run -> move to `cook-archive/<date>/`, start
  over

---

## Stop Check

Stop only when ALL of these are true:
- Every dimension in every shot meets the bar, by critic median
  after calibration
- Time floor reached
- User approved stills, final deliverable rendered and file checked

Done before the floor means the bar was read too low. Reread
references, check far distance, color, weakest shot, start another
round.

---

## Never (Guardrails)

- Ask a question after intake
- Start final render before user approves stills
- Copy one reference element 1:1
- Let your own score decide a stop
- Report a number you did not measure or a check you did not run
- Use 100% of a usage window
- Put API keys, tokens, or private information in anything you publish

---

## Companion Files Needed (SKILL.md alone is not enough)

- `references/intake.md` — step 1 questions, defaults, writing BRIEF.md
- `references/target-and-bar.md` — steps 2-3: references, shot list,
  motion analysis, rubric, calibration, measuring
- `references/loop-and-critics.md` — steps 6-7: round details, critic
  prompts, user feedback, pacing, long runs
- `references/rules.md` — step 4, and whenever adding anything visible
  or audible
- `references/ship.md` — step 8: final render, video spec, repo,
  honest numbers, privacy scan
- `templates/brief.md` — user-written brief
- `templates/ROUNDS.md` — copy to `cook/ROUNDS.md` at start of run
- `scripts/side-by-side.mjs` — every round (Node 18+ and ffmpeg)

---

## Setup

### Claude Code (CLI)

1. Place SKILL.md + companion files in:
   - User-level: `~/.claude/skills/cook/`
   - Project-level: `.claude/skills/cook/`
2. Companion files must be in the same folder:
   - `references/`
   - `templates/`
   - `scripts/side-by-side.mjs`
3. Trigger: `/cook` or `$cook` in session

### Kilo Code (VS Code)

- Check Kilo Code docs for skill path (`.kilocode/skills/` or global
  config)
- If Kilo does not support skill format:
  - Store SKILL.md as reference doc
  - Manually prompt: "Read SKILL.md and follow the Cook Loop"
  - Or use MCP pattern to inject instructions

### Dependencies

- Node.js 18+ (for `side-by-side.mjs`)
- ffmpeg (for side-by-side images)
- Full companion file package (SKILL.md alone is not enough)

---

## When to Use / When Not to Use (for our projects)

| Project | Use Cook? | Why |
|---|---|---|
| Document Vault backend | No | Backend is not visual |
| Document Vault frontend UI | Maybe | UI polish is a Cook use case |
| Pix N Purpose event UI (internship) | Yes, if UI polish needed | Gamified event UI must look polished |
| Portfolio visual demos | Yes | 3D / motion demos |
| Launch videos | Yes | Motion video use case |

---

## Reusable Patterns (learn these even if you never run Cook)

1. **Zero-context critics** — subagents with zero context get only the
   side-by-side images and the rubric. Their score is decisive; yours
   is only logged. Defeats self-bias.
2. **Calibration offset** — models rate themselves too high. Log the
   gap between user estimate and model estimate, apply to every later
   score.
3. **Numeric bar** — "make it good" fails. "99.9% similarity" or
   "9/10 minimum" works. Applies to code quality too: "0 lint errors,
   100% test pass, p95 < 100ms".
4. **State files as memory** — `cook/` folder survives context resets.
   Same pattern as `dev-handbook/`, `TASKS.md`.
5. **Anti-premature-done** — "Never stop when it first works." Applies
   to backend: when tests pass, check edge cases, security, perf.
6. **Autonomy after intake** — after brief, agent decides and logs.
   Never asks again.
7. **User feedback beats critic priorities** — supervisor decides.
   Same pattern as our supervisor-builder-PM roles.

---

## How Cook Fits Our Workflow

- **Kilo** (builder) — would run Cook when doing visual build
- **Claude** (PM/architect) — writes brief, defines bar
- **You** (supervisor) — approves stills, gives feedback
- **No conflict** with backend tasks (Tasks 1-11 in Document Vault)

If we ever do visual work:
1. Install Cook skill in the builder agent
2. Run intake, fill `cook/BRIEF.md`
3. Let loop run
4. Approve stills at Gate
5. Ship

---

## References

- SKILL.md (this skill's main file)
- references/intake.md
- references/target-and-bar.md
- references/loop-and-critics.md
- references/rules.md
- references/ship.md
- templates/brief.md
- templates/ROUNDS.md
- scripts/side-by-side.mjs

---

*Last updated: Day 5.*