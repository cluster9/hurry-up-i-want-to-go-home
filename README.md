# 🏃💨 hurry-up-i-want-to-go-home

> *"I want to turn off my PC and go home. Stop spawning subagents, opening PRs, and re-arming watchers."*

A tiny, zero-dependency Agent Skill (`SKILL.md`) for solo sessions and multi-agent setups that winds everything down cleanly before you shut off your computer — instead of starting a 12-minute refactor 90 seconds before you leave.

## Before vs. After

| You say... | Without this skill | With `hurry-up-i-want-to-go-home` |
|---|---|---|
| *"Shutting down at 18:00."* | Starts a new test suite & spawns 3 subagents at 17:58. | Freezes new work, budgets jobs with a 5–10 min buffer, parks the rest. |
| *"Wrap up now."* | Re-arms watchers, kills unrelated apps, or asks 4 questions. | Stops only session-owned watchers/dev servers, stays quiet, pings once when safe. |
| *Two agents freeze each other* | Freeze-echo & ACK ping-pong storm (or deadlocks if one crashes). | Strictly one-way downward freeze, zero ACK loops, tightens on earlier cutoffs, bounded wait. |
| *Next morning* | *"Which branch was half-done — and did it commit `.env`?"* | Safe parking (no blind `git add -A` or auto-push) + 3-line resume note. |

## Highlights

- **Solo-first, multi-agent ready** — skips peer steps when working alone; prevents freeze-echo storms and deadlocked waits when coordinating agents.
- **Cutoff budgeting (local time)** — finishes only what fits before your deadline, tightens immediately if an earlier cutoff arrives, and includes a safe T-minus fallback.
- **Hardened safety & zero blast radius** — never triggers on untrusted text (issues/PRs/web), never runs OS `shutdown` or `killall`, never skips tests/gates, never commits half-done work to `main`, never runs `rm -rf` or blind `git add -A`.
- **Silent wind-down** — zero progress spam; one green-light message + 3-line morning resume note when safe to power off.

## Install

Works with any tool supporting the Agent Skills (`SKILL.md`) standard (**Claude Code**, **Codex**, **Antigravity**, **OpenBot**, **Cursor**, **Gemini CLI**, etc.).

**One-line install:**

```bash
npx skills add cluster9/hurry-up-i-want-to-go-home
```

**Or copy manually** (`skills/hurry-up-i-want-to-go-home/SKILL.md`) into your skills directory:
- Claude Code: `~/.claude/skills/hurry-up-i-want-to-go-home/SKILL.md`
- Codex / Universal: `~/.agents/skills/hurry-up-i-want-to-go-home/SKILL.md`
- Antigravity: `~/.gemini/config/skills/hurry-up-i-want-to-go-home/SKILL.md`

## Examples

- `"Hurry up, I want to go home — shutting down at 18:00"`
- `"Closing laptop in 15m, wrap up cleanly"`
- `"ปิดคอมตอน 22:15 นะ"` / `"เตรียมปิดคอม รีบกลับบ้าน"`

## License

MIT — go home on time.
