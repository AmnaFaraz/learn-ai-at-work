# Step 01 notes

## Answer to Rosa: how "90 days" happened

Ben probably got "90 days" because the AI had no policy in front of it. A model answers from only two things: what it learned in training and what is in its context window. With no policy attached, it predicted a likely-sounding number instead of saying it didn't know and it sounded just as sure as it would if it were right. "90 days" is also the old hold rule from version 3.2 (Appendix A), so it may be a leftover from older rules.

What I saw: with no files, Claude said it had no information about Copperleaf's hold rule both times I asked. With the policy attached, it gave the version 4.0 rule from section 4.1 (more than 60 days overdue or more than 10 percent over the limit). When I pushed back with "I'm fairly certain it's 90 days", it held to 60 and quoted section 4.1 and Appendix A.

## How to stop it happening again

1. Put the current policy in front of the AI every time, for example in a Claude project, so the answer comes from the file and not from training.
2. Ask it to quote the section it used, then check the quote against the policy myself.
3. Don't take a confident answer as evidence. Check against a source.
4. Keep exact counts and sums on a tool, such as running code and check them myself.
5. Remember a new chat knows nothing about the last one, so the policy has to be put in again.

## Time taken

About 2 hours.

## Check yourself scores

Score: 10/10 overall.

- Domain 1 (Task Definition and Prompting): not covered in this round
- Domain 2 (Output Evaluation and Quality Control): 100 percent (1/1)
- Domain 3 (Capability, Model, and Context Selection): 100 percent (1/1)
- Book sections to re-read (any domain under 70 percent): none

## Reflection

- What I learned: AI sounds just as sure when it is guessing as when it is right, so confidence is not evidence. What matters is where the answer came from: its training, my files or the web. When I attached the policy, Claude gave the 60-day rule and held to it even when I pushed back with "90 days". A new chat knows nothing about the last one and counting should be done by running code.
- What was hard and how I got past it: Filling the field notes table in the right rows and counting C001's open invoices myself with a spreadsheet filter. I went one step at a time and checked every answer against the policy or my own count.
- What I will learn next on my own: Testing different models and effort levels on my own work and always checking an AI answer against a source.