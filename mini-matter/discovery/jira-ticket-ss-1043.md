# Jira Export — Ticket SS-1043

*Disclosed by Smith Software under PD 57AD Extended Disclosure (Model D) on the issue of Smith's pre-outage knowledge of the SKU double-decrement defect. Document reference SS-001847 through SS-001851. This is the single most cited document at trial.*

---

**Ticket**: SS-1043
**Project**: StockSense Core (SS)
**Type**: Bug
**Priority**: P3 — Won't fix this sprint
**Status**: Open
**Reporter**: Aaron Petrov (aaron@smithsoftware.io)
**Assignee**: Marcus Chen (marcus@smithsoftware.io)
**Created**: 2024-05-14 09:32 EDT
**Last updated**: 2024-11-23 08:11 EDT (status changed from "Open" to "In Progress" by Aaron Petrov)
**Components**: fulfillment-events, count-engine
**Affects versions**: 4.7.x, 4.8.x

## Summary
SKU double-decrement under concurrent fulfillment events

## Description (Aaron Petrov, 2024-05-14 09:32)

Repro on staging. When two fulfillment-confirmed events for the same SKU arrive within ~80ms of each other, both are processed against the in-memory count and both write back. The result is a single decrement on the database (last write wins) but a double-decrement on the broadcast count that downstream OMS integrations receive over the websocket. The websocket count is what most customers actually rely on.

The nightly reconciliation job catches and fixes the drift, so production-side this is invisible at low volume. Under sustained concurrent load (e.g., a holiday peak), drift accumulates faster than the nightly job runs and you can ship duplicates against a count that the OMS thinks is still positive.

Customers most exposed: anyone running >5K SKUs with >50 concurrent fulfillment workers. **Grünfeld in particular** is running ~12K SKUs with peak workers in the 80-100 range, and has flagged in onboarding that Q4 is their highest-volume window. They have not seen this yet because we are not at peak load.

Suggested fix: idempotency key on the websocket-broadcast path, plus a serializing semaphore around the count-update.

Estimated effort: 2 sprints to fix and test properly.

## Comments

**Marcus Chen, 2024-05-14 14:08:**
> P3, won't fix this sprint. Grünfeld account, and frankly their IT lead is impossible — Romano has been a pain on every config call we've had since onboarding. Not putting an engineer on a two-sprint fix to make his Q4 better. Reconciliation job is doing its job. We'll revisit if anyone actually hits it in production.

**Aaron Petrov, 2024-05-15 08:55:**
> Worth flagging this to Priya at least? She's their CSM, she should know there's a ceiling on the load profile we onboarded them at.

**Marcus Chen, 2024-05-15 09:12:**
> No, I don't want this on a customer-facing email chain. Drop it. We'll deal with it if it surfaces.

**Aaron Petrov, 2024-08-19 16:34:**
> Reraising — Priya just told me Grünfeld IT (Romano) is asking about disabling the reconciliation job entirely in favor of his own real-time hooks. If he does that, this bug stops being theoretical. Reconciliation is what was masking it.

**Marcus Chen, 2024-08-19 17:02:**
> Priya is going to push back. Romano is not going to override his own onboarding engineer. Dropping it again.

**Aaron Petrov, 2024-10-09 11:41:**
> Romano disabled the recon job last week per his own change-management ticket on their side. I told Priya. She put a warning in writing. I think we should reopen this and start work.

**Marcus Chen, 2024-10-09 12:18:**
> Q4. We have three other customers and an integration release. Not now.

**Aaron Petrov, 2024-11-23 08:11:**
> Marcus this is now happening. Grünfeld is paging us. Status changed to In Progress. We need everyone on this today.

---

## Activity log (auto-generated)

| Time | Field | Old | New | By |
|---|---|---|---|---|
| 2024-05-14 09:32 | — | — | created | Aaron Petrov |
| 2024-05-14 14:08 | priority | (unset) | P3 | Marcus Chen |
| 2024-05-14 14:08 | assignee | (unset) | Marcus Chen | Marcus Chen |
| 2024-08-19 17:02 | (no field change — comment only) |  |  |  |
| 2024-10-09 12:18 | (no field change — comment only) |  |  |  |
| 2024-11-23 08:11 | status | Open | In Progress | Aaron Petrov |
