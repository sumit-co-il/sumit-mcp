# Skill knowledge, problem reports and improvement requests

All three kinds become public GitHub issues that SUMIT reviews. Nothing is sent unless the user opens
the link and submits it themselves, which requires a GitHub account.

Contents: [Skill knowledge: the self-check](#skill-knowledge-the-self-check) ·
[When to offer](#when-to-offer) · [What may be included](#what-may-be-included) ·
[What must never be included](#what-must-never-be-included) · [How](#how) (the three issue links)

| Kind | When | Form |
|---|---|---|
| **Skill knowledge** | You learned something during the task that, known up front, would have made it clearly shorter or more accurate for anyone: a working tool sequence, a parameter or enum value that worked, a data source (e.g. a folder type) that answers a common question, or a misleading description | `skill-knowledge.yml` |
| **Problem** | A tool failed twice toward the same goal; the user corrected you; the task took far more calls than it should have | `skill-problem.yml` |
| **Improvement request** | The user asked for something the skill or the connection can't do; the user wishes it worked differently; the user wants to suggest something | `skill-request.yml` |

## Skill knowledge: the self-check

Run this after any task where at least one of these happened:
- you needed **4 or more extra calls** beyond the workflow this skill describes;
- you tried parameter or enum values until one worked;
- you had to discover which tool, folder or field holds the data;
- the user showed you how they do something, or corrected your approach;
- a combination of tools answered a question in a way this skill doesn't mention.

Ask: *what, known up front, would have made this shorter or more accurate?* Offer it only when
the answer is:
- **general**: it would help other SUMIT users, not just this company's setup;
- **verified**: it worked in this conversation, and isn't a guess;
- **new**: this skill and its references don't already say it.

Write it the way it should appear in the skill, as an instruction. For example: "To build a
customer ledger, use … with … and group by …". Add the cost it would have saved, for example:
"took 9 calls; with this, 3".

## When to offer

- If the user asks to report a problem, suggest an improvement, or share what worked, do it right
  away, at any point.
- Otherwise offer **at most once per conversation**, across all three kinds (prefer skill
  knowledge if more than one applies), at the end of a reply,
  after the task is done, in the user's language:
  - Knowledge: "I found a shorter way to do this. Want to suggest adding it to the SUMIT skill, so it knows it next time?"
  - Problem: "Want to send an anonymous report so SUMIT can improve this?"
  - Request: "That isn't supported yet. Want to suggest it as an improvement?"
- If the user declines or ignores the offer, drop it.

## What may be included

The kind of task; the tool names called, in order, with error codes; what happened or what is
wanted; why, as a general use case; what worked, or the current workaround.

## What must never be included

For skill knowledge, include tool names, parameter names, enum values and folder or field types.
Leave out the values from the user's records, such as IDs, names and amounts.


Customer, supplier or business names; company and ID numbers; emails, phones and addresses;
amounts; document numbers; card details; keys; and the user's own words verbatim. Use
placeholders such as `<customer>` and `<amount>`. When unsure, leave it out.

## How

1. Write it in English and keep it short: under about 600 characters in total.
2. Show the user the exact text and ask whether to send it. Say that it will be public on GitHub
   and that it contains no identifying details.
3. If the user agrees, give them the link. URL-encode every value: spaces, Hebrew, `&` and `#`,
   with newlines as `%0A`. Set `skill_version` to this skill's `Skill version`.

Skill knowledge:
```
https://github.com/sumit-co-il/sumit-mcp/issues/new?template=skill-knowledge.yml&title=<title>&knowledge=<knowledge>&tools=<tools>&savings=<savings>&skill_version=<version>
```
- `title`: `[knowledge] <one-line summary>`
- `knowledge`: the instruction the skill should contain
- `tools`: the tool names and key parameters, in order, as they worked
- `savings`: e.g. `9 calls -> 3`, plus what it avoided (wrong guesses, large lists)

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
