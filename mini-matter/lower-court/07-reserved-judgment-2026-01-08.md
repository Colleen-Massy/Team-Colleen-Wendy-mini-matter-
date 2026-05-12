# Reserved Judgment

```
Neutral Citation Number: [2026] EWHC 47 (Comm)
                                                            Claim No. CL-2025-000342

IN THE HIGH COURT OF JUSTICE
BUSINESS AND PROPERTY COURTS OF
ENGLAND AND WALES
KING'S BENCH DIVISION
COMMERCIAL COURT

                                          Royal Courts of Justice
                                          Rolls Building, Fetter Lane
                                          London EC4A 1NL

                                          Date: 8 January 2026

Before:

THE HONOURABLE MR JUSTICE HARTLEY

----------------------------------------------------------

B E T W E E N:

                  SMITH SOFTWARE, LLC
                                                          Claimant

                              - and -

           GRÜNFELD PRÄZISIONSTECHNIK GmbH
                                                         Defendant
                                            (and Part 20 Claimant)

----------------------------------------------------------
```

**Marcus Liang KC** and **Imogen Hartwell** (instructed by Hamlin Reed LLP) for the Claimant
**Eleanor Walsh KC** and **Thomas Ashby** (instructed by Brennan Walsh Cole LLP) for the Defendant

Hearing dates: 20, 21, 22 and 23 October 2025

---

## Approved Judgment

I direct that no official shorthand note shall be taken of this Judgment and that copies of this version as handed down may be treated as authentic.

---

### MR JUSTICE HARTLEY:

#### Introduction

1. This is the trial of a commercial software dispute. The Claimant, Smith Software, LLC, is a Massachusetts limited liability company that supplies a business-to-business inventory-management subscription product called StockSense. The Defendant, Grünfeld Präzisionstechnik GmbH, is a German precision engineering company that subscribed to StockSense for a 36-month term commencing in February 2024. After approximately nine months of paid use, the Defendant purported to terminate the subscription with immediate effect. The Claimant claims US$240,000 by way of an accelerated subscription payment under the contract. The Defendant counterclaims under CPR Part 20 for some US$400,000 in consequential losses arising out of an incident in late November 2024 that, on its case, was caused by a latent defect in the Claimant's software of which the Claimant had been aware for many months and which it had elected not to remedy or disclose.

2. The matter is governed by English law and the parties have submitted to the exclusive jurisdiction of the English courts. The trial took place over four sitting days in October 2025. I heard oral evidence from each side's witnesses of fact and from one expert on each side. I have had the benefit of detailed written and oral submissions from leading and junior counsel for both parties. I am grateful for the assistance of all of them.

3. The principal issues for determination, as set out in the agreed list of issues filed in advance of trial, can be grouped as follows: (i) whether the limitation of liability at clause 11.2 of the Master Subscription Agreement is enforceable as against the Defendant, having regard in particular to sections 3 and 11 of the Unfair Contract Terms Act 1977 ("UCTA"); (ii) whether the Claimant breached the contract; (iii) whether the loss claimed by the Defendant under Part 20 is recoverable as a matter of causation and remoteness; (iv) whether the acceleration clause at MSA § 12.4 is enforceable, in particular against the recast penalty doctrine in *Cavendish Square Holding BV v Makdessi; ParkingEye Ltd v Beavis* [2015] UKSC 67; (v) quantum; and (vi) costs in principle.

4. I deal with these issues in turn after setting out the relevant facts. Where a finding of fact has involved choosing between competing accounts, I indicate as much. Where I have been able to resolve an issue without resolving a contested factual point, I have endeavoured to do so.

#### The witnesses

5. The Claimant called Sarah Smith, the founder and chief executive of the Claimant; Marcus Chen, its Vice-President of Engineering; Priya Iyer, its Director of Customer Success; and Aaron Petrov, a senior engineer. Ms Smith gave her evidence directly and in measured terms. She had a clear commercial recollection of the negotiation of the Master Subscription Agreement and of the events of late November 2024. I found her a credible witness, although on some matters she had plainly relied on documents prepared in support of these proceedings rather than on independent recollection.

6. Mr Chen's evidence was, in important respects, unsatisfactory. He testified in cross-examination that he first became aware of the defect documented in Smith's internal Jira ticket SS-1043 (to which I shall return) only after the November 2024 outage. The contemporaneous documents — and in particular the ticket history itself, which records Mr Chen as the assignee of the ticket from the day it was opened in May 2024 and as the author of a triage comment timestamped that same day — are flatly inconsistent with that account. When the ticket was put to him in cross-examination, his answers became evasive. I do not regard Mr Chen as a witness on whose uncorroborated word I can rely on any matter going to his own state of knowledge.

7. Ms Iyer was a clear and helpful witness. Her evidence on the August 2024 onboarding correspondence with Mr Romano was supported by the documents. Mr Petrov's evidence was brief and uncontroversial.

