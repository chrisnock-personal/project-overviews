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
| **One call** | The same call step by step, from the first ring to the hang-up |
| **Phone systems** | Asterisk, FreePBX, FreeSWITCH and Cisco Unified CM files are recognised from their contents; any other CSV works once its columns are matched. Cisco fields follow Cisco's call record guide, and a missing end time is worked out from the start and length, and labelled as worked out |
| **Web page or command line** | The same analysis in both |
| **Take it with you** | A printable report, JSON, or [Open CDR](../open-cdr/README.md) records to load into [CallOwl](../callowl/README.md) |
| **Private** | No database, accounts or history, and no calls to other services |

---

## Four steps

1. **Add** a file of up to 10 MB, or paste the records.
2. **Match the columns**, if the format isn't known. CallMagpie fills in its best guesses and marks the ones to check.
3. **Confirm** the first few calls, the time zone and the settings.
4. **Read the result**, and click a call to follow it step by step.

![An unknown CSV: CallMagpie guesses the columns and marks two to check](images/02-match-columns.png)

![The report for a whole export: how calls ended, busy hours, waiting, who answered, and every call](images/03-report.png)

![One answered call, step by step from ringing to hang-up](images/04-call-step.png)

The column map for your own CSV can be downloaded and used again next time.

---

## It says when it doesn't know

A file is recognised only when its contents fully match a known format. Otherwise CallMagpie says what it saw and asks, instead of guessing. Estimates are labelled and missing data is named: if an export doesn't record when a person answered, the result says so. Outside numbers and callers' names can be hidden in a report before it is shared.

<img src="images/05-report-phone.png" width="300" alt="The report on a phone"> <img src="images/06-report-light.png" width="480" alt="The report in the light theme">

The screenshots use the made-up sample files that come with CallMagpie.

---

## How it runs

Python 3.10 or newer and nothing else, or one small container. The web page has no login, so it listens only on your own computer unless you choose otherwise. The browser holds the file and sends it for each step; the server reads it in memory and writes nothing to disk or to a log.

---

## Status

New in December 2026. The web page and the command line both work, and more phone systems are next. The tests compare every sample file with known answers and check the Open CDR output against the standard's schema. The samples are made up. The web page takes files up to 10 MB; the command line has no limit, and read a 31 MB file with 218,100 calls in 24 seconds, using 1.5 GB of memory.
