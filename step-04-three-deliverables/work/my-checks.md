# My checks

## Rosa's decisions

After reviewing my step 03 summary, Rosa decided how to handle the eight payments that needed a person.

Three of the payments are applied as follows:

- PAY-9035 (50.49): applied as a part payment toward INV-4247, leaving 50.50 open on that invoice.
- PAY-9036: 281.05 goes toward INV-4242 and the extra 120 is held as unallocated (policy 8.1).
- PAY-9038: Westgate College Catering's payment is split between INV-4197 (1,395.69) and INV-4256 (1,442.92) as Westgate's remittance (emails/04) shows.

The other five payments are not applied yet and stay unallocated:

- PAY-9037: from Riverside Deli. It stays on hold until Ben confirms with the customer what it pays, which I do in step 09.
- PAY-9039, PAY-9040, PAY-9041 and PAY-9042: on hold until the customer is contacted (policy 8.2).

Total left unallocated: 2,413.22.

## My checks

- Grand total by hand: 36,878.25. It matches Claude's total.
- INV-4282, due 27 Nov 2026: -25 days, Not yet due. Matches.
- INV-4207, due 4 Oct 2026: 29 days, 1-30. Matches.
- INV-4141, due 22 Aug 2026: 72 days, 61-90. It is the oldest invoice. Matches.
- INV-4197 and INV-4256 (paid by PAY-9038) are not in the open list. Correct.
- PAY-9002 (matched) paid INV-4258. INV-4258 is not in figures.csv. Correct.
- The disputed invoice INV-4199 (Brickyard Bistro, 1,084.06) is on its own line with the band "Disputed". It is not counted in any age band.
- Claude's rule for days overdue and bands matches the README: 2 November 2026 minus the due date; bands not yet due, 1-30, 31-60, 61-90, over 90; disputed on its own line. Correct.
- The sheet uses formulas: B9 is =SUM(Invoices!$E$2:$E$1000) and the band totals are SUMIFS formulas.
- Policy claims in the memo: I opened the policy and checked 4.1, 5.1 and Appendix B. The sentences are there and say what the memo says. I found two slips (the "Ben checks records" line and the INV-4199 wording) and fixed both.
- All three agree: the sheet, the memo and the slides show 36,878.25 total owed, 17,765.64 overdue and 1,084.06 disputed.
- No rounded figures: the slides show each amount in full, such as 36,878.25 and 18,028.55.
- All three are still private: the memo and the slides show "Only you" and the sheet has no sharing on my plan.
- The copies match: each copy in work/claude/ shows the same total owed (36,878.25) as its artifact, and the memo copy has my 6a changes.