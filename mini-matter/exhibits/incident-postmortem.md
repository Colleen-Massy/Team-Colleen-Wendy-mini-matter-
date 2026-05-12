# Smith Software — Internal Incident Postmortem (SS-1043 / Grünfeld November 2024 Outage)

*Trial Exhibit 44. Bates SS-003012 through SS-003017. Authored by Aaron Petrov on December 4, 2024 and circulated to Smith engineering leadership. Produced in Smith's Volume 2 production. Marked CONFIDENTIAL — ATTORNEYS' EYES ONLY designation removed by stipulation in July 2025.*

---

**Status**: Draft — internal use
**Author**: Aaron Petrov (Senior Engineer)
**Date**: December 4, 2024
**Reviewers**: M. Chen, P. Iyer, D. Wexler
**Classification**: Internal — Engineering

## Summary

Between November 22 and November 28, 2024, the Grünfeld Präzisionstechnik GmbH production tenant experienced a sustained SKU-count drift caused by a bug (tracked as SS-1043) in the StockSense fulfillment-event handler under sustained concurrent load. The bug was first identified internally on May 14, 2024 and was deprioritized at that time (P3, won't fix). It was escalated twice subsequently and remained open at the time of the incident.

Customer impact: Approximately 1,820 unintended duplicate units shipped across 14 SKUs over a six-day window. Customer has reported approximately $397K in unrecoverable cost. The customer has terminated the contract.

## Root cause

When two fulfillment-confirmed events for the same SKU arrive at the count engine within approximately 80 milliseconds, both events read the same in-memory count and both write back. The database write is serialized (last write wins, single decrement) but the websocket-broadcast count is calculated independently and reflects a double decrement. Downstream OMS clients consume the websocket count as authoritative.

Under steady-state load this manifests as occasional drift that the nightly reconciliation job catches and corrects. Under sustained concurrent peak load (≥80 concurrent fulfillment workers), drift accumulates faster than nightly reconciliation can correct.

## Why we did not catch this earlier

The bug was identified, reproduced on staging, and triaged on May 14, 2024. The triage decision — P3, won't fix this sprint — was made by the engineering lead. Two subsequent escalations (August 19, October 9) were rejected. The undersigned was the reporter of the original ticket and one of the two escalators. I cannot speak to the reasoning behind the triage decisions; the ticket comment trail is the contemporaneous record.

Grünfeld disabled the nightly reconciliation job in October 2024, against the documented written warning of P. Iyer dated August 22, 2024. With the reconciliation job disabled, no mechanism existed to correct the accumulated drift before duplicate fulfillment events were issued.

The relative contribution of the bug versus the configuration change is not, in my view, a question this postmortem is positioned to answer. The bug was a necessary cause; whether the configuration change was a sufficient additional cause for the magnitude of the observed drift is an empirical question for forensic analysis using the production telemetry we have preserved.

## What we have done since November 22

- Stopped the bleeding by helping Grünfeld disable affected SKUs and reconcile against physical inventory (Nov 23–25).
- Hot-patched the websocket-broadcast path with idempotency keys and a serializing semaphore (Nov 26 — deployed to all tenants Nov 28).
- Added a regression test covering the concurrent-fulfillment scenario at four load levels (Nov 30).
- Backported the fix to the prior LTS release for any customer not on current (Dec 2).

## What we should do differently

[REDACTED — privileged. See privilege log entries PR-SS-008 and PR-SS-009. Subsection headings retained below.]

1. Triage process for customer-affecting bugs
2. Communication with Customer Success on deprioritized engineering decisions affecting specific accounts
3. Personnel
