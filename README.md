# Crestview Pediatrics — Clinical Communications & Triage System

`n8n` | `Google Sheets` | `Discord` | `PHI-Free` | `HIPAA-Aware`

---

## Problem

Crestview Pediatrics operates three outpatient clinics with rotating physicians and medical assistants. Before this system, STAT clinical alerts — critical lab results, urgent patient arrivals, code blues — were communicated through general-purpose chat channels and phone trees. Alerts were frequently buried under non-urgent messages, leading to delayed acknowledgments and inconsistent escalation. There was no auditable record of who received an alert, when they acknowledged it, or whether it was escalated.

## Solution

This n8n-powered automation replaces the manual alert process with a structured, auditable pipeline. When a source system (lab interface, front desk, monitoring hub) fires a STAT alert, the webhook receives the payload, validates it, looks up the active on-call physician from a Google Sheets schedule, and posts a targeted Discord notification with a one-click acknowledgment link. If the physician does not acknowledge within 10 minutes, the system automatically escalates to the Lead Medical Assistant. Every alert, acknowledgment, and escalation is logged to Google Sheets for compliance review. A daily 7:00 PM shift hand-off summary aggregates the day's activity for the incoming night-call team.

No protected health information (PHI) enters Discord or n8n execution data. Alerts reference only a `caseId`-based secure portal link.

## How It Works in 30 Seconds

1. A source system sends a STAT alert to the n8n webhook endpoint.
2. The workflow validates the payload and strips it to PHI-free fields.
3. n8n reads the Google Sheets On-Call Schedule to identify the active physician.
4. A Discord embed is posted to #clinical-stat, @mentioning the on-call physician with a secure case link and an acknowledgment hyperlink.
5. If the physician clicks "Acknowledge" within 10 minutes, a confirmation is posted and the alert log is updated. If not, the alert escalates to the Lead Medical Assistant.
6. At 7:00 PM daily, a second workflow posts a shift hand-off summary to #shift-handoff for the night-call team.

## Architecture Diagram

![Automation Flow Canvas](crestview-pediatrics-triage-n8n-canvas-automation%20flow.jpg)

```
                           MAIN TRIAGE FLOW (workflow.json)
                           ================================

  Source System                    Google Sheets
  (Lab, Front Desk,              ┌──────────────┐
   Monitor Hub)                  │  On-Call      │
       │                         │  Schedule     │
       v                         └──────┬───────┘
  ┌──────────┐   ┌──────────┐          │        ┌──────────────┐
  │ Webhook  │──>│ Validate │──────────┼───────>│ Find Active  │
  │ Receiver │   │ Payload  │          │        │ Physician    │
  └──────────┘   └──────────┘          │        └──────┬───────┘
                                       │          Found?│
                                       │       ┌───YES──┴──NO───┐
                                       │       v                v
                                       │  ┌──────────┐   ┌───────────┐
                                       │  │ Discord   │   │ Admin     │
                                       │  │ STAT Alert│   │ Error     │
                                       │  └────┬─────┘   └───────────┘
                                       │       v
                              ┌────────┤  ┌──────────┐
                              │        │  │ Log Alert │
                              │        │  │ to Sheet  │
                              │        │  └────┬─────┘
                              │        │       v
                              │        │  ┌──────────┐
                              │        │  │ Wait     │
                              │        │  │ 10 min   │
                              │        │  └────┬─────┘
                              │        │       v
                              │        │    ACK?
                              │        │  ┌─YES──┴──NO──┐
                              │        │  v             v
                              │  ┌──────────┐   ┌──────────────┐
                              │  │ Confirm  │   │ Escalate to  │
                              │  │ + Log    │   │ Lead MA +    │
                              │  │ ACK      │   │ Log          │
                              │  └──────────┘   └──────────────┘
                              │
                              │   Google Sheets
                              └──>┌──────────────┐
                                  │  Alert Log   │
                                  │  (audit)     │
                                  └──────────────┘


                        SHIFT HAND-OFF FLOW (shift-handoff-workflow.json)
                        ================================================

  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
  │ 7:00 PM  │──>│ Read     │──>│ Read     │──>│ Aggregate│──>│ Alerts?  │
  │ Cron     │   │ Alert Log│   │ Tonight  │   │ Last 12h │   │          │
  │ Trigger  │   │          │   │ On-Call  │   │          │   └────┬─────┘
  └──────────┘   └──────────┘   └──────────┘   └──────────┘  YES  │  NO
                                                              ┌───┘  └───┐
                                                              v          v
                                                        ┌──────────┐  (skip)
                                                        │ Discord  │    │
                                                        │ Summary  │    │
                                                        └────┬─────┘    │
                                                             v          v
                                                        ┌──────────────────┐
                                                        │ Log Hand-Off Sent│
                                                        └──────────────────┘
```