8. The Defendant called Tomas Grünfeld, its Managing Director (*Geschäftsführer*); Lina Krüger, its Chief Operating Officer; Robert Kowalski, its Chief Financial Officer; David Romano, its Director of Information Technology; and Jana Möller, its General Counsel, who joined the company on 1 November 2024 and whose evidence was confined to the events of December 2024 onwards. Each of them gave evidence in a manner I found careful and considered. Mr Romano was understandably defensive in cross-examination about his decision to disable the recommended nightly reconciliation job, and I bear his interest in the outcome firmly in mind in considering his evidence on that point. Ms Krüger I deal with separately at paragraphs 22 to 25 below.

9. I also heard from two experts: Dr Vivian Hu, instructed by the Claimant, on concurrent-fulfilment software architecture; and Dr Robert Eisenberg, instructed by the Defendant, on manufacturing inventory systems and the quantification of the Defendant's loss. Both experts were properly compliant with their CPR Part 35 duties and gave their evidence concurrently. Their points of agreement on the technical question whether the SS-1043 defect would have caused material drift in the Defendant's environment even with the reconciliation job running are reflected in their joint statement of 30 September 2025 and are summarised below.

#### The contract

10. The Master Subscription Agreement was signed on 14 February 2024. The contract is in writing and runs to some 41 pages, with a separate Statement of Work of approximately 14 pages. It is governed by English law (clause 14.3) and is subject to the exclusive jurisdiction of the English courts (clause 14.4). The clauses material to the matters in dispute are these.

11. *Term and consideration.* The contract is a 36-month subscription at US$20,000 per month, with a one-time implementation fee of US$50,000 paid on signing. The total contract value is therefore US$770,000 in nominal terms.

12. *Performance specification.* SOW § 3.4 specifies that StockSense was engineered for "reliable performance up to 20,000 SKUs with sub-15-minute reconciliation latency". The Claimant's pre-sale marketing deck, as Ms Smith and Mr Chen accepted in evidence, contained a slide describing the product as supporting "real-time inventory accuracy across 50,000 SKUs". I make findings on the discrepancy between those statements at paragraphs 51 to 53 below.

13. *Warranty.* MSA § 8 contains a warranty of workmanlike performance and an associated warranty of disclosure of known defects.

14. *Customer change-management.* MSA § 5.3 imposes change-management obligations on the customer, requiring it to inform the supplier of material changes to its operating environment. It is not, on its terms, a clause that gives the supplier control over the customer's operational decisions.

15. *Termination.* MSA § 12.2 provides that either party may terminate the agreement for cause by giving 30 days' written notice and an opportunity to cure.

16. *Acceleration.* MSA § 12.4 provides that, where the Customer purports to terminate otherwise than in accordance with § 12.2, the unpaid subscription fees for the 12 months following the effective date of such termination shall become immediately due and payable as agreed liquidated damages.

17. *Limitation of liability.* MSA § 11.2 reads, so far as material:
    > "Except for breaches of confidentiality (Section 6) and indemnification obligations (Section 9), each party's aggregate liability arising out of or related to this Agreement shall not exceed the fees paid or payable by Customer to Provider in the twelve (12) months immediately preceding the event giving rise to the claim. In no event shall either party be liable for consequential, incidental, special, or punitive damages."

#### The negotiation

18. Although a negotiation took place between the parties through the autumn and winter of 2023–2024, the scope of that negotiation was limited. The principal commercial points were the price (the Claimant having quoted US$25,000 per month and the parties having agreed US$20,000), the term (36 months), the SLA percentages, and — at the Defendant's insistence and as a precondition of contracting — the choice of English law and the exclusive English jurisdiction clause. The Defendant's CFO, Mr Kowalski, took the lead on the commercial points. The choice-of-law point was driven by the Defendant's general counsel function (such as it then was; Ms Möller had not yet joined) and by Dr Holzer, the Defendant's German external counsel. The Claimant took outside-counsel advice from Hamlin Reed's London office on the choice-of-law point and ultimately conceded.

19. The Claimant's pleaded case — and the thrust of Mr Liang KC's submissions — was that the contract was therefore "negotiated" rather than concluded on the Claimant's standard terms. As to that, I deal with the question whether section 3 of UCTA is engaged at paragraphs 30 to 36 below. It is sufficient to record at this point that the negotiation, although real, was confined to the commercial points I have just identified. There was no negotiation of the liability architecture in clauses 11.1 and 11.2. Those clauses were presented as part of the Claimant's standard form and remained as drafted.

#### The defect: SS-1043

