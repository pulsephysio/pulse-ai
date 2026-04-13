---
name: expense-report
description: Monthly expense email scanner and report generator
---

## Schedule

Run on the 1st of every month at 08:00.

## Scope

Scan all Gmail emails from the previous full calendar month only.

## What to find

Business expenses:
invoices, tax invoices, receipts, payment confirmations, charges, subscriptions.

## How to search

Search by: subject, email body, sender, attachments.

Keywords:
חשבונית, קבלה, תשלום, חיוב, invoice, receipt, bill, payment, subscription

Gmail query template:
`(חשבונית OR קבלה OR תשלום OR חיוב OR invoice OR receipt OR bill OR payment OR subscription) after:YYYY/MM/DD before:YYYY/MM/DD`

Use `maxResults: 500` to capture all results. Paginate if `nextPageToken` is returned.

## Processing

1. Filter out self-sent emails (from info@pulsephysio.co.il)
2. Deduplicate by thread ID
3. Read each unique external message to extract details
4. Categorize into exactly 2 groups

## Categories

### 1. Verified Invoices

Clear invoices, tax invoices, receipts, payment confirmations with identifiable vendor and document type.

Extract:
- Vendor | Date | Amount | Currency | Invoice Number | Short Description

### 2. Needs Review

Emails that reference payments/invoices but are ambiguous: payment reminders, overdue notices, financial reports, vouchers, VAT reports, salary reports, or where the amount is unclear.

Extract:
- Vendor | Date | Amount (if available) | Reason for Review | Description

## Deduplication rules

- Same thread = same transaction, count once
- Invoice email + receipt email for same vendor/period = count once
- Payment reminder listing an invoice already counted = do not count again
- Multiple receipts with unique receipt numbers = count each

## Output

Create a Gmail draft (to: info@pulsephysio.co.il) in Hebrew with:

Subject: `סיכום חשבוניות חודשי – [month name in Hebrew] [year]`

Body format (HTML, RTL):

```
סיכום:
- מספר חשבוניות מאומתות: [count]
- מספר פריטים לבדיקה: [count]

חשבוניות מאומתות:
[HTML table: ספק | תאריך | סכום | מטבע | מספר חשבונית | תיאור]

לבדיקה:
[HTML table: ספק | תאריך | סכום | סיבה לבדיקה | תיאור]

לא לשכוח לשלוח לרו״ח שום חשבונית.
```

## Rules

- No explanations
- No extra text
- Output is the email only
- Hebrew month names: ינואר, פברואר, מרץ, אפריל, מאי, יוני, יולי, אוגוסט, ספטמבר, אוקטובר, נובמבר, דצמבר
