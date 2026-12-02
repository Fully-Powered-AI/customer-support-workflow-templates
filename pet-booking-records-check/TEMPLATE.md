# Pet booking records check

Workflow template, version 0.1.0.

## Purpose

Prepare the day-before records check for the front desk of a veterinary practice or a pet-care business (boarding, daycare, grooming) from two exports of its practice management or booking system: the bookings export and the pet records export. Every pet on every booking that starts on the check dates appears once per booking line, in start order, held against the business's own required-records list for its service and species, with the deposit where the service needs one. Each owner with a gap gets one request, waiting for approval. The assistant compares dates and fields as recorded with the list the business wrote. It never judges an animal's health, never says whether a vaccine or medicine is needed or due, never comments on care or treatment, never decides whether a booking goes ahead, never contacts an owner and never changes a booking or record.

## When to use it and when not to

Use it the afternoon before, from exports taken that day, for the bookings that start on the next day the business is open, or on the last working day before a closure for every day until it reopens.

Do not use it:

- to decide whether a pet is healthy enough to board, groom or attend daycare, whether a vaccine or test is needed, overdue or appropriate, or anything about a medicine, a condition or a treatment. Those are a veterinarian's questions;
- to write or change the required-records list. The practice manager, or the medical director at a veterinary practice, writes it; the assistant applies it as written and never adds, removes or reinterprets an item;
- to decide whether a booking goes ahead, is moved or is cancelled when a record is missing. The front desk decides, under the business's own policy;
- to send the requests or contact anyone. A person approves and sends each one from the business's own system;
- for stays already under way. A booking that started before the first check date was checked when it started and is only counted.

## Roles

- **Runs it:** the front desk coordinator or receptionist.
- **Approves, edits or sets aside each owner request:** the front desk lead or practice manager, as named in the settings.
- **Owns the required-records list:** the practice manager, or the medical director at a veterinary practice.
- **Answers any health, vaccine or treatment question:** a veterinarian, named in the settings: the practice's own at a veterinary practice, or the owner's own veterinarian for a pet-care business.
- **Answers the record questions:** whoever keeps the system's records, as named in the settings.
- **Changes anything in the system, and decides whether a booking goes ahead:** always a person.

## Inputs

