# Deals — Claude Code Skill

**Every day, advance 3 deals.** Not "check the CRM." Advance. Draft the follow-up, update the stage, set the next action.

Most founders open their CRM, stare at it, and close it. This skill does the thinking for you: it reads your pipeline, finds the 3 deals that need attention most, writes the follow-up emails, and updates the CRM — all before your first coffee gets cold.

---

## From Strategy Sprints

The Deals ritual is part of the **Strategy Sprint Method** — a 90-day system that helps B2B founders double revenue.

The #1 reason deals die isn't price or competition. It's silence. The follow-up that never happened. The "I'll get to it tomorrow" that turned into two weeks of nothing. This skill kills that pattern by making daily deal advancement automatic.

3 deals a day. 90 days. 270 follow-ups. That's how pipelines close.

**Want to sprint?** [Book a Strategy Call](https://www.strategysprints.com) | [Watch The Sales Show](https://youtube.com/@salesshow)

---

## Install

```bash
git clone https://github.com/SimonTheSalesBooster/deals.git ~/.claude/skills/deals
```

Or copy `SKILL.md` directly into `~/.claude/commands/deals.md`.

## What It Does

Every time you run `/deals`, Claude:

1. **Loads your pipeline** — reads every active deal from your Notion CRM (0% through 95%)
2. **Checks for signals** — searches Gmail for recent threads with each contact, scans Calendar for upcoming meetings, reads Obsidian people files for deep context
3. **Scores and picks 3** — prioritizes stale high-stage deals, unanswered inbounds, high-value momentum deals, and early-stage nudges
4. **Drafts 3 follow-up emails** — tailored to each deal's stage, referencing their specific pain point and last conversation
5. **Updates the CRM** — sets Next Action, updates Deal Stage if warranted, appends follow-up notes with today's date
6. **Reports** — pipeline snapshot, today's 3 actions, stale deal warnings, next actions set

## The Pipeline Stages

The skill understands your full sales pipeline:

| Stage | Goal of Follow-Up |
|---|---|
| 0% Engaged Person | Get a reply |
| 10% Initial Call Scheduled | Confirm + prep |
| 20% Pain Identified | Validate the pain |
| 40% Pain Validated | Surface budget |
| 50% Budget Identified | Engage decision makers |
| 75% Budget Validated | Engage decision makers |
| 80% Decision Makers Identified | Close |
| 90% Decision Makers Validated | Close |
| 95% Proposal/SOW Agreed | Get the signature |

Each stage gets a different email strategy — the right message at the right time.

## Usage

```
/deals
```

No arguments needed. Claude reads your pipeline, picks the top 3, drafts the emails, updates Notion.

### Examples

#### Morning pipeline review
```
/deals
```
Claude loads all active deals, finds 3 that need attention (a stale 40% deal, an unanswered inbound, a 90% deal ready to close), drafts follow-ups, and updates the CRM. You review the drafts, hit send, and move on.

#### After a sales call
```
/deals
```
Run it after a call that moved a deal forward. Claude picks up the Gmail and Calendar signals from the conversation and factors them into today's priority picks.

#### Weekly pipeline health check
Run `/deals` every day for a week and watch the stale deals list shrink. By Friday, every deal in your pipeline has been touched.

## What You Need

- **Notion** — a CRM Deals database with: Firm (title), Person, Email, Deal Stage (select with percentage stages), Next Meeting (select), Next Action (text), Reason to Talk (text), Notes (text), Estimated Deal Value (number)
- **Gmail** — connected via Claude's Gmail MCP integration (for thread history and drafts)
- **Google Calendar** — connected via Claude's Calendar MCP integration (for meeting detection)
- **Obsidian** (optional) — People folder for deep context on contacts

## The Follow-Up Format

Every email follows Simon's style:

- **Under 100 words** for early stage, under 80 for close stage
- **References the specific pain** — not generic "checking in"
- **ONE clear CTA** — never "let me know your thoughts"
- **Warm and direct** — no corporate speak
- **Bounded urgency** — "If we start by [date], you'll see results by [date+90 days]"

## The Report

Every run ends with a pipeline snapshot:

```
DEALS — 2026-03-18

PIPELINE SNAPSHOT
Active deals: 14
Total weighted value: $127,500
Deals with no next meeting: 8
Stale deals (14+ days, no meeting): 4

TODAY'S 3 FOLLOW-UPS
1. Ecamm — Katie Fawkes — 20% Pain Identified
2. North Oil Qatar — Wassim Chiadli — 40% Pain Validated
3. Struggle GbR — Willi Boogen — 0% Engaged Person

STALE DEALS
- BiarTec — 10% — last activity 2026-02-28
- Soy Austria — 0% — last activity 2026-03-01
```

## Automation

Set it up as a daily launchd agent to run at 09:00 (after `/morning` and `/triad`):

```bash
# Create plist: ~/Library/LaunchAgents/com.strategysprints.deals.plist
# Schedule: Daily 09:00
# Command: claude -p "/deals"
```

Or just run `/deals` manually each morning.

## License

MIT