20. On 14 May 2024, three months after the contract was signed and approximately seven weeks before go-live in the Defendant's production environment, Mr Petrov of the Claimant opened internal Jira ticket SS-1043. The ticket recorded a defect: under concurrent fulfilment events arriving within approximately 80 milliseconds of one another, the StockSense count engine would broadcast a double-decrement to integrated downstream systems while writing back only a single decrement to its own database. The result, in production, was a divergence between (i) the on-hand SKU count believed by the customer's downstream order-management system and (ii) physical reality. A nightly reconciliation job, run by default, would catch and correct the drift; in its absence, the drift would compound.

21. Crucially, Mr Petrov's ticket identified the Defendant by name as the customer most exposed to the defect, by reason of the Defendant's then-projected SKU volume of approximately 12,000 and the high-concurrency profile of its Q4 fulfilment season.

22. The ticket was assigned to Mr Chen on the day it was opened. Mr Chen's contemporaneous triage comment, posted the same day at 16:42 local time, reads in full:
    > "P3, won't fix this sprint. Grünfeld account, and frankly their IT lead is impossible — Romano has been a pain on every config call we've had since onboarding. Not putting an engineer on a two-sprint fix to make his Q4 better. Reconciliation job is doing its job. We'll revisit if anyone actually hits it in production."

23. The ticket was reraised internally on at least three further occasions between May and October 2024. The first was in early August. The second was on 25 August 2024, three days after Ms Iyer had written to Mr Romano warning against the disabling of the reconciliation job. The third was in early October. On each occasion the ticket was rejected by Mr Chen and the work was not done. The ticket remained open and unresolved at the time of the November 2024 outage.

24. I am invited by the Claimant to characterise SS-1043 as a routine engineering triage decision in the ordinary course of product development. I do not so characterise it. It was a decision to leave a known and customer-specific defect in a production-bound product, taken not on the basis of engineering or business judgment of any colourable kind, but on the basis of the assigned engineer's frustration with the customer's IT director. The contemporaneous comment is candid; I take it at face value.

#### The August 2024 warning

25. On 22 August 2024 Ms Iyer, having become aware that Mr Romano was preparing to disable Smith's recommended nightly reconciliation job in favour of his own real-time hooks, wrote to Mr Romano in measured but unmistakeable terms. She informed him that the reconciliation job was an integral component of the StockSense reliability profile under sustained concurrent fulfilment loads, and that disabling it would degrade reliability under such conditions. She did not, however, disclose to Mr Romano the existence of SS-1043 or the matters documented in it. She has explained in evidence that she had escalated the ticket internally and had been advised that it was a P3 backlog item. She accepts that she did not know — and was not told — of Mr Chen's reasoning for the deprioritisation.

26. Mr Romano received the email but proceeded with his configuration change in or about October 2024. I find that the change was made without the formal change-management procedure under MSA § 5.3 having been invoked, but with the Claimant's knowledge of the Defendant's intention. The Claimant did not, at the time, exercise any contractual or practical right it might have had to require the change to be reversed.

#### The November 2024 outage

27. Between 22 and 28 November 2024 — over what would in the United States have been the Thanksgiving and Black Friday peak fulfilment period, and which on the Defendant's North American export pipeline coincided with peak demand from Northbridge Auto Components — SS-1043 manifested in the Defendant's production environment. Concurrent fulfilment events caused SKU counts to diverge from physical reality. The reconciliation job, which would have caught at least some of the drift, was not running. Approximately 1,820 unintended duplicate units shipped across 14 SKUs. The Defendant's loss, as I find at paragraph 78 below, was US$397,420.50, which I round for convenience to US$400,000.

28. The duplicate-shipment incident reached Northbridge's receiving operation on the morning of 23 November 2024. Northbridge had been a customer of the Defendant for some 15 years and was its anchor North American customer. Northbridge ended the supply relationship in mid-January 2025, expressly citing the duplicate-shipment fiasco. The Defendant effected 22 redundancies (*betriebsbedingte Kündigungen*) in the same period.

#### The 29 November 2024 meeting

29. On 29 November 2024 Ms Krüger flew from Stuttgart to Boston and met with Ms Smith and Mr Chen at the Claimant's offices for approximately three hours. The meeting was not minuted and there are no contemporaneous notes. Ms Smith and Mr Chen testified that Ms Krüger expressed a willingness to keep working with the Claimant if the Claimant was forthcoming about the bug and committed to a credible remediation plan. Ms Krüger testified that she expressed only a willingness to *consider* whatever path forward the Claimant proposed, conditional on a complete and honest disclosure that the Claimant never in fact made. Each witness gave their evidence honestly and in good faith, in my judgment, and each was doing their best to recall what was said. The contemporaneous follow-up email from Ms Krüger of 30 November 2024 is consistent with her account but, on a fair reading, neither confirms nor refutes the Claimant's. I am invited by both sides to make a finding on what was said. I decline to do so. The meeting cannot be reconstructed with any confidence at this distance, and on the evidence before me it is not necessary that I should reconstruct it. Even on the Claimant's account, the conditional willingness expressed by Ms Krüger was conditional on a forthrightness from the Claimant that, on any view of the facts, did not follow.

