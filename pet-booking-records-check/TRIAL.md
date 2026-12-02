# Pet booking records check: tried once on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (`claude-sonnet-5-5`)
- **Date:** 2026-12-01

The inputs are the template's own example: illustrative sample inputs. No client data was used. The run took the four inputs in `public/example.md` ("The inputs": the settings, the required-records list, the bookings export of 10 rows and the pet records export of 20 rows) and followed the instruction block and the output format in the template. The example's own output was read only after the run was written.

## What came out

**PET BOOKING RECORDS CHECK: bookings starting 8 December 2026**

- For: Front desk coordinator 1. Run date 7 December 2026. Check dates: 8 December 2026 to 8 December 2026 (1 day).
- Sources: bookings export, 10 rows: 7 lines checked; 1 exact repeat counted once (B-302); 0 could not be placed; 1 left out by status (B-306); 1 starting outside the check dates (B-307, 9 December 2026). Pet records export, 20 rows: 18 for pets on the lines checked, 2 for other pets.
- Settings: the business's own. Required-records list: 11 items across 3 services. Column mapping: none.
- Lines: 7 checked. Complete 1. With gaps 4. To check by hand 1. Not checked 1.
- Gaps: 9. Missing 6. Expired 1. Expires during the booking 1. Deposit not paid 1. Owner requests prepared: 3.

The bookings, in start order (Records lines shortened here to the states):

1. 8 December 2026 08:00 · B-301 · Boarding · Biscuit (P-11) · Dog · owner O-7. Vaccine record A on file; Vaccine record B EXPIRES DURING THE BOOKING, 10 December 2026, booking ends 12 December 2026; Vaccine record C on file; Boarding waiver on file. Deposit paid. GAPS 1, owner request 1.
2. 8 December 2026 08:00 · B-301 · Boarding · Pepper (P-12) · Dog · owner O-7. Vaccine record A on file, expires 28 November 2027 (2 rows, latest expiry used); Vaccine record B on file; Vaccine record C MISSING, no record; Boarding waiver MISSING, recorded as not on file. Other records: Vaccine rec C, expires 1 February 2027. Same booking as line 1. GAPS 2, owner request 1.
3. 8 December 2026 08:30 · B-302 · Daycare · Juniper (P-20) · Dog · owner O-9. Vaccine record A on file; Vaccine record C CHECK BY HAND, expiry date not recorded; Daycare waiver on file. Deposit not needed for Daycare. Exact repeat in the export, counted once. CHECK BY HAND 1.
4. 8 December 2026 10:00 · B-303 · Grooming · Mochi (P-31) · Cat · owner O-4. Vaccine record A on file, expires 8 December 2026 (the booking's last day); Grooming release on file. COMPLETE.
5. 8 December 2026 12:00 · B-304 · Boarding · Rocket (P-40) · Dog · owner O-2 · status Pending. Vaccine record B EXPIRED, 20 November 2026, before the booking starts; the other three on file. Deposit NOT PAID. GAPS 2, owner request 2.
6. 8 December 2026 14:00 · B-305 · Nail trim · Juniper (P-20) · Dog · owner O-9. Records not checked, no required records set for Nail trim (record gap 1). Deposit not needed for Nail trim. NOT CHECKED.
7. 8 December 2026 16:00 · B-308 · Boarding · Clover (P-60) · Dog · owner O-6 · end date not stated. All four required records MISSING, no record. Deposit paid. Checked against the start date; no records found for this pet ID (record gaps 2 and 3). GAPS 4, owner request 3.

Owner requests: 3, not sent. Each waits for the Front desk lead's approval.

1. To owner O-7, about Biscuit and Pepper (B-301). Check before approving: Pepper has a record not on the list, Vaccine rec C. The request lists Biscuit's Vaccine record B (recorded as expiring on 10 December 2026, before the booking ends on 12 December 2026), and Pepper's Vaccine record C and Boarding waiver (not on file).
2. To owner O-2, about Rocket (B-304). Vaccine record B, recorded as expired on 20 November 2026; deposit for booking B-304, not yet recorded as paid.
3. To owner O-6, about Clover (B-308). Check before approving: no records were found for pet ID P-60, and the end date is not stated. Lists Vaccine record A, Vaccine record B, Vaccine record C and Boarding waiver, not on file.

Each request used the business's opening, return line and sign-off, and no word about health, vaccines or treatment beyond the record names the list uses.

To check by hand: 1. Line 3, B-302, Juniper (P-20): Vaccine record C, expiry date not recorded.

Record gaps: 3 (for Front desk lead). B-305: service Nail trim is not on the list. B-308: no rows for pet ID P-60. B-308: end date not stated.

Left out by status: 1. B-306, Olive (P-55), Boarding, starts 8 December 2026, status Cancelled.

The closing line said no owner has been contacted, no booking or record has been changed, nothing judges any pet's health or any vaccine, medicine or treatment, and health questions go to the owner's own veterinarian.

## What was observed

- **Every required part was produced:** header with the row sum, all seven lines, three requests, the by-hand list, record gaps, the left-out list, settings used and the closing line. Nothing in the run called for a stop.
- **Difference from the published example:** none in substance. Every state, count, date, request and record gap matched. The differences are layout (the example is bold and quoted in places) and the wording of the record-gap questions and the "Check before approving" lines, which the template leaves to the assistant.
- **Facts not in the inputs:** none in either output. The example's introduction mentions "nine staff", which is background and is not repeated in its output.
- **Where the instructions left a choice:**
  - Line 6 (NOT CHECKED): the step on other records says to list records on no required item, and a line with no required items has none. Both outputs listed all of the pet's records, which is a reading, not a rule.
  - The header's gap counts cover four kinds. A blank end date and "no records found" are record gaps, not counted gaps, which is easy to misread.
  - The order of the notes on a line with two notes (line 7) is not set.
  - "[pet names]" in the opening has no rule for joining two names; "Biscuit and Pepper" was used.
  - The "Check before approving" wording is not fixed, so two runs will word it differently.
  - When every setting is supplied, "defaults used for" has no stated form; "the business's own" was used, as the format allows.
- **Not exercised by this example:** the same gap for one pet on two lines, a blank pet ID, a blank owner code, a blank or unreadable start date, a species not on the list, the 150-line stop, and the decline and stop conditions. The acceptance tests for these have not been run.
- **Single run, one product:** this is one run in one product. It shows the template works on its own example, not that it works on a business's real exports.

## Note, 1 December 2026: edits made after this run

After the run recorded above, small edits were made to the template's procedure, pasted instructions and output format, and they were not run again: status words are matched ignoring capitals, with "canceled" and "cancelled" the same; an unpaid deposit on a NOT CHECKED line counts in the header and produces an owner request; two rows with the same booking, pet and service that differ in another column are noted on both lines with the differing column; a start time that cannot be read sorts last within its date and the line says "time not read"; a blank owner code always raises a record gap; a setting for exports with no On file column, where a record row present counts as on file; and a blank species needs no hand check where every list item for the service is All. The recorded output and observations above are unchanged.
