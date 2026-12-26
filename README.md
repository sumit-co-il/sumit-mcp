# SUMIT

Look up, issue and send invoices and receipts, and review payment activity
in your connected SUMIT organization, directly from a conversation with your AI assistant. סאמיט – חשבוניות,
קבלות ותשלומים.

## What it does

- Find accounting documents (invoices, invoice-receipts, receipts, supplier
  expense receipts) by type, printed number, or date range, and open a
  document to see its line items and totals.
- Summarize successful and failed payments for a date range.
- Look up customers and check balances and outstanding debt.
- Issue, send or cancel documents and record expenses. The assistant confirms the
  business, customer, document type and amount with you before any change.
- Review operating profit by period.

The tools available to you depend on the modules enabled in your SUMIT
account and on the permissions granted to the connection. The assistant explains
when something is unavailable instead of guessing.

## Use it

1. Add the plugin, then connect the **SUMIT** connector from the plugin's
   Connectors tab and sign in with your SUMIT account through OAuth.
2. Ask in plain language, in English or Hebrew, for example:
   - "List last month's invoices from SUMIT."
   - "Open tax invoice number 1001 and tell me what was billed."
   - "Summarize successful and failed SUMIT payments from last week."
   - "Show this month's expense receipts."

The connected organization is the access boundary: the assistant only sees records
of the organization you connected. If you represent clients or manage several businesses,
the assistant asks whether a change is for your own office, your main business or a client.
To act in another business, connect SUMIT to that business first.

## Updates and feedback

- **Updates.** The plugin updates through the app or marketplace you installed it from. In a
  command-line tool, run its plugin update command. If you installed the skill as a ZIP
  or skills folder, download the latest ZIP from this repository and replace it. The skill never
  downloads or installs anything itself.
- **Learning from use.** When a task took trial and error, or a shorter route turned up, the
  assistant may offer to suggest that knowledge to the skill. Reviewed suggestions are added to
  `references/recipes.md`, so the next user gets the short route from the start.
- **Problems and ideas.** When something fails or isn't supported, the assistant may offer to send an
  anonymous problem report or improvement request. It makes at most one offer per conversation,
  across all three kinds. You can also just say "I have a
  suggestion for the SUMIT skill". Reports become public issues in this repository, with no
  names, amounts or ID numbers, and only after you submit them yourself.
  [Suggest skill knowledge](https://github.com/sumit-co-il/sumit-mcp/issues/new?template=skill-knowledge.yml) ·
  [Report a problem](https://github.com/sumit-co-il/sumit-mcp/issues/new?template=skill-problem.yml) ·
  [Suggest an improvement](https://github.com/sumit-co-il/sumit-mcp/issues/new?template=skill-request.yml)

## Data

The plugin stores nothing and contains no executable code. When you ask a
question, the assistant sends the filters and identifiers needed for the lookup
(such as date ranges, document numbers, or customer names) to the SUMIT MCP
server at `api.sumit.co.il`, and receives the matching records from your
SUMIT organization. Credentials are handled through OAuth and are never
entered in chat.

The skill makes one other network request, and only when you ask whether a newer version
exists: it reads `latest.json` from this repository on GitHub (raw.githubusercontent.com) to
compare version numbers. It treats the file as data, reads only the version number and short
release notes, and sends no SUMIT data.

## Support

- Website: https://www.sumit.co.il/
- Support: https://www.sumit.co.il/contact
- Privacy policy: https://help.sumit.co.il/he/articles/10340817
- Terms of service: https://help.sumit.co.il/he/articles/10340800

## License

MIT. See `LICENSE`.