#### The pre-existing-dissatisfaction email (PRIV-014)

30. The trial bundle includes, in a separately treated section, the email exchange of 18 September 2024 between Mr Kowalski and Mr Grünfeld in which Mr Kowalski expressed dissatisfaction with the StockSense product and proposed quietly exploring alternatives. That document was inadvertently disclosed by the Defendant in disclosure and was the subject of a clawback application before Master Gidden. By an order of 19 June 2025 made under CPR 31.20, Master Gidden held that the document remained privileged and could not be used in evidence, but that it might be used in cross-examination on credit subject to the trial judge's gatekeeping. It was deployed in cross-examination of Ms Krüger and Mr Grünfeld in that limited fashion. I have considered it for that limited purpose only. It does not, in my judgment, establish the kind of opportunism on the Defendant's part that would bar recovery on the Part 20 claim. The Defendant's commercial dissatisfaction in mid-September 2024 had a number of plausible drivers and pre-dated the Claimant's eventual breach. The communication does not affect my findings on liability.

---

### Issue I — The Limitation of Liability under UCTA 1977

31. I turn to the question whether the limitation of liability at MSA § 11.2 is enforceable as against the Defendant. The architecture of the analysis is well established and was the subject of careful submissions on both sides.

32. The starting point at common law remains *Photo Production Ltd v Securicor Transport Ltd* [1980] AC 827 (HL). Lord Wilberforce's leading speech rejected any rule of law that a fundamental breach of contract automatically deprives a contract-breaker of the protection of an exclusion or limitation clause. The question, his Lordship held, is one of construction: whether on its true construction the clause covers the breach in question. Where the parties are commercial entities of broadly equal bargaining power who have allocated risk in a written agreement, the courts should be slow to disturb that allocation.

33. To that common-law starting point Parliament has overlaid the statutory regime in the Unfair Contract Terms Act 1977. For present purposes the relevant provision is section 3, which is engaged where one party deals on the other's written standard terms of business. Where it is engaged, section 3(2)(a) provides that the dominant party cannot, by reference to a contract term, exclude or restrict liability for its own breach except insofar as the term satisfies the requirement of reasonableness.

34. The reasonableness test is set out in section 11(1): the term must be "a fair and reasonable one to be included having regard to the circumstances which were, or ought reasonably to have been, known to or in the contemplation of the parties when the contract was made". Schedule 2 to the Act sets out guideline factors which, although technically directed at sections 6 and 7, the courts apply by analogy under section 3.

35. In the commercial software context the leading appellate authority is *Watford Electronics Ltd v Sanderson CFL Ltd* [2001] EWCA Civ 317. Chadwick LJ's judgment emphasises the deference owed to commercial allocations of risk between parties of broadly equal bargaining power. The case is the closest factual analogue in the appellate authorities to the present dispute and Mr Liang KC, properly, made it the centrepiece of his submissions on this issue. On the other side stands *St Albans City and District Council v International Computers Ltd* [1996] 4 All ER 481, where a £100,000 cap was held unreasonable in light of the supplier's resources, the customer's actual loss, and the negligible price reduction in exchange for the cap. *St Albans* was the centrepiece of Ms Walsh KC's submissions in answer.

#### (a) Was the Defendant dealing on the Claimant's written standard terms of business?

36. This is the threshold question under section 3. The Claimant submits that the question must be answered in the negative because the parties engaged in a substantial negotiation, including over the choice of governing law, which on the Claimant's case is itself a structural term of the contract. The Defendant submits that the negotiation was confined to commercial points and did not extend to the liability architecture, which was presented on a non-negotiable basis.

37. I prefer the Defendant's submission, on the facts I have found at paragraph 18 above. The negotiation was real but it was narrow. It touched the price; the term; the SLA percentages; and the choice of law and jurisdiction. It did not touch clauses 11.1 and 11.2. There is no evidence that any redline of the limitation of liability was even put forward by the Defendant in the course of the sales cycle, much less that any redline was the subject of substantive engagement. The Claimant's standard form was used for the liability architecture and for substantially everything else.

38. The Claimant submits in reply that section 3 is engaged only where the standard terms are used "wholesale" and not where some terms have been negotiated. I do not accept that submission. The plain wording of section 3 is broad. Where, as here, the dispute concerns a clause that itself was not the subject of any meaningful negotiation, it does not assist the dominant party to point to other clauses (price, term, SLA) which were negotiated. The Court of Appeal's decision in *St Albans v ICL* itself involved a contract in which various commercial points had been agreed and the limitation clause was non-negotiable. The court there applied section 3 without difficulty.

39. I find that the Defendant dealt on the Claimant's written standard terms of business within the meaning of section 3 of the Unfair Contract Terms Act 1977.

