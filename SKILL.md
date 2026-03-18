Daily deal advancement — review your pipeline, pick the 3 highest-leverage follow-ups, draft emails, and update the CRM. Part of the Strategy Sprint Method by Simon Severino.

---

# /deals — Daily Pipeline Ritual

> **The rule:** Every day, advance 3 deals. Not "check the CRM." Advance. Draft the follow-up, update the stage, clear the next action.
> **Why 3:** Enough to compound over 90 days (270 touches). Few enough to be specific and high-quality.
> **The output:** 3 Gmail drafts ready to send + 3 updated Notion deal rows.

---

## Step 1 — Load the Pipeline

### Notion CRM Deals Database
- Database ID: `5ee0f40e75eb45629571a2e4baea0b5f`
- Data source ID: `c10aab27-2a7d-415b-9fc1-9ace27aabaf2`

Search using `notion-search` with data_source_url `collection://c10aab27-2a7d-415b-9fc1-9ace27aabaf2` to load all deals. Fetch each deal page to get:
- **Firm** (title)
- **Person** (contact name)
- **Email**
- **Deal Stage** (0% through 100%, or Closed Lost)
- **Next Meeting** (Scheduled / Not Scheduled)
- **Next Action** (what was supposed to happen next)
- **Reason to Talk (Pain Point)**
- **Notes**
- **Estimated Deal Value**
- **Annual Revenue**
- **LinkedIn URL**
- **CRM Focus / Niche**

### Filter to Active Deals
Exclude:
- `100% Closed (SOW Signed)` — already won
- `Closed Lost` — dead

Keep all deals from `0% Engaged Person` through `95% Proposal/SOW Agreed`.

---

## Step 2 — Enrich with Signals

Gather context in parallel:

### 2a. Gmail — Recent Thread History
For each active deal, search Gmail using `gmail_search_messages` with query: `from:{email} OR to:{email} newer_than:60d` to find the last email exchange. Note:
- When was the last email sent/received?
- What was discussed?
- Is there an unanswered email from them?

If a deal has no email address, search by person name or firm name instead.

### 2b. Calendar — Scheduled Meetings
Use `gcal_list_events` for the next 14 days. Cross-reference with deal contacts. If a meeting is coming up, that deal doesn't need a follow-up email — it needs meeting prep.

### 2c. Obsidian — Deep Context
Check `$VAULT/05 People/` for files matching the person's name. If found, read their expertise, current focus, and collaboration notes for richer follow-up context.

```
VAULT = /Users/Simon/Library/CloudStorage/GoogleDrive-severino@strategysprints.com/Shared drives/Team Sprints/TEAM Strategy Sprints/1 Operations/Obsidian Vault/SimVault26
```

---

## Step 3 — Score and Pick the Top 3

Score each active deal using this priority system:

### Scoring Factors (highest to lowest weight)

1. **Stale + high stage (urgent):** Deal is at 40%+ but `Next Meeting = Not Scheduled` and no email in 14+ days → highest priority. These are deals that will die without action.

2. **Unanswered inbound:** They emailed and Simon hasn't replied → second priority. Never leave money on the table.

3. **High deal value + momentum:** `Estimated Deal Value` is high AND there's been recent activity (email or meeting in last 14 days) → keep the momentum going.

4. **Early stage + pain identified:** Deal is at 20-40% with a clear `Reason to Talk` → needs a nudge to validate the pain or identify budget.

5. **Fresh engaged (0-10%):** New contacts with no next action set → need a first or second touch to qualify.

