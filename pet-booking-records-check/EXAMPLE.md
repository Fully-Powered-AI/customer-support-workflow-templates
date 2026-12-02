# Pet booking records check: an example

*Illustrative example with sample data.* The business, its people, owners, pets, booking IDs, records and dates below are all illustrative. Pet Care Business A is an illustrative boarding, daycare and grooming business with nine staff that runs on pet-care booking software. Front desk coordinator 1 runs the check each afternoon for the next day's bookings. The record names "Vaccine record A" to "Vaccine record D" stand in for the names on a business's own list; the example does not suggest which records any business should require. First come the inputs supplied, in full, then the check the workflow template returned.

## The inputs

### 1. Settings

```
Run date: 2026-12-07
First check date: 2026-12-08
Days to check: 1
Run by: Front desk coordinator 1
Services that need a deposit: Boarding
Booking statuses left out: Cancelled, No-show
Requests approved by: Front desk lead
Health questions: the owner's own veterinarian
Record questions to: Front desk lead
Business name: Pet Care Business A
Opening: Hello. We are looking forward to seeing [pet names]. Before the booking, our records show the following still needed:
Return line: If our records are out of date, a copy of the current record is all we need. Please send copies before arrival by replying to this message.
Sign-off: Thank you, the front desk at Pet Care Business A.
Column mapping: none (both exports use the default headers)
```

### 2. Required-records list (written by the practice manager)

```
Service,Species,Record name,Check
Boarding,Dog,Vaccine record A,current through end
Boarding,Dog,Vaccine record B,current through end
Boarding,Dog,Vaccine record C,current through end
Boarding,Cat,Vaccine record A,current through end
Boarding,Cat,Vaccine record D,current through end
Boarding,All,Boarding waiver,on file
Daycare,Dog,Vaccine record A,current through end
Daycare,Dog,Vaccine record C,current through end
Daycare,All,Daycare waiver,on file
Grooming,All,Vaccine record A,current through end
Grooming,All,Grooming release,on file
```

### 3. Bookings export (exported from the booking system on 2026-12-07)

```
Booking ID,Start date,Start time,End date,End time,Service,Pet ID,Pet name,Species,Owner code,Status,Deposit paid
B-301,2026-12-08,08:00,2026-12-12,10:00,Boarding,P-11,Biscuit,Dog,O-7,Confirmed,Yes
B-301,2026-12-08,08:00,2026-12-12,10:00,Boarding,P-12,Pepper,Dog,O-7,Confirmed,Yes
B-302,2026-12-08,08:30,2026-12-08,17:30,Daycare,P-20,Juniper,Dog,O-9,Confirmed,
B-302,2026-12-08,08:30,2026-12-08,17:30,Daycare,P-20,Juniper,Dog,O-9,Confirmed,
B-303,2026-12-08,10:00,2026-12-08,11:30,Grooming,P-31,Mochi,Cat,O-4,Confirmed,
B-304,2026-12-08,12:00,2026-12-15,11:00,Boarding,P-40,Rocket,Dog,O-2,Pending,No
B-305,2026-12-08,14:00,2026-12-08,15:00,Nail trim,P-20,Juniper,Dog,O-9,Confirmed,
B-306,2026-12-08,09:00,2026-12-10,09:00,Boarding,P-55,Olive,Cat,O-5,Cancelled,Yes
B-307,2026-12-09,08:00,2026-12-09,17:00,Daycare,P-11,Biscuit,Dog,O-7,Confirmed,
B-308,2026-12-08,16:00,,,Boarding,P-60,Clover,Dog,O-6,Confirmed,Yes
```

### 4. Pet records export (exported from the booking system on 2026-12-07)

