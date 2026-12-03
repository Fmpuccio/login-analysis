# Findings and Interpretation

**Course/NetID:** [fill in, e.g. "ACC 625, jsmith22"]

This file is entirely yours — `bot.py` never reads or writes it. `FACTS.md`, the CSVs, and the charts are the computed half of this lab; this file is the judgment half. Replace every bracketed placeholder below with your actual answer. A few sentences per item is normally enough.

## Part 2 — Logins by day of week

[Does the day-of-week pattern make sense? Does the chart make anything easier to see than the numbers alone?]

## Part 3 — The failure-rate list

[What did you notice at the very top of the username failure-rate ranking, and why is it suspicious?]

**Post-termination logins:** [A sentence or two describing what you found.]

**Inactive accounts (30+ days, not terminated):** [A sentence or two describing what you found.]

**Non-employee logins:** [A sentence or two describing what you found.]

## Part 4 — Who deleted the records

Your candidate and one-sentence reasoning:

**ECarluccio12.** ECarluccio12 appears directly next to 11 of the 810 log rows that border the 418 gaps in `LogEntry`, about 7.4 times what their share of overall login activity (0.18%) would predict and the highest ratio among the 36 users with enough neighbor rows to rank reliably. These rows are spread across 7 of the 13 dates on which gaps occur (May 28 – Aug 9, 2022), during which the account was continuously active, so the pattern is hard to attribute to chance or to one coincidental session, though it remains circumstantial because the log records logins, not deletions.

Additional test before concluding: confirm whether ECarluccio12 had write or delete rights on the authentication log table during May–August 2022, and review the database's own change history (audit trail or transaction log) for deletions made under that account on the 13 gap dates. If they had no delete rights, the pattern points to coincidence or to someone else using their credentials; if the change history shows deletions under their account, the circumstantial case becomes direct evidence.

The agent's take:
- Agent's answer: [paste it]
- Do you agree? [yes/no, and why or why not]

## Part 5 — Holidays

Your baseline/expectation and what the bot found:

[What did you expect, and what did the bot compute?]

The agent's take:
- Agent's answer: [paste it]
- Do you agree? [yes/no, and why or why not]

## Part 6 — Travel distance

Your threshold and what the bot flagged:

[What threshold or rule did you use, and how many pairs did it flag?]

The agent's take:
- Agent's answer: [paste it]
- Do you agree? [yes/no, and why or why not]

## Part 7 — What we found on our own

[What did you look for? What (if anything) did you find? Do you think it's worth escalating? What's one additional check that would help you decide?]