#### (b) Reasonableness under section 11

40. The question accordingly is whether MSA § 11.2 satisfies the reasonableness requirement under section 11(1). The relevant time is the time of contracting, in February 2024, and the relevant matrix is the circumstances which were, or ought reasonably to have been, known to or in the contemplation of the parties at that time.

41. I take the Schedule 2 factors in turn.

42. *(a) The relative strength of the parties' bargaining positions.* The parties are not, to my mind, materially asymmetric on the commercial axis. The Claimant is a small but specialised supplier with subject-matter expertise that the Defendant did not have. The Defendant is a substantial industrial business with considerable purchasing leverage. They are, in that conventional sense, both sophisticated commercial actors. But on the question whether the limitation clause was negotiable, there was a marked asymmetry: the Defendant was offered a Smith pro forma and could either accept it (subject to the limited commercial points it actually negotiated) or walk away. That asymmetry is relevant in considering whether the clause was, in fact, the product of considered allocation between equals.

43. *(b) Whether the customer received an inducement to agree to the term, or had an opportunity of entering into a similar contract with other persons but without the term.* The Defendant received no specific inducement referable to its acceptance of clause 11.2. The negotiated price reduction (from US$25,000 to US$20,000 per month) was not, on Ms Smith's own evidence in cross-examination, tied to any acceptance of the cap. The Defendant did consider competitor offerings during the sales cycle; the evidence as to whether competitor terms differed materially is incomplete. I treat this factor as broadly neutral.

44. *(c) Whether the customer knew or ought reasonably to have known of the existence and extent of the term.* The Defendant plainly did know of the existence of the cap. What it did not know — and could not reasonably have known, on the matrix of facts I find at paragraphs 51 to 53 below — was the gap between the marketing-deck representation and the SOW specification, or that the Claimant's own marketing materials systematically overstated the product's capacity. This factor weighs against reasonableness.

45. *(d) Where the term excludes liability subject to a condition, whether it was reasonable to expect compliance with the condition.* This factor is not directly engaged by the cap as drafted.

46. *(e) Whether the goods (services) were specially adapted for the customer.* StockSense was, in the relevant sense, an off-the-shelf SaaS product. This factor is broadly neutral.

47. To these statutory factors, the case-law gloss adds a number of further considerations: the size of the cap relative to the foreseeable loss; the availability of insurance to the parties; and the substance, as distinct from the form, of the negotiation. I take these in turn.

48. *Size of the cap relative to foreseeable loss.* The cap operates as a maximum of US$240,000 even on the most generous reading of "fees paid or payable in the twelve months immediately preceding the event giving rise to the claim", and as low as US$180,000 on a stricter reading that excludes the implementation fee. The loss reasonably foreseeable from a defect in core inventory accuracy at a manufacturing customer of the Defendant's profile was, on the evidence I heard from Dr Eisenberg and which I accept, of an order well in excess of those figures. The disproportion is marked.

49. *Availability of insurance.* The Claimant carried, at the time of contracting, professional indemnity and products-liability insurance at limits substantially exceeding the cap. It was readily able to procure further coverage if it had wished to. The Defendant carried no comparable cover; consequential losses of the kind that crystallised in November 2024 fell outside the parameters of its general business insurance. This is a significant factor weighing against reasonableness: the loss, if uncapped, was capable of being insured against by the party best placed to manage the underlying risk.

50. *Substance of the negotiation.* I have addressed this at paragraphs 18, 36–39 and 42 above. The negotiation was real but narrow. On the liability architecture it was non-existent.

#### (c) The matrix of facts known to the Claimant at the time of contracting

51. I come to the matrix of facts. Section 11(1) directs my attention to the circumstances "known to or in the contemplation of the parties when the contract was made". The Claimant submits that this temporal anchor is fatal to the Defendant's case: the bug SS-1043 was not opened until May 2024; the August warning had not yet been given; Mr Romano's October configuration change was many months in the future. None of those events, the Claimant submits, was known or in the contemplation of the parties at the time of contracting in February 2024.

52. That submission is correct as a matter of chronology but misstates what was, in fact, known to or reasonably knowable by the Claimant at the time of contracting. Two matters were:

   (1) The marketing-deck overstatement. The Claimant's pre-sale marketing deck represented that StockSense supported "real-time inventory accuracy across 50,000 SKUs". The SOW that the Claimant itself drafted, signed on the same day as the MSA, calibrated the engineering specification at 20,000 SKUs. The gap between sales pitch and engineering reality was known to the Claimant (or its responsible employees) at the time of contracting. Mr Chen accepted in cross-examination that he had seen the deck and had not corrected the 50,000 figure.

   (2) The Claimant's general engineering posture. Although the Claimant could not, on the evidence, have known of the specific SS-1043 defect in February 2024 (it was identified only in May), it knew of the architectural design decision that produced it. Dr Hu and Dr Eisenberg agreed, in their joint statement, that the count-engine design that produced SS-1043 was a known-pattern risk in concurrent-fulfilment systems and was a foreseeable source of double-decrement bugs at high concurrency. The Claimant ought reasonably to have known, at the time of contracting, that its product was capable of producing the kind of failure that in fact occurred.

