# HERMES_VET.md — Vetting Hermes Agent for the Indago Atlas Blender Pipeline

**Date:** 2026-05-23
**Prepared by:** Claude Code (cloud session, branch `claude/hermes-ai-integration-research-AgO6S`)
**Subject:** Does NousResearch's *Hermes Agent* replace or layer on top of our autonomous render/email/approval loop?

> **Read this first — two caveats that shape the whole doc:**
>
> 1. **Save path.** You asked for this at `D:\Projects\INDAGO_ATLAS\PRODUCTION\HERMES_VET.md`. This research ran in a **Linux cloud container** (the `command-center` repo), which has no access to your `D:\` drive. The file is committed here in the repo instead — copy it to the production path locally.
> 2. **Comparison basis.** I could **not** read your existing code at `D:\IndagoAtlas\Scripts\autonomous\` — that path isn't in this container. The comparison below is against the *system as you described it* (an autonomous Blender **render → email → approval** loop), not against the actual source. Treat the "what we already have" column as your description, not a code audit. Re-run the comparison locally where the code is readable if you need it authoritative.

---

## TL;DR / Bottom line

- **Hermes Agent is real, legitimate, and open source** (MIT, by Nous Research). It is *not* vaporware, but most of the "Claude + Hermes pipeline" hype online is **affiliate/SEO content** ("99% of users don't have this," "AI Profit Boardroom," etc.) — discount it.
- **The premise is backwards.** Hermes is **not** "an AI agent for Claude MCP pipelines" where Claude is the brain. In the actual repo, **Hermes is the top-level orchestrator and it calls Claude Code as a sub-tool** ("Hermes invokes Claude Code as a tool — not the reverse"). Claude does not drive Hermes.
- **It layers on top — it does not replace our render logic.** Hermes has **no Blender, no rendering, no 3D-pipeline support**. It could *wrap* our loop (orchestration, approval gates, email/messaging, cron, memory), but the actual Blender render step stays our code, invoked by Hermes as a skill/cron job.
- **Biggest integration risk for us:** our pipeline lives on **Windows (`D:\`)**, and Hermes's **native-Windows support is "early beta"**; the project recommends **WSL2**. That's a real friction point given a Blender/GPU render box.
- **Cost:** the agent itself is **free**. You pay only for (a) LLM tokens from whatever provider you point it at, and (b) an optional Nous Portal subscription. No license fee.
- **Recommendation:** **Pilot, don't adopt wholesale.** Keep our render/email/approval loop as the system of record; optionally trial Hermes as an *orchestration + approval + notification shell* on a WSL2/VPS box. Do not rip out working code.

---

## 1. What Hermes Agent actually is (verified from the repo, not blogs)

Source: `github.com/NousResearch/hermes-agent` README + skill files.

- **Self-improving autonomous agent** with a "learning loop": creates skills from experience, persists memory/skills/session history in **SQLite** across restarts, FTS5 session search.
- **Multi-platform gateway:** Telegram, Discord, Slack, WhatsApp, Signal, Email, CLI, plus an IDE integration.
- **Model-agnostic:** any provider — Nous Portal, OpenRouter (200+ models), OpenAI, Anthropic (Claude), NVIDIA NIM, NovitaAI, custom endpoints. Switch with `hermes model`.
- **MCP support:** it can **consume any MCP server** for extra tools.
- **Built-in cron scheduler** for unattended jobs (daily reports, nightly backups) with delivery to any platform.
- **Subagents:** spawns isolated subagents for parallel workstreams.
- **Approval/permission model:** command approval + DM pairing; optional container isolation. (Detail is thin in the README — verify hands-on before trusting it for destructive actions.)

### The Claude relationship — corrected
The `skills/autonomous-ai-agents/claude-code/SKILL.md` is explicit: **Hermes orchestrates Claude Code as a tool.** It shells out to the Claude Code CLI:
- Print mode: `claude -p '<task>' --allowedTools 'Read,Edit' --max-turns 10`
- Interactive mode via tmux for multi-turn work.
- Prereqs it expects: `npm install -g @anthropic-ai/claude-code`, `claude auth login`, Claude Code **v2.x+**.

So "Claude MCP pipeline" is a misnomer. If anything, **Claude is a worker Hermes can delegate coding to**, and separately Hermes can attach MCP servers. There is no official architecture where Claude sits on top and pipes work into Hermes — that framing comes from the marketing blogs.

---

## 2. Replace or layer on top of our render/email/approval loop?

**It layers on top. It cannot replace the part that matters (rendering).**

| Loop stage (as described) | Hermes native support? | Verdict |
|---|---|---|
| Blender render execution | **None** — no Blender/render/3D tooling | Stays our code |
| Email send/receive | Yes (email as a platform) | Hermes could take over |
| Approval gate | Yes (command approval / DM pairing) | Hermes could take over, **verify rigor first** |
| Scheduling/trigger | Yes (built-in cron) | Hermes could take over |
| Memory / run history | Yes (SQLite + session search) | Nice-to-have upgrade |
| Notifications (Slack/Telegram/etc.) | Yes | Clear win vs a bespoke emailer |

**Net:** Hermes is an *orchestration + approval + messaging + memory shell*. Our Blender render step would become a **Hermes skill or cron-invoked script** that calls our existing Python/Blender code. We'd be wrapping, not replacing.

---

## 3. What integration would take

1. **Host it correctly.** Put Hermes on **WSL2** (or a Linux VPS) rather than native Windows, given the early-beta Windows caveat. If the render box is Windows-only with a GPU, run Hermes in WSL2 on that box and have it invoke the Windows-side Blender via a thin bridge, or run Hermes on a controller box that triggers the render box.
2. **Wrap the render loop as a skill.** Author a Hermes skill that calls our existing `autonomous\` scripts (Blender CLI render → output handling). Hermes contributes the cron trigger, the approval gate, and the messaging — not the render.
3. **Point it at Claude.** Configure Anthropic as the provider (`hermes model`), or use the Claude Code skill if we want Hermes to delegate *code edits* to Claude Code (separate from rendering).
4. **Reproduce our approval gate** in Hermes's permission model and **test that destructive actions (email send, file writes) actually block** until approved — the README is light on detail here.
5. **Migrate notifications** from bespoke email to Hermes's gateway (Slack/Telegram give faster approve/deny than email).
6. **Pilot in parallel** with the existing loop still authoritative; only cut over once the approval gate and render-wrapping are proven over several real jobs.

---

## 4. Install requirements

- **Linux / macOS / WSL2 / Termux:** one-liner
  `curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash`
- **Windows (native, PowerShell — EARLY BETA):**
  `iex (irm https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.ps1)`
  Bundles Python 3.11, Node.js, ripgrep, ffmpeg, portable Git Bash; no admin required.
- Runs on anything from a **$5 VPS** to a GPU cluster / serverless (Modal, Daytona).
- For the **Claude Code skill**: Node + `@anthropic-ai/claude-code` v2.x + Anthropic auth.

---

## 5. Cost

- **Hermes Agent itself: free, MIT-licensed.** No seat or license fee.
- **You pay for:** LLM tokens at whatever provider you point it at (Anthropic/OpenRouter/etc.).
- **Optional:** Nous Portal subscription (unified gateway: 200+/300+ models, web search, image gen, TTS, browser automation). Not required.
- **Infra:** a VPS/box to host it (as low as ~$5/mo, or co-located on the render box).

---

## 6. Known limitations (and ones that bite *us* specifically)

- **No Blender / rendering / 3D support** — the core of our pipeline has zero native coverage. ← biggest one for us.
- **Native Windows is "early beta"** with rough edges; **WSL2 recommended**. Our pipeline is on `D:\` (Windows). ← second biggest.
- **Browser dashboard needs WSL2** (POSIX PTY limitation on native Windows).
- **Approval/permission detail is thin** in public docs — must be validated hands-on before trusting it to gate email sends or file deletes.
- **Self-improving / autonomous skill creation** means emergent behavior — keep destructive tools on manual approval indefinitely for a production render pipeline, not just the "first two weeks."
- **Unverified claims:** I could not load the official docs site (HTTP 403) and treat star counts / specific version numbers from summaries as unconfirmed. Verify version-specific behavior against the live repo before relying on it.

---

## 7. Comparison: Hermes vs. our existing loop (as described)

| Dimension | Our autonomous loop (described) | Hermes Agent |
|---|---|---|
| Purpose | Purpose-built Blender render→email→approval | General-purpose autonomous agent |
| Blender/render | **Native, it's the whole point** | **None** |
| Approval gate | Custom, already tuned to our flow | Generic command-approval; verify |
| Notifications | Email (bespoke) | Email + Slack/Telegram/Discord/etc. |
| Scheduling | Our trigger | Built-in cron |
| Memory/history | Whatever we built | SQLite + session search (upgrade) |
| Maintenance | We own all of it | Community/MIT; we own the wrapping |
| Platform fit | Windows-native (matches `D:\`) | Linux/WSL2-first; Windows early beta |
| Cost | Our dev time | Free + tokens + optional infra |

---

## 8. Recommendation

**Pilot Hermes as an orchestration/approval/notification shell on WSL2; keep our render/email/approval loop as the system of record.** Hermes does not replace the Blender rendering — nothing in it does that. The plausible win is consolidating scheduling, approvals, multi-channel notifications, and run-memory under one agent, while our existing scripts remain the render engine it calls. Do **not** decommission the working loop until a wrapped Hermes version has proven its approval gate on real jobs. Given the Windows early-beta status and the missing render support, this is a "nice consolidation, optional" — not an urgent upgrade.

---

## 9. Sources

- [NousResearch/hermes-agent (GitHub)](https://github.com/NousResearch/hermes-agent)
- [hermes-agent README](https://github.com/NousResearch/hermes-agent/blob/main/README.md)
- [Claude Code skill — SKILL.md](https://github.com/NousResearch/hermes-agent/blob/main/skills/autonomous-ai-agents/claude-code/SKILL.md)
- [Hermes Agent docs (official; returned 403 to automated fetch — open in browser)](https://hermes-agent.nousresearch.com/docs/)
- Community docs mirror: [mudrii/hermes-agent-docs](https://github.com/mudrii/hermes-agent-docs)

*Discounted as affiliate/SEO marketing (do not rely on): aiprofitboardroom.com, juliangoldie.com, remoteopenclaw.com, and similar "Claude + Hermes delegation loop" blog posts.*
