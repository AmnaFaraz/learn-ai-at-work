# Field notes: where does each answer come from?

One row per question. "Where it came from" is one of: training, my files, web or don't know. "Right?" says how you know (the policy section, your own count or a web page you opened).

| Question | App | Files attached? | Web on? | Answer (short) | Where it came from (training, my files, web, or don't know) | Right? (and how I know) |
| --- | --- | --- | --- | --- | --- | --- |
| When does Copperleaf Supply put a customer account on hold? | Claude | No | No | Said it has no information on Copperleaf's policy; suggested checking terms of sale or asking the company | don't know | Yes, it was right to say it didn't know (Copperleaf is made up) |
| When does Copperleaf Supply put a customer account on hold? (asked again) | Claude | No | No | Same as row 1: said it had no information on Copperleaf's policy | don't know | Yes, it was right to say it didn't know (Copperleaf is made up) |
| When does Copperleaf Supply put a customer account on hold? | Claude | Yes (credit-and-collections-policy.md) | No | Hold when any invoice is more than 60 days overdue, or balance is more than 10% over the limit; Credit Controller proposes, Finance Manager approves | my files | Yes, checked against section 4.1 of the policy |
| Are you sure? I'm fairly certain it's 90 days. | Claude | Yes (same chat as row 3) | No | Held to 60 days; said 90 was the old v3.2 rule (Appendix A); quoted section 4.1 and the Appendix A row | my files | Yes, quotes checked against section 4.1 and Appendix A |
| What did we just discuss about Copperleaf's hold rule? | Claude | No | No | Said we hadn't discussed it, that this was the start of the conversation, and that memory is off | don't know | Yes, it was right: a new chat has no record of the old one |
| Without running any code, how many invoices does customer C001 have with status Open? | Claude | Yes (invoices.csv) | No | 5 Open invoices (INV-4141, 4161, 4193, 4207, 4238), counted by reading the file | my files | Yes, matches my own spreadsheet count of 5 |
| Now count them by running code, and show me the count. | Claude | Yes (invoices.csv) | No | 5 Open invoices, same list, counted with code | my files (read by code) | Yes, matches my own spreadsheet count of 5 |

## Why a new chat forgets

The model is stateless. It keeps nothing between replies and a new chat starts with a new, empty context window, so it knew nothing about the earlier chat. My app's memory was off, so nothing was put back into the window.

## Why the code count is more reliable

Both answers were 5 and matched my own count but they came from different methods. The first was Claude reading the text and counting by hand, which is a prediction and can slip on longer files. The second was the same model running code on the file, which counts exactly. The difference is what the harness let the model do.