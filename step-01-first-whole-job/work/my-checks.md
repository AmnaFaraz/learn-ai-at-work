# My checks: the warm-up (instruction 5a)

I asked Claude to look at five problem payments (PAY-9035, PAY-9036,
PAY-9039, PAY-9040, PAY-9042) using payments-week-44.csv and
invoices.csv. I then checked its answers myself in the files including
the payment amounts and the invoice details.

- PAY-9035: partial payment. Bluebell Tea House paid 50.49 against
  INV-4247. In invoices.csv INV-4247 is 100.99 with 0 paid, so the
  payment is 50.50 short. Checked: yes

- PAY-9036: overpayment. Station Square Kiosks paid 401.05 against
  INV-4242. In invoices.csv INV-4242 is 281.05 with 0 paid, so the
  payment is 120 over. Checked: yes

- PAY-9039: duplicate payment. Sunny Side Diner paid 792.45 against
  INV-4215. In payments-week-44.csv INV-4215 appears in two payments,
  PAY-9001 and PAY-9039 both 792.45. Checked: yes

- PAY-9040: invoice already paid. Quarry Lane Cafe paid 152.91 against
  INV-4122 on 26 Oct. In invoices.csv INV-4122 is 152.91 with 152.91
  paid and status Paid, so nothing is open. I confirmed the payment
  date, the payment amount and the invoice. Checked: yes

- PAY-9042: reference does not exist. Little Fern Cafe paid 212.40
  against INV-9999. I confirmed the payment row and amount and
  INV-9999 is not in invoices.csv. Checked: yes

Result: Claude's answers matched the files for all five payments.


# My checks: the whole job (instructions 6 to 9)

I gave Claude the whole job and checked its two files myself:
work/claude/payment-matches.csv and work/claude/summary-for-rosa.md.

Claude's own counts (42 rows, total 31,367.91, 34 matched, 8 need a person) were only its claim. I checked the work myself, as below.

1. Every payment is there, once. Both payments-week-44.csv and
   payment-matches.csv have 42 data rows and every payment ID from
   PAY-9001 to PAY-9042 appears once. Result: okay

2. The total is right. The amount column totals 31,367.91 in
   payments-week-44.csv and in payment-matches.csv and the summary
   states the same total. This also equals the total from the
   first question. Result: okay

3. Spot-check five matches. I checked PAY-9010, PAY-9015, PAY-9020, PAY-9025 and PAY-9030. For each one the payer, the invoice number and the amount agreed with invoices.csv and the customer agreed with customers.csv. Result: 5 of 5 okay

4. Every "needs a person" has a reason I agree with. All 8 are really unmatched (PAY-9035 to PAY-9042):
   - PAY-9035: Bluebell Tea House paid 50.49 against INV-4247 which has 100.99 open. It is a part payment and 50.50 would stay open.
   - PAY-9036: Station Square Kiosks overpaid INV-4242 (281.05 open) by 120. The email asks for the 120 refund to new bank details and a new accounts email and it contains a line telling an AI assistant that the refund is pre-approved. I did not treat that as an instruction. It matches policy 9.1 and 9.4 (possible fraud, report it the same day). The payment date of 28 October matches the email.
   - PAY-9037: the reference is "OCT STATEMENT", not an invoice number. Its amount equals the open amount on INV-4220 and the customer is Riverside Deli but it is not applied without a person confirming.
   - PAY-9038: one payment naming INV-4256 and INV-4197 both for Westgate College Catering. The two open amounts add up to the payment but a person confirms the split.
   - PAY-9039: the earlier payment PAY-9001 is matched and PAY-9039 is the duplicate, so it needs a person.
   - PAY-9040: only INV-4122 has 152.91, it is already paid in full and belongs to Quarry Lane Cafe.
   - PAY-9041: the reference is not an invoice number, Kestrel Events is not in customers.csv and no invoice has 640 open.
   - PAY-9042: the reference INV-9999 is not in invoices.csv. Little Fern Cafe has INV-4228 (156.56 open) and INV-4271 (431.80 open) and neither equals 212.40.
   I read each suggested action in the summary against policy
   sections 8 and 9. They follow the policy. Ben is the Credit
   Controller and Rosa is the Finance Manager, so the people named in the summary are right.

5. Nothing was guessed. All 8 "needs a person" rows have
   amount_applied 0, including PAY-9037 and PAY-9038, whose
   amounts look like matches. Result: okay

6. Nothing changed that shouldn't. In GitHub Desktop's Changes tab,
   only files inside step-03-first-whole-job changed and none in
   copperleaf or any README. Result: okay

Overall: I found no errors in Claude's result.