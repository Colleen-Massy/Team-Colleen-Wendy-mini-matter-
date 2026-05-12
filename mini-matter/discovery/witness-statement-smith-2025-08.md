# First Witness Statement of Sarah Smith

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


              FIRST WITNESS STATEMENT OF SARAH SMITH
```

I, **Sarah Smith**, of Smith Software, LLC, 711 Atlantic Avenue, Suite 401, Boston, MA 02111, United States of America, will say as follows:

1. I am the Founder and Chief Executive Officer of the Claimant, Smith Software, LLC. I have held that position since I incorporated the company in 2018. I make this witness statement on behalf of the Claimant.

2. The matters set out in this statement are within my own knowledge save where I expressly state otherwise. Where they are not within my own knowledge, I identify the source of my information or belief.

3. I make this statement in support of the Claimant's case at trial of the present claim and the Defendant's Part 20 counterclaim, and in particular in respect of the issues identified in the parties' agreed List of Issues.

4. There is now produced and shown to me a paginated bundle of documents marked "**ES1**" to which I refer in this statement. References in the form [ES1/p.X] are to pages of that bundle.

## Background and the company

5. I founded Smith Software in 2018 after seven years of working as a product manager at two enterprise software companies in the Boston area. I had identified what I considered to be a gap in the inventory-management market for mid-market manufacturers and distributors who were under-served by enterprise systems on the one hand and small-business tools on the other.

6. The company's flagship product is StockSense. StockSense is a Software-as-a-Service product. It is delivered to customers through their web browser and through APIs that integrate with the customer's order-management and ERP systems.

7. As at the end of 2024 the company had 47 employees, of whom 31 were in engineering. The company has grown organically and on the strength of customer references; we have not raised institutional venture capital.

8. The company's working capital is provided by a revolving credit facility with Cambridge Trust Company in Cambridge, Massachusetts. I have personally guaranteed that line up to the sum of US$750,000. The personal guarantee was a condition of the bank's willingness to extend credit to a young software company.

## The Grünfeld sales cycle

9. I first met Ms Lina Krüger of Grünfeld Präzisionstechnik GmbH at the Hannover Messe industry fair in late August 2023. We had a long conversation on the floor of the trade hall. Ms Krüger described Grünfeld's inventory pain points, particularly the challenge of reconciling SKU counts across two shipping lines under just-in-time supply commitments to OEMs.

10. I followed up by email the following week and arranged a product demonstration. Between October 2023 and January 2024 I, my Vice President of Engineering Mr Marcus Chen, and our Director of Customer Success Ms Priya Iyer presented StockSense to Grünfeld on five occasions, twice in person at our offices in Boston and three times by video conference.

11. The Grünfeld procurement team, led by Mr Robert Kowalski, negotiated extensively. They drove the monthly subscription fee from our list price of US$25,000 down to US$20,000. They negotiated SLA percentages for uptime and for support response. They negotiated a 36-month term in preference to our preferred 12-month renewal term.

12. Grünfeld's procurement team also insisted, as a precondition of signing, that the Master Subscription Agreement be governed by English law and subject to the exclusive jurisdiction of the English courts. I was initially reluctant. We had never signed a contract on those terms before. I took advice from our then outside counsel at Hamlin Reed's London office, who advised that English law and English jurisdiction were workable for a SaaS subscription of this kind and that the costs of resisting the point further outweighed the benefit. We conceded.

13. The reference customers Grünfeld asked to speak with all gave us strong recommendations. None of them, to my knowledge, raised any concerns about SKU counting under concurrent fulfilment events.

14. The Master Subscription Agreement and the accompanying Statement of Work were signed on 14 February 2024. Total contract value was US$770,000 over the 36-month term, comprising a US$50,000 implementation fee paid at signing and a US$20,000 monthly subscription fee.

## Implementation and onboarding

15. Implementation was led by Ms Iyer with support from a small onboarding team. The implementation timeline in the Statement of Work was four months, from 14 February to 14 June 2024. We slipped to a go-live date of 8 July 2024, which was within the tolerance contemplated by Section 2.3 of the Statement of Work.

16. I was not involved in day-to-day onboarding decisions. My understanding from Ms Iyer at the time was that Grünfeld's IT team, led by Mr David Romano, had strong views on configuration and was not always easy to work with, but that the implementation was on track.

17. I now know, having reviewed documents in the course of this litigation, that on 22 August 2024 Ms Iyer wrote to Mr Romano warning him in writing that disabling the recommended nightly reconciliation job would degrade reliability under load. I exhibit a copy of that email at [ES1/p.214]. I did not see that warning at the time it was sent.

## Smith's knowledge of the SKU defect

18. I had no knowledge, prior to 22 November 2024, of the matter tracked internally at Smith as Jira ticket SS-1043 (the "SKU double-decrement under concurrent fulfilment events" ticket). I do not as a matter of practice review individual engineering tickets. Mr Chen runs engineering. The ticket was filed by Mr Aaron Petrov, a senior engineer, on 14 May 2024 and was triaged at P3 by Mr Chen the same day.

19. I learnt of SS-1043 in the week of 24 November 2024, during the incident response to the Grünfeld outage. By that stage the duplicate-shipment events had already occurred.

20. I record this for the avoidance of doubt: I did not personally know of SS-1043 at the time of contracting in February 2024. I did not personally know of it during onboarding. I did not personally know of it at any time before the November 2024 outage. The Claimant's case at trial does not depend on Mr Chen's state of knowledge being attributed to me personally; that is a matter for the Court.

## The November 2024 outage and the immediate aftermath

21. On the morning of Saturday, 23 November 2024 I received a telephone call from Mr Petrov. He told me that Grünfeld was paging Smith because their order-management system had shipped what appeared to be substantial volumes of duplicate orders over the Black Friday weekend. He told me that the matter was probably linked to a bug that had been logged in May.

22. I drove to the office. Mr Chen, Mr Petrov, Mr Daniel Wexler and Ms Iyer were already on a video call with Grünfeld. The next four days are something of a blur. We were on calls with Grünfeld at all hours.

23. By Tuesday, 26 November 2024, the scale of what had happened was becoming clear. Grünfeld had shipped approximately 1,800 duplicate units across 14 SKUs to a number of OEM customers, with North American Thanksgiving demand making the volume unusually high.

24. On Thursday, 28 November 2024 (US Thanksgiving), Ms Krüger telephoned me. She told me that Grünfeld's largest OEM customer, Northbridge Auto Components, had received duplicate shipments of safety-critical brake-housing assemblies. She said she would be flying to Boston the following day.

## The 29 November 2024 meeting

25. Ms Krüger arrived at our offices in Boston at approximately 10:00 a.m. on Friday, 29 November 2024. She had flown overnight from Stuttgart. I met her at reception. She looked tired but composed.

26. We met in our smaller conference room. Ms Krüger, Mr Chen and I were the only three people in the room. No one took notes. I believed at the time, and believe now, that we all understood it was the kind of conversation in which notes would have been a barrier rather than an aid.

27. The meeting lasted approximately three hours. Ms Krüger described what had happened on Grünfeld's end in considerable detail. She described the call she had received from her counterpart at Northbridge. She described the impact on Grünfeld's two shipping lines and the redundancy mathematics she was already doing in her head.

28. I asked her, twice, what Grünfeld wanted from us. The first time, towards the beginning of the meeting, she told me she did not yet know. The second time, towards the end of the meeting, she said something to the substantive effect of: "If you can fix this and tell us honestly what happened, we want to keep working with you."

29. Those were not Ms Krüger's exact words. I cannot now reproduce her exact words. I am clear, however, on the substance: she was offering us a path forward, conditional on Smith fixing the bug and being honest about how the events of the prior week had come about. I read what she said as a commitment, conditional on those two things. I appreciate that Ms Krüger remembers the conversation differently.

30. On leaving the office I sent Mr Chen a text message from my car. I no longer have that text message; I delete texts on a rolling basis. My recollection is that I wrote something to the effect of "She's giving us a chance, don't screw it up."

31. The following morning I received an email from Ms Krüger, dated 30 November 2024, in which she summarised the conversation in considerably more measured terms than I had been expecting. The email ends with the sentence: "Whatever this turns out to be on the legal side, I am asking you, person to person, not to make us chase you for it." I exhibit a copy of that email at [ES1/p.483].

32. I read Ms Krüger's email at the time, and I read it now, as a communication from a person who had not yet decided to walk away from the relationship. I accept that Ms Krüger may have intended the email to be read differently.

## The termination notice and the events following

33. On 6 December 2024, six days after the meeting, I received a written notice of termination for cause from Grünfeld's recently appointed General Counsel, Ms Jana Möller. The notice cited Section 12.2 of the MSA. I was, frankly, surprised by the speed with which it had been served.

34. I exhibit a copy of the termination notice at [ES1/p.514].

35. We did not invoice Grünfeld for the December 2024 subscription fee. We did not provide notice to cure under our reading of the MSA. Our position is that Grünfeld's termination did not comply with the MSA's notice-and-cure procedure and triggered the acceleration provision at Section 12.4.

## The marketing deck

36. The Defendant has placed considerable weight in this litigation on the marketing deck used during the sales cycle, in particular a slide describing StockSense as supporting "real-time inventory across 50,000 SKUs."

37. The deck was prepared in mid-2023. The 50,000 figure represents the upper end of what the system was then designed to handle in development. The Statement of Work signed in February 2024 specifies a performance target of 20,000 SKUs (Section 3.4 of the Statement of Work). Grünfeld was, at all material times, running approximately 12,000 SKUs.

38. I accept that the deck, considered in isolation, sets a higher expectation than the Statement of Work delivers. I do not accept that any reasonable reader of the deck could have understood it to constitute a contractual representation in priority to the explicit terms of the Statement of Work. The Statement of Work was signed by Mr Kowalski personally.

## The Claimant's claim

39. The Claimant's claim is for the sum of US$240,000, comprising twelve months of accelerated subscription fees under Section 12.4 of the MSA. That figure represents the period from 1 December 2024 (the first month for which Grünfeld did not pay) through 30 November 2025 (the end of the twelve-month acceleration window measured from termination).

40. The Claimant has not invoiced Grünfeld for any subscription fees since November 2024.

41. I am aware that the Defendant contends, in the alternative, that Section 12.4 is a penalty clause. The Claimant's position on that point is set out in the parties' statements of case and in the expert evidence of Mr Andrew Hopper on the economics of subscription-business revenue protection. I do not address the point further here.

## Smith's financial position

42. The November 2024 outage and the loss of the Grünfeld contract did serious damage to Smith Software's financial position. We drew the credit facility close to its limit through Q1 2025. I exercised options not to draw bonus or to take a salary increase for the 2024 calendar year, and I asked Mr Chen and Ms Iyer to do likewise. They both agreed.

43. We did not make any redundancies on the engineering side; we did regretfully part company with two members of the customer success team in February 2025, on the basis that the loss of the Grünfeld account had reduced our customer success workload.

44. As at the date of this statement, we are stable but not prosperous. The outcome of these proceedings will materially affect our position over the next 18 months.

## Conduct of the litigation

45. The Claimant has co-operated fully with the Defendant in disclosure under PD 57AD. We disclosed the Jira ticket SS-1043, the engineering Slack export, the marketing deck, and the postmortem prepared by Mr Petrov. We have not, to the best of my knowledge, withheld any document on which the Defendant might wish to rely as adverse to our case.

46. I confirm that I have given instructions to our solicitors, Hamlin Reed LLP, that I expect them to continue to comply with the Claimant's disclosure obligations on a continuing basis, including any further adverse documents which come to light.

## Concluding remarks

47. The Court will, in due course, decide the issues in this case on the documentary record and the oral evidence. I do not seek to prejudge that exercise. I record, however, my regret at what happened to Grünfeld in November 2024 and at the loss of the Northbridge relationship. I record my respect for Ms Krüger and for the way she conducted herself during the worst week of either of our professional lives. I record, finally, that I do not believe Smith Software acted improperly in any respect material to this Claim.

---

## Statement of Truth

I believe that the facts stated in this witness statement are true. I understand that proceedings for contempt of court may be brought against anyone who makes, or causes to be made, a false statement in a document verified by a statement of truth without an honest belief in its truth.

Signed: …………………………………………

Name: Sarah Smith
Date: 15 August 2025
