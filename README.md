# SUMIT

Look up invoices, receipts, and payment activity from your connected SUMIT
organization, directly from a conversation with Claude. סאמיט – חשבוניות,
קבלות ותשלומים.

## What it does

- Find accounting documents (invoices, invoice-receipts, receipts, supplier
  expense receipts) by type, printed number, or date range, and open a
  document to see its line items and totals.
- Summarize successful and failed payments for a date range.
- Look up customers and check balances and outstanding debt.
- Review operating profit by period.

The tools available to you depend on the modules enabled in your SUMIT
account and on the permissions granted to the connection. Claude explains
when something is unavailable instead of guessing.

## Use it

1. Add the plugin, then connect the **SUMIT** connector from the plugin's
   Connectors tab and sign in with your SUMIT account through OAuth.
2. Ask in plain language, in English or Hebrew, for example:
   - "List last month's invoices from SUMIT."
   - "Open tax invoice number 1001 and tell me what was billed."
   - "Summarize successful and failed SUMIT payments from last week."
   - "Show this month's expense receipts."

The connected organization is the access boundary: Claude only sees records
of the organization you connected.

## Updates and feedback

- **Updates.** Once per conversation, the skill checks `latest.json` in this repository and, if
  a newer version exists, offers to update. It installs only after you agree. Plugins installed
  from an app directory update through that directory.
- **Learning from use.** When a task took trial and error, or a shorter route turned up, Claude
  may offer to suggest that knowledge to the skill. Reviewed suggestions are added to
  `references/recipes.md`, so the next user gets the short route from the start.
- **Problems and ideas.** When something fails or isn't supported, Claude may offer to send an
  anonymous problem report or improvement request. It makes at most one offer per conversation,
  across all three kinds. You can also just say "I have a
  suggestion for the SUMIT skill". Reports become public issues in this repository, with no
  names, amounts or ID numbers, and only after you submit them yourself.
  [Suggest skill knowledge](https://github.com/sumit-co-il/sumit-mcp/issues/new?template=skill-knowledge.yml) ·
  [Report a problem](https://github.com/sumit-co-il/sumit-mcp/issues/new?template=skill-problem.yml) ·
  [Suggest an improvement](https://github.com/sumit-co-il/sumit-mcp/issues/new?template=skill-request.yml)

## Data

The plugin stores nothing. Its only code is an optional script the skill can run, with your
approval, to update itself from this repository. When you ask a
question, Claude sends the filters and identifiers needed for the lookup
(such as date ranges, document numbers, or customer names) to the SUMIT MCP
server at `api.sumit.co.il`, and receives the matching records from your
SUMIT organization. Credentials are handled through OAuth and are never
entered in chat. The update check reads `latest.json` from GitHub and sends no SUMIT data.

## Support

- Website: https://www.sumit.co.il/
- Support: https://www.sumit.co.il/contact
- Privacy policy: https://help.sumit.co.il/he/articles/10340817-%D7%9E%D7%93%D7%99%D7%A0%D7%99%D7%95%D7%AA-%D7%A4%D7%A8%D7%98%D7%99%D7%95%D7%AA
- Terms of service: https://help.sumit.co.il/he/articles/10340800-%D7%AA%D7%A0%D7%90%D7%99-%D7%A9%D7%99%D7%9E%D7%95%D7%A9

## License

MIT. See `LICENSE`.
