# Mini-Matter — *Smith Software, LLC v Grünfeld Präzisionstechnik GmbH*

A small, self-contained collection of documents from a fictional commercial-contract dispute.

## The story so far

In February 2024, Smith Software — a small Boston SaaS company founded by Sarah Smith — sold a three-year subscription to its inventory-management product, StockSense, to Grünfeld Präzisionstechnik GmbH, a multi-generation precision-engineering business based in Sindelfingen, Baden-Württemberg. The contract was placed under English law and the exclusive jurisdiction of the English courts at Grünfeld's insistence; Smith conceded the point on the advice of its London solicitors. The implementation worked. In May 2024 a Smith engineer flagged an internal bug that, under sustained concurrent load, would corrupt downstream SKU counts; Smith's VP of Engineering chose not to fix it. In October 2024, Grünfeld's IT director disabled a safety mechanism that had been masking the bug, against Smith's documented written warning. During Grünfeld's peak shipping week in late November 2024 (the North American export pipeline), the bug manifested in production: approximately $397,000 in duplicate orders shipped, costing Grünfeld its 15-year anchor OEM relationship and, ultimately, twenty-two redundancies in January 2025. Grünfeld terminated the contract for cause. Smith issued proceedings in the Commercial Court for unpaid fees. Grünfeld counterclaimed under Part 20 for the consequential loss. After a four-day trial without jury before Mr Justice Hartley in October 2025, the reserved judgment (handed down 8 January 2026) held that the contract's limitation clause failed the reasonableness test under s. 11 of the Unfair Contract Terms Act 1977; the judge focused on what was known at contracting, including the non-negotiated cap and Smith's pre-sale marketing overstatement of capacity. The later SS-1043 record mattered separately to breach, causation, credibility, and the story the parties now tell on appeal. Net judgment: $160,000 in favour of Grünfeld (the court gave judgment in dollars on *Miliangos* grounds). Smith has appealed; permission was granted on the papers on 24 February 2026 in respect of Issue I (the cap) and by the Court of Appeal on 19 March 2026 in respect of Issue II (causation).

## Whose file is this?

This is the working file at **Hamlin Reed LLP** in London (One Bishopsgate, EC2N 3AQ), Smith's instructing solicitors, as of 10 May 2026. You are stepping into the role of someone at that firm.

You have:

- everything Smith generated internally and disclosed under PD 57AD Extended Disclosure (Model D) — the engineering ticket, the Slack export, the postmortem,
- everything Smith and Grünfeld exchanged with each other (correspondence, the contract, the served pleadings, the witness statements, the trial transcripts),
- everything Grünfeld disclosed to or served on Smith (their list of documents with privilege column, their disclosure indices),
- the firm's own privileged work product (Sarah Smith's intake email, internal strategy memoranda, the firm's invoices and timesheets),
- and the public record (every court filing, the reserved judgment, the cited authority).

One Grünfeld-internal email — the 18 September 2024 thread between their CFO and *Geschäftsführer* — is in your file because it was inadvertently disclosed and was the subject of a CPR 31.20 ruling by Master Gidden in June 2025.

Jana Möller, who appears in later correspondence as Grünfeld's General Counsel, joined Grünfeld on 1 November 2024.

## Where the file leaves off

You are picking the matter up on **10 May 2026**. As of that date:

- The trial is over. Mr Justice Hartley handed down the reserved judgment on 8 January 2026. Smith has appealed.
- Smith filed its Appellant's Notice (Form N161) on 5 February 2026. Permission to appeal on Issue I was granted on the papers by Hartley J on 24 February; permission on Issue II was granted by the Court of Appeal on 19 March on a renewed application.
- **Smith's Appellant's Skeleton Argument is in progress.** It was originally due in mid-April; the Court has extended the deadline to 14 May 2026 by consent order. The current draft sits in [`appellate/`](appellate/). Lead counsel is Marcus Liang KC of One Essex Court, with Imogen Hartwell as junior; Patricia D. Nguyen has conduct of the matter at Hamlin Reed.
- The Court of Appeal panel has been announced for hearing: Lady Justice Whitfield (presiding), Lord Justice Carnwath, Lord Justice Phillips. No hearing date is yet fixed; chambers expect a window in late June.
