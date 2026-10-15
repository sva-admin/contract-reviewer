<p align="center"><a href="https://loop.sv-academy.org"><img src="https://raw.githubusercontent.com/sva-admin/claude-skills/main/assets/sv-academy-512.png" width="96" alt="Silicon Valley Academy"/></a></p>

# contract-reviewer

Paste a contract. Get back the clauses that will bite you, quoted, each one with the day it goes wrong and the exact sentence to ask for instead.

> **Transparency**
>
> Inspired by a Claude skill called `contract-reviewer` that circulates in unattributed community bundles: no author named, no repository, no license attached. We tried to trace it and could not. An unclear license means we do not republish someone else's text, so we read it once to understand the job, closed it, and wrote this from scratch. If you wrote the original, open an issue and we will credit you here by name and link.
>
> None of that skill's wording is reused. This is an independent SV Academy implementation, licensed MIT.

## Learn it free, step by step

We teach this skill end to end in a free lesson: [Contract red flags](https://loop.sv-academy.org/articles/contract-red-flags)

## Try it

Paste this into Claude Code:

```
Install the skill from https://github.com/sva-admin/contract-reviewer, then review this freelance agreement before I sign it and tell me the three things to negotiate.
```

## Use it

```
Should I sign this NDA? They want 5 years and worldwide.
Review this employment offer, I care most about the non-compete and the IP clause.
Check this SaaS agreement before we commit the team to it.
Is a 90 day termination notice on their side and 30 on mine normal?
Compare this to the draft they sent last week and tell me what changed.
```

## What you get

A file at `contracts/YYYY-MM-DD-<counterparty>-review.md` that opens with what you are signing in three plain sentences, then answers the four questions every dispute eventually turns on: **money**, **exit**, **ownership**, **blame**.

Then the findings, grouped by what to actually do: do not sign until this changes, ask for this, know about this. Every finding quotes the contract's own words with the section number, because "the indemnification is broad" is not something you can act on and "Section 9.2 has no cap and no carve-out for their own negligence, so their customer suing them can land on your invoice" is.

Two things make the difference. Every clause gets read twice, once as you and once as them, and anything that only runs one direction gets flagged even when one-sided is normal for the deal. And every flag has to name the specific day it goes wrong. If a clause has no bad day, it does not make the list.

Then it cuts everything down to three asks, with the replacement wording written out ready to paste, because a counterparty handed eleven requested changes grants zero. Reply `redline` and you get the negotiation email itself.

The section people find most useful is the one about clauses that are not there: no liability cap at all, no change-order process on fixed-price creative work, no definition of "complete" so the work never is, no consequence for paying late. Half the risk in a contract sits in the paragraph nobody wrote.

It is an informational read, not legal advice, and it says so in one line rather than hedging every paragraph. It also ends with a specific list of what in your particular document is above an AI's pay grade, so the lawyer's hour is cheap and focused instead of skipped.

## License

MIT. See [LICENSE](LICENSE). The grant covers the SV Academy text in this repository.

## More from Silicon Valley Academy

- All of our published skills: [github.com/sva-admin/claude-skills](https://github.com/sva-admin/claude-skills)
- Courses and free lessons: [sv-academy.org](https://sv-academy.org)
- Software and AI built for your business: [svinnovation.com](https://svinnovation.com), Silicon Valley Innovation, the company behind SV Academy
