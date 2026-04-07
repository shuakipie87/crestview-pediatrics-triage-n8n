# Crestview Pediatrics — Implementation Guide

Comprehensive guide for deploying, configuring, testing, and customizing the Clinical Communications & Triage System.

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. Prerequisites](#2-prerequisites)
- [3. Quick Start](#3-quick-start)
- [4. Google Sheets Setup](#4-google-sheets-setup)
- [5. Workflow 1: Main Triage — Node-by-Node Walkthrough](#5-workflow-1-main-triage--node-by-node-walkthrough)
  - [5.1 Input Layer (Nodes 01-02)](#51-input-layer-nodes-01-02)
  - [5.2 Schedule Lookup (Nodes 03-04)](#52-schedule-lookup-nodes-03-04)
  - [5.3 Routing Gate (Node 05)](#53-routing-gate-node-05)
  - [5.4 Notification Layer (Nodes 06-07)](#54-notification-layer-nodes-06-07)
  - [5.5 Escalation Timer (Nodes 08-09)](#55-escalation-timer-nodes-08-09)
  - [5.6 Outcome Branches (Nodes 10-13)](#56-outcome-branches-nodes-10-13)
  - [5.7 Terminal (Node 14)](#57-terminal-node-14)
  - [5.8 Error Paths (Nodes 15-18)](#58-error-paths-nodes-15-18)
- [6. Workflow 2: Shift Hand-Off — Node-by-Node Walkthrough](#6-workflow-2-shift-hand-off--node-by-node-walkthrough)
- [7. PHI-Free Design](#7-phi-free-design)
- [8. Acknowledgment Mechanism](#8-acknowledgment-mechanism)
- [9. Escalation Logic](#9-escalation-logic)
- [10. Error Handling](#10-error-handling)
- [11. Testing](#11-testing)
- [12. Troubleshooting](#12-troubleshooting)
- [13. Customization](#13-customization)
- [14. Acceptance Criteria Checklist](#14-acceptance-criteria-checklist)

---

## 1. Overview

### Problem

Crestview Pediatrics' three outpatient clinics process STAT clinical alerts — critical lab results, urgent patient arrivals, code blues, and critical lab values — throughout the day. Before this system, alerts were communicated through phone trees and general-purpose chat channels. This led to delayed acknowledgments, missed escalations, and no auditable trail of who was notified and when.

### Solution

An n8n automation pipeline receives STAT alerts via webhook, identifies the active on-call physician from a Google Sheets schedule, posts a targeted Discord notification with a one-click acknowledgment link, and escalates unacknowledged alerts to the Lead Medical Assistant after 10 minutes. A companion workflow generates a daily shift hand-off summary at 7:00 PM ET.

### Key Design Principles

- **PHI-Free** — No protected health information enters Discord or n8n. Only a `caseId`-based portal link crosses the boundary.
- **Automated Escalation** — The 10-minute acknowledgment window with automatic Lead MA escalation removes human dependency from the follow-up process.
- **Timezone-Safe** — All time comparisons use `America/New_York` (Eastern Time) via `Intl.DateTimeFormat`. Display timestamps are formatted in ET with AM/PM notation.
- **Auditable** — Every alert, acknowledgment, and escalation is logged to Google Sheets with timestamps and Discord IDs.

---

## 2. Prerequisites

Before starting, confirm you have:

- **n8n instance** running version 1.0 or later (self-hosted or n8n Cloud)
- **Google account** with Google Sheets API enabled (the OAuth2 flow handles this for most accounts)
- **Discord server** with permission to create webhooks in at least two channels (#clinical-stat and #clinical-ops-admin)
- **Three environment variables** configured in n8n:
  - `CRESTVIEW_SHEETS_ID`
  - `DISCORD_CLINICAL_STAT_WEBHOOK`
  - `DISCORD_ADMIN_WEBHOOK`
- **Google Sheets spreadsheet** with two tabs: "On-Call Schedule" and "Alert Log" (see [docs/google-sheets-setup.md](docs/google-sheets-setup.md))

---

## 3. Quick Start

1. Copy or clone the project folder to a location accessible from your n8n instance.
2. Create the Google Sheets spreadsheet following [docs/google-sheets-setup.md](docs/google-sheets-setup.md). Use the CSV templates in `data/` for initial data.
3. Create two Discord webhooks: one for #clinical-stat, one for #clinical-ops-admin.
4. Set the three environment variables in your n8n instance.
5. In n8n, go to Credentials and create a **Google Sheets OAuth2 API** credential named "Google Sheets Account."
6. In n8n, create two **Discord Webhook API** credentials: "Discord Webhook - Clinical STAT" and "Discord Webhook - Admin."
7. Import `workflow.json` and `shift-handoff-workflow.json` into n8n. Wire the three credentials to each placeholder.
8. Send a test alert using the curl command in [Section 11](#11-testing). Verify the Discord message and sheet updates.

---

## 4. Google Sheets Setup

Full instructions are in [docs/google-sheets-setup.md](docs/google-sheets-setup.md). Summary:

- **Tab 1: On-Call Schedule** — 10 columns: Date, ShiftStart, ShiftEnd, PhysicianName, PhysicianDiscordId, SpecialtyArea, LeadMADiscordId, LeadMAName, DiscordChannelId, NightCallDiscordId
- **Tab 2: Alert Log** — 11 columns: AlertId, Timestamp, AlertType, CaseLink, AssignedPhysicianDiscordId, AssignedPhysicianName, AckStatus, AckTimestamp, EscalatedTo, Priority, ShiftDate

Use the CSV files in `data/oncall-schedule-template.csv` and `data/alert-log-template.csv` as starting templates.

---

## 5. Workflow 1: Main Triage — Node-by-Node Walkthrough

The main workflow (`workflow.json`) contains 18 nodes organized into three tracks: the main triage flow (Nodes 01-14), the no-schedule error path (Node 15), and the error trigger flow (Nodes 16-18).

### 5.1 Input Layer (Nodes 01-02)

**Node 01: Alert - Webhook Receiver**
- **Type:** `n8n-nodes-base.webhook` (v1.1)
- **Purpose:** Listens for incoming STAT alert POST requests at `/webhook/crestview-stat-alert`.
- **Key Parameters:** HTTP method POST, path `crestview-stat-alert`, response mode `lastNode`.
- **Gotcha:** The webhook path is hardcoded. If you change it, update all source system integrations and test curl commands accordingly.

**Node 02: Alert - Extract and Validate Payload**
- **Type:** `n8n-nodes-base.code` (v2)
- **Purpose:** Extracts `alertType`, `priority`, `caseId`, `sourceSystem`, `requestingUnit`, and `timestamp` from the raw POST body. Validates that required fields are present and `alertType` is one of the four allowed values. Generates a unique `alertId` (format `ALERT-YYYYMMDD-NNNN`), constructs the PHI-free `caseLink`, and formats the timestamp for Eastern Time display.
- **Key Parameters:** JavaScript code block. The `validTypes` array defines accepted alert types: `STAT_RESULT`, `URGENT_ARRIVAL`, `CODE_BLUE`, `CRITICAL_LAB`.
- **Gotcha:** This node throws on validation failure, which triggers the error path (Nodes 16-18). If you add a new alert type, add it to the `validTypes` array in this node's `jsCode`.

### 5.2 Schedule Lookup (Nodes 03-04)

**Node 03: Sheets - Read On-Call Schedule**
- **Type:** `n8n-nodes-base.googleSheets` (v4.2)
- **Purpose:** Reads all rows from the "On-Call Schedule" tab of the configured Google Sheet.
- **Key Parameters:** Operation `read`, sheet name `On-Call Schedule`, document ID from `$env.CRESTVIEW_SHEETS_ID`.
- **Credential:** `Google Sheets Account` (placeholder: `PLACEHOLDER_SHEETS_CRED`).
- **Gotcha:** `continueOnFail` is enabled. If the Sheets API call fails (auth error, network timeout), the workflow continues with empty data rather than crashing. Node 04 will then set `_oncall_found: false`.

**Node 04: Code - Find Active Physician**
- **Type:** `n8n-nodes-base.code` (v2)
- **Purpose:** Iterates through the schedule rows to find the row matching today's date (Eastern Time) and the current shift window. Outputs all alert fields plus the physician's name, Discord ID, specialty, Lead MA info, and night-call Discord ID.
- **Key Parameters:** JavaScript code block with timezone-aware date comparison using `Intl.DateTimeFormat` with `America/New_York`.
- **Gotcha:** If no exact time-window match is found, the code falls back to any row with today's date. If no rows match today at all, it sets `_oncall_found: false`. The node has `continueOnFail` enabled.

### 5.3 Routing Gate (Node 05)

**Node 05: Check - Physician Found**
- **Type:** `n8n-nodes-base.if` (v2)
- **Purpose:** Branches on `_oncall_found === true`. TRUE output goes to the notification layer. FALSE output goes to the no-schedule error path (Node 15).
- **Key Parameters:** Boolean condition on `$json._oncall_found`.

### 5.4 Notification Layer (Nodes 06-07)

**Node 06: Discord - Send STAT Alert**
- **Type:** `n8n-nodes-base.discord` (v2)
- **Purpose:** Posts a red-sidebar embed to #clinical-stat. The embed @mentions the on-call physician, displays the alert type, priority, case link, alert ID, and a "Click to Acknowledge" hyperlink pointing to `$execution.resumeUrl`.
- **Key Parameters:** Authentication `webhook`, webhook URI from `$env.DISCORD_CLINICAL_STAT_WEBHOOK`, embed color `15548997` (red).
- **Credential:** `Discord Webhook - Clinical STAT` (placeholder: `PLACEHOLDER_DISCORD_STAT_CRED`).
- **Gotcha:** `continueOnFail` is enabled. If the Discord API is unreachable, the workflow continues (the alert is still logged to the sheet). However, no notification reaches the physician, and no ACK link exists.

**Node 07: Sheets - Log Alert to Sheet**
- **Type:** `n8n-nodes-base.googleSheets` (v4.2)
- **Purpose:** Appends a new row to the "Alert Log" tab with the alert details and `AckStatus: PENDING`.
- **Key Parameters:** Operation `append`, sheet name `Alert Log`, mapping all 11 columns.
- **Gotcha:** The `AckTimestamp` and `EscalatedTo` fields are written as empty strings. They are updated later by Nodes 10 or 12.

### 5.5 Escalation Timer (Nodes 08-09)

**Node 08: Wait - 10 Minute Ack Window**
- **Type:** `n8n-nodes-base.wait` (v1.1)
- **Purpose:** Pauses execution for up to 10 minutes. Resumes immediately if the physician clicks the ACK link (which calls the resume URL). Resumes with empty data after 10 minutes if no click occurs.
- **Key Parameters:** `resume: webhook`, `limitWaitTime: true`, `resumeAmount: 10`, `resumeUnit: minutes`.
- **Gotcha:** The resume URL is unique per execution. If the n8n instance restarts during the 10-minute window, the execution may be lost depending on your n8n persistence configuration (database-backed executions survive restarts; in-memory executions do not).

**Node 09: Check - Acknowledged**
- **Type:** `n8n-nodes-base.if` (v2)
- **Purpose:** Checks if the resume URL was called with `ack=yes` in the query string. If the Wait node timed out, `$json.query` is empty and the condition fails.
- **Key Parameters:** String condition on `$json.query?.ack` equals `"yes"`.

### 5.6 Outcome Branches (Nodes 10-13)

**Node 10: Sheets - Mark Acknowledged** (TRUE branch)
- **Type:** `n8n-nodes-base.googleSheets` (v4.2)
- **Purpose:** Updates the Alert Log row (matched by `AlertId`) to set `AckStatus: ACKNOWLEDGED` and `AckTimestamp` to the current ISO timestamp.
- **Key Parameters:** Operation `update`, column to match on `AlertId`.

**Node 11: Discord - Escalate to Lead MA** (FALSE branch)
- **Type:** `n8n-nodes-base.discord` (v2)
- **Purpose:** Posts a yellow-sidebar escalation embed to #clinical-stat, @mentioning the Lead MA. The embed identifies the unacknowledged alert, the original physician, and the case link, with an instruction to contact the physician directly.
- **Key Parameters:** Embed color `16776960` (yellow), webhook URI from `$env.DISCORD_CLINICAL_STAT_WEBHOOK`.

**Node 12: Sheets - Mark Escalated** (FALSE branch, after Node 11)
- **Type:** `n8n-nodes-base.googleSheets` (v4.2)
- **Purpose:** Updates the Alert Log row to set `AckStatus: ESCALATED` and `EscalatedTo` to the Lead MA's Discord ID.

**Node 13: Discord - Ack Confirmation** (TRUE branch, after Node 10)
- **Type:** `n8n-nodes-base.discord` (v2)
- **Purpose:** Posts a green-sidebar confirmation embed to #clinical-stat confirming the physician's name and alert ID. Indicates no escalation is required.
- **Key Parameters:** Embed color `3066993` (green).

### 5.7 Terminal (Node 14)

**Node 14: noOp - Alert Processed**
- **Type:** `n8n-nodes-base.noOp` (v1)
- **Purpose:** Terminal node where all main-flow paths converge. Serves as a clean endpoint for execution tracking. The ACK branch (via Node 13), escalation branch (via Node 12), and no-schedule error (via Node 15) all connect here.

### 5.8 Error Paths (Nodes 15-18)

**Node 15: Error - No Schedule Found** (FALSE branch from Node 05)
- **Type:** `n8n-nodes-base.discord` (v2)
- **Purpose:** Posts a red-sidebar routing failure alert to #clinical-ops-admin when no on-call physician matches today's schedule. Includes the alert ID, type, and priority so the admin can manually assign the case.
- **Credential:** `Discord Webhook - Admin` (placeholder: `PLACEHOLDER_DISCORD_ADMIN_CRED`).

**Node 16: Error - Workflow Trigger**
- **Type:** `n8n-nodes-base.errorTrigger` (v1)
- **Purpose:** Catches any uncaught error in the workflow (validation failures, unhandled exceptions). This is a separate execution track that runs independently of the main flow.

**Node 17: Code - Format Error Alert**
- **Type:** `n8n-nodes-base.code` (v2)
- **Purpose:** Extracts the error message, last executed node, execution ID, and timestamp from the error trigger data. Formats them into a human-readable Discord message.

**Node 18: Error - Discord Admin Alert**
- **Type:** `n8n-nodes-base.discord` (v2)
- **Purpose:** Posts the formatted error message to #clinical-ops-admin. This is the last-resort notification for any workflow failure.
- **Credential:** `Discord Webhook - Admin`.

---

## 6. Workflow 2: Shift Hand-Off — Node-by-Node Walkthrough

The shift hand-off workflow (`shift-handoff-workflow.json`) contains 10 nodes in two tracks: the main hand-off flow (SH-01 through SH-08) and the error trigger flow (SH-09 through SH-10).

**SH-01: Schedule Trigger - 7PM**
- **Type:** `n8n-nodes-base.scheduleTrigger` (v1.2)
- **Purpose:** Fires at 7:00 PM daily. Cron expression: `0 19 * * *`.
- **Gotcha:** The cron expression uses the n8n server's timezone. If the server runs in UTC, adjust to `0 23 * * *` for 7:00 PM ET (during EDT) or configure the instance timezone.

**SH-02: Sheets - Read Alert Log**
- **Type:** `n8n-nodes-base.googleSheets` (v4.2)
- **Purpose:** Reads all rows from the "Alert Log" tab. The next node filters to the last 12 hours.

**SH-03: Sheets - Read Tonight On-Call**
- **Type:** `n8n-nodes-base.googleSheets` (v4.2)
- **Purpose:** Reads the On-Call Schedule to identify the night-call physician (the row with `ShiftStart: 19:00` or a populated `NightCallDiscordId`).

**SH-04: Code - Aggregate Last 12 Hours**
- **Type:** `n8n-nodes-base.code` (v2)
- **Purpose:** Filters alert log rows to the last 12 hours. Counts total, acknowledged, escalated, and pending alerts. Builds a bulleted list of pending/critical items with alert IDs and case links. Identifies the night-call Discord ID.
- **Key Output Fields:** `total`, `acked`, `escalated`, `pending`, `pendingItems`, `nightCallDiscordId`, `summaryTs`, `shiftDate`, `_has_alerts`.

**SH-05: Check - Any Alerts Today**
- **Type:** `n8n-nodes-base.if` (v2)
- **Purpose:** Branches on `total > 0`. If there were alerts, send a summary. If not, skip to the noOp.

**SH-06: Discord - Send Shift Summary** (TRUE branch)
- **Type:** `n8n-nodes-base.discord` (v2)
- **Purpose:** Posts a blue-sidebar embed to #clinical-stat with the shift summary: alert counts, pending items, and an @mention of the night-call physician. Color `3447003` (blue).

**SH-07: noOp - No Alerts Today** (FALSE branch)
- **Type:** `n8n-nodes-base.noOp` (v1)
- **Purpose:** Clean skip when no alerts occurred in the last 12 hours.

**SH-08: Sheets - Log Hand-Off Sent**
- **Type:** `n8n-nodes-base.googleSheets` (v4.2)
- **Purpose:** Appends a `SHIFT_HANDOFF` row to the Alert Log with `AckStatus: SENT` and `Priority: INFO` for audit purposes. The AlertId is formatted as `HANDOFF-YYYY-MM-DD`.

**SH-09: Error - Workflow Trigger**
- **Type:** `n8n-nodes-base.errorTrigger` (v1)
- **Purpose:** Catches uncaught errors in the hand-off workflow.

**SH-10: Error - Discord Admin Alert**
- **Type:** `n8n-nodes-base.discord` (v2)
- **Purpose:** Posts a plain-text error message to #clinical-ops-admin with the failing node name, error message, and a note to check n8n logs.

---

## 7. PHI-Free Design

The PHI firewall is enforced at Node 02 (Alert - Extract and Validate Payload). This node accepts only the following fields from the incoming webhook:

| Field | Contains PHI? | Allowed |
|-------|:---:|:---:|
| `alertType` | No | Yes |
| `priority` | No | Yes |
| `caseId` | No (opaque identifier) | Yes |
| `sourceSystem` | No | Yes |
| `timestamp` | No | Yes |
| `requestingUnit` | No | Yes |
| `patientName` | **Yes** | **Rejected** (not read from payload) |
| `dob` | **Yes** | **Rejected** |
| `diagnosis` | **Yes** | **Rejected** |
| `mrn` | **Yes** | **Rejected** |

The `caseId` is converted into a portal link: `https://portal.crestviewpeds.org/secure/case/{caseId}`. This link requires authentication on the Crestview portal — the link itself does not expose any clinical data. Discord messages, n8n execution logs, and Google Sheets entries contain only the fields listed above.

If a source system sends additional fields (including PHI), Node 02 explicitly selects only the allowed fields and discards everything else in its return statement.

---

## 8. Acknowledgment Mechanism

The acknowledgment system uses n8n's Wait node in `resume: webhook` mode.

### How It Works

1. When Node 06 posts the STAT alert embed, the embed description includes a hyperlink: `[Click to Acknowledge]({$execution.resumeUrl}?ack=yes&alertId={alertId})`.
2. `$execution.resumeUrl` is a unique URL generated by n8n for this specific execution. It looks like: `https://your-n8n-instance.com/webhook-waiting/abc123-def456`.
3. The physician sees the Discord notification on mobile or desktop. They open the message and click the "Click to Acknowledge" link.
4. The link opens in the physician's browser. The browser makes a GET request to the resume URL with query parameters `ack=yes&alertId=ALERT-...`.
5. n8n receives the request, resumes the paused execution, and passes the query parameters as `$json.query`.
6. Node 09 checks `$json.query?.ack === "yes"`. If true, the ACK branch fires. If false (timeout or missing parameter), the escalation branch fires.

### What the Physician Sees

After clicking the link, their browser receives n8n's last-node response. Since the workflow terminates at a noOp node, the physician sees a minimal JSON response or an empty page. This is expected behavior — the important action is the acknowledgment itself, not the browser response.

### Timeout Behavior

If 10 minutes pass without a click, the Wait node auto-resumes with no query data. `$json.query` is `undefined`, so `$json.query?.ack` evaluates to `undefined`, which does not equal `"yes"`. The FALSE branch fires, triggering escalation.

---

## 9. Escalation Logic

Here is a step-by-step trace of the unacknowledged path with data values at each node:

**Starting context:** A `STAT_RESULT` / `CRITICAL` alert for case `CVP-20260408-004` was sent to Dr. Anika Patel at 3:22 PM ET. She did not click the acknowledge link.

1. **Node 08 (Wait):** 10 minutes elapse. The node resumes with `$json = {}` (no query data).

2. **Node 09 (Check - Acknowledged):** Evaluates `$json.query?.ack === "yes"` → `undefined === "yes"` → `false`. Execution follows the FALSE branch.

3. **Node 11 (Discord - Escalate to Lead MA):** Posts to #clinical-stat:
   - Embed color: Yellow (16776960)
   - Title: "ESCALATION — Unacknowledged STAT Alert"
   - Body: @mentions the Lead MA (`<@582946103728451690>` — Jordan Rivera), identifies the alert (`ALERT-20260408-4821`), states the original physician did not acknowledge, provides the case link, and instructs the Lead MA to contact the physician directly.

4. **Node 12 (Sheets - Mark Escalated):** Updates the Alert Log row where `AlertId = ALERT-20260408-4821`:
   - `AckStatus` → `ESCALATED`
   - `EscalatedTo` → `582946103728451690`

5. **Node 14 (noOp):** Execution terminates.

---

## 10. Error Handling

The system has three layers of error handling:

### Layer 1: Validation Errors (Node 02)

If the webhook payload is missing `alertType`, `priority`, or `caseId`, or if the `alertType` is not in the allowed list, Node 02 throws an error. This triggers the Error Trigger (Node 16), which formats and sends an admin alert (Nodes 17-18) to #clinical-ops-admin.

**Example:** A POST to the webhook with `{"alertType": "UNKNOWN_TYPE", "caseId": "CVP-001"}` throws `"Unknown alertType: UNKNOWN_TYPE"`.

### Layer 2: Routing Failures (Node 05 / Node 15)

If the Google Sheets lookup succeeds but no schedule row matches today's date and shift window, Node 04 sets `_oncall_found: false`. Node 05 routes to Node 15, which posts a routing failure alert to #clinical-ops-admin with the alert details.

**Key difference from Layer 1:** The alert data was valid — the problem is the schedule, not the source system. The admin alert instructs the on-call coordinator to manually assign the case.

### Layer 3: Catastrophic Errors (Nodes 16-18)

Any unhandled exception in any node (Google Sheets API failure, Discord API failure during a non-continueOnFail node, JavaScript runtime errors) triggers the Error Trigger (Node 16). Node 17 extracts the error details (failing node name, error message, execution ID). Node 18 posts them to #clinical-ops-admin.

Many nodes have `continueOnFail: true`, which means they suppress their own errors and continue execution with the error data. This is intentional — a Discord API hiccup should not prevent the alert from being logged to the sheet, and vice versa.

---

## 11. Testing

### Test STAT_RESULT Alert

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

### Test URGENT_ARRIVAL Alert

```bash
curl -X POST http://localhost:5678/webhook/crestview-stat-alert \
  -H "Content-Type: application/json" \
  -d '{
    "alertType": "URGENT_ARRIVAL",
    "priority": "HIGH",
    "caseId": "CVP-TEST-002",
    "sourceSystem": "FrontDesk",
    "timestamp": "2026-04-08T10:30:00Z",
    "requestingUnit": "General Pediatrics"
  }'
```

### Expected Execution Trace

After sending a test alert:

1. **Discord #clinical-stat** — A red STAT ALERT embed appears @mentioning the on-call physician for today's shift. The embed contains a case link and an "Click to Acknowledge" hyperlink.
2. **Google Sheets Alert Log** — A new row appears with `AckStatus: PENDING` and the alert details.
3. **n8n execution log** — The execution shows as "waiting" (the Wait node is active for 10 minutes).

### Testing the Escalation Path

To test escalation without waiting 10 minutes:

1. Open the n8n execution that is in "waiting" status.
2. In n8n's UI, you can manually advance or cancel the wait. Alternatively, wait the full 10 minutes.
3. After the wait expires, verify:
   - A yellow ESCALATION embed appears in #clinical-stat @mentioning the Lead MA.
   - The Alert Log row updates to `AckStatus: ESCALATED`.

### Testing the ACK Path

1. Send a test alert.
2. In Discord, click the "Click to Acknowledge" hyperlink in the STAT alert embed.
3. Verify:
   - A green ACK Confirmed embed appears in #clinical-stat.
   - The Alert Log row updates to `AckStatus: ACKNOWLEDGED` with an `AckTimestamp`.

### Verifying Sheet Updates

Open the Google Sheets spreadsheet and check the "Alert Log" tab. Each test should produce a new row with the correct alert details. After acknowledgment or escalation, the `AckStatus` column should update from `PENDING` to `ACKNOWLEDGED` or `ESCALATED`.

---

## 12. Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| Webhook returns 404 | Workflow is not active, or the webhook path does not match | Activate the workflow in n8n. Verify the webhook path is `crestview-stat-alert` |
| Discord message does not appear | Webhook URL is invalid, or the Discord channel was deleted | Verify `DISCORD_CLINICAL_STAT_WEBHOOK` is a valid webhook URL. Test it with a direct curl to the Discord webhook |
| "No on-call schedule" admin alert fires even though the schedule has today's row | Date format mismatch. The sheet uses `MM/DD/YYYY` but the code expects `YYYY-MM-DD` | Reformat the Date column in Google Sheets to `YYYY-MM-DD` (plain text, not a date format) |
| ACK link does not work | The n8n instance URL is not reachable from the physician's network (e.g., `localhost` in a remote setup) | Configure n8n's `WEBHOOK_URL` environment variable to the publicly accessible URL of your n8n instance |
| Escalation fires even though the physician clicked ACK | The physician clicked the link after the 10-minute window expired | The 10-minute limit is strict. Consider extending the window in Node 08 if clinically appropriate |
| Google Sheets "PERMISSION_DENIED" error | OAuth2 credential expired or the account lost access to the sheet | Re-authorize the Google Sheets credential in n8n. Verify the account has Editor access to the spreadsheet |

---

## 13. Customization

### Change Escalation Window (10 min to 5 min)

1. Open `workflow.json` in n8n (or edit the JSON directly).
2. Navigate to Node 08 ("Wait - 10 Minute Ack Window").
3. Change `resumeAmount` from `10` to `5`.
4. Save and re-activate the workflow.
5. Update the Discord embed text in Node 06 to say "within 5 minutes" instead of "within 10 minutes."

### Add a New Alert Type

1. Open Node 02 ("Alert - Extract and Validate Payload") in the n8n editor.
2. Find the `validTypes` array in the JavaScript code:
   ```javascript
   const validTypes = ['STAT_RESULT','URGENT_ARRIVAL','CODE_BLUE','CRITICAL_LAB'];
   ```
3. Add your new type to the array:
   ```javascript
   const validTypes = ['STAT_RESULT','URGENT_ARRIVAL','CODE_BLUE','CRITICAL_LAB','NEW_TYPE'];
   ```
4. Save the node and re-activate the workflow.

### Add a Second Escalation Tier (Lead MA to Medical Director)

To add an escalation from the Lead MA to a Medical Director after an additional timeout:

1. After Node 12 (Sheets - Mark Escalated), add a second Wait node with your desired timeout (e.g., 15 minutes).
2. Add an IF node to check for a second acknowledgment from the Lead MA.
3. On the FALSE branch, add a Discord node that posts to #clinical-stat @mentioning the Medical Director.
4. Add a Sheets update node to mark the alert as `ESCALATED_TIER2`.
5. Add the Medical Director's Discord ID to the On-Call Schedule (new column: `MedDirectorDiscordId`).

### Use Email Instead of Discord

To replace Discord notifications with email:

1. Replace Nodes 06, 11, 13, 15, and 18 with n8n's Email (Send) node or a service-specific node (Gmail, Outlook, etc.).
2. Add an email address column to the On-Call Schedule: `PhysicianEmail`, `LeadMAEmail`.
3. The acknowledgment mechanism still works — the ACK link in the email body points to the same n8n resume URL. The physician clicks the link from their email client.
4. Update the shift hand-off workflow (Node SH-06) similarly.

---

## 14. Acceptance Criteria Checklist

- [ ] n8n receives STAT alert webhook and validates the payload
- [ ] Invalid payloads produce an error alert to #clinical-ops-admin
- [ ] The workflow reads the Google Sheets On-Call Schedule and matches today's active physician
- [ ] A missing schedule entry produces a routing failure alert to #clinical-ops-admin
- [ ] A red STAT ALERT embed posts to #clinical-stat with the correct physician @mention
- [ ] The embed contains a PHI-free case portal link (no patient name, DOB, or diagnosis)
- [ ] The embed contains a clickable "Acknowledge" hyperlink
- [ ] Clicking the ACK link within 10 minutes updates the sheet to ACKNOWLEDGED and posts a green confirmation
- [ ] Not clicking within 10 minutes escalates to the Lead MA with a yellow embed and updates the sheet to ESCALATED
- [ ] Every alert is logged to the Alert Log tab with the correct fields
- [ ] The shift hand-off workflow fires at 7:00 PM daily
- [ ] The shift summary includes alert counts, pending items, and @mentions the night-call physician
- [ ] Workflow errors produce an admin alert to #clinical-ops-admin
- [ ] No PHI appears in Discord, n8n execution data, or the Google Sheets alert log
- [ ] All four alert types are accepted: STAT_RESULT, URGENT_ARRIVAL, CODE_BLUE, CRITICAL_LAB
- [ ] The system uses Eastern Time for all display timestamps and schedule matching

---

Crestview Pediatrics | Implementation Guide | Powered by n8n
