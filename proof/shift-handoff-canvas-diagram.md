# Workflow Canvas Diagram — Crestview Pediatrics Shift Hand-Off Summary

## Canvas Diagram (10 Nodes)

Two horizontal tracks: Main Flow (y=300), Error Flow (y=700).

```
MAIN FLOW TRACK  (y=300)
================================================================================================================================================================

 ┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐
 │ [SH-01] Schedule  │     │ [SH-02] Sheets -  │     │ [SH-03] Sheets -  │     │ [SH-04] Code -    │     │ [SH-05] Check -   │
 │ Trigger - 7PM     │────>│ Read Alert Log    │────>│ Read Tonight      │────>│ Aggregate Last    │────>│ Any Alerts Today  │
 │ (scheduleTrigger) │     │ (googleSheets)    │     │ On-Call            │     │ 12 Hours          │     │ (if)              │
 └───────────────────┘     └───────────────────┘     │ (googleSheets)    │     │ (code)            │     └─────────┬─────────┘
                                                     └───────────────────┘     └───────────────────┘          TRUE │  FALSE
                                                                                                                  │  │
                                                                                                     ┌────────────┘  └────────────┐
                                                                                                     v                            v
                                                                                               ┌───────────────────┐     ┌───────────────────┐
                                                                                               │ [SH-06] Discord - │     │ [SH-07] noOp -    │
                                                                                               │ Send Shift        │     │ No Alerts Today   │
                                                                                               │ Summary           │     │ (noOp)            │
                                                                                               │ (discord)         │     └───────────────────┘
                                                                                               └─────────┬─────────┘
                                                                                                         │
                                                                                                         v
                                                                                               ┌───────────────────┐
                                                                                               │ [SH-08] Sheets -  │
                                                                                               │ Log Hand-Off Sent │
                                                                                               │ (googleSheets)    │
                                                                                               └───────────────────┘


ERROR TRACK  (y=700)
================================================================================================================================================================

 ┌───────────────────┐     ┌───────────────────┐
 │ [SH-09] Error -   │     │ [SH-10] Error -   │
 │ Workflow Trigger  │────>│ Discord Admin     │
 │ (errorTrigger)    │     │ Alert             │
 └───────────────────┘     │ (discord)         │
                           └───────────────────┘
```

## Connection Map

| From | Output | To |
|------|--------|----|
| [SH-01] Schedule Trigger - 7PM | main | [SH-02] Sheets - Read Alert Log |
| [SH-02] Sheets - Read Alert Log | main | [SH-03] Sheets - Read Tonight On-Call |
| [SH-03] Sheets - Read Tonight On-Call | main | [SH-04] Code - Aggregate Last 12 Hours |
| [SH-04] Code - Aggregate Last 12 Hours | main | [SH-05] Check - Any Alerts Today |
| [SH-05] Check - Any Alerts Today | TRUE | [SH-06] Discord - Send Shift Summary |
| [SH-05] Check - Any Alerts Today | FALSE | [SH-07] noOp - No Alerts Today |
| [SH-06] Discord - Send Shift Summary | main | [SH-08] Sheets - Log Hand-Off Sent |
| [SH-09] Error - Workflow Trigger | main | [SH-10] Error - Discord Admin Alert |

## Node Quick Reference

| # | Name | Type | Position (x, y) | Purpose |
|---|------|------|------------------|---------|
| SH-01 | Schedule Trigger - 7PM | scheduleTrigger | (0, 300) | Fires daily at 7:00 PM ET to start the hand-off |
| SH-02 | Sheets - Read Alert Log | googleSheets | (250, 300) | Reads all rows from the Alert Log sheet |
| SH-03 | Sheets - Read Tonight On-Call | googleSheets | (500, 300) | Reads tonight's on-call physician from the schedule |
| SH-04 | Code - Aggregate Last 12 Hours | code | (750, 300) | Filters alerts to the last 12 hours and builds the summary |
| SH-05 | Check - Any Alerts Today | if | (1000, 300) | Branches on whether any alerts occurred in the window |
| SH-06 | Discord - Send Shift Summary | discord | (1250, 200) | Posts the shift summary to the clinical Discord channel |
| SH-07 | noOp - No Alerts Today | noOp | (1250, 400) | Terminal no-op when there are no alerts to report |
| SH-08 | Sheets - Log Hand-Off Sent | googleSheets | (1500, 200) | Logs the hand-off event to the Alert Log sheet |
| SH-09 | Error - Workflow Trigger | errorTrigger | (0, 700) | Catches any unhandled workflow error |
| SH-10 | Error - Discord Admin Alert | discord | (250, 700) | Posts the error details to the admin Discord channel |

## Execution Order Note

> SH-02 reads the **Alert Log** before SH-03 reads the **On-Call Schedule**. Both datasets are then available to the Code - Aggregate Last 12 Hours node (SH-04) via `$('Sheets - Read Alert Log').all()` and `$('Sheets - Read Tonight On-Call').all()`.