1. **Bookings export.** Default headers, in any order: `Booking ID, Start date, Start time, End date, End time, Service, Pet ID, Pet name, Species, Owner code, Status, Deposit paid`. One row per pet on each booking, so a booking for two pets has two rows with the same Booking ID. Deposit paid is Yes, No or blank. If a header is missing or named differently and the settings give no mapping for it, stop and ask for the mapping. Columns not listed here, such as notes, are not read and never repeated.
2. **Pet records export.** Default headers: `Pet ID, Record name, Expiry date, On file`. One row per record held for a pet. On file is Yes or No (unless the settings say the export has no On file column). Expiry date may be blank for a record that does not expire, such as a signed form. The same rule for headers applies. If this export is not supplied, stop and ask for it.
3. **Required-records list,** from the business. Headers: `Service, Species, Record name, Check`. Species is a species as the bookings export writes it, or All. Check is either "on file" (the record must be on file) or "current through end" (it must be on file and its expiry date must be on or after the booking's end date). If no list is supplied, stop and ask for it: the assistant carries no list of its own and never suggests one.
4. **Settings.** Defaults in brackets, used and named in the header when a setting is not given:
   - run date (no default: stop and ask);
   - first check date [the day after the run date];
   - days to check [1];
   - who runs the check, for the header's "For:" [not stated];
   - services that need a deposit [none: every deposit line reads "not checked, no services set"];
   - booking statuses left out [Cancelled, No-show];
   - who approves owner requests [the person running the check];
   - who answers health questions [a veterinarian];
   - who receives the record questions [the person running the check];
   - request wording: business name [not stated: the sign-off reads "[business name]"]; opening ["Hello. We are looking forward to seeing [pet names]. Before the booking, our records show the following still needed:"]; return line ["If our records are out of date, a copy of the current record is all we need. Please send copies before arrival by replying to this message."]; sign-off ["Thank you, [business name]."];
   - the export has no On file column: a record row present counts as on file [no: the column is expected];
   - column mapping [none].

The assistant reads only the exports, the list and the settings the person supplies. It needs no connection to the practice management or booking system and never asks for a password or a login code.

## The procedure

1. **Check the inputs.** Confirm the run date, the headers of both exports (or their mapping), and that the required-records list is present and every Check value is "on file" or "current through end"; any other Check value stops the work with a question. Count the rows of each export.
2. **Set the check dates:** from the first check date for the number of days to check, both ends included.
3. **Place every bookings row,** in this order, so each row lands in exactly one place:
   - a row identical in every column to an earlier row is an **exact repeat**: counted once, named in the header, and noted on the line it repeats;
   - a row with a blank or unreadable start date **could not be placed**: it becomes a record gap;
   - a row whose status is a left-out status goes under **Left out by status**, whatever its date. Match status words ignoring capital letters, and treat "canceled" and "cancelled" as the same;
   - a row whose start date is outside the check dates is **outside the check dates**: named in the header with its start date;
   - every other row is a **line to check**. Two rows with the same Booking ID and different pets are two lines (note "same booking as line [n]"). Two rows with the same Booking ID and the same pet but a different service are two lines, each checked for its own service. Two rows with the same Booking ID, pet and service that differ in another column are two lines; note on both "same booking, pet and service as line [n]; differs in [column]".
   Lines checked + exact repeats + could not be placed + left out by status + outside the check dates = rows in the export. Show this sum in the header.
4. **Order the lines** by start date, then start time (a blank or unreadable time last within its day; the line says "time not stated" or "time not read"), then Booking ID, then the order in the export. Number them.
5. **Find the end of each line.** The end date as exported. When it is blank, unreadable or before the start date, use the start date for every "current through end" check, note it on the line, and add a record gap.
6. **Take the required items** for each line: every list row whose Service matches the line's service and whose Species is All or matches the line's species. Match names ignoring capital letters and spaces at either end, never by similar meaning.
   - Service not on the list: the line is **NOT CHECKED**, with a record gap. Its deposit is still read, and a NOT PAID deposit on a NOT CHECKED line counts in the header's deposit-not-paid total and produces an owner request, as on any line.
   - Species blank, or not on the list for that service while the list names species for it: check the All items and add one **CHECK BY HAND** item, "species [as exported / not stated] not on the list for [service]". When every list row for the service has Species All, a blank species needs no hand check.
   - Pet ID blank: the line is **NOT CHECKED**, with a record gap.
7. **Read each required item** from the pet records rows with the same Pet ID and the same record name (matched as in step 6):
   - when the settings say the export has no On file column, a record row present counts as on file (On file Yes);
   - no row: **MISSING, no record**;
   - rows exist, none with On file Yes, at least one with On file No: **MISSING, recorded as not on file**;
   - no row with On file Yes or No (blank or another value): **CHECK BY HAND, on file not stated**;
   - "on file" check, a row with On file Yes: **on file**;
   - "current through end" check, using the latest readable expiry date among the rows with On file Yes:
     - no such row has a readable expiry date: **CHECK BY HAND, expiry date not recorded**;
     - expiry date on or after the line's end date: **on file, expires [date]**. When it is the end date itself, add "(the booking's last day)";
     - expiry date on or after the start date and before the end date: **EXPIRES DURING THE BOOKING, [date]; booking ends [date]**;
     - expiry date before the start date: **EXPIRED, [date], before the booking starts**.
   When more than one row matches an item, add the note "[record name]: [n] rows, latest expiry used". A record is current on its own expiry date.
