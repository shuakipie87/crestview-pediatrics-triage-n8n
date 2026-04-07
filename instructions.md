# Crestview Pediatrics — Setup Instructions

Quick-start checklist for deploying the Clinical Triage & Escalation system. For detailed explanations, see [guide.md](guide.md).

---

## Credential Setup Checklist

- [ ] 1. In n8n, go to **Credentials > Add Credential**.
- [ ] 2. Search for **Google Sheets OAuth2 API**. Complete the OAuth2 flow with a Google account that has Editor access to the spreadsheet. Name it **Google Sheets Account**. Note the credential ID.
- [ ] 3. Add a second credential: **Discord Webhook API**. Paste the webhook URL for #clinical-stat. Name it **Discord Webhook - Clinical STAT**. Note the credential ID.
- [ ] 4. Add a third credential: **Discord Webhook API**. Paste the webhook URL for #clinical-ops-admin. Name it **Discord Webhook - Admin**. Note the credential ID.

---

## Environment Variables

| Variable | Description | Where to Set | Example Value |
|----------|-------------|-------------|---------------|
| `CRESTVIEW_SHEETS_ID` | Google Sheets spreadsheet ID (from the URL between `/d/` and `/edit`) | n8n `.env` file or Settings > Variables (Cloud) | `1aBcDeFgHiJkLmNoPqRsTuVwXyZ` |
| `DISCORD_CLINICAL_STAT_WEBHOOK` | Webhook URL for the #clinical-stat Discord channel | n8n `.env` file or Settings > Variables (Cloud) | `https://discord.com/api/webhooks/123.../abc...` |
| `DISCORD_ADMIN_WEBHOOK` | Webhook URL for the #clinical-ops-admin Discord channel | n8n `.env` file or Settings > Variables (Cloud) | `https://discord.com/api/webhooks/456.../def...` |

---

## Placeholder Replacement

After importing the workflows, replace these placeholder credential IDs with your actual n8n credential IDs.

| Placeholder | Replace With | Found In File(s) |
|-------------|-------------|-------------------|
| `PLACEHOLDER_SHEETS_CRED` | Your n8n Google Sheets OAuth2 credential ID | `workflow.json`, `shift-handoff-workflow.json` |
| `PLACEHOLDER_DISCORD_STAT_CRED` | Your n8n Discord STAT webhook credential ID | `workflow.json`, `shift-handoff-workflow.json` |
| `PLACEHOLDER_DISCORD_ADMIN_CRED` | Your n8n Discord Admin webhook credential ID | `workflow.json`, `shift-handoff-workflow.json` |

You can replace placeholders either by editing the JSON files before import, or by re-selecting credentials in the n8n UI after import (click each node, open the credential dropdown, and select the correct credential).

---

## Import Steps

1. **Import `workflow.json`** — In n8n, go to Workflows > Import from File. Select `workflow.json`. The workflow appears as "Crestview Pediatrics - Clinical Triage & Escalation."
2. **Import `shift-handoff-workflow.json`** — Repeat the import for `shift-handoff-workflow.json`. The workflow appears as "Crestview Pediatrics - Shift Hand-Off Summary."
3. **Wire credentials** — Open each workflow. Click every Google Sheets node and select "Google Sheets Account." Click every Discord node and select the appropriate Discord webhook credential (STAT or Admin — check the node name).
4. **Set environment variables** — Add the three environment variables (`CRESTVIEW_SHEETS_ID`, `DISCORD_CLINICAL_STAT_WEBHOOK`, `DISCORD_ADMIN_WEBHOOK`) to your n8n instance.
5. **Activate workflows** — Toggle both workflows to "Active" in the n8n UI. The main workflow begins listening for webhooks immediately. The shift hand-off workflow waits for 7:00 PM.

---

## Test Commands

### Test STAT_RESULT Alert

```bash
curl -X POST http://localhost:5678/webhook/crestview-stat-alert \
  -H "Content-Type: application/json" \
  -d '{"alertType":"STAT_RESULT","priority":"CRITICAL","caseId":"CVP-TEST-001","sourceSystem":"TestLab","timestamp":"2026-04-08T15:00:00Z","requestingUnit":"Urgent Care"}'
```

