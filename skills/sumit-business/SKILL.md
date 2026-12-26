---
name: sumit-business
description: Use when the user works with SUMIT (סאמיט) through the connected SUMIT tools, in Hebrew or English - finding customers, invoices, receipts, credit notes, quotes or expense documents; checking who owes money, a customer's balance or ledger, or payment status; issuing, sending or cancelling a document; or summarizing income, expenses and operating profit for a period. Trigger words include חשבונית, חשבונית מס, קבלה, חשבונית מס קבלה, חשבונית זיכוי, זיכוי, הצעת מחיר, דרישת תשלום, לקוח, ספק, הוצאה, חוב, חייבים, יתרה, כרטסת, תשלום, סליקה, רווח, דוח, סאמיט, SUMIT, invoice, receipt, credit note, quote, customer, debt, balance, ledger, payment. Maps the numeric enum values the tools expect (document type, debt source, currency, language) and gives verified shortcuts for multi-step reports.
---

# Work with SUMIT

Skill version: 0.1.7

Use the SUMIT tools available in the current connection. The connection determines the company, and its permissions and active modules determine which operations are available. Treat the live tool descriptions and schemas as authoritative. If an operation is unavailable, explain what is missing and continue with any available information that helps answer the request.

Resolve customer, document, and payment IDs within the connected company. If several records match, show the smallest set of distinguishing details and ask which record the user means. Use the user's language and preserve the spelling of names and document references returned by SUMIT.

Enum parameters (document types, debt sources, search modes, payment types, language, currency) appear as bare numbers in the tool schemas. Map them with `references/enums.md`, which also lists verified behaviour such as the debt sign. Never guess a value.

Before a multi-step task, such as a ledger, a reconciliation or a period report, check `references/recipes.md` for a verified shorter route.

## Which business

Some users can access several businesses in SUMIT. Typical cases are representatives (מייצגים: accountants, bookkeepers, tax advisers) and owners of more than one business. An action in the wrong business creates real documents in someone else's books, so settle the business before any change.

- **Identify the connected business.** Before the first change in a conversation, and again after any connection switch, call `website_companies_getdetails` and note the business name and registered number. If it is unavailable, ask the user which business is connected.
- **Recognize a user with several businesses.** Signs are that they say they represent clients or run several businesses, more than one SUMIT connection is present, a tool offers a choice of business, or they name a business other than the connected one. Don't infer it from the connected business alone, and don't question a user who shows none of these signs.
- **Ask when it isn't explicit.** If such a user requests a change without naming the business, ask one short question, naming the connected business: is this for their own office, their main business, or one of their clients (and which)? In Hebrew, for example: "החיבור הנוכחי הוא לעסק X. לבצע את הפעולה במשרד שלך, בעסק הראשי, או עבור אחד הלקוחות שלך (איזה)?" Don't take the connected business as the answer.
- **Separate the two meanings of "client".** "An invoice for client Y" can mean the office bills Y (issued in the office's business, Y is the customer) or Y bills its own customer (issued in Y's business). If the request fits both, ask which one.
- **Stop on a mismatch.** If the intended business isn't the connected one, make no change. Say which business is connected and that the user needs to connect SUMIT to the intended one, or use its connection if one is present. Then identify the business again before continuing.
- **Keep businesses apart.** The answer holds for later changes in the same business. Ask again when the user moves to another client or the target becomes unclear. Never reuse customer, document or payment IDs from one business in another.
- **Lookups don't need the question** unless the target is unclear, but name the business in the answer when the user has several.

## Customers and balances

- Use `accounting_customers_list` to look up a customer by name or a known exact email, phone, or registered company number. Name matching is partial and supplied filters are combined. Use `accounting_customers_get` with the returned internal `CustomerID` when the user needs more detail.
- Use `accounting_documents_getdebt` for a customer's settlement balance. The debit and credit document groups determine the result. Use the groups requested by the user or clarify the intended basis when it would materially affect the answer. Use `accounting_documents_getdebtreport` for balances across customers and resolve names only where needed.

## Documents and payments

- Use `accounting_documents_list` for a document search by type, printed number, or date. It excludes drafts by default and has no customer filter. For a customer-specific search, narrow the date or number range when possible, then match the returned `CustomerID`.
- Use `accounting_documents_getdetails` for line items and payment details. Supply the internal `DocumentID` when available, or the document type and printed number together. Use `accounting_documents_getpdf` when the user asks for the PDF and the operation is available. Share links or files only when the tools actually return them.
- Use `billing_payments_get` for a known payment ID and `billing_payments_list` for a date range. Inspect each payment's processing result before treating it as collected. Use the document settlement tools for outstanding balances.
- For customer and document lists, continue while `HasNextPage` is true when a complete result is needed, advancing `Paging.StartIndex` by the effective page size. For payment lists, advance the top-level `StartIndex` by 1000. Preserve the filters between pages. Label any partial result and avoid reporting a complete total from it.

## Operating profit

- Use `internalapi_accounting_profit_list` with the requested reference-date range and reporting period. Match `BudgetRecords` to `BudgetItems` by item ID. Report income, expenses, and the difference using SUMIT's categories. The report retains VAT and excludes drafts and cancelled documents.
- If `IsTruncated` is true, narrow the date range where practical or label the figures as incomplete. State the date range, grouping, and currency where known. Keep amounts in different currencies separate unless the user asks for a conversion and supplies or approves its basis.

## Changes to records

- Distinguish requests to prepare or review from requests to execute. Before creating, sending, or cancelling a document, recording an expense, or initiating a payment, settle the business (see "Which business") and resolve any ambiguity about the target, amount and currency, and recipient or side effects where applicable.
- Before the write call, show the user in one short line what will happen (the business it is done in, customer, document type, amount and currency, and any email it will send) and wait for their confirmation. Skip this only when the user's own message already states all of these and asks you to go ahead. For a user with one business, the business counts as stated. For a user with several, they must have named it, and it must match the connected one.
- Use OAuth for the company connection and keep credentials and raw card details out of chat. If a customer needs to enter card details, use a SUMIT-hosted payment page when available.
- Check both the tool result and the returned business status before reporting success. If a write times out or its result is unclear, look up the record or payment before any retry. Report what SUMIT confirmed and include the returned identifier when available.

## Skill updates and feedback

- If the user asks which version they have or whether there is an update, follow `references/self-update.md`. Don't check for updates on your own, and never download or install anything.
- After a task, look back at how it went. If it took trial and error, or you or the user found a way that this skill doesn't describe, ask yourself: *what, known up front, would have made this shorter or more accurate?* If the answer is general and would help other users, offer to submit it as suggested skill knowledge. Also offer a problem report when a tool failed twice or the user corrected you, and an improvement request when something isn't supported. Make at most one offer per conversation. If the user asks to report or suggest something, do it right away. Follow `references/feedback.md`.
