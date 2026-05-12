# Grünfeld's Response to Smith's Request for Further Information under CPR Part 18

*Served 12 May 2025. Verified by a statement of truth signed by Robert Kowalski, Chief Financial Officer of Grünfeld Präzisionstechnik GmbH, as the Defendant's authorised signatory.*

---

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


             DEFENDANT'S RESPONSE TO CLAIMANT'S REQUEST FOR
              FURTHER INFORMATION UNDER CPR PART 18
```

The Defendant, by its solicitors Brennan Walsh Cole LLP, responds to the Claimant's Request for Further Information dated 10 April 2025 as follows. References to paragraph numbers in the Request are retained for ease of reference. Where the response refers to documents, those documents have been disclosed under the parties' Disclosure Review Document agreed under PD 57AD and form part of the Defendant's Extended Disclosure (Model D).

## General observations

The Defendant has answered each Request to the extent the information requested is reasonably necessary and proportionate within the meaning of CPR 18.1 and PD 18 paragraph 1.2. Where information is not in the Defendant's possession or recollection, that fact is stated. Nothing in this Response is to be taken as a waiver of any privilege.

## Responses

**Response to Request 1.** The decision to disable the StockSense nightly reconciliation job was taken by Mr David Romano, the Defendant's Director of IT, in or about October 2024. Implementation was carried out by Mr Romano with the assistance of two members of his team, namely Mr Karthik Subramaniam (Senior Systems Engineer) and Ms Maria Velez (Integration Specialist). Mr Romano was the only individual who participated in the decision itself.

**Response to Request 2.** The Defendant identifies (a) the email from Ms Priya Iyer of the Claimant to Mr Romano dated 22 August 2024 (document reference JX-0114); (b) the chain of email correspondence between Mr Romano and the Claimant's Customer Success team during August and September 2024 (disclosed at GF-002447 to GF-002615); and (c) Mr Romano's internal change-management ticket dated 4 October 2024 (disclosed at GF-002281 to GF-002293). The Defendant is not aware of any oral communications on this subject other than as memorialised in the foregoing.

**Response to Request 3.** The Defendant's case is that the SS-1043 defect was the proximate cause of the duplicate-shipment events. The disabling of the nightly reconciliation job affected the rate at which drift accumulated and the timing of detection but did not cause the underlying double-decrement behaviour. The Defendant's expert, Dr Robert Eisenberg, will give evidence under CPR Part 35 that, on the production telemetry preserved from the Defendant's tenant, the SS-1043 defect would have produced material SKU drift exceeding the Defendant's drift-threshold alerting (set per Statement of Work § 3.3 at 0.5% per SKU per 24-hour window) under the Defendant's Q4 2024 load profile, with or without the reconciliation job operating, by the second business day of the affected period.

**Response to Request 4.** Without prejudice to legal professional privilege over communications with counsel concerning these subjects: Mr Tomas Grünfeld (Managing Director), Mr Robert Kowalski (CFO) and Ms Lina Krüger (COO) participated in periodic internal discussions concerning the Defendant's level of satisfaction with the Claimant in the ordinary course of vendor management. Discussions of alternatives are reflected in disclosed documents at GF-002616 to GF-002780.

**Response to Request 5.** The 29 November 2024 meeting at the Claimant's offices was attended on the Defendant's behalf by Ms Krüger alone. The Defendant is aware of one calendar entry on Ms Krüger's calendar (disclosed at GF-002201) reflecting the meeting; the Defendant is not aware of any contemporaneous notes, recordings or other documents memorialising the substance of the meeting on either side.

**Response to Request 6.** The figure of US$400,000 represents the Defendant's claim, rounded for ease of reference. The precise figure is US$397,420.50, calculated as the sum of (a) cost basis of unrecoverable goods shipped in duplicate during 22–28 November 2024 (US$291,180.00); (b) freight cost of duplicate shipments (US$43,890.50); and (c) customer-credit obligations issued to Northbridge Auto Components and other affected customers in mitigation (US$62,350.00). A SKU-by-SKU breakdown is disclosed in the Defendant's Volume 3 disclosure currently in process. The Defendant reserves the right to supplement.

**Response to Request 7.** The Defendant supplied steering and brake-housing assemblies to Northbridge Auto Components on a just-in-time basis from approximately 2009 through January 2025. The relationship was the Defendant's largest single OEM relationship, accounting for approximately 38% of one of the Defendant's two shipping lines. Northbridge ended the relationship by written notice dated 12 January 2025, citing operational unreliability evidenced by the duplicate-shipment events of 22–28 November 2024. The Defendant's basis for attributing the loss is the express statement in Northbridge's termination letter, the contemporaneous correspondence between the Defendant and Northbridge during November 2024 to January 2025, and the evidence of the Defendant's COO and Managing Director regarding their direct conversations with Northbridge personnel.

**Response to Request 8.** The Defendant maintains a business-interruption insurance policy with Allianz SE, Policy No. BI-7711420. The Defendant submitted a claim under that policy on 8 January 2025. Allianz accepted partial cover and paid the Defendant approximately US$79,640 in March 2025 against the direct duplicate-shipment costs. The policy did not cover the loss of the Northbridge customer relationship or the redundancy-related costs. The amounts paid by Allianz are not part of the Defendant's claim against the Claimant.

**Response to Request 9.** Without prejudice to privilege, and reserving the right to supplement following expert evidence: the Defendant contends that clause 11.2 of the MSA is unenforceable on grounds including (a) that the Claimant dealt on its written standard terms of business within the meaning of section 3 of the Unfair Contract Terms Act 1977, the negotiated amendments having been confined to commercial points (price, term, SLA percentages, choice of law and jurisdiction) without touching the limitation clause itself; and (b) that the clause does not satisfy the reasonableness requirement under section 11 of the Act and Schedule 2 thereto, having regard in particular to (i) the marketing-deck overstatement of capacity ("real-time across 50,000 SKUs" as against a Statement of Work specification of 20,000), (ii) the absence of any specific price reduction or reciprocal concession referable to the clause 11.2 cap, (iii) the scale of the cap as against the foreseeable duplicate-shipment risk, and (iv) the Claimant's later handling of SS-1043 as evidence of the practical risk allocation the cap was being asked to bear. The Defendant relies on, among other authorities, *Watford Electronics Ltd v Sanderson CFL Ltd* [2001] EWCA Civ 317 and *St Albans City and District Council v International Computers Ltd* [1996] 4 All ER 481.

**Response to Request 10.** Following the events of 22 to 28 November 2024, the Defendant (a) immediately disabled affected SKUs in StockSense and reverted to manual inventory tracking on the affected lines through 5 December 2024; (b) attempted to reconcile physical inventory against contractual orders to identify and recover duplicate shipments where customers had not yet received them; (c) communicated openly with Northbridge Auto Components and other affected OEMs in an effort to preserve customer relationships; (d) engaged a replacement supplier (**Inventexx, Inc.**) under a substitute three-year subscription dated 22 January 2025 at a monthly subscription fee comparable to the Claimant's; and (e) made the redundancy decisions of 17 January 2025 only after exhausting available short-term financing options to retain the affected positions through Q1 2025.

Dated: 12 May 2025

BRENNAN WALSH COLE LLP
30 Old Bailey, London EC4M 7HW
Solicitors for the Defendant
(Ref: WPB/RS/GRÜ-001)

---

## Statement of Truth

I believe that the facts stated in this Response to Request for Further Information are true. I am duly authorised by the Defendant to sign this statement.

Signed: …………………………………………

Name: Robert Kowalski
Position: Chief Financial Officer, Grünfeld Präzisionstechnik GmbH
Date: 12 May 2025
