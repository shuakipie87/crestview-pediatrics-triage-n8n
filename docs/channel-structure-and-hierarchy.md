# Crestview Pediatrics — Discord Channel Structure & Notification Hierarchy

**Document Version:** 1.0
**Date:** 2026-04-08
**Audience:** Clinical Administration, IT/Systems, Compliance
**Classification:** Internal — Operational Reference

---

## Table of Contents

1. [Purpose and Scope](#1-purpose-and-scope)
2. [Discord Server Architecture](#2-discord-server-architecture)
3. [Channel Hierarchy](#3-channel-hierarchy)
4. [Role Hierarchy](#4-role-hierarchy)
5. [Routing Logic](#5-routing-logic)
6. [Message Anatomy](#6-message-anatomy)
7. [Acknowledgment Mechanism](#7-acknowledgment-mechanism)
8. [Escalation SLA](#8-escalation-sla)
9. [Shift Hand-Off Protocol](#9-shift-hand-off-protocol)
10. [On-Call Schedule Governance](#10-on-call-schedule-governance)
11. [Environment Variable Reference](#11-environment-variable-reference)
12. [Credential Reference](#12-credential-reference)
13. [Implementation Notes](#13-implementation-notes)

---

## 1. Purpose and Scope

This document defines the Discord channel architecture, notification routing rules, role-based access model, and escalation hierarchy for the Crestview Pediatrics Clinical Communications & Triage System.

The system automates STAT clinical alert routing across Crestview Pediatrics' three outpatient clinics. It replaces manual phone trees and general-purpose chat with a structured, auditable notification pipeline built on n8n, Google Sheets, and Discord.

### PHI-Free Rationale

Discord is a third-party platform. Even with enterprise-grade encryption in transit, clinical communications on external platforms carry inherent risk under HIPAA's minimum necessary standard. This system enforces a strict PHI firewall: no patient names, dates of birth, diagnoses, medical record numbers, or other individually identifiable health information ever appear in Discord messages, n8n execution data, or the Google Sheets alert log. All clinical alerts reference only a `caseId`-based link to the secure Crestview case portal (`https://portal.crestviewpeds.org/secure/case/{caseId}`), where authenticated users can access full clinical details.

> **Note:** This document describes operational best practices. It does not constitute legal advice regarding HIPAA compliance. Consult your compliance officer and legal counsel for binding guidance on your organization's obligations.

---

## 2. Discord Server Architecture

### Recommended Server Name

**Crestview Pediatrics Clinical Hub**

### Category and Channel Layout

The server uses three channel categories to separate clinical operations from administrative and general communication.

```
CRESTVIEW PEDIATRICS CLINICAL HUB
│
├── CLINICAL OPERATIONS
│   ├── #clinical-stat           STAT alerts, ACK links, escalation notices
│   ├── #clinical-escalations    Escalation archive and audit trail
│   └── #shift-handoff           Daily 7:00 PM shift hand-off summaries
│
├── ADMINISTRATION
│   ├── #clinical-ops-admin      Routing failures, schedule gaps, manual interventions
│   └── #workflow-errors         n8n workflow error alerts (error trigger output)
│
└── GENERAL
    ├── #announcements           Clinic-wide notices, policy updates
    └── #general                 Non-clinical team communication
```

### Channel Configuration Notes

- **#clinical-stat** should have notification overrides set to "Only @mentions" for all users except the bot. This prevents notification fatigue from escalation and confirmation messages intended for specific individuals.
- **#clinical-escalations** can mirror content from #clinical-stat for audit purposes, or receive only escalation-specific posts depending on your preference. In the current workflow implementation, escalation notices post to #clinical-stat. If you want a separate escalation channel, duplicate the Discord node (Node 11) with a second webhook URL.
- **#shift-handoff** should use "All Messages" notifications for users with the Night-Call role, so the incoming team sees the summary immediately.

---

## 3. Channel Hierarchy

| Channel | Purpose | Who Posts | Who Reads | Notification Level |
|---------|---------|-----------|-----------|-------------------|
| #clinical-stat | STAT alerts with acknowledgment links, ACK confirmations, and escalation notices | n8n bot (via webhook) | On-Call Physician, Lead MA | @mentions only |
| #clinical-escalations | Escalation archive for compliance review and audit | n8n bot (via webhook) | Lead MA, Clinical Admin | All messages |
| #shift-handoff | 7:00 PM daily hand-off summary for night-call team | n8n bot (via webhook) | Night-Call Team, Clinical Admin | All messages |
| #clinical-ops-admin | Routing failures (no schedule found), manual intervention alerts | n8n bot (via webhook) | Clinical Admin | All messages |
| #workflow-errors | n8n error trigger output — workflow failures, node errors | n8n bot (via webhook) | IT/System Admin | All messages |
| #announcements | Clinic-wide policy updates and notices | Clinical Admin | All staff | All messages |
| #general | Non-clinical team communication | All staff | All staff | Default |

---

## 4. Role Hierarchy

| Role | Discord Role Name | Permissions | Notification Setting |
|------|-------------------|-------------|---------------------|
| On-Call Physician | `@On-Call Physician` | Read #clinical-stat; click ACK links | @mentions only in #clinical-stat |
| Lead Medical Assistant | `@Lead MA` | Read #clinical-stat, #clinical-escalations; receive escalation @mentions | @mentions only in #clinical-stat; all messages in #clinical-escalations |
| Clinical Admin | `@Clinical Admin` | Read all clinical and admin channels; manage on-call schedule | All messages in #clinical-ops-admin |
| Night-Call Team | `@Night-Call` | Read #shift-handoff, #clinical-stat | All messages in #shift-handoff |
| IT/System Admin | `@IT Admin` | Read #workflow-errors; manage Discord server and n8n instance | All messages in #workflow-errors |

### Role Assignment

Roles should be assigned based on the current on-call rotation. The Google Sheets On-Call Schedule does not automatically update Discord roles — it references Discord user IDs directly. Each physician and Lead MA must have a Discord account, and their Discord user ID must be recorded in the schedule spreadsheet.

---

## 5. Routing Logic

```
  STAT Alert Received (Webhook)
         │
         v
  ┌──────────────────────┐
  │ Validate Payload     │
  │ (alertType, caseId,  │
  │  priority required)  │
  └──────────┬───────────┘
             │
             v
  ┌──────────────────────┐
  │ Read On-Call Schedule │
  │ (Google Sheets)       │
  └──────────┬───────────┘
             │
             v
  ┌──────────────────────┐
  │ Find Active Physician│
  │ (match today's date  │     NO    ┌─────────────────────────┐
  │  + current shift)    │─────────> │ ROUTING FAILURE         │
  └──────────┬───────────┘           │ Post to #clinical-ops-  │
             │ YES                   │ admin with alert details │
             v                       └─────────────────────────┘
  ┌──────────────────────┐
  │ Post STAT Alert to   │
  │ #clinical-stat       │
  │ @mention physician   │
  │ + ACK hyperlink      │
  └──────────┬───────────┘
             │
             v
  ┌──────────────────────┐
  │ Log Alert to Sheet   │
  │ (status: PENDING)    │
  └──────────┬───────────┘
             │
             v
  ┌──────────────────────┐
  │ Wait 10 Minutes      │
  │ (resume: webhook)    │
  └──────────┬───────────┘
             │
             v
        Acknowledged?
        ┌─YES──┴──NO──┐
        v              v
  ┌───────────┐  ┌────────────────┐
  │ Update    │  │ Post ESCALATION│
  │ Sheet:    │  │ to #clinical-  │
  │ ACK'd     │  │ stat, @mention │
  │           │  │ Lead MA        │
  │ Post ACK  │  │                │
  │ confirm   │  │ Update Sheet:  │
  │ to #stat  │  │ ESCALATED      │
  └───────────┘  └────────────────┘
```

---

## 6. Message Anatomy

The STAT alert Discord message is a rich embed with the following fields:

### STAT Alert Embed

```
┌─────────────────────────────────────────────────────┐
│  [RED SIDEBAR — color: #ED4245 / 15548997]          │
│                                                     │
│  STAT ALERT — Action Required              (title)  │
│                                                     │
│  @Dr. Anika Patel New STAT_RESULT requires          │
│  your immediate review.                             │
│                                                     │
│  Case Link: Open Secure Case               (link)   │
│  Priority: CRITICAL                                 │
│  Received: 04/08/2026, 03:00:00 PM         (ET)    │
│  Alert ID: ALERT-20260408-4821                      │
│                                                     │
│  Click to Acknowledge — React or click this         │
│  link within 10 minutes or this alert               │
│  escalates to Lead MA.                     (link)   │
│                                                     │
│  ─────────────────────────────────────────────────  │
│  Crestview Pediatrics Clinical Triage |             │
│  #clinical-stat                        (footer)     │
│  04/08/2026 3:00 PM                   (timestamp)   │
└─────────────────────────────────────────────────────┘
```

**Field-by-field breakdown:**

| Field | Value | Purpose |
|-------|-------|---------|
| Sidebar Color | Red (#ED4245 / decimal 15548997) | Visually signals urgency; stands out in the channel |
| Title | "STAT ALERT — Action Required" | Identifies the message type at a glance |
| Physician @mention | `<@{PhysicianDiscordId}>` | Triggers a push notification on the physician's mobile and desktop Discord |
| Alert Type | `STAT_RESULT`, `URGENT_ARRIVAL`, `CODE_BLUE`, or `CRITICAL_LAB` | Tells the physician what category of clinical event occurred |
| Case Link | `https://portal.crestviewpeds.org/secure/case/{caseId}` | PHI-free hyperlink to the secure portal where full clinical details are available |
| Priority | `CRITICAL` or `HIGH` | Indicates urgency level from the source system |
| Received Timestamp | Formatted in Eastern Time (12-hour with AM/PM) | Shows when the source system generated the alert |
| Alert ID | `ALERT-YYYYMMDD-NNNN` (generated by Node 02) | Unique identifier for audit trail and sheet lookups |
| Acknowledge Link | `{$execution.resumeUrl}?ack=yes&alertId={alertId}` | Clickable hyperlink that resumes the n8n execution, confirming the physician saw the alert |
| Footer | "Crestview Pediatrics Clinical Triage \| #clinical-stat" | Branding and channel identification |
| Timestamp | ISO 8601 (rendered by Discord) | Discord displays this as a relative time ("2 minutes ago") |

### ACK Confirmation Embed

| Field | Value |
|-------|-------|
| Sidebar Color | Green (#2ECC71 / decimal 3066993) |
| Title | "ACK Confirmed" |
| Description | "{PhysicianName} acknowledged alert {AlertId}. No escalation required." |

### Escalation Embed

| Field | Value |
|-------|-------|
| Sidebar Color | Yellow (#FFFF00 / decimal 16776960) |
| Title | "ESCALATION — Unacknowledged STAT Alert" |
| Lead MA @mention | `<@{LeadMADiscordId}>` |
| Description | Alert ID, case link, alert type, priority, original timestamp, and instruction to contact the physician directly |

---

## 7. Acknowledgment Mechanism

The acknowledgment flow uses n8n's Wait node with `resume: webhook` mode. This creates a unique URL for each execution that, when called, resumes the paused workflow.

### Step-by-Step

1. **Alert posted.** Node 06 (Discord - Send STAT Alert) posts the embed to #clinical-stat. The embed's description includes a "Click to Acknowledge" hyperlink pointing to `$execution.resumeUrl?ack=yes&alertId={alertId}`.

2. **Physician receives notification.** Discord sends a push notification to the physician's mobile device and desktop client because the embed contains an `<@{discordId}>` mention.

3. **Physician opens Discord.** The physician sees the red STAT ALERT embed in #clinical-stat with the case link and acknowledgment link.

4. **Physician clicks "Click to Acknowledge."** This opens the n8n resume URL in the physician's browser. The URL includes query parameters `ack=yes` and `alertId={alertId}`.

5. **n8n resumes execution.** The Wait node (Node 08) resumes with the query data `{ ack: "yes", alertId: "ALERT-..." }`. Node 09 (Check - Acknowledged) evaluates `$json.query.ack === "yes"`.

6. **ACK path fires.** Node 10 updates the Alert Log row to `AckStatus: ACKNOWLEDGED` with the current timestamp. Node 13 posts a green ACK Confirmed embed to #clinical-stat.

7. **Workflow completes.** Node 14 (noOp - Alert Processed) terminates the execution.

### Timeout Behavior

If the physician does not click the acknowledge link within 10 minutes:

1. The Wait node times out and resumes with empty query data (`$json.query` is undefined or empty).
2. Node 09 evaluates `$json.query?.ack` as falsy — the condition fails.
3. The FALSE branch fires: Node 11 posts an escalation embed to #clinical-stat @mentioning the Lead MA.
4. Node 12 updates the Alert Log row to `AckStatus: ESCALATED` with the Lead MA's Discord ID in the `EscalatedTo` column.

---

## 8. Escalation SLA

| Priority | Ack Window | Escalation Target | Follow-Up Action | Status Written to Sheet |
|----------|------------|-------------------|------------------|------------------------|
| CRITICAL | 10 minutes | Lead Medical Assistant | Contact physician directly by phone; confirm awareness of critical case | ESCALATED |
| HIGH | 10 minutes | Lead Medical Assistant | Alert physician via secondary channel; document contact attempt | ESCALATED |
| STANDARD | 10 minutes | Lead Medical Assistant | Notify physician; monitor for acknowledgment | ESCALATED |

> **Note:** The current workflow applies the same 10-minute window regardless of priority level. To implement differentiated SLAs (e.g., 5 minutes for CRITICAL, 10 for HIGH), modify the `resumeAmount` expression in Node 08 to reference `$json.priority`. See the Customization section in [guide.md](../guide.md) for instructions.

---

## 9. Shift Hand-Off Protocol

### Timing

The shift hand-off workflow (`shift-handoff-workflow.json`) fires at **7:00 PM ET daily** via a cron schedule trigger (`0 19 * * *`).

> **Important:** The cron expression uses the n8n server's system timezone. If your n8n instance runs in UTC, set the expression to `0 23 * * *` (23:00 UTC = 19:00 ET during EDT) or configure the n8n instance timezone to `America/New_York`.

### Content

The shift summary embed includes:

- **Shift date** and generation timestamp
- **Total alerts** in the last 12 hours
- **Breakdown:** Acknowledged count, Escalated count, still PENDING count
- **Unacknowledged/High-Priority items** — bulleted list with alert ID, type, priority, and case link
- **Night-call physician** — @mentioned by Discord ID so they receive a push notification
- **Action instruction** — "Please review all PENDING items immediately"

### Recipients

The summary posts to #clinical-stat (using the STAT webhook) and @mentions the night-call physician identified in the On-Call Schedule.

### Required Action

The incoming night-call physician must:

1. Read the summary in #shift-handoff (or #clinical-stat, depending on webhook routing).
2. Review any PENDING items by opening their secure case links.
3. Follow up on ESCALATED items that may still need attention.

---

## 10. On-Call Schedule Governance

### Who Updates It

The clinical administrator or office manager maintains the Google Sheets On-Call Schedule. Physicians do not edit the schedule directly — they submit schedule preferences or swap requests through existing administrative channels.

### Update Cadence

The schedule must be populated **at least 48 hours in advance**. The workflow checks for today's date in the `Date` column and matches the current time against `ShiftStart` and `ShiftEnd` to find the active physician.

### What Happens If a Shift Has No Entry

If no row exists for today's date, or no row matches the current time window, the workflow routes to Node 15 (Error - No Schedule Found). This posts a routing failure alert to #clinical-ops-admin with the alert details and an instruction to manually assign the alert and update the schedule.

The alert itself is NOT lost — it was validated and its data is in the n8n execution log. However, no STAT notification goes to any physician, and no row is written to the Alert Log until the schedule gap is resolved.

### Adding a New Physician

1. Obtain the physician's Discord user ID (right-click their name in Discord, select "Copy User ID" — requires Developer Mode enabled in Discord settings).
2. Add rows to the On-Call Schedule tab with the physician's name, Discord ID, specialty, and shift times.
3. Ensure the corresponding `LeadMADiscordId` and `NightCallDiscordId` columns are populated for every shift.

---

## 11. Environment Variable Reference

| Variable | Description | Example |
|----------|-------------|---------|
| `CRESTVIEW_SHEETS_ID` | Google Sheets spreadsheet ID extracted from the URL | `1aBcDeFgHiJkLmNoPqRsTuVwXyZ` |
| `DISCORD_CLINICAL_STAT_WEBHOOK` | Discord webhook URL for #clinical-stat channel | `https://discord.com/api/webhooks/123.../abc...` |
| `DISCORD_ADMIN_WEBHOOK` | Discord webhook URL for #clinical-ops-admin channel | `https://discord.com/api/webhooks/456.../def...` |

Set these in your n8n instance's environment configuration. For self-hosted n8n, add them to the `.env` file or system environment. For n8n Cloud, set them under Settings > Variables.

---

## 12. Credential Reference

| Credential Name | n8n Credential Type | Used By |
|----------------|--------------------|---------| 
| Google Sheets Account | `googleSheetsOAuth2Api` | Both workflows — reads On-Call Schedule; reads, appends, and updates Alert Log |
| Discord Webhook - Clinical STAT | `discordWebhookApi` | Both workflows — STAT alerts, ACK confirmations, escalations, shift summaries |
| Discord Webhook - Admin | `discordWebhookApi` | Both workflows — routing failure alerts, workflow error notifications |

---

## 13. Implementation Notes

### n8n Version Compatibility

The workflows use node type versions available in n8n v1.0 and later:

- `n8n-nodes-base.webhook` typeVersion 1.1
- `n8n-nodes-base.code` typeVersion 2
- `n8n-nodes-base.googleSheets` typeVersion 4.2
- `n8n-nodes-base.discord` typeVersion 2
- `n8n-nodes-base.wait` typeVersion 1.1
- `n8n-nodes-base.if` typeVersion 2
- `n8n-nodes-base.scheduleTrigger` typeVersion 1.2
- `n8n-nodes-base.errorTrigger` typeVersion 1

If you are running an older n8n version, some node type versions may not be available. Upgrade to n8n >= 1.0 before importing these workflows.

### Discord Bot vs. Webhook

This system uses **Discord Webhooks**, not a Discord Bot. Key differences:

- **Webhooks** can only send messages to a specific channel. They cannot read messages, manage roles, or respond to interactions.
- **Bots** can read messages, manage roles, and handle button interactions — but require a bot application, token management, and gateway connection.
- Webhooks are sufficient for this use case because the acknowledgment mechanism uses a URL (n8n's resume URL), not a Discord interaction. The physician clicks a link that calls back to n8n, not a Discord button.

If you later need interactive buttons or role-based routing within Discord itself, consider migrating to a Discord Bot integration.

### Google Sheets API Rate Limits

Google Sheets API has the following relevant limits:

- **Read requests:** 300 per minute per project
- **Write requests:** 300 per minute per project
- **Cells per request:** 10 million cells

For a typical clinical environment processing 10-30 STAT alerts per day, these limits are unlikely to be a concern. Each alert execution makes 2-3 Sheets API calls (read schedule, append log, update log). The shift hand-off workflow makes 2-3 calls per execution (read log, read schedule, append log).

If you anticipate higher volumes (e.g., multiple source systems generating hundreds of alerts daily), consider migrating the Alert Log to a database and using Google Sheets only for the On-Call Schedule.

---

Crestview Pediatrics | Clinical Communications & Triage System | Powered by n8n