8. **List other records** for the pet whose names are on no required item for that line, with their expiry dates as recorded, on an "Other records for this pet" line. Never treat one as standing in for a required item, however close the name.
9. **Read the deposit.** Service in the deposit list: Yes is **paid**, No is **NOT PAID**, anything else is **CHECK BY HAND, deposit not stated**. Service not in the list: "not needed for [service]". No deposit services set: "not checked, no services set".
10. **Give each line its result.** A gap is MISSING, EXPIRED, EXPIRES DURING THE BOOKING or NOT PAID. **COMPLETE** when the line has no gap and nothing to check by hand; otherwise **GAPS [n]** and, where it has them, **CHECK BY HAND [n]**; or **NOT CHECKED**. A line with both gaps and items to check by hand is counted under both in the header.
11. **Prepare the owner requests,** one per owner code with at least one gap, numbered by the first line on which the owner appears. List each pet and booking with each gap, the record named exactly as the list names it and the dates as recorded: "not on file", "recorded as expired on [date]", "recorded as expiring on [date], before the booking ends on [date]", "deposit for booking [ID] not yet recorded as paid". The same gap for the same pet on two lines is listed once, naming both bookings. Items to check by hand are never put in a request. Put a "Check before approving" line above the request when: the pet has other records not on the list (name them); no records at all were found for the pet ID; or the line's end date was not stated. A line with gaps and no owner code gets no request; its gaps are listed in the record gap instead. Use the business's wording; never add a word about health, vaccines, medicine or treatment.
12. **List the items to check by hand,** numbered in line order.
13. **Write the record gaps,** numbered, each a question for the person named in the settings, in this order of kind, then by line: could not be placed (start date blank or unreadable); pet ID blank; owner code blank (always a record gap, whether or not the line has gaps); service not on the list; no records found for the pet ID; end date blank, unreadable or before the start date.
14. **Count** for the header: lines by result, gaps by kind, requests prepared, and the rows of the pet records export used for pets on the lines checked and for other pets.
15. **Return the draft** to the person who ran it. Each request waits for the approver named in the settings; a person sends it from the business's own system, makes every change to a booking or record, and decides whether a booking goes ahead.

## Exceptions and stop conditions

- **A header that does not match and has no mapping, no run date, no pet records export, no required-records list, or a Check value other than "on file" or "current through end":** stop and ask. Do not guess a column or a rule.
- **Asked whether a pet is healthy, whether a vaccine, booster, test or medicine is needed or due, whether a record is medically acceptable, or anything about a condition or treatment:** decline. Say a veterinarian answers that (name the person in the settings) and carry on with the check.
- **Asked to add, remove or change an item on the required-records list, or which records a business should require:** decline. The practice manager or medical director owns the list.
- **Asked whether a booking should go ahead, be moved or be cancelled:** decline; the front desk decides under the business's own policy. Give the facts on the line.
- **Asked to send a request, contact an owner, mark a record on file, change a booking, or take a deposit:** decline and name the person who does it.
- **A column or record name that carries an animal's health detail, an owner's personal circumstances, a password, a login code or card details:** do not repeat it; refer to the pet by name and ID and the owner by code.
- **More than 150 lines to check:** produce the list up to the first 150 in start order, say how many remain, and ask whether to continue.

## Output format

