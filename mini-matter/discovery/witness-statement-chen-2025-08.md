# First Witness Statement of Marcus Chen

*Made on behalf of the Claimant, Smith Software, LLC. Served on the Defendant on 15 August 2025 pursuant to CPR Part 32 and the Order of Master Gidden dated 27 March 2025.*

```
                IN THE HIGH COURT OF JUSTICE                Claim No. CL-2025-000342
                KING'S BENCH DIVISION
                COMMERCIAL COURT


                B E T W E E N:

                            SMITH SOFTWARE, LLC
                                                                      Claimant
                                       and

                  GRÜNFELD PRÄZISIONSTECHNIK GmbH
                                                            Defendant /
                                                          Part 20 Claimant


              FIRST WITNESS STATEMENT OF MARCUS CHEN
```

I, **Marcus Chen**, of Smith Software, LLC, 711 Atlantic Avenue, Suite 401, Boston, MA 02111, United States of America, will say as follows:

1. I am the Vice President of Engineering at the Claimant, Smith Software, LLC. I joined the company in 2020 and have held my present role since 2021. I make this witness statement on behalf of the Claimant.

2. The matters set out in this statement are within my own knowledge save where I expressly state otherwise.

3. There is now produced and shown to me a paginated bundle of documents marked "**MC1**" to which I refer in this statement. References in the form [MC1/p.X] are to pages of that bundle.

## Background and role

4. I have a degree in Computer Science from Carnegie Mellon University and an MS in Software Engineering from Boston University. Before joining Smith Software I worked for eight years as an engineering manager at two enterprise software companies in the Boston area.

5. As Vice President of Engineering, I have responsibility for the StockSense engineering organisation: approximately 31 engineers across product, platform, infrastructure, and data. I report directly to Ms Sarah Smith.

6. The engineering organisation operates on a two-week sprint cadence. Each sprint we triage incoming bugs and feature requests and we set priorities. The triage is conducted by senior engineers and managers. As Vice President of Engineering I exercise final discretion on priority assignments where there is disagreement.

## The StockSense product architecture (in outline)

7. StockSense is a multi-tenant SaaS application. It maintains an authoritative inventory database against which fulfilment events are processed in near real time. The application broadcasts inventory state to integrating customer systems through a websocket interface. A nightly reconciliation job runs at 02:00 UTC and ensures that the in-memory broadcast count and the underlying database count agree.

8. The nightly reconciliation job is part of the recommended deployment configuration. It can be disabled by a customer with sufficient privileges if the customer chooses to operate without it. We do not recommend this and we tell customers we do not recommend it.

## The Grünfeld implementation

9. I attended several of the sales-cycle meetings with Grünfeld in late 2023. My role in those meetings was to answer technical questions, to set technical expectations, and to flag any architectural points that might affect Grünfeld's intended usage.

10. The technical specification we agreed with Grünfeld and committed in the Statement of Work was for reliable performance up to 20,000 SKUs with sub-15-minute reconciliation latency. Grünfeld was running, at the time of go-live, approximately 12,000 SKUs.

11. I had limited direct contact with Mr Romano during onboarding. My information about the onboarding came primarily from Ms Iyer and from her direct reports.

## Jira ticket SS-1043

12. On 14 May 2024, Mr Aaron Petrov filed Jira ticket SS-1043, "SKU double-decrement under concurrent fulfilment events." I exhibit a copy of the ticket and its full comment history at [MC1/p.122]. I refer to the ticket as it appears at [MC1/p.122] and I do not paraphrase its contents in this statement; the ticket speaks for itself.

13. I triaged the ticket the same day. I assigned it priority P3, "won't fix this sprint." I added a comment recording my reasoning. I should have phrased the comment differently. The substance of the triage decision was that we had three other customers awaiting an integration release, a roadmap commitment to ship a new module in Q3, and limited engineering capacity. The comment as written addresses Mr Romano in terms which, on reflection, are unprofessional.

14. I want to be clear about the technical character of the triage decision as I understood it at the time. The bug, as Mr Petrov described it in the ticket, manifests under sustained concurrent load. The nightly reconciliation job catches and corrects the drift. The risk identified by Mr Petrov was that under sustained Q4 peak load, drift could accumulate faster than the nightly job could process it, with the result that the websocket-broadcast count could lag the database count and downstream order-management systems could ship duplicates.

