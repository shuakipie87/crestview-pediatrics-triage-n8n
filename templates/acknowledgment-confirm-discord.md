# Acknowledgment Confirmation — Discord Embed Template

## Purpose

Sent to **#clinical-stat** to confirm that the on-call physician has acknowledged a STAT alert. This message closes the alert loop and indicates that **no escalation is required**. **This template contains zero protected health information (PHI).**

---

## Embed Properties

| Property | Value |
|----------|-------|
| Color | Green `#57F287` / decimal `5763719` |
| Title | `ACK Confirmed — Alert Acknowledged` |
| Channel | `#clinical-stat` |

---

## Template Body

```
**{PHYSICIAN_NAME}** (<@{PHYSICIAN_DISCORD_ID}>) acknowledged alert **{ALERT_ID}**.

**Acknowledged At:** {ACK_TIMESTAMP_ET}
**Response Time:** {RESPONSE_TIME_MINUTES} minutes
No escalation required. Alert status updated to ACKNOWLEDGED in the log.
```

---

## Footer

```
Crestview Pediatrics Clinical Triage | Response logged
```

---

## Variable Reference

| Variable | Description | Example Value |
|----------|-------------|---------------|
| `{PHYSICIAN_NAME}` | Display name of the acknowledging physician | `Dr. Anika Patel` |
| `{PHYSICIAN_DISCORD_ID}` | Discord user ID of the acknowledging physician | `123456789012345678` |
| `{ALERT_ID}` | System-generated alert ID that was acknowledged | `ALERT-20260408-4712` |
| `{ACK_TIMESTAMP_ET}` | Timestamp when acknowledgment was received (Eastern) | `04/08/2026, 11:28:44 AM` |
| `{RESPONSE_TIME_MINUTES}` | Elapsed time between alert send and acknowledgment, in minutes | `6` |

---

## Workflow Node Reference

This notification fires from **Node 13** (`Discord - Ack Confirmation`) in the n8n workflow. The confirmation path is triggered when:

1. **Node 06** (`Discord - STAT Alert`) sends the initial STAT alert with an acknowledgment link.
2. **Node 08** (`Wait - 10 Minute Ack Window`) pauses the workflow execution. The physician clicks the acknowledgment link, which hits the resume webhook and resumes execution before the 10-minute timeout.
3. **Node 09** (`Check - Acknowledged`) evaluates to `TRUE`.
4. The `TRUE` branch routes to **Node 10** (`Sheets - Mark Acknowledged`), which updates the alert log in Google Sheets with the acknowledgment timestamp and response time.
5. **Node 13** (`Discord - Ack Confirmation`) then sends this confirmation message to the channel.

---

## PHI Compliance Note

This template contains **no** patient name, date of birth, medical record number, diagnosis, or any other protected health information. The physician name shown is the staff member who acknowledged the alert, not any patient data. Alert status is logged using only the system-generated alert ID.