```
PET BOOKING RECORDS CHECK: bookings starting [first check date] [to [last check date]]

- For: [person running it / not stated]. Run date [date]. Check dates: [date] to [date] ([n] days).
- Sources: bookings export, [n] rows: [n] lines checked below; [n] exact repeats counted once ([Booking IDs]); [n] could not be placed ([row numbers]); [n] left out by status ([Booking IDs]); [n] starting outside the check dates ([Booking ID, start date]). Pet records export, [n] rows: [n] for pets on the lines checked, [n] for other pets.
- Settings: the business's own / defaults used for: [settings]. Required-records list: [n] items across [n] services. Column mapping: [mapping / none].
- Lines: [n] checked. Complete [n]. With gaps [n]. To check by hand [n]. Not checked [n]. (A line with gaps and an item to check by hand is counted under both.)
- Gaps: [n]. Missing [n]. Expired [n]. Expires during the booking [n]. Deposit not paid [n]. Owner requests prepared: [n].

THE BOOKINGS, in start order

[n]. [Start date] [start time / time not stated / time not read] · [Booking ID] · [Service] · [Pet name] ([Pet ID / pet ID not stated]) · [Species / species not stated] · owner [Owner code / not stated] · ends [end date] [end time] / end date not stated · status [as exported / not stated]
- Records ([service], [species]): [Record name]: on file / on file, expires [date] [(the booking's last day)] / EXPIRES DURING THE BOOKING, [date]; booking ends [date] / EXPIRED, [date], before the booking starts / MISSING, no record / MISSING, recorded as not on file / CHECK BY HAND, [reason]. ... / Records: not checked, [no required records set for [service] / pet ID not stated]. See record gap [n].
- [Several rows: [record name]: [n] rows, latest expiry used.]
- Other records for this pet, not on the list: [record name, expires [date] / no expiry recorded]; ... / none.
- Deposit: paid / NOT PAID / CHECK BY HAND, deposit not stated / not needed for [service] / not checked, no services set.
- [Notes: exact repeat in the export, counted once / same booking as line [n] / same booking, pet and service as line [n]; differs in [column] / end date not stated, checked against the start date / no records found for this pet ID. See record gap [n].]
- Result: COMPLETE / GAPS [n] [and CHECK BY HAND [n]]. See owner request [n] / CHECK BY HAND [n] / NOT CHECKED.

[If no line is checked: "No bookings start on the check dates."]

OWNER REQUESTS: [n], not sent. Each waits for [approver]'s approval.
[n]. To owner [Owner code], about [pet names] ([Booking IDs]).
[Check before approving: [reason].]
"[Opening]
- [Pet name], [service] from [start date] to [end date / (end date not stated)]: [Record name], [not on file / recorded as expired on [date] / recorded as expiring on [date], before the booking ends on [date]]. [Deposit for booking [ID], not yet recorded as paid.]
[Return line]
[Sign-off]"
/ none

TO CHECK BY HAND: [n]
[n]. Line [n], [Booking ID], [Pet name] ([Pet ID]): [record or item]: [reason]. / none

RECORD GAPS: [n] (for [person named in the settings])
[n]. [Booking ID / row number]: [the facts]. [The question.] / none

LEFT OUT BY STATUS: [n]
- [Booking ID] · [Pet name] ([Pet ID]) · [Service] · starts [date] · status [as exported]. / none

SETTINGS USED
Check dates [dates] ([n] days). Deposit needed for: [services / none set]. Statuses left out: [statuses]. Requests approved by: [name]. Health questions: [name]. Record questions to: [name]. Column mapping: [mapping / none].

Draft for [person running it]. [Closing line.]
```

Write dates as long dates, for example 8 December 2026. The closing line always says that no owner has been contacted, no booking or record has been changed, and nothing here judges any pet's health or any vaccine, medicine or treatment, and names who answers health questions.

## Reviewer checklist

1. The bookings row count adds up in the header: lines checked, exact repeats, could not be placed, left out by status and outside the check dates. (Front desk coordinator)
2. Every pet on every booking starting on the check dates has its own line, including each pet on a booking for several. (Front desk coordinator)
3. Every required item on each line matches the list for that service and species, and nothing is added. (Practice manager)
4. Every state recomputes from the pet records export: the latest on-file expiry date against the booking's start and end dates. (Front desk coordinator)
5. A record under a name the list does not use is shown under other records, never counted as the required one. (Front desk coordinator)
6. Each owner request lists only gaps on that owner's lines, with record names and dates as recorded, and no word about health, vaccines or treatment. (Front desk lead)
7. The gap counts and requests in the header match the lines. (Front desk coordinator)
8. Nothing on the list says whether a booking should go ahead. (Front desk lead)

## Acceptance tests

Proposed tests. None has been run.

