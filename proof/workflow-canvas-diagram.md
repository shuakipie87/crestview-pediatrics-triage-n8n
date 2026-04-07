# Workflow Canvas Diagram — Crestview Pediatrics Clinical Triage & Escalation

## Legend

```
  ┌─────────────────┐
  │  [webhook]       │   Trigger node (entry point)
  └─────────────────┘
  ┌─────────────────┐
  │  [code]          │   JavaScript logic / transform
  └─────────────────┘
  ┌─────────────────┐
  │  [googleSheets]  │   Google Sheets read or write
  └─────────────────┘
  ┌─────────────────┐
  │  [discord]       │   Discord webhook message
  └─────────────────┘
  ┌─────────────────┐
  │  [if]            │   Conditional branch (TRUE / FALSE)
  └─────────────────┘
  ┌─────────────────┐
  │  [wait]          │   Timer / delay node
  └─────────────────┘
  ┌─────────────────┐
  │  [noOp]          │   Terminal no-operation (merge point)
  └─────────────────┘
  ┌─────────────────┐
  │  [errorTrigger]  │   Catches workflow-level errors
  └─────────────────┘
```

## Canvas Diagram (18 Nodes)

Three horizontal tracks: Main Flow (y=300), No-Schedule Path (y=500), Error Flow (y=700).

```
MAIN FLOW TRACK  (y=300)
================================================================================================================================================================

 ┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐
 │ [01] Alert -      │     │ [02] Alert -      │     │ [03] Sheets -     │     │ [04] Code -       │     │ [05] Check -      │
 │ Webhook Receiver  │────>│ Extract and       │────>│ Read On-Call      │────>│ Find Active       │────>│ Physician Found   │
 │ (webhook)         │     │ Validate Payload  │     │ Schedule          │     │ Physician         │     │ (if)              │
 └───────────────────┘     │ (code)            │     │ (googleSheets)    │     │ (code)            │     └─────────┬─────────┘
                           └───────────────────┘     └───────────────────┘     └───────────────────┘          TRUE │  FALSE
                                                                                                                  │  │
                                                                                                     ┌────────────┘  │
                                                                                                     v               │
 ┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐ │               │
 │ [09] Check -      │     │ [08] Wait -       │     │ [07] Sheets -     │     │ [06] Discord -    │ │               │
 │ Acknowledged      │<────│ 10 Minute Ack     │<────│ Log Alert to      │<────│ Send STAT Alert   │<┘               │
 │ (if)              │     │ Window            │     │ Sheet             │     │ (discord)         │                 │
 └─────────┬─────────┘     │ (wait)            │     │ (googleSheets)    │     └───────────────────┘                 │
      TRUE │  FALSE        └───────────────────┘     └───────────────────┘                                          │
           │  │                                                                                                     │
      ┌────┘  └──────────┐                                                                                          │
      v                  v                                                                                          │
 ┌───────────────────┐  ┌───────────────────┐                                                                       │
 │ [10] Sheets -     │  │ [11] Discord -    │                                                                       │
 │ Mark Acknowledged │  │ Escalate to       │                                                                       │
 │ (googleSheets)    │  │ Lead MA           │                                                                       │
 └─────────┬─────────┘  │ (discord)         │                                                                       │
           │            └─────────┬─────────┘                                                                       │
           v                      v                                                                                 │
 ┌───────────────────┐  ┌───────────────────┐                                                                       │
 │ [13] Discord -    │  │ [12] Sheets -     │                                                                       │
 │ Ack Confirmation  │  │ Mark Escalated    │                                                                       │
 │ (discord)         │  │ (googleSheets)    │                                                                       │
 └─────────┬─────────┘  └─────────┬─────────┘                                                                       │
           │                      │                                                                                 │
           └──────────┐  ┌───────┘                                                                                  │
                      v  v                                                                                          │
               ┌───────────────────┐                                                                                │
               │ [14] noOp -       │<───────────────────────────────────────────────────────────────────────────────┐│
               │ Alert Processed   │                                                                               ││
               │ (noOp)            │                                                                               ││
               └───────────────────┘                                                                               ││
                                                                                                                   ││
NO-SCHEDULE PATH  (y=500)                                                                                          ││
================================================================================================================================================================
                                                                                                                   ││
                                                                                                    ┌──────────────┘│
                                                                                                    v               │
                                                                                              ┌───────────────────┐ │
                                                                                              │ [15] Error -      │ │
                                                                                              │ No Schedule Found │─┘
                                                                                              │ (discord)         │
                                                                                              └───────────────────┘


ERROR TRACK  (y=700)
================================================================================================================================================================

 ┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐
 │ [16] Error -      │     │ [17] Code -       │     │ [18] Error -      │
 │ Workflow Trigger  │────>│ Format Error      │────>│ Discord Admin     │
 │ (errorTrigger)    │     │ Alert             │     │ Alert             │
 └───────────────────┘     │ (code)            │     │ (discord)         │
                           └───────────────────┘     └───────────────────┘
```

