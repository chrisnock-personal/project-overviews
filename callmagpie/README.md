# CallMagpie

**A one-shot call record analyser: give it one call or a whole export from a phone system, and read what happened. Nothing is kept.**

![The CallMagpie start page: drop a call records file or paste rows](images/01-start.png)

Phone systems can export their call records, but the files are hard to read. One call can be spread over several rows, the columns differ from system to system, and "answered" may only mean that a menu picked up. CallMagpie puts the rows back together into calls, says how each one ended, and shows its working.

---

## At a glance

| | |
|---|---|
| **Many calls** | A report on the whole export: how calls ended, and when they came in |
| **Where the trouble is** | Inbound calls split by number dialled, queue and trunk (the line the call came in on), where the export names them: calls, not answered, typical wait and sound quality |
| **Missed calls** | Callers with no later call, and missed calls in and out of your opening hours |
| **Two periods** | What changed in missed calls, answer rate, waits and sound score |
| **One call** | The same call step by step, from the first ring to the hang-up |
| **Phone systems** | Asterisk, FreePBX, FreeSWITCH and Cisco Unified CM files are recognised from their contents; any other CSV works once its columns are matched. Cisco fields follow Cisco's call record guide, and a missing end time is worked out from the start and length, and labelled as worked out |
| **More systems** | Readers for Microsoft Teams, Zoom Phone, Webex Calling, Genesys Cloud and Avaya Aura records, tested against made-up samples built from vendor documentation, not yet against real exports; Zoom Meetings can be summarised from the command line |
| **Web page or command line** | The same analysis in both |
| **Take it with you** | A printable report, JSON, or [Open CDR](../open-cdr/README.md) records to load into [CallOwl](../callowl/README.md) |
| **Private** | No database, accounts or history, and no calls to other services |

---

## Four steps

1. **Add** a file of up to 10 MB, or paste the records.
2. **Match the columns**, if the format isn't known. CallMagpie fills in its best guesses and marks the ones to check.
3. **Confirm** the first few calls, the time zone and the settings.
4. **Read the result**, and click a call to follow it step by step.

All names and numbers shown are made up.

**Match the columns** of an unknown file. The guesses to check are marked.

![Matching the columns of an unknown CSV](images/02-match-columns.png)

**The report** for a whole export.

![The report: how calls ended, busy hours and missed calls in and out of hours](images/03-report.png)

**One call**, step by step.

![One call where the caller gave up waiting](images/04-call-step.png)

**Missed calls in and out of opening hours.**

![Missed calls split into in hours and out of hours](images/05-opening-hours.png)

**Missed callers with no later call.**

![List of callers who were missed and never called back, with CSV export](images/06-missed-callers.png)

**Two periods compared.**

![What changed between two periods: missed calls, answer rate, waits and sound score](images/07-compare.png)

**On a phone.**

<img src="images/08-report-phone.png" width="300" alt="The report on a phone">

**The dark theme.**

<img src="images/09-report-dark.png" width="420" alt="The report in the dark theme"> <img src="images/10-compare-dark.png" width="420" alt="Comparing two periods in the dark theme">

---

## How it runs

Python 3.10 or newer and nothing else, or one small container. The web page has no login, so it listens only on your own computer unless you choose otherwise. The browser holds the file and sends it for each step; the server reads it in memory and writes nothing to disk or to a log.

---

## Status

New in December 2026. The web page and the command line both work, and more phone systems are next. The tests compare every sample file with known answers and check the Open CDR output against the standard's schema. The samples are made up. The web page takes files up to 10 MB; the command line has no limit, and read a 31 MB file with 218,100 calls in 24 seconds, using 1.5 GB of memory.