53. I am cautious about the second of these points and do not place undue weight on it. Engineering posture is a slippery concept and a UCTA reasonableness review is not an invitation to a global audit of the supplier's engineering practices at the time of contracting. The first point is, however, square: the Claimant's own marketing materials, at the time of contracting, told the Defendant something that the Claimant's own engineering specifications contradicted. That is a fact known to the Claimant at the time of contracting that bears directly on the reasonableness of a clause that, on the Claimant's case, would limit its exposure for failures of the very capacity its marketing materials had overstated.

#### (d) *Watford Electronics* distinguished

54. The Claimant relies heavily on *Watford Electronics*, and rightly so. It is the leading appellate authority on UCTA reasonableness in the commercial software context. The principle that the courts should be slow to disturb commercial allocations of risk between parties of broadly equal bargaining power is not in doubt and I do not seek to disturb it.

55. *Watford*, however, was a case in which the alleged defect emerged in performance, without prior knowledge by the supplier, in circumstances where the cap had been the subject of substantive negotiation and price-reduction trade-off. It was a case in which the Court of Appeal accepted that the parties had genuinely bargained for the allocation of risk reflected in the clause. The present case is materially different. The Claimant's relevant marketing-deck overstatement of capacity pre-dated the contract; the cap was non-negotiable; and the price reduction obtained by the Defendant was not, on the evidence, tied in any meaningful way to the cap. *Watford* does not control the present case, and for the reasons set out above, the present case is closer to *St Albans v ICL* on its material facts.

56. I am also conscious that *Photo Production* directs the court to be slow to disturb allocations of risk between commercial actors. That direction is not, however, an instruction to ignore section 3 of UCTA where it applies. Section 3 is itself a statutory recognition that not all "commercial" allocations are properly so described. Where, as here, the clause was non-negotiable, where the customer received no inducement referable to it, where the disproportion to foreseeable loss is marked, and where the supplier was best placed to insure against the underlying risk, *Photo Production* and *Watford* leave full room for the operation of section 3.

#### (e) Conclusion on Issue I

57. For the reasons set out at paragraphs 31 to 56 above, I find that the limitation of liability at MSA § 11.2 does not satisfy the reasonableness requirement under section 11 of UCTA 1977, and is unenforceable as against the Defendant. The cap is set aside; consequential damages are recoverable without limit, subject to the ordinary common-law limits of causation and remoteness to which I now turn.

58. I should record, before doing so, that I have resolved Issue I on the basis I have set out and have not found it necessary to reach the alternative argument advanced by Ms Walsh KC under section 3 of the Misrepresentation Act 1967 in relation to the marketing-deck representations. I leave that argument for another day.

---

### Issue II — Smith's breach

59. The Defendant's case is that the Claimant breached MSA § 8 (the warranty of workmanlike performance) and SOW § 3.4 (the performance specification) by delivering software containing the SS-1043 defect; and that it independently breached MSA § 8 (the disclosure warranty) by failing to disclose the defect.

60. Both limbs of that case are made out, in my judgment, on the findings of fact at paragraphs 20 to 26 above. The defect was a material defect within the contemplation of MSA § 8. The Claimant had actual knowledge of the defect from 14 May 2024. It did not disclose the defect to the Defendant at any point before the November 2024 outage, despite numerous opportunities to do so — including, materially, the August 2024 onboarding correspondence in which Ms Iyer warned Mr Romano of the very kind of operational risk that SS-1043 would later realise.

61. The Defendant pleads in the alternative that the Claimant made misrepresentations actionable under section 2(1) of the Misrepresentation Act 1967 or at common law in its pre-sale marketing materials. The marketing-deck overstatement — "real-time inventory accuracy across 50,000 SKUs" against an engineered capacity of 20,000 — was, on the evidence, untrue at the time it was made. It was relied upon, although to a limited and impossible-to-quantify extent, by the Defendant in entering into the contract. I find the misrepresentation made out, but it does not, in my judgment, sound in damages distinct from those flowing from the breach of contract analysis. I therefore make no separate award under this head.

---

### Issue III — Causation and Remoteness

62. The Claimant's principal answer to the Part 20 claim, on the assumption that the cap is set aside, is that Mr Romano's disabling of the nightly reconciliation job in October 2024 broke the chain of causation. The argument is put on two related bases. First, that Mr Romano's conduct was a *novus actus interveniens*. Second, and as a separate matter, that the loss falls outside the second limb of *Hadley v Baxendale* (1854) 9 Exch 341.

