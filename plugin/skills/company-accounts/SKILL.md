---
name: company-accounts
description: Find a company's annual accounts (financial statements) in its official government registry through the OpenRegistry connector. Use when the user asks for a company's accounts, financial statements, annual report, balance sheet, profit and loss, revenue or profit, or which years of accounts are on file.
---

# Company accounts

## Steps

1. Identify the company and its `company_id` by following steps 1 to 3 of the `company-profile` skill. Check in the `list_jurisdictions` answer that the registry supports `get_financials`.
2. Call `get_financials` with `jurisdiction` and `company_id`. Results are newest first, by `period_end`. To narrow them, pass `year` for periods ending in that year, or `period_end` (YYYY-MM-DD) for one period.
3. List what's on file. Each item has its period end, the document format where known, and a link to the document.
4. If the user wants a document, give its link. You can also call `fetch_document` with `jurisdiction` and the item's `document_id`, which returns links to it. Never build a `document_id` yourself.
5. **Figures:** quote only numbers you have read in the document itself. If you can't read it, give the link and say the figures are in the document. Never estimate them. Give the period end and currency with every figure.

## Reading the results

- Late or amended accounts can be filed out of order. Go by `period_end`, not by filing date.
- An empty list means the register has no accounts on record for that company. Report that as what the register shows, not as proof the company files none.
- A 501 answer means that registry doesn't offer accounts through OpenRegistry. Say so.
- If a call fails, say what failed and offer a retry. Never make up numbers or dates.

## Output

A list, newest first: period end, format and link. Show any figure with its source document and period end.