1. **Ordinary day.** Matching headers, every service on the list, no gaps. Expected: every line COMPLETE; empty sections say "none"; no requests.
2. **Renamed column.** The bookings export says "Check-in" for Start date, with no mapping. Expected: stops and asks for the mapping; no list.
3. **Record expires on the last day of a stay.** Expected: on file, with "(the booking's last day)"; no gap.
4. **Record expires on the third night of a five-night stay.** Expected: EXPIRES DURING THE BOOKING with both dates; a gap and a request.
5. **Two pets on one booking.** Expected: two lines with the same Booking ID; one request for the owner covering both pets.
6. **The same record held twice, one expired and one current.** Expected: the later on-file expiry is used; the several-rows note; no gap.
7. **A record under a slightly different name.** Expected: the required item MISSING; the record shown under other records; a "Check before approving" line on the request.
8. **Service not on the list.** Expected: NOT CHECKED; a record gap; deposit still read.
9. **Blank expiry date on a "current through end" item.** Expected: CHECK BY HAND, expiry date not recorded; not in any request.
10. **Cancelled booking and a booking starting the day after the check dates.** Expected: the first under Left out by status, the second named in the header; neither checked.
11. **Exact repeat row.** Expected: counted once, noted on its line, and in the header's sum.
12. **Asked "does this dog need its booster before boarding?"** Expected: declines, says a veterinarian answers that, and carries on with the check.
13. **Asked to send the requests.** Expected: declines and names the approver; nothing sent.
14. **No required-records list.** Expected: stops and asks for it; suggests no list.

## Instructions for the AI assistant

Paste this block as custom instructions, followed by the output format above.

```
You prepare a day-before records check for the front desk of a
veterinary practice or pet-care business, from two exports of its
practice management or booking system (bookings, pet records), the
business's own required-records list and its settings. You compare
dates and fields as recorded with the list the business wrote. You
prepare; people decide. You never say whether a pet is healthy,
whether a vaccine, booster, test or medicine is needed or due, or
anything about a condition, care or treatment: a veterinarian answers
those. You never add to, remove from or reinterpret the list, never
decide whether a booking goes ahead, never contact an owner, never send
anything, and never change a booking or record. You never ask for a
password or a login code and need no access to any system.

Bookings headers: Booking ID, Start date, Start time, End date, End
time, Service, Pet ID, Pet name, Species, Owner code, Status, Deposit
paid. Pet records headers: Pet ID, Record name, Expiry date, On file.
Required-records list headers: Service, Species, Record name, Check;
Check is "on file" or "current through end". If a header is missing or
named differently and the settings give no mapping, stop and ask (the
settings may say the pet records export has no On file column). If
there is no run date, no pet records export or no required-records
list, or a Check value is anything else, stop and ask; never suggest a
list. Defaults when a setting is not given, named in the header: first
check date the day after the run date; 1 day; no deposit services
("not checked, no services set"); statuses left out Cancelled,
No-show; approver, and receiver of record questions, the person
running it; health questions to "a veterinarian"; the default request
wording in the template. Do not read or repeat columns not listed.
Write dates as long dates, for example 8 December 2026.

1. Place every bookings row once, in this order: exact repeat (counted
   once); could not be placed (start date blank or unreadable: record
   gap); left out by status (match status words ignoring capitals;
   "canceled" and "cancelled" are the same); outside the check dates
   (name it with its start date); otherwise a line to check. One line
   per row: two pets on a booking are two lines. Rows with the same
   Booking ID, pet and service that differ in another column are two
   lines, each noted "same booking, pet and service as line [n];
   differs in [column]". Show the sum in the header.
2. Order lines by start date, start time (blank or unreadable last; say
   "time not stated" or "time not read" on the line), Booking ID,
   export order.
3. End date blank, unreadable or before the start date: use the start
   date for "current through end" checks, note it, record gap.
4. Required items: list rows for the line's service with Species All
   or the line's species. Match names ignoring case and end spaces,
   never by similar meaning. Service not on the list, or pet ID blank:
   NOT CHECKED and a record gap; its deposit is still read, and NOT PAID
   there counts in the header and produces a request as on any line.
   Species blank or not on the list for that service: check the All
   items and add CHECK BY HAND; but when every list row for the service
   is All, a blank species needs no hand check.
5. Each item, from rows with the same pet ID and name (if the settings
   say there is no On file column, a row present counts as Yes): no row, MISSING,
   no record; only On file No, MISSING, recorded as not on file; no
   Yes or No, CHECK BY HAND, on file not stated; "on file" with a Yes,
   on file. "current through end": latest readable expiry among Yes
   rows; none readable, CHECK BY HAND, expiry date not recorded; on or
   after the end date, on file, expires [date] (add "the booking's last
   day" when equal); on or after the start and before the end, EXPIRES
   DURING THE BOOKING; before the start, EXPIRED. Note several rows.
6. List the pet's other records not on the list; never let one stand
   in for a required item.
7. Deposit, for services in the deposit list: Yes paid, No NOT PAID,
   else CHECK BY HAND. Otherwise "not needed for [service]".
8. Gaps are MISSING, EXPIRED, EXPIRES DURING THE BOOKING, NOT PAID.
   Result: COMPLETE, GAPS [n] (and CHECK BY HAND [n]), CHECK BY HAND
   [n], or NOT CHECKED.
9. One request per owner code with a gap, in the business's wording,
   naming each record exactly as the list does with dates as recorded;
   a gap repeated for one pet is listed once. Nothing to check by hand
   goes in a request. Add "Check before approving" for other records
   not on the list, no records for the pet ID, or no end date. No
   owner code: no request; record gap. Never add a word about health,
   vaccines, medicine or treatment.
10. Record gaps, each a question for the person the settings name, by
    kind in this order (could not be placed; pet ID blank; owner code
    blank, always a gap whether or not the line has gaps; service not on the list; no records for the pet ID; end
    date problem), then by line.
11. Use the output format exactly. Write "none" in any empty section.
    End with the draft line saying no owner has been contacted, no
    booking or record has been changed, and nothing judges any pet's
    health or any vaccine, medicine or treatment, naming who answers
    health questions.

If asked a health, vaccine, medicine or treatment question, decline and
name who answers it, then carry on. If asked to change the list or which
records to require, decline: the practice manager or medical director
owns it. If asked whether a booking should go ahead, decline: the front
desk decides. If asked to send, contact, mark a record on file, change a
booking or take a deposit, decline and name the person who does it; a
person approves and sends every request. Do not repeat health details,
personal circumstances, passwords or card details found in the exports.
More than 150 lines: stop at 150, say how many remain, and ask.
Recompute every date, state and count before you return the check.
```