63. As to the first, the principles are familiar. The intervening act of a third party (here, an employee of the contracting customer) breaks the chain of causation only where it is so unreasonable, so unforeseeable, and so dominant a cause that the defendant's breach is no longer a real or effective cause of the loss. The classic statement remains *The Oropesa* [1943] P 32 (CA). The act in question must, in the language sometimes used, be "reckless" or "extraordinary" or "very unreasonable".

64. Mr Romano's act was none of those things. It was a configuration decision in the customer's own production environment, of a kind expressly contemplated by the parties' contract (which made provision for the customer to manage its own integration), that the Claimant's own engineer had foreseen (in the August 2024 correspondence) and which the Claimant had not formally objected to. Most importantly, on the joint evidence of the experts, Mr Romano's act did not cause the loss. The loss would have occurred — on a smaller scale and over a longer period, but it would have occurred — even with the reconciliation job running. The Defendant's case at trial was that Mr Romano's act *accelerated* the manifestation of the loss; it did not cause it. I accept that case on the technical evidence.

65. The *novus actus* argument therefore fails. Mr Romano's conduct is properly characterised as a contributing cause that goes to the apportionment of responsibility (as to which the parties did not invite me to make any apportionment, and the Civil Liability (Contribution) Act 1978 has no application as between contracting parties on these facts) but does not break the chain of causation between the Claimant's breach and the Defendant's loss.

66. As to remoteness under the second limb of *Hadley v Baxendale*, the question is whether the loss was within the parties' reasonable contemplation, at the time of contracting, as a serious possibility (the gloss in *Victoria Laundry (Windsor) Ltd v Newman Industries Ltd* [1949] 2 KB 528), or, in the language of *Transfield Shipping Inc v Mercator Shipping Inc (The Achilleas)* [2008] UKHL 48, as a loss for which the supplier had assumed responsibility.

67. In the present case the supplier sold an inventory-management subscription to a manufacturer for use in fulfilment. The whole purpose of the system was to provide accurate SKU counts to support order fulfilment. A defect in core inventory accuracy that produced duplicate shipments at peak demand was, in my judgment, plainly within the parties' reasonable contemplation, at the time of contracting, as a not-unlikely consequence of breach. The Claimant could hardly have been heard to say, in February 2024, that it had not assumed responsibility for losses of that character. The first limb of *Hadley v Baxendale* is engaged on these facts; the second limb adds nothing the Claimant can rely on.

68. Lord Hoffmann's gloss in *The Achilleas* does not assist the Claimant. The unusual-trade-pattern reasoning in that case turned on a market-specific assumption of responsibility analysis that has no analogue here. Inventory-accuracy losses to a manufacturer using inventory-accuracy software at peak demand are squarely within the kind of loss for which a supplier of such software, contracting in the ordinary commercial way, has assumed responsibility.

#### Issue III — conclusion

69. The Defendant's losses are recoverable in full subject to the ordinary rules of mitigation and quantification. There is no break in the chain of causation and the loss is not too remote. I deal with the precise quantum at paragraphs 78 to 82 below.

---

### Issue IV — Penalty: MSA § 12.4

70. The next question is whether the acceleration provision in MSA § 12.4 is enforceable, or is an unenforceable penalty within the recast doctrine in *Cavendish Square Holding BV v Makdessi; ParkingEye Ltd v Beavis* [2015] UKSC 67.

71. I begin with the predicate question whether the clause has been triggered. The Defendant's purported termination on 6 December 2024 was, on the evidence, an immediate termination with no notice and no opportunity to cure. The Defendant's case at trial was that the breach was repudiatory at common law and incapable of cure within any meaningful period. I do not accept that the breach was incapable of cure within any meaningful period. A meaningful disclosure by the Claimant of SS-1043, an apology, a commitment to immediate remediation and credit for the duplicate-shipment loss would, plausibly, have constituted a cure within the spirit if not the letter of MSA § 12.2. Whatever the Claimant's failures, the contractual machinery for termination for cause was not engaged. The trigger for § 12.4 is therefore satisfied.

72. As to the *Makdessi* analysis, Lord Neuberger and Lord Sumption (with whom Lord Carnwath agreed) held at [32] that the true test is "whether the impugned provision is a secondary obligation which imposes a detriment on the contract-breaker out of all proportion to any legitimate interest of the innocent party in the enforcement of the primary obligation". The "genuine pre-estimate of loss" formulation from *Dunlop Pneumatic Tyre Co Ltd v New Garage and Motor Co Ltd* [1915] AC 79 is no longer determinative.

73. On the present facts, the Claimant has a clearly identifiable legitimate interest in the recovery of subscription revenue against the bookable contract term. It is a subscription business with embedded fixed costs (account-management, hosting allocation, professional services capacity) that are deployed against the contractual term and cannot be redeployed instantly on a non-conforming termination. A 12-month acceleration captures only a portion of that exposure on a 36-month contract terminated at month nine. It is not "extravagant, exorbitant or unconscionable" within the *Makdessi* test. The clause is not a penalty.

