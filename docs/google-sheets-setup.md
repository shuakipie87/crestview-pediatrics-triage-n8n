# Google Sheets Setup Guide

This guide walks through creating, configuring, and maintaining the Google Sheets spreadsheet that powers the Crestview Pediatrics Triage System's on-call scheduling and alert logging.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Spreadsheet Creation](#2-spreadsheet-creation)
3. [Tab 1: On-Call Schedule](#3-tab-1-on-call-schedule)
4. [Tab 2: Alert Log](#4-tab-2-alert-log)
5. [Sharing and Permissions](#5-sharing-and-permissions)
6. [n8n Credential Setup](#6-n8n-credential-setup)
7. [Obtaining the Spreadsheet ID](#7-obtaining-the-spreadsheet-id)
8. [Public Template](#8-public-template)
9. [Maintenance](#9-maintenance)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. Overview

Google Sheets serves two purposes in this system:

- **On-Call Schedule** — The single source of truth for which physician is on call during any given shift. Non-technical administrative staff can update the schedule directly in Google Sheets without touching n8n or code.
- **Alert Log** — An append-only audit trail of every STAT alert, its acknowledgment status, escalation history, and shift hand-off records.

Google Sheets was chosen over a database for several reasons:

- Clinical administrators can view and edit the schedule using a familiar spreadsheet interface.
- No database provisioning, hosting, or maintenance is required.
- Google Sheets' free tier supports the alert volume of a 3-clinic pediatric network.
- n8n has native Google Sheets nodes with OAuth2 support, minimizing integration complexity.

---

## 2. Spreadsheet Creation

1. Open [Google Sheets](https://sheets.google.com) while signed into the Google account that will serve as the n8n service account (or the account you will authorize via OAuth2).
2. Create a new blank spreadsheet.
3. Rename the spreadsheet to **Crestview Pediatrics On-Call & Alert Log**.
4. The default first sheet tab is named "Sheet1." Rename it to **On-Call Schedule** (right-click the tab at the bottom, select "Rename").
5. Add a second tab by clicking the **+** icon at the bottom. Name it **Alert Log**.
6. Populate the column headers exactly as specified in the sections below. Column names are case-sensitive — the n8n workflow references them by exact name.

---

## 3. Tab 1: On-Call Schedule

### Column Headers (Row 1)

| Column | Data Type | Validation Rule | Description |
|--------|-----------|-----------------|-------------|
| Date | Text (YYYY-MM-DD) | Must match format `YYYY-MM-DD` (e.g., `2026-04-08`) | The calendar date of the shift |
| ShiftStart | Text (HH:MM) | 24-hour format (e.g., `07:00`, `19:00`) | Shift start time in Eastern Time |
| ShiftEnd | Text (HH:MM) | 24-hour format (e.g., `19:00`, `07:00`) | Shift end time in Eastern Time |
| PhysicianName | Text | Non-empty | Display name of the on-call physician (e.g., `Dr. Anika Patel`) |
| PhysicianDiscordId | Text (numeric string) | 17-20 digit Discord snowflake ID | The physician's Discord user ID |
| SpecialtyArea | Text | Non-empty | Clinical specialty (e.g., `General`, `Neonatology`, `Urgent Care`) |
| LeadMADiscordId | Text (numeric string) | 17-20 digit Discord snowflake ID | Discord user ID of the Lead Medical Assistant for escalation |
| LeadMAName | Text | Non-empty | Display name of the Lead MA (e.g., `Jordan Rivera`) |
| DiscordChannelId | Text (numeric string) | 17-20 digit Discord snowflake ID | Discord channel ID (reserved for future bot-based integrations) |
| NightCallDiscordId | Text (numeric string) | 17-20 digit Discord snowflake ID | Discord user ID of the night-call physician receiving the shift summary |

### Example Row

```
Date            ShiftStart  ShiftEnd  PhysicianName     PhysicianDiscordId   SpecialtyArea  LeadMADiscordId      LeadMAName       DiscordChannelId     NightCallDiscordId
2026-04-08      07:00       19:00     Dr. Anika Patel   394718265031842917   General        582946103728451690   Jordan Rivera    111222333444555666   710394826153748291
```

### Data Validation Tips

- Apply Google Sheets data validation to the `Date` column: select the column, go to Data > Data validation, and set criteria to "Custom formula" with `=REGEXMATCH(A2, "^\d{4}-\d{2}-\d{2}$")`.
- Apply validation to `ShiftStart` and `ShiftEnd`: use `=REGEXMATCH(B2, "^\d{2}:\d{2}$")`.
- For overnight shifts (e.g., 19:00 to 07:00), the workflow's shift-matching logic handles the wraparound correctly. ShiftEnd can be earlier than ShiftStart.

### Shift Matching Logic

The workflow (Node 04, "Code - Find Active Physician") performs the following match:

1. Filters rows where `Date` equals today's date in Eastern Time (`America/New_York`).
2. For each matching row, checks if the current ET time falls within the `ShiftStart`-`ShiftEnd` window. For overnight shifts where `ShiftEnd < ShiftStart`, the logic uses an OR condition: current time >= start OR current time < end.
3. Returns the first matching row. If no time-window match is found, falls back to any row matching today's date.
4. If no rows match today's date at all, the workflow triggers a routing failure.

---

## 4. Tab 2: Alert Log

### Column Headers (Row 1)

| Column | Data Type | Written By | Description |
|--------|-----------|-----------|-------------|
| AlertId | Text | n8n (auto-generated) | Unique alert identifier, format: `ALERT-YYYYMMDD-NNNN` |
| Timestamp | Text (ISO 8601) | n8n | UTC timestamp of when the source system generated the alert |
| AlertType | Text | n8n | One of: `STAT_RESULT`, `URGENT_ARRIVAL`, `CODE_BLUE`, `CRITICAL_LAB`, `SHIFT_HANDOFF` |
| CaseLink | Text (URL) | n8n | PHI-free secure portal link |
| AssignedPhysicianDiscordId | Text | n8n | Discord ID of the physician assigned to this alert |
| AssignedPhysicianName | Text | n8n | Display name of the assigned physician |
| AckStatus | Text | n8n | Alert lifecycle status (see allowed values below) |
| AckTimestamp | Text (ISO 8601) | n8n | UTC timestamp of when the physician acknowledged (empty until ACK) |
| EscalatedTo | Text | n8n | Discord ID of the escalation target (empty unless escalated) |
| Priority | Text | n8n | `CRITICAL`, `HIGH`, or `INFO` |
| ShiftDate | Text (YYYY-MM-DD) | n8n | The shift date this alert belongs to |

### AckStatus Allowed Values

| Status | Meaning |
|--------|---------|
| `PENDING` | Alert sent, waiting for physician acknowledgment |
| `ACKNOWLEDGED` | Physician clicked the ACK link within the 10-minute window |
| `ESCALATED` | 10-minute window expired; alert escalated to Lead MA |
| `EXPIRED` | Reserved for future use (alerts that exceed a secondary timeout) |
| `SENT` | Used for `SHIFT_HANDOFF` type entries to indicate the summary was posted |

### Example Rows

```
AlertId    Timestamp               AlertType       CaseLink                                                      AssignedPhysicianDiscordId  AssignedPhysicianName  AckStatus      AckTimestamp             EscalatedTo          Priority  ShiftDate
ALERT-20260408-1001    2026-04-08T08:14:32Z    STAT_RESULT     https://portal.crestviewpeds.org/secure/case/CVP-20260408-001 394718265031842917          Dr. Anika Patel        ACKNOWLEDGED   2026-04-08T08:17:05Z                          HIGH      2026-04-08
ALERT-20260408-1247    2026-04-08T09:41:17Z    URGENT_ARRIVAL  https://portal.crestviewpeds.org/secure/case/CVP-20260408-002 394718265031842917          Dr. Anika Patel        ESCALATED                               582946103728451690   CRITICAL  2026-04-08
```

> **Note:** Do not manually edit rows in the Alert Log unless correcting a known data issue. The workflow manages all writes. Manual edits can cause lookup mismatches when the workflow attempts to update a row by `AlertId`.

---

## 5. Sharing and Permissions

### For OAuth2 Authentication (recommended)

The Google account you use to authorize n8n's OAuth2 credential must have **Editor** access to the spreadsheet. If you create the spreadsheet while logged into that account, you already have Owner access.

### For Service Account Authentication

If your n8n instance uses a Google service account instead of OAuth2:

1. Go to the Google Cloud Console for your project.
2. Navigate to IAM & Admin > Service Accounts.
3. Copy the service account email address (format: `name@project-id.iam.gserviceaccount.com`).
4. Open the spreadsheet in Google Sheets.
5. Click "Share" in the top right.
6. Paste the service account email and grant **Editor** access.
7. Click "Send" (the service account does not need to accept the invitation).

---

## 6. n8n Credential Setup

1. In the n8n UI, navigate to **Credentials** in the left sidebar.
2. Click **Add Credential**.
3. Search for and select **Google Sheets OAuth2 API**.
4. Follow the OAuth2 authorization flow:
   - You will be redirected to Google's consent screen.
   - Sign in with the Google account that has Editor access to the spreadsheet.
   - Grant the requested permissions (read and write Google Sheets).
5. After authorization, name the credential **Google Sheets Account**.
6. Click **Save**.
7. Note the credential ID (visible in the URL when editing the credential, or in the credential list). You will need this to replace `PLACEHOLDER_SHEETS_CRED` in both workflow files.

---

## 7. Obtaining the Spreadsheet ID

The spreadsheet ID is the long alphanumeric string in the Google Sheets URL between `/d/` and `/edit`:

```
https://docs.google.com/spreadsheets/d/1aBcDeFgHiJkLmNoPqRsTuVwXyZ/edit#gid=0
                                       └──────────────────────────────┘
                                           This is the Spreadsheet ID
```

Set this value as the `CRESTVIEW_SHEETS_ID` environment variable in your n8n instance:

- **Self-hosted n8n:** Add `CRESTVIEW_SHEETS_ID=1aBcDeFgHiJkLmNoPqRsTuVwXyZ` to your `.env` file or system environment.
- **n8n Cloud:** Go to Settings > Variables and add the variable.

---

## 8. Public Template

A pre-formatted Google Sheets template with correct column headers and data validation rules is available for quick setup.

**To use the template:**

1. Open the template link (provided by your organization).
2. Go to **File > Make a copy**.
3. Rename the copy to **Crestview Pediatrics On-Call & Alert Log**.
4. Share it with your service account email (if using service account auth) or confirm the OAuth2 account has access.
5. Copy the new spreadsheet ID from the URL and set it as `CRESTVIEW_SHEETS_ID`.

> **Note:** If no organizational template link exists yet, create one by populating a spreadsheet using the CSV files in `data/oncall-schedule-template.csv` and `data/alert-log-template.csv`, then share the spreadsheet as "Anyone with the link can view" and record that link here for future deployments.

---

## 9. Maintenance

### Weekly: Confirm Next 7 Days of Schedule

Every week (recommended: Monday morning), verify that the On-Call Schedule tab has rows populated for at least the next 7 calendar days. Each day should have entries for the day shift (typically 07:00-19:00) and night shift (typically 19:00-07:00). Missing entries will cause routing failures.

### Monthly: Archive Old Alert Log Rows

The Alert Log grows by one row per alert plus one row per daily shift hand-off. At typical volume (10-30 alerts per day), the log accumulates 300-900+ rows per month.

Archive rows older than 90 days:

1. Sort the Alert Log tab by the `Timestamp` column.
2. Select all rows with timestamps older than 90 days.
3. Cut and paste them into a separate "Archive" tab or a dedicated archive spreadsheet.
4. Do not delete the header row.

### Adding a New Physician

1. Obtain the physician's Discord user ID (Discord Settings > Advanced > enable Developer Mode, then right-click the user > Copy User ID).
2. Add new rows to the On-Call Schedule for their assigned shifts.
3. Ensure every column is populated, especially `PhysicianDiscordId`, `LeadMADiscordId`, and `NightCallDiscordId`.

### Removing a Physician

Delete or clear the physician's future schedule rows. Do not delete historical rows — they serve as an audit trail for past alerts.

---

## 10. Troubleshooting

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| n8n shows "PERMISSION_DENIED" when reading the sheet | The OAuth2 account or service account does not have Editor access to the spreadsheet | Re-share the spreadsheet with the correct account and grant Editor permission |
| Workflow finds no on-call physician for today | The On-Call Schedule tab has no row where `Date` matches today (in `YYYY-MM-DD` format, Eastern Time) | Add a row for today's date with correct shift times. Verify the date format is `YYYY-MM-DD`, not `MM/DD/YYYY` or another locale format |
| Alert Log append fails with "Sheet not found" | The tab name does not exactly match `Alert Log` (check for extra spaces, capitalization) | Rename the tab to exactly `Alert Log` (capital A, capital L, one space) |
| Overnight shift physician not matched | `ShiftEnd` is formatted as `7:00` instead of `07:00` | Use zero-padded 24-hour format for all times: `07:00`, `19:00` |
| Google Sheets API rate limit exceeded (429 error) | Too many API calls in a short window (unlikely at normal clinical volumes) | Add a short delay between workflow executions, or migrate the Alert Log to a database for high-volume environments |

---

Crestview Pediatrics | Google Sheets Setup Guide