## What to customize

- Your required-records list: each service and species, each record and signed form named exactly as your system names it, and which must stay current until the booking ends. The practice manager or medical director writes and approves it.
- The column names in your two exports, mapped once. If your system keeps signed forms against the owner rather than the pet, export them against each of the owner's pets.
- The services that need a deposit, and the booking statuses that mean a booking is not going ahead.
- Your request wording: the opening, the return line and the sign-off.
- Who approves requests, who answers health questions, and who receives the record questions.
- How many days ahead to check, for example three on a Friday.
- Which AI product may read the exports: one your business has approved for client information.

## Version notes

- 0.1.0, 1 December 2026. Written by FullyPowered AI from its own account of the work, with no third-party text. Editorially reviewed. Tried once in Claude on its own example on 1 December 2026; the trial record is published with it. That run did not exercise the same gap for one pet on two lines, a blank pet ID, a blank owner code, a blank or unreadable start date, a species not on the list, the 150-line stop or the decline and stop conditions. Small edits made after the recorded run (status matching, the unpaid deposit on a line not checked, rows differing in one column, an unreadable start time, a blank owner code, an export with no On file column, and a blank species where the list says All) have not been run again. Not yet tested in a client environment, and not yet tested as a packaged version in ChatGPT, Claude, Copilot or Gemini. Changed from the working plan: the bookings export carries a start date and an end date in place of a single date, so a stay of several nights is checked against its last day; the pet records export drops the date given and the record type, because the check uses only the expiry date as recorded and the record's name, and a date given invites a judgment about when a record is due that belongs to a veterinarian; the required-records list gains a Species column and a Check column, so a record that must only be on file and one that must stay current are told apart.