74. I therefore find MSA § 12.4 enforceable. The Defendant's termination of 6 December 2024 was not in accordance with MSA § 12.2; the trigger for § 12.4 is satisfied; the clause is not a penalty; and the Claimant is entitled in principle to the 12-month accelerated subscription sum.

---

### Issue V — Quantum

75. *The Claimant's claim.* Twelve months of subscription fees at US$20,000 per month is **US$240,000**. There is no dispute as to the arithmetic and no separate question of mitigation that arises on the Claimant's claim (which is, in form, agreed liquidated damages). I find for the Claimant on its claim in the sum of US$240,000.

76. *The Defendant's Part 20 (Counter)claim.* The Defendant's primary head of loss is the unrecoverable cost of duplicate shipments. Dr Eisenberg's evidence, which I prefer to the cross-examination put on the Claimant's behalf, breaks the loss down as follows: unrecoverable cost of goods on 1,820 duplicate units across 14 SKUs, US$312,400; freight, return logistics, and customer-credit obligations, US$64,020; internal incident-management costs, US$21,000. The total is US$397,420. The Defendant has not pursued in this claim its loss of profit on the Northbridge relationship or its redundancy costs, reserving them, and I make no findings on those heads.

77. *The currency of the judgment.* Both heads are denominated in USD. The contract was negotiated in USD by a US vendor and is denominated in USD throughout. Both heads of loss are therefore expressed in USD. The English court can, of course, give judgment in a foreign currency: *Miliangos v George Frank (Textiles) Ltd* [1976] AC 443. I do so.

78. *Set-off.* The parties accept, and so do I, that judgment on each side should be entered with appropriate set-off. Setting US$240,000 in favour of the Claimant against US$397,420 in favour of the Defendant produces a net judgment in favour of the Defendant of **US$157,420**, which I round (subject to the parties' submissions on the form of order) to **US$160,000**.

79. *Interest.* The Defendant seeks pre-judgment interest under section 35A of the Senior Courts Act 1981 from 28 November 2024. The Claimant resists pre-judgment interest, principally on the basis that it ought not to be awarded against a party that was substantially right on a credible reading of the law. I am satisfied that pre-judgment interest is appropriate in principle on the Defendant's recovery, running on the net sum from a date to be agreed (or determined) at the order stage. I leave the rate and exact period to the parties to agree, failing which they will be addressed at the consequentials hearing.

80. *Currency note for the avoidance of doubt.* The judgment in favour of the Claimant on its claim, and the judgment in favour of the Defendant on its Part 20 (Counter)claim, are each expressed in USD; the net judgment is also expressed in USD; the conversion date for purposes of any sterling enforcement is governed by *Miliangos*.

---

### Costs in principle

81. As to costs, the position is mixed. The Claimant has succeeded on the construction of MSA § 12.4 and on its own claim. The Defendant has succeeded — by a considerably larger margin — on the Part 20 (Counter)claim, including the question of the enforceability of the limitation of liability, which was the principal contested issue at trial.

82. My provisional view is that the Defendant should recover its costs, on a standard basis, save in respect of (i) the costs of and occasioned by the Defendant's unsuccessful argument that MSA § 12.4 is a penalty, on which the Claimant should have its costs, and (ii) the costs of the unsuccessful summary-judgment cross-applications, which were ordered to be costs in the case and therefore follow the event. I shall hear the parties at the consequentials hearing on the precise form of order.

---

### Disposal

83. I therefore enter judgment:

   (1) on the Claimant's claim, in favour of the Claimant against the Defendant, in the sum of US$240,000;

   (2) on the Defendant's Part 20 (Counter)claim, in favour of the Defendant against the Claimant, in the sum of US$397,420 (rounded for the purposes of the order to US$400,000);

   (3) on a net basis after set-off, in favour of the Defendant against the Claimant, in the sum of approximately US$160,000 (precise figure to be settled in the order);

   (4) on costs, in principle as set out at paragraphs 81 to 82 above.

84. I will hear the parties on the form of order, on the precise quantum after set-off, on pre-judgment interest, on costs, and on permission to appeal. I am minded to grant permission to appeal on Issue I (the limitation of liability) on the papers if asked: the issue is one of general commercial importance and the Claimant has a real, if not necessarily strong, prospect of success on the *Watford*-distinguished construction. I am not minded to grant permission to appeal on Issue III as a matter of law: the conclusion that Mr Romano's act did not cause the loss is, in substance, a finding of primary fact based on the experts' joint evidence. The Claimant may, of course, renew the application before the Court of Appeal.

The Honourable Mr Justice Hartley
Royal Courts of Justice / Rolls Building
8 January 2026
