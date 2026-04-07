# Sample Notification Output — Crestview Pediatrics Clinical Triage

These are simulated Discord embed notifications as they would appear in the **#clinical-stat** and **#shift-handoff** channels. All case IDs, alert IDs, Discord user IDs, and physician names are **fictional test data** created for demonstration purposes. **No protected health information (PHI) is present anywhere in this document.**

---

## Sample 1: STAT Alert — STAT_RESULT (CRITICAL)

> **Embed Color Bar: RED** `#ED4245`
>
> ### STAT ALERT — Action Required
>
> <@123456789012345678> New **STAT_RESULT** requires your immediate review.
>
> **Case Link:** [Open Secure Case](https://portal.crestviewpeds.org/secure/case/CVP-20260408-001)
> **Priority:** CRITICAL
> **Received:** 04/08/2026, 09:14:22 AM
> **Alert ID:** ALERT-20260408-4231
>
> [Click to Acknowledge](https://n8n.crestviewpeds.org/webhook/resume/exec-7a3f9b12?ack=yes&alertId=ALERT-20260408-4231) — Click this link within 10 minutes or this alert will automatically escalate to the Lead Medical Assistant.
>
> ---
> *Crestview Pediatrics Clinical Triage | #clinical-stat*

**Rendered context:** This alert mentions Dr. Anika Patel (Discord ID `123456789012345678`). The acknowledgment link points to the n8n resume webhook. URL shown above is simulated and non-functional.

---

## Sample 2: STAT Alert — URGENT_ARRIVAL (HIGH)

> **Embed Color Bar: RED** `#ED4245`
>
> ### STAT ALERT — Action Required
>
> <@223344556677889900> New **URGENT_ARRIVAL** requires your immediate review.
>
> **Case Link:** [Open Secure Case](https://portal.crestviewpeds.org/secure/case/CVP-20260408-003)
> **Priority:** HIGH
> **Received:** 04/08/2026, 01:47:09 PM
> **Alert ID:** ALERT-20260408-5512
>
> [Click to Acknowledge](https://n8n.crestviewpeds.org/webhook/resume/exec-2c8d4e56?ack=yes&alertId=ALERT-20260408-5512) — Click this link within 10 minutes or this alert will automatically escalate to the Lead Medical Assistant.
>
> ---
> *Crestview Pediatrics Clinical Triage | #clinical-stat*

**Rendered context:** This alert mentions Dr. Marcus Chen (Discord ID `223344556677889900`). Different alert type and priority level from Sample 1.

---

## Sample 3: Escalation Notice

This escalation fires because Dr. Anika Patel did **not** click the acknowledgment link for ALERT-20260408-4231 (Sample 1) within the 10-minute window.

> **Embed Color Bar: YELLOW** `#FAA61A`
>
> ### ESCALATION — Unacknowledged STAT Alert
>
> <@987654321098765432> Alert **ALERT-20260408-4231** was NOT acknowledged by <@123456789012345678> within 10 minutes.
>
> **Case Link:** [Open Secure Case](https://portal.crestviewpeds.org/secure/case/CVP-20260408-001)
> **Alert Type:** STAT_RESULT
> **Priority:** CRITICAL
> **Original Timestamp:** 04/08/2026, 09:14:22 AM
> **Time Elapsed:** 10 minutes (auto-escalation threshold reached)
>
> Please contact the on-call physician directly and confirm awareness of this case.
>
> ---
> *Crestview Pediatrics Clinical Triage — Escalation | Alert escalated automatically*

**Rendered context:** This message mentions Lead MA Jordan Rivera (Discord ID `987654321098765432`) and references the original physician Dr. Anika Patel. The escalation was triggered automatically by the n8n workflow after the 10-minute wait node timed out.

---

## Sample 4: Acknowledgment Confirmation

Dr. Sofia Reyes acknowledged ALERT-20260408-5512 within 4 minutes of receipt.

> **Embed Color Bar: GREEN** `#57F287`
>
> ### ACK Confirmed — Alert Acknowledged
>
> **Dr. Sofia Reyes** (<@334455667788990011>) acknowledged alert **ALERT-20260408-5512**.
>
> **Acknowledged At:** 04/08/2026, 01:51:03 PM
> **Response Time:** 4 minutes
> No escalation required. Alert status updated to ACKNOWLEDGED in the log.
>
> ---
> *Crestview Pediatrics Clinical Triage | Response logged*

**Rendered context:** The alert loop is now closed. The Google Sheets log has been updated with the acknowledgment timestamp and 4-minute response time. No escalation was triggered.

---

## Sample 5: Shift Hand-Off Summary

Daily summary generated at 7:00 PM ET on 2026-04-08, aggregating all alerts from the preceding 12 hours.

> **Embed Color Bar: BLUE** `#3498DB`
>
> ### SHIFT HAND-OFF SUMMARY
>
> **2026-04-08** Day Shift → Night Call
> Generated: 04/08/2026, 07:00:00 PM
>
> Alerts in last 12 hours: **6**
> Acknowledged: ✅ 3
> Escalated: ⚠️ 2
> Still PENDING: 🔴 1
>
> **Unacknowledged / High-Priority Items:**
> - **ALERT-20260408-6203** | STAT_RESULT | CRITICAL | [Open Case](https://portal.crestviewpeds.org/secure/case/CVP-20260408-009)
>
> Night call physician: <@445566778899001122>
> Please review all PENDING items immediately and confirm status before midnight.
>
> ---
> *Crestview Pediatrics — Automated Shift Hand-Off | Powered by n8n*

**Rendered context:** This summary mentions Dr. James Okonkwo (Discord ID `445566778899001122`) as the night-call physician. One alert remains in PENDING status and requires immediate review. Three alerts were successfully acknowledged during the day shift, and two required escalation to the Lead MA before being resolved.

---

## PHI Compliance Verification

### Present in Notifications

| Data Element | Purpose |
|---|---|
| Alert ID | System-generated identifier for tracking (e.g., `ALERT-20260408-4231`) |
| Alert Type | Classification of the alert (e.g., `STAT_RESULT`, `URGENT_ARRIVAL`) |
| Priority | Urgency level (e.g., `CRITICAL`, `HIGH`) |
| Timestamp | Date and time the alert was created or acknowledged |
| Case Portal Link | Authenticated URL to view case details in the secure portal |
| Physician Discord Mention | Staff member notification via Discord user ID |
| Physician Display Name | Staff member name (acknowledgment confirmation only) |

### Never Present in Notifications

| Data Element | Status |
|---|---|
| Patient name | Never included |
| Date of birth | Never included |
| Medical record number | Never included |
| Diagnosis or condition | Never included |
| Medication details | Never included |
| Insurance information | Never included |
| Social Security number | Never included |
| Lab results or values | Never included |
| Treatment plans | Never included |
| Address or contact info | Never included |

All patient-identifiable clinical data is accessible **only** through the authenticated secure portal. The portal enforces role-based access control and multi-factor authentication before displaying any protected health information.

---

## Color Code Reference

| Color | Discord Hex | Decimal | Meaning |
|-------|-------------|---------|---------|
| Red | `#ED4245` | `15548997` | STAT Alert — immediate action required |
| Yellow | `#FAA61A` | `16416282` | Escalation — unacknowledged alert |
| Green | `#57F287` | `5763719` | ACK Confirmed — alert resolved |
| Blue | `#3498DB` | `3447003` | Shift Summary — informational |