### Deprioritize:
- Deals with a meeting already scheduled in the next 7 days (they're covered)
- Deals with no person name AND no email (can't follow up)
- Deals touched in the last 3 days (give them breathing room)

Select the **3 highest-scoring deals** for today.

---

## Step 4 — Draft Follow-Up Emails

For each of the 3 deals, create a Gmail draft using `gmail_create_draft`.

### Email Strategy by Deal Stage

**0% Engaged Person → Goal: Get a reply**
- Reference how you're connected or why you're reaching out
- Name their pain point (from `Reason to Talk`)
- Soft CTA: "Would it be worth a 15-min look?"
- Under 80 words

**10% Initial Call Scheduled → Goal: Confirm + prep**
- Confirm the meeting time
- Share one relevant insight or resource
- Set expectations: "I'll share [X] on the call"

**20% Pain Identified → Goal: Validate the pain**
- Reference the specific pain from the last conversation
- Share a case study or data point that makes the pain tangible
- CTA: "Can we dig into this on a quick call this week?"

**40% Pain Validated → Goal: Surface budget**
- Acknowledge the validated problem
- Hint at the solution framework
- CTA: "I'd like to walk you through what a sprint looks like — 20 min?"

**50-75% Budget Identified/Validated → Goal: Engage decision makers**
- Reference progress so far
- Ask about the decision process: "Who else should be in the room?"
- Propose a specific next meeting with stakeholders

**80-90% Decision Makers → Goal: Close**
- Reference alignment so far
- Address any outstanding objections
- Propose sending a SOW/proposal with specific terms
- Create urgency through a bounded timeframe: "If we kick off by [date], we'll have results by [date+90 days]"

**95% Proposal/SOW Agreed → Goal: Get the signature**
- Brief, warm, direct
- "Ready to go on our end. Anything holding things up?"
- Offer to simplify: "Happy to jump on a 5-min call to sort out any last details"

### Email Rules
- **To:** Deal contact's email (if available). If no email, note this in the report and skip the draft.
- **Subject:** Reply to the last thread if one exists (`threadId`). New subject if first touch.
- **Tone:** Warm, direct, no corporate speak. Write like Simon — confident, helpful, no fluff.
- **Length:** Under 100 words for cold/early stage. Under 150 for mid-stage. Under 80 for close-stage.
- **CTA:** Always ONE clear next step. Never "let me know your thoughts."
- **Sign off:** `Best, Simon`

---

## Step 5 — Update the CRM (Notion)

For each of the 3 deals, update the Notion row using `notion-update-page`:

| Property | Update |
|---|---|
| Next Action | What Simon should do AFTER the email is sent (e.g., "Follow up Thursday if no reply", "Send SOW by Friday", "Prep case study for call") |
| Next Meeting | Update to `Scheduled` if a meeting was proposed in the email |
| Deal Stage | Advance ONLY if the email moves the deal forward substantively (e.g., sending a SOW moves from 90% to 95%). Do NOT advance just because a follow-up was sent. |
| Notes | Append today's date and a one-line summary of the follow-up: `[2026-03-18] Follow-up sent: referenced pain point, proposed 20-min call` |

---

## Step 6 — Pipeline Report

Output a brief summary:

```
DEALS — [TODAY]

PIPELINE SNAPSHOT
Active deals: [count]
Total weighted value: [sum of Weighted Deal across active deals]
Deals with no next meeting: [count]
Deals with no email in 14+ days: [count of stale deals]

TODAY'S 3 FOLLOW-UPS

1. [Firm] — [Person] — [Deal Stage]
   Pain: [Reason to Talk]
   Action: [what the email does]
   Gmail draft created.

2. [Firm] — [Person] — [Deal Stage]
   Pain: [Reason to Talk]
   Action: [what the email does]
   Gmail draft created.

3. [Firm] — [Person] — [Deal Stage]
   Pain: [Reason to Talk]
   Action: [what the email does]
   Gmail draft created.

STALE DEALS (no activity 14+ days, no meeting scheduled)
- [Firm] — [Person] — [Stage] — last activity [date]
- ...

NEXT ACTIONS SET
- [Firm]: [Next Action]
- [Firm]: [Next Action]
- [Firm]: [Next Action]
```

---

## Automation (launchd)

To run daily at 09:00 (after /morning and /triad):
```bash
# Create plist: ~/Library/LaunchAgents/com.strategysprints.deals.plist
# Schedule: Daily 09:00
# Command: /Users/Simon/.local/bin/claude -p "/deals"
# Logs: /tmp/deals.log
```
