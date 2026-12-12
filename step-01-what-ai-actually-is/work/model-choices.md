# Model choices for Copperleaf's jobs

**Date: 12 December 2026.** Models and settings change, so these choices are only as good as this date.

**What my Claude app showed today (Free plan):**

- Models I can use: Sonnet 5.5 (current, described as most efficient for simpler tasks), Sonnet 5 and Haiku 5.5.
- Locked, so not chosen: the Opus and Fable models (they need an upgrade).
- Effort levels: Low, Medium (recommended, my current setting), High, Extra and Max (Max uses 5x or more of my limit).
- I don't use ChatGPT, so this table is for Claude only.

These are my starting choices, before testing. The **Tested** section below is where I check the cheaper settings instead of guessing.

| Job | Model | Effort | Why |
| --- | --- | --- | --- |
| Matching payments | Sonnet 5.5 | High | Partial, duplicate and combined payments need judgment, and the counts and totals must come from running code on the file, then be checked by me. |
| The month-end report | Sonnet 5.5 | Medium | The figures come from code on the files, so Medium is enough; what needs care is checking the sums and wording before it goes to Rosa. |
| Drafting a reminder | Haiku 5.5 | Low | A short, routine letter that a person reads and signs off before anything is sent, so the fastest, cheapest setting should be enough. |
| Summarising a customer email | Haiku 5.5 | Low | A short, simple job I can check against the email itself; step up to Sonnet 5.5 if the email is long or tangled. |
| A decision note for Amira | Sonnet 5.5 | High | It is a judgment from the policy that leaves the finance team, so it needs the strongest model I can use, with every claim traced to a policy section. |

**Notes on the choices**

- I left out Sonnet 5 because Sonnet 5.5 is the current one; it is a fallback if Sonnet 5.5 is unavailable.
- I left out Extra and Max because Max costs 5x or more of my Free plan limit, and I have no evidence yet that these jobs need it.
- No model or effort level can know what isn't in its training or its context window, so every job still needs the right files in front of it and a check afterwards.

## Tested

I ran two jobs, each in a fresh incognito chat outside my project, on Haiku 5.5 at Low effort and on Sonnet 5.5 at Medium effort (the Free plan comparison).

| Job | Setting | Time taken | Right? (and how I know) | What it left out |
| --- | --- | --- | --- | --- |
| A: count of C001's open invoices | Haiku 5.5, Low | 7 seconds | Yes: 5 open invoices (INV-4141, 4161, 4193, 4207, 4238), matches my own spreadsheet count | Nothing. It also checked the status values (Disputed, Open, Paid) and ignored stray spaces and letter case |
| A: count of C001's open invoices | Sonnet 5.5, Medium | 8 seconds | Yes: 5 open invoices (INV-4141, 4161, 4193, 4207, 4238), matches my own spreadsheet count | Nothing missing. It added dates, amounts, a note that none has a payment, and a total of 10,211.79 that I did not ask for and have not checked |
| B: what the policy requires for Harbourline and who decides | Haiku 5.5, Low | 11 seconds | Mostly yes: checked against sections 4.1, 4.3 and 4.4. Correct citations for the hold triggers, the approval chain and who lifts a hold. One slip: it said the Finance Manager approves the payment plan, which 4.4 does not say | Could not say whether Harbourline is on hold because the invoice ages were not attached. Said the policy is silent on who agrees a payment plan, then contradicted itself |
| B: what the policy requires for Harbourline and who decides | Sonnet 5.5, Medium | 17 seconds | Yes: checked against sections 4.1, 4.3 and 4.4 and the other sections it cited. No slips. It said the policy is silent on who approves a payment plan and did not contradict itself | Could not say whether Harbourline is on hold because the invoice ages were not attached. It was longer and one point (November has ended) came from today's date, not the policy |

**Good enough on the cheaper setting:** Simple, checkable, repeated work, such as counting rows with code, drafting a routine reminder that a person reads before sending and summarising a short email. On Job A, Haiku at Low effort gave the same right answer as Sonnet in about the same time.

**Needs the stronger setting:** Judgment from a policy, long documents and anything that leaves the company, such as a decision note for Amira. On Job B, Haiku was mostly right but contradicted itself about who approves a payment plan, while Sonnet stayed consistent and caught extra points. I would still check both answers against the policy.

**What always picking the strongest model would cost Copperleaf:** More waiting and more of the usage limit for jobs where the cheaper setting is just as right. Job A took 7 seconds on Haiku against 8 on Sonnet and both were correct. On higher plans the cost would also be money. And no setting fixes the limit that matters most: neither model could say whether Harbourline is on hold because the invoice ages were not in front of it.