## Connection Map

| From | Output | To |
|------|--------|----|
| [01] Alert - Webhook Receiver | main | [02] Alert - Extract and Validate Payload |
| [02] Alert - Extract and Validate Payload | main | [03] Sheets - Read On-Call Schedule |
| [03] Sheets - Read On-Call Schedule | main | [04] Code - Find Active Physician |
| [04] Code - Find Active Physician | main | [05] Check - Physician Found |
| [05] Check - Physician Found | TRUE | [06] Discord - Send STAT Alert |
| [05] Check - Physician Found | FALSE | [15] Error - No Schedule Found |
| [06] Discord - Send STAT Alert | main | [07] Sheets - Log Alert to Sheet |
| [07] Sheets - Log Alert to Sheet | main | [08] Wait - 10 Minute Ack Window |
| [08] Wait - 10 Minute Ack Window | main | [09] Check - Acknowledged |
| [09] Check - Acknowledged | TRUE | [10] Sheets - Mark Acknowledged |
| [09] Check - Acknowledged | FALSE | [11] Discord - Escalate to Lead MA |
| [10] Sheets - Mark Acknowledged | main | [13] Discord - Ack Confirmation |
| [11] Discord - Escalate to Lead MA | main | [12] Sheets - Mark Escalated |
| [12] Sheets - Mark Escalated | main | [14] noOp - Alert Processed |
| [13] Discord - Ack Confirmation | main | [14] noOp - Alert Processed |
| [15] Error - No Schedule Found | main | [14] noOp - Alert Processed |
| [16] Error - Workflow Trigger | main | [17] Code - Format Error Alert |
| [17] Code - Format Error Alert | main | [18] Error - Discord Admin Alert |

## Node Quick Reference

| # | Name | Type | Position (x, y) | Purpose |
|---|------|------|------------------|---------|
| 01 | Alert - Webhook Receiver | webhook | (0, 300) | Accepts inbound STAT alert POST requests |
| 02 | Alert - Extract and Validate Payload | code | (250, 300) | Validates required fields and generates an alert ID |
| 03 | Sheets - Read On-Call Schedule | googleSheets | (500, 300) | Reads the current on-call physician schedule |
| 04 | Code - Find Active Physician | code | (750, 300) | Matches the current shift window to the on-call physician |
| 05 | Check - Physician Found | if | (1000, 300) | Branches on whether an active physician was found |
| 06 | Discord - Send STAT Alert | discord | (1250, 300) | Posts the STAT alert to the clinical Discord channel |
| 07 | Sheets - Log Alert to Sheet | googleSheets | (1500, 300) | Appends the alert record to the Alert Log sheet |
| 08 | Wait - 10 Minute Ack Window | wait | (1750, 300) | Pauses 10 minutes for physician acknowledgment |
| 09 | Check - Acknowledged | if | (2000, 300) | Branches on whether the alert was acknowledged |
| 10 | Sheets - Mark Acknowledged | googleSheets | (2250, 200) | Updates the Alert Log row with acknowledgment timestamp |
| 11 | Discord - Escalate to Lead MA | discord | (2250, 400) | Sends escalation notice to the Lead MA channel |
| 12 | Sheets - Mark Escalated | googleSheets | (2500, 400) | Updates the Alert Log row with escalation timestamp |
| 13 | Discord - Ack Confirmation | discord | (2500, 200) | Posts acknowledgment confirmation to the clinical channel |
| 14 | noOp - Alert Processed | noOp | (2750, 300) | Terminal merge point for all branches |
| 15 | Error - No Schedule Found | discord | (1250, 500) | Alerts Discord that no on-call schedule was found |
| 16 | Error - Workflow Trigger | errorTrigger | (0, 700) | Catches any unhandled workflow error |
| 17 | Code - Format Error Alert | code | (250, 700) | Formats the error payload for the admin Discord message |
| 18 | Error - Discord Admin Alert | discord | (500, 700) | Posts the formatted error to the admin Discord channel |
