# STAT Alert — Discord Embed Template

## Purpose

Sent to **#clinical-stat** when a new urgent alert arrives. Mentions the on-call physician by Discord ID. Contains a clickable acknowledgment link that feeds back into the n8n workflow via a resume webhook. **This template contains zero protected health information (PHI).**

---

## Embed Properties

| Property | Value |
|----------|-------|
| Color | Red `#ED4245` / decimal `15548997` |
| Title | `STAT ALERT — Action Required` |
| Channel | `#clinical-stat` |

---

## Template Body

```
<@{PHYSICIAN_DISCORD_ID}> New **{ALERT_TYPE}** requires your immediate review.

**Case Link:** [Open Secure Case]({CASE_PORTAL_URL})
**Priority:** {PRIORITY}
**Received:** {TIMESTAMP_ET}
**Alert ID:** {ALERT_ID}

[Click to Acknowledge]({RESUME_URL}?ack=yes&alertId={ALERT_ID}) — Click this link within 10 minutes or this alert will automatically escalate to the Lead Medical Assistant.
```

---

## Footer

```
Crestview Pediatrics Clinical Triage | #clinical-stat
```

---

## Variable Reference

| Variable | Description | Example Value |
|----------|-------------|---------------|
| `{PHYSICIAN_DISCORD_ID}` | Discord user ID of on-call physician | `123456789012345678` |
| `{ALERT_TYPE}` | Type of clinical alert | `STAT_RESULT` |
| `{CASE_PORTAL_URL}` | Secure portal deep link (no PHI in URL) | `https://portal.crestviewpeds.org/secure/case/CVP-20260408-001` |
| `{PRIORITY}` | Alert urgency level | `CRITICAL` |
| `{TIMESTAMP_ET}` | Alert receipt time (Eastern) | `04/08/2026, 11:22:00 AM` |
| `{ALERT_ID}` | System-generated alert ID | `ALERT-20260408-4712` |
| `{RESUME_URL}` | n8n execution resume URL | `https://n8n.crestviewpeds.org/webhook/resume/abc123-def456` |

---

## PHI Compliance Note

This template contains **no** patient name, date of birth, medical record number, diagnosis, or any other protected health information. All patient-identifiable data is accessed only through the authenticated secure portal link. The portal enforces role-based access control and requires the physician's credentials before displaying any clinical details.

The `{CASE_PORTAL_URL}` uses an opaque case identifier (e.g., `CVP-20260408-001`) that cannot be reverse-engineered to reveal patient identity without authenticated portal access.