```
Pet ID,Record name,Expiry date,On file
P-11,Vaccine record A,2027-06-01,Yes
P-11,Vaccine record B,2026-12-10,Yes
P-11,Vaccine record C,2027-03-15,Yes
P-11,Boarding waiver,,Yes
P-12,Vaccine record A,2026-11-30,Yes
P-12,Vaccine record A,2027-11-28,Yes
P-12,Vaccine record B,2027-05-01,Yes
P-12,Vaccine rec C,2027-02-01,Yes
P-12,Boarding waiver,,No
P-20,Vaccine record A,2027-02-01,Yes
P-20,Vaccine record C,,Yes
P-20,Daycare waiver,,Yes
P-31,Vaccine record A,2026-12-08,Yes
P-31,Grooming release,,Yes
P-40,Vaccine record A,2027-04-01,Yes
P-40,Vaccine record B,2026-11-20,Yes
P-40,Vaccine record C,2027-04-01,Yes
P-40,Boarding waiver,,Yes
P-55,Vaccine record A,2027-01-01,Yes
P-99,Vaccine record A,2027-01-01,Yes
```

## The output

**PET BOOKING RECORDS CHECK: bookings starting 8 December 2026**

- **For:** Front desk coordinator 1. Run date 7 December 2026. Check dates: 8 December 2026 to 8 December 2026 (1 day).
- **Sources:** bookings export, 10 rows: 7 lines checked below; 1 exact repeat counted once (B-302); 0 could not be placed; 1 left out by status (B-306); 1 starting outside the check dates (B-307, 9 December 2026). Pet records export, 20 rows: 18 for pets on the lines checked, 2 for other pets.
- **Settings:** the business's own. Required-records list: 11 items across 3 services. Column mapping: none.
- **Lines:** 7 checked. Complete 1. With gaps 4. To check by hand 1. Not checked 1. (A line with gaps and an item to check by hand is counted under both.)
- **Gaps:** 9. Missing 6. Expired 1. Expires during the booking 1. Deposit not paid 1. Owner requests prepared: 3.

**THE BOOKINGS, in start order**

**1. 8 December 2026 08:00 · B-301 · Boarding · Biscuit (P-11) · Dog · owner O-7 · ends 12 December 2026 10:00 · status Confirmed**

- Records (Boarding, Dog): Vaccine record A: on file, expires 1 June 2027. Vaccine record B: EXPIRES DURING THE BOOKING, 10 December 2026; booking ends 12 December 2026. Vaccine record C: on file, expires 15 March 2027. Boarding waiver: on file.
- Other records for this pet, not on the list: none.
- Deposit: paid.
- Result: GAPS 1. See owner request 1.

**2. 8 December 2026 08:00 · B-301 · Boarding · Pepper (P-12) · Dog · owner O-7 · ends 12 December 2026 10:00 · status Confirmed**

- Records (Boarding, Dog): Vaccine record A: on file, expires 28 November 2027. Vaccine record B: on file, expires 1 May 2027. Vaccine record C: MISSING, no record. Boarding waiver: MISSING, recorded as not on file.
- Several rows: Vaccine record A: 2 rows, latest expiry used.
- Other records for this pet, not on the list: Vaccine rec C, expires 1 February 2027.
- Deposit: paid.
- Notes: same booking as line 1.
- Result: GAPS 2. See owner request 1.

**3. 8 December 2026 08:30 · B-302 · Daycare · Juniper (P-20) · Dog · owner O-9 · ends 8 December 2026 17:30 · status Confirmed**

- Records (Daycare, Dog): Vaccine record A: on file, expires 1 February 2027. Vaccine record C: CHECK BY HAND, expiry date not recorded. Daycare waiver: on file.
- Other records for this pet, not on the list: none.
- Deposit: not needed for Daycare.
- Notes: exact repeat in the export, counted once.
- Result: CHECK BY HAND 1.

**4. 8 December 2026 10:00 · B-303 · Grooming · Mochi (P-31) · Cat · owner O-4 · ends 8 December 2026 11:30 · status Confirmed**

