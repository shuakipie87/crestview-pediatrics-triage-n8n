# Escalation Notice — Discord Embed Template

## Purpose

Sent to **#clinical-stat** (mentioning the Lead Medical Assistant) when a STAT alert is **not acknowledged within 10 minutes**. This is an automated escalation designed to ensure no critical alert goes unreviewed. **This template contains zero protected health information (PHI).**

---

## Embed Properties

| Property | Value |
|----------|-------|
| Color | Yellow/Gold `#FAA61A` / decimal `16416282` |
| Title | `ESCALATION — Unacknowledged STAT Alert` |
| Channel | `#clinical-stat` |

---

## Template Body

```
<@{LEAD_MA_DISCORD_ID}> Alert **{ALERT_ID}** was NOT acknowledged by <@{PHYSICIAN_DISCORD_ID}> within 10 minutes.

**Case Link:** [Open Secure Case]({CASE_PORTAL_URL})
**Alert Type:** {ALERT_TYPE}
**Priority:** {PRIORITY}
**Original Timestamp:** {ORIGINAL_TIMESTAMP_ET}
**Time Elapsed:** 10 minutes (auto-escalation threshold reached)

Please contact the on-call physician directly and confirm awareness of this case.
```

---

## Footer

```
Crestview Pediatrics Clinical Triage — Escalation | Alert escalated automatically
```

---

## Variable Reference

| Variable | Description | Example Value |
|----------|-------------|---------------|
| `{LEAD_MA_DISCORD_ID}` | Discord user ID of the Lead Medical Assistant | `987654321098765432` |
| `{PHYSICIAN_DISCORD_ID}` | Discord user ID of the on-call physician who did not acknowledge | `123456789012345678` |
| `{ALERT_ID}` | System-generated alert ID (same as original STAT alert) | `ALERT-20260408-4712` |
| `{CASE_PORTAL_URL}` | Secure portal deep link (no PHI in URL) | `https://portal.crestviewpeds.org/secure/case/CVP-20260408-001` |
| `{ALERT_TYPE}` | Type of clinical alert | `STAT_RESULT` |
| `{PRIORITY}` | Alert urgency level | `CRITICAL` |
| `{ORIGINAL_TIMESTAMP_ET}` | Timestamp when the original STAT alert was sent (Eastern) | `04/08/2026, 11:22:00 AM` |

---

## Escalation Flow Note

This notification fires from **Node 11** (`Discord - Escalate to Lead MA`) in the n8n workflow. The escalation path is triggered when:

1. **Node 06** (`Discord - STAT Alert`) sends the initial STAT alert with an acknowledgment link.
2. **Node 08** (`Wait - 10 Minute Ack Window`) pauses the workflow execution for up to 10 minutes, waiting for the physician to click the acknowledgment link (which hits the resume webhook).
3. If the 10-minute window **times out without a resume webhook hit**, the workflow proceeds to **Node 09** (`Check - Acknowledged`), which evaluates to `FALSE`.
4. The `FALSE` branch routes to **Node 11**, which sends this escalation message.

The Lead Medical Assistant is expected to make direct contact with the on-call physician (phone call, page, or in-person) and ensure the case is reviewed.

---

## PHI Compliance Note

This template contains **no** patient name, date of birth, medical record number, diagnosis, or any other protected health information. The escalation notice references only the alert identifier and case portal link. All clinical details are accessible solely through the authenticated secure portal.
