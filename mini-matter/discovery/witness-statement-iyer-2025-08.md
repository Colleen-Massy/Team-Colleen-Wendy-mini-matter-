# First Witness Statement of Priya Iyer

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


              FIRST WITNESS STATEMENT OF PRIYA IYER
```

I, **Priya Iyer**, of Smith Software, LLC, 711 Atlantic Avenue, Suite 401, Boston, MA 02111, United States of America, will say as follows:

1. I am the Director of Customer Success at the Claimant, Smith Software, LLC. I joined the company in 2021 from a similar role at a competing inventory-management vendor. I make this witness statement on behalf of the Claimant.

2. The matters set out in this statement are within my own knowledge save where I expressly state otherwise.

3. I am the person referred to in the parties' statements of case and in disclosed documents as the "onboarding engineer" who served the warning to Mr Romano in writing on 22 August 2024. My role is broader than the term "onboarding engineer" suggests; I lead the customer success function for all of Smith Software's enterprise accounts.

4. There is now produced and shown to me a paginated bundle of documents marked "**PI1**" to which I refer in this statement. References in the form [PI1/p.X] are to pages of that bundle.

## My role on the Grünfeld account

5. I was the executive sponsor for Grünfeld from the closing of the contract in February 2024 through the termination in December 2024. My day-to-day point of contact on Grünfeld's side was Mr David Romano, the Director of IT.

6. The implementation team was led on Smith's side by my direct report, Ms Hannah Park (Senior Customer Success Manager). Ms Park has served her own witness statement and I do not duplicate her account here.

7. I attended the sales-cycle meetings in late 2023. My role in those meetings was to set onboarding expectations and to flag the operational discipline we expected of customer-side IT teams.

## Mr Romano's approach to onboarding

8. Mr Romano is a capable senior engineer with strong views about how systems should be configured. His inclination, from the first call, was to substitute his own judgment for the recommended deployment patterns we provide to customers.

9. To take one example, Mr Romano expressed a preference, from June 2024 onwards, for replacing the recommended nightly reconciliation job with a real-time webhook-based reconciliation that he proposed to write himself. I expressed concern at that proposal in calls and in writing on at least four occasions between June and August 2024.

10. My concerns were of two kinds. First, the nightly reconciliation job had been engineered, tested, and operated by Smith over several years and was a known-good safeguard. A custom replacement would have to be re-tested at scale before it could be relied on. Secondly, the trade-offs of a real-time approach (which sounds intuitively superior) include a higher sensitivity to webhook delivery failures and to ordering ambiguities under concurrent load.

11. I should record, for the avoidance of doubt, that during the period in which I was raising these concerns I was not aware of the existence of Jira ticket SS-1043 or of the SKU double-decrement defect described in it. I learnt of SS-1043 in late November 2024, in the immediate aftermath of the outage. With the benefit of hindsight, my concerns about Mr Romano's plan were materially understated; SS-1043 made the disabling of the reconciliation job a far more serious risk than I had appreciated at the time.

## The 22 August 2024 written warning

12. On 22 August 2024 I sent Mr Romano an email setting out, in writing, my concern that disabling the nightly reconciliation job in favour of his proposed real-time hooks would degrade reliability under load. I copied Ms Krüger and Mr Kowalski. I exhibit a copy of the email at [PI1/p.84].

13. The email is short. It is in plain English. It says what it says. I urged Mr Romano not to make the change without further joint testing. I offered to put a Smith engineer on his calendar to walk through the failure modes.

14. Mr Romano replied the next day. He thanked me for my note. He said he would be proceeding with his plan. He did not accept the offer of a joint walk-through.

## Mr Romano's October 2024 configuration change

15. I learnt from Mr Petrov on or about 9 October 2024 that Mr Romano had, in fact, disabled the nightly reconciliation job and deployed his own webhook-based replacement. I telephoned Ms Krüger on 10 October 2024. I told her what Mr Romano had done. I told her I was concerned about it. I asked her, in plain terms, to ask Mr Romano to revert.

16. Ms Krüger told me that Mr Romano had operational autonomy over IT configuration in Grünfeld's environment and that she was not in a position to override his judgment without escalation to Mr Grünfeld. She undertook to raise the matter with Mr Grünfeld.

17. I do not know what discussions took place inside Grünfeld following that telephone call. The reconciliation job was not re-enabled.

## The November 2024 outage

18. I received a page from Mr Romano at approximately 04:30 Eastern Standard Time on Saturday, 23 November 2024. Mr Romano told me that Grünfeld's order-management system had shipped substantial volumes of duplicate orders over the holiday weekend.

19. I was on calls with Mr Romano and his team continuously through that day and into Sunday. The Smith engineering team rolled an emergency patch which we deployed in Grünfeld's environment on Sunday, 24 November.

20. I was not in the conference room for the meeting with Ms Krüger on 29 November 2024. My understanding of that meeting comes from Ms Smith and from Mr Chen.

## The 6 December 2024 termination notice

21. The termination notice from Ms Möller, dated 6 December 2024, was the first formal communication I received from Grünfeld's recently appointed General Counsel.

22. I had had no prior dealings with Ms Möller. I learnt subsequently that Ms Möller had joined Grünfeld on 1 November 2024, three weeks before the outage.

## Disclosure

23. I have reviewed the customer success communications produced in disclosure under the agreed List of Issues. To the best of my knowledge, every document responsive to the Issues and within my custodial scope has been disclosed.

24. The matter of the 22 August 2024 email to Mr Romano is, in my view, a centrally important document for the Court's consideration of what Smith did and did not warn Grünfeld about. It has been disclosed. The recipient of the email is one of the Defendant's own witnesses. The Court will, in due course, decide what weight to attach to it.

## Concluding remarks

25. I make this statement in good faith and to assist the Court. I record my regret at what happened to Grünfeld in November 2024 and at the loss of the Northbridge relationship. I record my own view, formed at the time and held since, that Mr Romano's decision to disable the reconciliation job was the proximate operational error that allowed SS-1043 to manifest in production at the scale it did. I record my acceptance that, had the Claimant disclosed SS-1043 to Mr Romano in August or October 2024, his decision might have been different.

---

## Statement of Truth

I believe that the facts stated in this witness statement are true. I understand that proceedings for contempt of court may be brought against anyone who makes, or causes to be made, a false statement in a document verified by a statement of truth without an honest belief in its truth.

Signed: …………………………………………

Name: Priya Iyer
Date: 15 August 2025