### Test URGENT_ARRIVAL Alert

```bash
curl -X POST http://localhost:5678/webhook/crestview-stat-alert \
  -H "Content-Type: application/json" \
  -d '{"alertType":"URGENT_ARRIVAL","priority":"HIGH","caseId":"CVP-TEST-002","sourceSystem":"FrontDesk","timestamp":"2026-04-08T10:30:00Z","requestingUnit":"General Pediatrics"}'
```

---

## Expected Results

After sending a **STAT_RESULT** test:

1. A red **STAT ALERT** embed appears in #clinical-stat, @mentioning the on-call physician for today's shift.
2. The embed contains a "Click to Acknowledge" hyperlink and a secure case link.
3. A new row appears in the Google Sheets **Alert Log** tab with `AckStatus: PENDING`.
4. The n8n execution enters a 10-minute wait state.
5. If you click the ACK link within 10 minutes: a green **ACK Confirmed** embed appears and the sheet row updates to `ACKNOWLEDGED`.
6. If you do not click within 10 minutes: a yellow **ESCALATION** embed appears @mentioning the Lead MA, and the sheet row updates to `ESCALATED`.

After sending an **URGENT_ARRIVAL** test, the same sequence applies with `alertType: URGENT_ARRIVAL`.

---

## File Inventory

| File | Purpose | Must Edit? |
|------|---------|------------|
| `workflow.json` | Main triage workflow (18 nodes) | After import: wire credentials |
| `shift-handoff-workflow.json` | 7 PM shift summary workflow (10 nodes) | After import: wire credentials |
| `data/oncall-schedule-template.csv` | Sample on-call schedule with 6 shift entries | Copy data to Google Sheet |
| `data/alert-log-template.csv` | Sample alert log with 8 entries | Copy headers to Google Sheet |
| `data/sample-stat-payload.json` | 4 test payloads for webhook testing | Use with curl commands |
| `docs/channel-structure-and-hierarchy.md` | Discord channel structure & escalation hierarchy (PDF deliverable) | No |
| `docs/google-sheets-setup.md` | Google Sheets configuration guide | No |
| `proof/workflow-canvas-diagram.md` | Main workflow canvas layout | No |
| `proof/shift-handoff-canvas-diagram.md` | Hand-off workflow canvas layout | No |
| `guide.md` | Comprehensive implementation guide | No |
| `instructions.md` | This file — setup checklist | No |
| `README.md` | Project overview | No |

---

## Common Operations

### 1. Add a New Physician to the On-Call Rotation

1. Get the physician's Discord user ID (enable Developer Mode in Discord settings, right-click their name, select "Copy User ID").
2. Open the Google Sheets spreadsheet, go to the **On-Call Schedule** tab.
3. Add new rows for the physician's shifts with all 10 columns populated: Date (`YYYY-MM-DD`), ShiftStart, ShiftEnd, PhysicianName, PhysicianDiscordId, SpecialtyArea, LeadMADiscordId, LeadMAName, DiscordChannelId, NightCallDiscordId.

### 2. Change the Escalation Timer from 10 to 5 Minutes

1. Open the main workflow in the n8n editor.
2. Click Node 08 ("Wait - 10 Minute Ack Window").
3. Change **Resume Amount** from `10` to `5`.
4. Open Node 06 ("Discord - Send STAT Alert") and update the embed text from "within 10 minutes" to "within 5 minutes."
5. Save and re-activate the workflow.

### 3. Add a New Alert Type

1. Open the main workflow in the n8n editor.
2. Click Node 02 ("Alert - Extract and Validate Payload").
3. In the JavaScript code, find the `validTypes` array and add the new type:
   ```javascript
   const validTypes = ['STAT_RESULT','URGENT_ARRIVAL','CODE_BLUE','CRITICAL_LAB','YOUR_NEW_TYPE'];
   ```
4. Save and re-activate the workflow.

---

Crestview Pediatrics | Setup Instructions
