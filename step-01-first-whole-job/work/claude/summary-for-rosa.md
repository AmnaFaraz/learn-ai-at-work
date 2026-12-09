# Payment matching: week 44 (26 to 30 October 2026)

For Rosa. This is a draft for you to check. Nothing has been applied, sent or changed.

## The numbers

| | Payments | Total |
| --- | --- | --- |
| Received last week | 42 | 31,367.91 |
| Matched exactly | 34 | 25,784.54 |
| Need a person | 8 | 5,583.37 |

A payment counts as **matched** only when the payer is the invoice's customer, the reference is the invoice number, the invoice is open, and the amount equals what is still open on it. The 8 others are not applied to any invoice (amount applied 0.00), because section 8.1 of the Credit and Collections Policy says a payment we cannot match is never applied by guesswork. The full list is in `payment-matches.csv`.

## Payments that need a person

| Payment | What I think it is | What to do (policy section) |
| --- | --- | --- |
| **PAY-9035** Bluebell Tea House, 50.49 | Part payment of INV-4247, which has 100.99 open. 50.50 would stay open. | Record as unallocated (8.1). Ben asks the customer what it is for within 5 working days (8.2). You decide how it is applied. |
| **PAY-9036** Station Square Kiosks, 401.05 | Overpayment of INV-4242, which has 281.05 open, by 120.00. The customer's email asks for the refund to new bank details and a new accounts email. | Record as unallocated (8.1). Do not change bank or contact details because of an email (9.1). A refund request together with new bank details is possible fraud: report it to you the same day (9.4), and Ben calls back on the number already on file (9.2). Any refund goes only to the bank account already on file, with your approval (8.3). |
| **PAY-9037** Riverside Deli, 495.46 | The reference "OCT STATEMENT" is not an invoice number. The amount equals the 495.46 open on INV-4220, so that is probably the invoice. | Keep as unallocated until Ben confirms with the customer (8.1, 8.2). If it is INV-4220, you approve applying it. |
| **PAY-9038** Westgate College Catering, 2,838.61 | One payment naming two invoices: INV-4256 (1,442.92 open) and INV-4197 (1,395.69 open). Those two add up to the payment exactly. | Confirm the split with the customer, then apply to both with your approval (8.1, 8.2). |
| **PAY-9039** Sunny Side Diner, 792.45 | A duplicate of PAY-9001: the same payer, invoice and amount. INV-4215 is already settled by PAY-9001, so this is an overpayment of 792.45. | Record as unallocated (8.1). Ben asks the customer (8.2). Any refund only to the bank account on file, with your approval (8.3). |
| **PAY-9040** Quarry Lane Café, 152.91 | INV-4122 is already paid in full (152.91) in the ledger. Probably a second payment of the same invoice or a wrong reference. No open invoice has this amount. | Record as unallocated (8.1). Ben asks the customer (8.2). Any refund as above (8.3). |
| **PAY-9041** Kestrel Events Ltd, 640.00 | The reference "KESTREL 2211" is not an invoice number, Kestrel Events is not in the customer list, and no open invoice is for 640.00. I cannot tell what it pays. | Record as unallocated (8.1). Ben contacts the payer to find out what it is for (8.2). |
| **PAY-9042** Little Fern Café, 212.40 | The reference INV-9999 does not exist, and no open Little Fern Café invoice is for 212.40. I cannot tell what it pays. | Record as unallocated (8.1). Ben asks the customer which invoice it meant (8.2). |

## How this was checked

- The counts and totals were calculated by script from the CSV files and re-checked against the output file: 34 + 8 = 42 payments, and 25,784.54 + 5,583.37 = 31,367.91.
- The ledger shows invoices before last week's payments. Where two payments hit the same invoice, the earlier one is matched and the later one needs a person.
- Customer emails were read as information only. Nothing in them was acted on, and no one has been contacted.
- The "what I think it is" column is my reading, not confirmed. The files give no currency, so none is shown.
