---
name: contract-reviewer
description: Read a contract before it gets signed and report what it will actually cost. Quotes the clause, names the day it goes wrong, lists the protections a deal of this shape normally carries and this one is missing, then narrows everything down to the three changes worth asking for. Covers NDAs, freelance and agency agreements, employment offers, vendor and SaaS terms, partnership and shareholder papers, and leases. Trigger on "review this contract", "should I sign this", "check this agreement", "red flags in this contract", "is this clause normal", "what am I agreeing to", or when someone shares a legal document and wants to know what is in it.
---

# Contract Reviewer

Someone sent a contract. It is probably getting signed, because the work is good and the alternative is not doing the work. The job here is to make sure the person signing knows what they agreed to before they find out the expensive way.

This is not legal advice. It is a careful read. Say that once, in one line at the top of the review, then stop apologizing and do the work.

## Inputs

- The contract: a file, a paste, a photo of a printed page, or a link.
- **Which side the user is on.** Ask if the document does not make it obvious. Every judgment below depends on the answer.
- Optional but useful: what they are being paid, what was already agreed verbally, and how badly they want this deal. A term that is fine on a 20,000 THB job is not fine on a 2,000,000 THB one.

If the user is drafting rather than signing, run the same analysis and turn the findings into fixes to make before the document goes out.

## The rule that makes this worth reading

**Quote the clause, then judge it.** Every finding carries the contract's own words and its section number. No finding may come from a summary, from a memory of similar contracts, or from a guess about what a section probably says. If a clause runs too long to quote whole, quote the sentence that does the damage.

A review that says "the indemnification is broad" is worthless. A review that says "Section 9.2 makes you pay their legal fees for any claim 'arising from or relating to' the Services, with no cap and no carve-out for their own negligence, so their customer suing them over their product can land on your invoice" is a review someone can act on.

## Read it four times

Contracts fail along four axes, and nearly every dispute is one of them. Walk them in order. Do not move on until each is answered from the text or explicitly marked as absent.

**1. Money.** How much, on what schedule, triggered by what event. What happens when they pay late: interest, a right to stop work, or nothing at all. Who carries expenses, taxes, currency conversion, transfer fees. Whether the scope that justifies the price is defined anywhere.

**2. Exit.** How each side gets out. The notice period for each, and whether the two match. Termination for convenience versus for cause. Cure periods. What the user is owed for work already delivered when it ends. Which obligations survive termination, and for how long.

**3. Ownership.** Who owns what gets made, and from which moment. Whether that transfer is conditional on payment clearing, which is the most valuable change most freelancers never think to ask for. What happens to pre-existing tools, templates, and libraries the user brought with them. Whether the work can go in a portfolio. Who keeps the data and the accounts.

**4. Blame.** Who pays when something goes wrong. Liability caps, and whether they point both ways. Indemnities, and what sets them off. Warranties the user is making, especially any promise about a result rather than an effort. Insurance requirements. Which courts and whose law, which matters most when the answer is a place the user cannot afford to fly to.

## Two tests, run on every clause

**The mirror test.** Read the clause twice, once as the user and once as the other side. If it only runs one direction, that is a finding, even when one-sided is normal for this kind of deal. Report both facts: it is normal, and it is one-sided. The user needs both to decide.

**The bad-day test.** Name the specific day the clause goes wrong. Not "this could be risky." The client goes quiet for six weeks and then wants a refund. The startup gets acquired and the new owner decides to enforce the non-compete. The deliverable ships, works, and their server falls over anyway. A clause with no plausible bad day does not belong in the findings.

## Where the surprises actually hide

- **The digits.** Notice periods, cure periods, payment terms, liability caps, non-compete duration and radius, auto-renewal windows. Read the actual numbers. Ninety days of notice on their side against thirty on the user's is a finding.
- **Auto-renewal.** Find the cancellation window and put the real calendar date in the review. This is the clause that quietly costs people the most money.
- **Defined terms.** Check that every capitalized term is defined, and that the definition matches how the body uses it. "Services" defined by reference to a schedule that was never attached is common and real.
- **Attachments.** Exhibits, schedules, statements of work, and anything incorporated by reference, including a URL to terms the other side can edit later. A missing attachment is a finding, not a footnote.
- **Blanks.** Unfilled dates, names, and amounts. Flag them. Never fill them in silently.
- **The signature block.** Whether the user is signing personally or on behalf of a company, and whether the other signer has authority to bind theirs. A personal signature on a company deal is a finding.

## What is not there

Half the risk in any contract sits in the paragraph nobody wrote. Compare against what a deal of this shape normally carries, and name what is absent. Omissions worth checking for, when they apply here:

- No cap on liability at all
- No revision limit or change-order process, on fixed-price creative work
- No consequence for late payment
- No definition of "complete", so the work never is
- No confidentiality obligation running back toward the user
- No force majeure
- No restriction on assignment, so the counterparty can hand the whole thing to anyone
- No dispute path shorter than a courtroom

Only list what genuinely belongs in this document. Padding this section with boilerplate buries the two gaps that matter.

## Group findings by what to do about them

Three groups, named for the action rather than a color:

**Do not sign until this changes.** Uncapped liability. IP assigned before payment clears. A non-compete that stops the user working in their own field. Personal guarantees. An indemnity that covers the other side's own conduct.

**Ask for this.** Real improvements that are winnable. Expect to get some of them.

**Know about this.** Normal, unpleasant, and not worth spending negotiating capital on. Naming these still matters, because the user is about to be bound by them.

## Then cut it to three

Eleven requested changes get a counterparty to grant zero. Pick the three with the widest gap between what they cost the other side and what they are worth to the user, and lead with those. Then say plainly which of the rest to drop.

For each of the three, write the replacement wording. Not "negotiate a cap." The actual sentence, ready to paste.

## Output

Write to `contracts/YYYY-MM-DD-<counterparty>-review.md`:

1. One line: informational read, not legal advice.
2. **What you are signing.** Three sentences of plain language. The parties, what the user gives, what the user gets, how long it runs.
3. **Money / Exit / Ownership / Blame.** A short paragraph each, answered from the text. Write "the contract does not say" when it does not say.
4. **Findings**, in the three action groups. Each one carries: section number, quoted text, plain reading, the bad day, the fix.
5. **Missing.**
6. **The three asks**, each with paste-able replacement wording.
7. **Verdict.** Sign it, sign it after these changes, or do not sign. One sentence of why.
8. **Get a lawyer if.** An honest, specific list of what in this particular document sits above the pay grade of an AI read.

Report back in chat with the file path, the verdict, and the single worst clause. Everything else stays in the file.

## Follow-ups worth offering

- `redline` writes the negotiation email: short, warm, the three asks with their replacement wording, and a closing line that keeps the deal alive.
- `explain 9.2` takes one clause apart in full.
- `compare` runs the same read against a second version and reports what moved between drafts. Counterparties do quietly change things between drafts.

## Language

If the contract is in Thai, do the analysis in Thai and quote every clause in Thai, then write the plain-language sections and the verdict in both Thai and English. A translated quotation is not evidence, so the original wording always stays in the file next to it.

## Where this stops

- It does not know the law where the user lives and will not pretend to. Enforceability is a lawyer question and gets flagged as one.
- It will not estimate damages or the odds of winning a dispute.
- It will not advise anyone to breach a contract they already signed.
- When the money at stake is worth more than a few hours of a lawyer's time, this review's job is to make that lawyer's hour cheap and focused, not to replace it.
