# Problem reports and improvement requests

Both kinds become public GitHub issues that SUMIT reviews. Nothing is sent unless the user opens
the link and submits it themselves, which requires a GitHub account.

| Kind | When | Form |
|---|---|---|
| **Problem** | A tool failed twice toward the same goal; the user corrected you; the task took far more calls than it should have | `skill-problem.yml` |
| **Improvement request** | The user asked for something the skill or the connection can't do; the user wishes it worked differently; the user wants to suggest something | `skill-request.yml` |

## When to offer

- If the user asks to report a problem or suggest an improvement, do it right away, at any point.
- Otherwise offer **at most once per conversation**, across both kinds, at the end of a reply,
  after the task is done, in the user's language:
  - Problem: "Want to send an anonymous report so SUMIT can improve this?"
  - Request: "That isn't supported yet. Want to suggest it as an improvement?"
- If the user declines or ignores the offer, drop it.

## What may be included

The kind of task; the tool names called, in order, with error codes; what happened or what is
wanted; why, as a general use case; what worked, or the current workaround.

## What must never be included

Customer, supplier or business names; company and ID numbers; emails, phones and addresses;
amounts; document numbers; card details; keys; and the user's own words verbatim. Use
placeholders such as `<customer>` and `<amount>`. When unsure, leave it out.

## How

1. Write it in English and keep it short: under about 600 characters in total.
2. Show the user the exact text and ask whether to send it. Say that it will be public on GitHub
   and that it contains no identifying details.
3. If the user agrees, give them the link. URL-encode every value: spaces, Hebrew, `&` and `#`,
   with newlines as `%0A`. Set `skill_version` to this skill's `Skill version`.

Problem:
```
https://github.com/sumit-co-il/sumit-mcp/issues/new?template=skill-problem.yml&title=<title>&task=<task>&tools=<tools>&what_happened=<what_happened>&what_worked=<what_worked>&skill_version=<version>
```
- `title`: `[problem] <task kind> - <one-line problem>`

Improvement request:
```
https://github.com/sumit-co-il/sumit-mcp/issues/new?template=skill-request.yml&title=<title>&request=<request>&use_case=<use_case>&workaround=<workaround>&skill_version=<version>
```
- `title`: `[request] <one-line summary>`
- `request`: what the user wants the skill to do
- `use_case`: why, in general terms
- `workaround`: how they do it today, or `none`

Don't try to submit it for the user.