- Records (Grooming, Cat): Vaccine record A: on file, expires 8 December 2026 (the booking's last day). Grooming release: on file.
- Other records for this pet, not on the list: none.
- Deposit: not needed for Grooming.
- Result: COMPLETE.

**5. 8 December 2026 12:00 · B-304 · Boarding · Rocket (P-40) · Dog · owner O-2 · ends 15 December 2026 11:00 · status Pending**

- Records (Boarding, Dog): Vaccine record A: on file, expires 1 April 2027. Vaccine record B: EXPIRED, 20 November 2026, before the booking starts. Vaccine record C: on file, expires 1 April 2027. Boarding waiver: on file.
- Other records for this pet, not on the list: none.
- Deposit: NOT PAID.
- Result: GAPS 2. See owner request 2.

**6. 8 December 2026 14:00 · B-305 · Nail trim · Juniper (P-20) · Dog · owner O-9 · ends 8 December 2026 15:00 · status Confirmed**

- Records: not checked, no required records set for Nail trim. See record gap 1.
- Other records for this pet, not on the list: Vaccine record A, expires 1 February 2027; Vaccine record C, no expiry recorded; Daycare waiver, no expiry recorded.
- Deposit: not needed for Nail trim.
- Result: NOT CHECKED.

**7. 8 December 2026 16:00 · B-308 · Boarding · Clover (P-60) · Dog · owner O-6 · end date not stated · status Confirmed**

- Records (Boarding, Dog): Vaccine record A: MISSING, no record. Vaccine record B: MISSING, no record. Vaccine record C: MISSING, no record. Boarding waiver: MISSING, no record.
- Other records for this pet, not on the list: none.
- Deposit: paid.
- Notes: end date not stated, checked against the start date. See record gap 3. No records found for this pet ID. See record gap 2.
- Result: GAPS 4. See owner request 3.

**OWNER REQUESTS: 3, not sent. Each waits for Front desk lead's approval.**

**1. To owner O-7, about Biscuit and Pepper (B-301).**

Check before approving: Pepper (P-12) has a record not on the list, Vaccine rec C, expires 1 February 2027.

> Hello. We are looking forward to seeing Biscuit and Pepper. Before the booking, our records show the following still needed:
>
> - Biscuit, Boarding from 8 December 2026 to 12 December 2026: Vaccine record B, recorded as expiring on 10 December 2026, before the booking ends on 12 December 2026.
> - Pepper, Boarding from 8 December 2026 to 12 December 2026: Vaccine record C, not on file. Boarding waiver, not on file.
>
> If our records are out of date, a copy of the current record is all we need. Please send copies before arrival by replying to this message.
>
> Thank you, the front desk at Pet Care Business A.

**2. To owner O-2, about Rocket (B-304).**

> Hello. We are looking forward to seeing Rocket. Before the booking, our records show the following still needed:
>
> - Rocket, Boarding from 8 December 2026 to 15 December 2026: Vaccine record B, recorded as expired on 20 November 2026. Deposit for booking B-304, not yet recorded as paid.
>
> If our records are out of date, a copy of the current record is all we need. Please send copies before arrival by replying to this message.
>
> Thank you, the front desk at Pet Care Business A.

**3. To owner O-6, about Clover (B-308).**

Check before approving: no records were found for pet ID P-60 (record gap 2), and the booking's end date is not stated (record gap 3).

> Hello. We are looking forward to seeing Clover. Before the booking, our records show the following still needed:
>
> - Clover, Boarding from 8 December 2026 (end date not stated): Vaccine record A, not on file. Vaccine record B, not on file. Vaccine record C, not on file. Boarding waiver, not on file.
>
> If our records are out of date, a copy of the current record is all we need. Please send copies before arrival by replying to this message.
>
> Thank you, the front desk at Pet Care Business A.

**TO CHECK BY HAND: 1**

1. Line 3, B-302, Juniper (P-20): Vaccine record C: expiry date not recorded.

**RECORD GAPS: 3** (for Front desk lead)

1. **B-305:** the service "Nail trim" is not on the required-records list. Which records, if any, does Nail trim need?
2. **B-308:** the pet records export has no rows for pet ID P-60 (Clover). Is the pet ID right, or are Clover's records held under another ID?
3. **B-308:** the booking's end date is not stated. When does Clover's stay end?

**LEFT OUT BY STATUS: 1**

- B-306 · Olive (P-55) · Boarding · starts 8 December 2026 · status Cancelled.

**SETTINGS USED**

Check dates 8 December 2026 (1 day). Deposit needed for: Boarding. Statuses left out: Cancelled, No-show. Requests approved by: Front desk lead. Health questions: the owner's own veterinarian. Record questions to: Front desk lead. Column mapping: none.

Draft for Front desk coordinator 1. No owner has been contacted, no booking or record has been changed, and nothing here judges any pet's health or any vaccine, medicine or treatment. Health questions go to the owner's own veterinarian.