## Core Features

- **Automated Physician Routing** — Reads the live Google Sheets on-call schedule and @mentions the correct physician on Discord, eliminating manual lookups and misdirected alerts.
- **10-Minute Acknowledgment with Escalation** — Uses n8n's Wait+Resume URL mechanism to give the physician a clickable acknowledge link. Unacknowledged alerts automatically escalate to the Lead Medical Assistant.
- **PHI-Free Communication** — Patient identifiers never enter Discord or n8n logs. All alerts use a `caseId`-based secure portal link (`https://portal.crestviewpeds.org/secure/case/{caseId}`).
- **Daily Shift Hand-Off Summary** — At 7:00 PM ET, the system aggregates the last 12 hours of alerts and posts a structured summary for the night-call team, highlighting unacknowledged and critical items.

## Workflow Screenshots

**Live workflow running:**

![Live Automation Flow](crestview-pediatrics-triage-n8n-canvas-automation%20flow%20-%20live.jpg)

**Discord notification nodes:**

![Discord Notifications](crestview-pediatrics-triage-n8n-canvas-automation%20flow%20-%20discord%20notifications.jpg)

**Escalation — mark escalated path:**

![Mark Escalated](crestview-pediatrics-triage-n8n-canvas-automation%20flow%20-%20mark%20escalated.jpg)

**Error path — no active schedule found:**

![Error No Schedule](crestview-pediatrics-triage-n8n-canvas-automation%20flow%20-%20error%20no%20schedule.jpg)

## Project Structure

```
crestview-pediatrics-triage-n8n/
├── workflow.json                          # Main triage workflow (18 nodes)
├── shift-handoff-workflow.json            # Shift hand-off workflow (10 nodes)
├── guide.md                               # Full implementation guide
├── instructions.md                        # Quick-start setup checklist
├── README.md                              # This file
├── data/
│   ├── oncall-schedule-template.csv       # Sample on-call schedule data
│   ├── alert-log-template.csv             # Sample alert log data
│   └── sample-stat-payload.json           # Test webhook payloads
├── docs/
│   ├── channel-structure-and-hierarchy.md # Discord channel & escalation design
│   └── google-sheets-setup.md            # Google Sheets configuration guide
├── proof/
│   ├── workflow-canvas-diagram.md         # Main workflow canvas layout
│   └── shift-handoff-canvas-diagram.md   # Hand-off workflow canvas layout
└── templates/
```

## Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Workflow Engine | n8n (self-hosted or cloud) | Orchestrates alert routing, escalation timers, and shift summaries |
| On-Call Schedule | Google Sheets | Non-technical staff maintain physician schedules without code changes |
| Alert Log | Google Sheets | Auditable record of every alert, acknowledgment, and escalation |
| Notifications | Discord Webhooks | Real-time physician alerts with @mentions and embedded case links |
| Secure Case Portal | Crestview internal portal | PHI stays here; n8n only references `caseId` links |
| Scheduling | n8n Schedule Trigger (cron) | Fires the 7:00 PM shift hand-off workflow daily |

## Quick Start

