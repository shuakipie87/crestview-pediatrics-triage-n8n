# Shift Hand-Off Summary — Discord Embed Template

## Purpose

Sent daily at **7:00 PM ET** to **#shift-handoff**. Aggregates all alerts from the last 12 hours. Mentions the night-call physician. Provides an actionable summary of any unresolved PENDING items that require immediate attention during the night shift. **This template contains zero protected health information (PHI).**

---

## Embed Properties

| Property | Value |
|----------|-------|
| Color | Blue `#3498DB` / decimal `3447003` |
| Title | `SHIFT HAND-OFF SUMMARY` |
| Channel | `#shift-handoff` |

---

## Template Body

```
**{SHIFT_DATE}** Day Shift → Night Call
Generated: {SUMMARY_TIMESTAMP_ET}

Alerts in last 12 hours: **{TOTAL_ALERTS}**
Acknowledged: ✅ {ACK_COUNT}
Escalated: ⚠️ {ESCALATED_COUNT}
Still PENDING: 🔴 {PENDING_COUNT}

**Unacknowledged / High-Priority Items:**
{PENDING_ITEMS_LIST}

Night call physician: <@{NIGHT_CALL_DISCORD_ID}>
Please review all PENDING items immediately and confirm status before midnight.
```

---

## Footer

```
Crestview Pediatrics — Automated Shift Hand-Off | Powered by n8n
```

---

## PENDING_ITEMS_LIST Format

Each pending item is rendered as a single line with the following structure:

```
• **{ALERT_ID}** | {ALERT_TYPE} | {PRIORITY} | [Open Case]({CASE_PORTAL_URL})
```

**Example output with multiple pending items:**

```
• **ALERT-20260408-4712** | STAT_RESULT | CRITICAL | [Open Case](https://portal.crestviewpeds.org/secure/case/CVP-20260408-002)
• **ALERT-20260408-5891** | URGENT_ARRIVAL | HIGH | [Open Case](https://portal.crestviewpeds.org/secure/case/CVP-20260408-005)
```

If there are no pending items, this section displays:

```
No unacknowledged items. All alerts resolved during day shift.
```

---

## Variable Reference

| Variable | Description | Example Value |
|----------|-------------|---------------|
| `{SHIFT_DATE}` | Date of the shift being summarized | `2026-04-08` |
| `{SUMMARY_TIMESTAMP_ET}` | Timestamp when the summary was generated (Eastern) | `04/08/2026, 07:00:00 PM` |
| `{TOTAL_ALERTS}` | Total number of alerts in the last 12 hours | `6` |
| `{ACK_COUNT}` | Number of alerts acknowledged within the ack window | `3` |
| `{ESCALATED_COUNT}` | Number of alerts that triggered escalation | `2` |
| `{PENDING_COUNT}` | Number of alerts still in PENDING status | `1` |
| `{PENDING_ITEMS_LIST}` | Formatted list of unacknowledged/high-priority items | See format above |
| `{NIGHT_CALL_DISCORD_ID}` | Discord user ID of the night-call physician | `112233445566778899` |

---

## When No Alerts Exist

If the total alert count for the 12-hour window is **zero**, the workflow routes to a **noOp** node and **no message is sent**. A clean shift with no alerts does not generate a hand-off summary. This avoids unnecessary channel noise and ensures the #shift-handoff channel only contains actionable information.

---

## PHI Compliance Note

This template contains **no** patient name, date of birth, medical record number, diagnosis, or any other protected health information. The summary uses only system-generated alert IDs, alert type classifications, priority levels, and authenticated portal links. No clinical details are embedded in the message body.