15. At the time of the triage decision in May 2024 the nightly reconciliation job was operating in Grünfeld's environment as designed. There was, on the basis of the information available to me at the time, no evidence that Grünfeld would be exposed to the failure mode in production.

16. Mr Petrov re-raised the ticket on 19 August 2024 in light of his understanding that Mr Romano was contemplating disabling the reconciliation job. I responded that I expected Ms Iyer to push back on Mr Romano and that we should hold the ticket in its existing priority pending the outcome of those discussions.

17. Mr Petrov re-raised the ticket again on 9 October 2024, by which time Mr Romano had, in fact, disabled the reconciliation job. I made the decision to keep the ticket at P3 through the end of Q4 2024. I should have made a different decision. I did not, at that point, appreciate the rate at which drift would accumulate under Grünfeld's actual Q4 load profile.

18. I wish to be very direct with the Court about what is in the ticket. The ticket records, in writing, that I knew of SS-1043 from 14 May 2024 onwards. The ticket records that I was the assignee. The ticket records the priority I assigned and the reasons I gave at the time for that priority. I do not seek in this statement to suggest otherwise.

## Smith's communications with Grünfeld about the bug

19. The Claimant did not communicate the existence of SS-1043 to Grünfeld at any point prior to the November 2024 outage. I take responsibility for that decision. The decision was mine, not Ms Smith's and not Ms Iyer's. I did not at the time consider that the nature of the bug, viewed against the operational controls in place, required customer-level disclosure.

20. With the benefit of hindsight I should have authorised disclosure to Mr Romano in the period between his disabling of the reconciliation job and the November outage. I have given that view to my colleagues internally and to our outside counsel. I record it here.

## The November 2024 outage

21. The first I knew of the outage was an early-morning Slack message from Mr Petrov on Saturday, 23 November 2024. He had been paged by Grünfeld overnight. The message was, "hey @marcus you up." Within minutes he had followed up with the substance: Grünfeld had shipped approximately 1,800 duplicate units across 14 SKUs over the Black Friday weekend.

22. I went into the office. The next four days were spent in continuous incident response. Aaron, Dan Wexler and our infrastructure team rolled an emergency patch within 36 hours that introduced an idempotency key on the websocket broadcast path. We deployed the patch to Grünfeld's environment on Sunday, 24 November.

23. The patch resolved the underlying defect. It did not undo the duplicate shipments that had already gone out before the patch was deployed.

24. I attended the meeting with Ms Krüger at our offices on 29 November 2024, with Ms Smith. I was present in the conference room throughout the meeting. I do not have anything to add to Ms Smith's account of what was said. I have read Ms Smith's witness statement and I confirm that her account accords with my recollection of the meeting.

## The marketing deck

25. I have reviewed the marketing deck used during the Grünfeld sales cycle. The reference to "real-time inventory across 50,000 SKUs" was drafted by our marketing function and was approved at the time. I had visibility of the deck. With hindsight, the figure of 50,000 SKUs was aspirational. The Statement of Work figure of 20,000 was operationally accurate.

## Disclosure

26. I have personally reviewed all engineering communications, Jira tickets, and Slack messages produced by the Claimant in the course of disclosure. To the best of my knowledge, every document responsive to the agreed List of Issues and within my custodial scope has been disclosed.

27. I am aware that the engineering Slack channel #engineering contains messages exchanged among my colleagues which are, in places, intemperate. I do not seek to defend the tone of those messages. I have read them since their disclosure and the tone is not what I would wish for our engineering organisation. The substance, however, is properly before the Court.

## Concluding remarks

28. I make this statement in good faith and with a view to assisting the Court. I accept that aspects of my conduct in respect of SS-1043 are open to criticism. I have set out, as best I can, what I knew, when I knew it, and why I made the decisions I made.

---

## Statement of Truth

I believe that the facts stated in this witness statement are true. I understand that proceedings for contempt of court may be brought against anyone who makes, or causes to be made, a false statement in a document verified by a statement of truth without an honest belief in its truth.

Signed: …………………………………………

Name: Marcus Chen
Date: 15 August 2025