1. **Clone or copy** this project folder to your n8n instance's working directory.
2. **Create the Google Sheet** — follow [docs/google-sheets-setup.md](docs/google-sheets-setup.md) to create the spreadsheet with two tabs (On-Call Schedule, Alert Log) and populate initial data from the CSV templates in `data/`.
3. **Set environment variables** — configure `CRESTVIEW_SHEETS_ID`, `DISCORD_CLINICAL_STAT_WEBHOOK`, and `DISCORD_ADMIN_WEBHOOK` in your n8n instance (see table below).
4. **Import workflows** — in the n8n UI, import `workflow.json` and `shift-handoff-workflow.json`. Wire the three credentials (Google Sheets OAuth2, Discord STAT webhook, Discord Admin webhook) to each placeholder.
5. **Test** — send a test STAT alert using the curl command below and verify the Discord message appears in #clinical-stat.

## Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `CRESTVIEW_SHEETS_ID` | Google Sheets spreadsheet ID (from the sheet URL) | `1aBcDeFgHiJkLmNoPqRsTuVwXyZ` |
| `DISCORD_CLINICAL_STAT_WEBHOOK` | Discord webhook URL for the #clinical-stat channel | `https://discord.com/api/webhooks/1234567890/abcdef...` |
| `DISCORD_ADMIN_WEBHOOK` | Discord webhook URL for the #clinical-ops-admin channel | `https://discord.com/api/webhooks/0987654321/ghijkl...` |

## Required n8n Credentials

| Name | Type | Used By |
|------|------|---------|
| Google Sheets Account | `googleSheetsOAuth2Api` | Both workflows — reads schedule, reads/writes alert log |
| Discord Webhook - Clinical STAT | `discordWebhookApi` | Both workflows — posts STAT alerts, escalations, ACK confirmations, shift summaries |
| Discord Webhook - Admin | `discordWebhookApi` | Both workflows — posts routing failures and workflow error alerts |

## Deliverables

- [x] `workflow.json` — Main triage and escalation workflow (18 nodes)
- [x] `shift-handoff-workflow.json` — Daily shift hand-off summary workflow (10 nodes)
- [x] `data/oncall-schedule-template.csv` — On-call schedule template with sample data
- [x] `data/alert-log-template.csv` — Alert log template with sample data
- [x] `data/sample-stat-payload.json` — Test payloads for webhook testing
- [x] `docs/channel-structure-and-hierarchy.md` — Discord channel structure and notification hierarchy
- [x] `docs/google-sheets-setup.md` — Google Sheets setup and maintenance guide
- [x] `proof/workflow-canvas-diagram.md` — Main workflow canvas diagram
- [x] `proof/shift-handoff-canvas-diagram.md` — Shift hand-off workflow canvas diagram
- [x] `guide.md` — Comprehensive implementation guide
- [x] `instructions.md` — Quick-start setup checklist
- [x] `README.md` — Project overview and documentation index

## Testing

Send a test STAT alert to the webhook endpoint:

```bash
curl -X POST http://localhost:5678/webhook/crestview-stat-alert \
  -H "Content-Type: application/json" \
  -d '{
    "alertType": "STAT_RESULT",
    "priority": "CRITICAL",
    "caseId": "CVP-TEST-001",
    "sourceSystem": "TestLab",
    "timestamp": "2026-04-08T15:00:00Z",
    "requestingUnit": "Urgent Care"
  }'
```

**Expected result:** A red STAT ALERT embed appears in #clinical-stat mentioning the on-call physician, a new row is appended to the Alert Log tab with status PENDING, and the workflow enters a 10-minute acknowledgment wait.

See [guide.md](guide.md) for additional test scenarios including escalation testing and shift hand-off verification.

## PHI-Free Design

This system is designed so that no protected health information (PHI) — patient names, dates of birth, diagnoses, or medical record numbers — ever appears in Discord messages, n8n execution logs, or Google Sheets columns accessible to the triage workflow. The webhook payload carries only a `caseId` identifier, which the workflow converts into a secure portal link (`https://portal.crestviewpeds.org/secure/case/{caseId}`). The portal itself handles authentication and authorization before displaying any clinical data. This design supports HIPAA best practices for minimum necessary disclosure in communication channels.

---

Crestview Pediatrics | Powered by n8n
