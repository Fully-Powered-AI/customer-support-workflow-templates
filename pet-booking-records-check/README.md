# Pet booking records check

Tomorrow's pet bookings checked against your own required-records list: expiry dates, signed forms, deposits, with owner requests held for approval.

> [!TIP]
> **Missing a template that is not listed here, or want these customized for your organization? Reach out to us.** This is a template, made to be customized and deployed. FullyPowered AI customizes and builds AI workflows, connects them to your business systems, installs them in your agents and puts them in the hands of the people who own the work. [See Pet booking records check on our website](https://fullypowered.ai/workflows/pet-booking-records-check/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check). Not sure where to start? Email hello@fullypowered.ai and a person will answer.

**Quick start**

1. Read EXAMPLE.md to see what a good result looks like.
2. Copy all of TEMPLATE.md into your assistant, then give it your own inputs, or the sample ones from EXAMPLE.md.
3. Read what comes back. It marks what it checked and what is left for you.

*Workflow template · Customer support and service · version 0.1.0 · [Workflows Directory](https://fullypowered.ai/workflows/pet-booking-records-check/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check)*

## The outcome

The front desk finds out the day before, not at the door, which pets arriving tomorrow are missing something the business requires. Every booking that starts on the day is on one list, in start order, and every pet on it is held against your own required-records list for its service and species: the records your business asks for, the signed forms such as a boarding waiver or a grooming release, and the deposit where the service needs one.

Each record is marked as it stands in your system: on file and current through the booking, expired before it starts, expiring during the stay, missing, or to be checked by hand when the record's date or status is blank. A boarding stay is checked against its last day, so a record that runs out on the third night of a five-night stay is caught.

For each owner with a gap there is one request, covering all their pets and naming each record exactly as your list does, ready for the front desk to approve, change or set aside. Nothing is sent until someone approves it.

The check compares dates and fields as recorded with the list your business wrote. It never says whether a pet is healthy, whether a vaccine is needed or due, or anything about care or treatment. A veterinarian answers those questions. It changes no booking, contacts no owner, and leaves to the front desk whether a booking goes ahead.

## Who starts the work, and when

The front desk coordinator or receptionist runs it each afternoon for the next day's bookings, or on the last working day before a weekend for every day until the business next opens. The front desk lead or practice manager approves each owner request before it goes. The practice manager, or the medical director at a veterinary practice, owns the required-records list it applies.

## What they supply

- **The bookings export from your veterinary practice management or pet-care booking system:** one row per pet on each booking, with the booking ID, start and end dates and times, service, pet ID, pet name, species, owner code, status and whether the deposit is paid.
- **The pet records export from the same system:** one row per record held for each pet, with the pet ID, the record's name, its expiry date as recorded and whether it is on file.
- **Your required-records list:** for each service and species, the records and signed forms a pet needs, and whether each must simply be on file or must stay current until the booking ends. The template carries no list of its own.
- **Your settings:** the run date, the days to check, the services that need a deposit, the booking statuses to leave out, who approves requests, who answers health questions, and the wording of your requests.

It works from the exports a person takes from the system. It needs no connection to your system and never asks for a password or a login code. Owners are shown by code only, so no phone numbers or addresses are needed. If the column headers in an export do not match the ones it expects, it stops and asks you to match them once.

## What comes out

One list in a fixed order:

1. **The header:** the days checked, how every row of each export was used, how many bookings are complete, have gaps, need a check by hand or could not be checked, and how many gaps of each kind.
2. **The bookings, in start order:** each pet on each booking with every required record and its state, any records on file under a name the list does not use, the deposit, and the result.
3. **Owner requests, not sent:** one per owner with a gap, listing each pet, booking and record, each waiting for approval.
4. **To check by hand:** records whose date or on-file status is blank, and species the list does not cover.
5. **Record gaps:** a service with no required records set, a pet with no records at all, a missing owner code or end date, each written as a question.
6. **Left out by status,** such as cancelled bookings, and **the settings used.**

A good list can be checked line by line against the two exports and your list, with nothing on it that they do not say.

See the worked example in [EXAMPLE.md](EXAMPLE.md).

## Where it fits

- [Customer support and service](https://fullypowered.ai/functions/customer-support-and-service/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check), where the front desk keeps bookings and owners in order and answers for what happens at check-in.
- [Operations and process improvement](https://fullypowered.ai/functions/operations-and-process-improvement/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check), where a records check that lived in one receptionist's habits becomes one anyone covering the desk runs the same way.
- [Local and consumer services](https://fullypowered.ai/industries/local-and-consumer-services/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check), where boarding kennels, daycares and groomers run on booking software and turn away or delay a pet whose forms are missing on the day.
- [Healthcare](https://fullypowered.ai/industries/healthcare/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check), where veterinary practices with boarding or grooming check the same records before a stay, and the medical director owns the list.
- [Established businesses](https://fullypowered.ai/situations/established-businesses/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check), where the check has been done by eye at the door by whoever is on the desk.
- [Growth & scaling](https://fullypowered.ai/situations/growth-and-scaling/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check), when bookings grow past what the desk can check by hand the morning of each stay.

It is not [Appointment confirmation and no-show follow-up](https://fullypowered.ai/workflows/appointment-confirmation-and-no-show-follow-up/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check), which fills a practice's approved confirmation scripts for tomorrow's bookings and offers open slots to no-shows, and checks no records. This check reads each pet's records against the business's list and asks owners for what is missing. It is not [Incoming referral completeness check](https://fullypowered.ai/workflows/incoming-referral-completeness-check/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check) either: that checks one referral packet sent by another office, document by document, against a practice's referral checklist.

## What has to change for your company

- **Your required-records list** comes first: for each service and species, the records and signed forms you ask for, named exactly as your system names them, and which must stay current until the booking ends. The practice manager or medical director writes it; the template applies it as written.
- **Your column names,** matched once to the ones the check expects, for both exports.
- **Your services and statuses:** which services need a deposit, and which booking statuses mean the booking is not going ahead.
- **Your request wording:** the opening, how owners send records back, and your sign-off.
- **Who approves requests,** who receives the record questions, and who answers health questions: your own veterinarian at a practice, or the owner's veterinarian for a pet-care business.
- **How far ahead to check,** for example the whole weekend on a Friday.
- **Your AI product.** It runs in ChatGPT, Claude, Copilot or Gemini from the exports you supply; use one your business has approved for client information.

## What has been checked

FullyPowered AI wrote this workflow template in its own words from its own account of the work. It was editorially reviewed on 1 December 2026. It was tried once in Claude on its own example on 1 December 2026, and the record of that run is published with it. The run did not exercise the same gap for one pet on two lines, a blank pet ID, a blank owner code, a blank or unreadable start time or date, a species not on the list, the 150-line stop or the decline and stop conditions. Small edits made afterward have not been run again. It has not yet been tested in a client environment. It has not yet been tested as a packaged version in ChatGPT, Claude, Copilot or Gemini.

Testing in your environment means running it on a past day your front desk remembers, with hard cases written in advance: a renamed column, a record that expires on the last day of a stay, a record that expires halfway through one, two pets on one booking, the same record held twice, a record under a slightly different name, a service missing from your list, and a request to say whether a pet needs a booster. The front desk checks every state against the exports before anyone relies on the list. [Pilot acceptance-test preparation](https://fullypowered.ai/workflows/pilot-acceptance-test-preparation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check) sets those cases up, and [what we test before we call an AI workflow ready](https://fullypowered.ai/insights/what-we-test-before-a-workflow-is-ready/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check) describes the record we keep.

- Written by FullyPowered AI.
- Sources and rights reviewed.
- Editorially reviewed on 1 December 2026.
- Package format checked by script on every release.
- Tried once on its example in Claude on 1 December 2026. The record is in [TRIAL.md](TRIAL.md).
- Not yet tested in a client environment.

## What is in this folder

- [TEMPLATE.md](TEMPLATE.md): the complete workflow template. Roles, inputs, the procedure, exceptions and stop conditions, the output format, a reviewer checklist, acceptance tests, the instructions for an AI assistant and what to customize.
- [EXAMPLE.md](EXAMPLE.md): a worked example.
- [TRIAL.md](TRIAL.md): what came out when the template was tried on its example.
- [SKILL.md](SKILL.md): the technical file, for AI products that load packaged instructions from a folder.
- [SOURCES.md](SOURCES.md): what the workflow template drew on, with licences.
- [LICENSE](LICENSE): MIT. Use it, change it, make it yours.

## Start using it

1. Read [EXAMPLE.md](EXAMPLE.md) to see what a good result looks like.
2. Open [TEMPLATE.md](TEMPLATE.md) and set every item under "What to customize" to your own rules, roles and limits.
3. Give your AI assistant the instruction block and the output format from the template, with your own limits in place of the ones the instructions leave open in square brackets. Paste them in as custom instructions in ChatGPT, Claude, Copilot or Gemini, or copy this whole folder into a product that loads `SKILL.md` packages. This folder stands alone; you do not need the rest of the repository.
4. Run it on past work first, using the reviewer checklist and acceptance tests in the template, before anyone relies on it.

## Related workflow templates

- [Appointment confirmation and no-show follow-up](https://fullypowered.ai/workflows/appointment-confirmation-and-no-show-follow-up/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check)
- [Incoming referral completeness check](https://fullypowered.ai/workflows/incoming-referral-completeness-check/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check)
- [Client document request tracker](https://fullypowered.ai/workflows/client-document-request-tracker/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check)

## Make it yours

This workflow template is an example and a starting point. FullyPowered AI adapts it to how your company works, proves it on real work and rolls it out to the roles that use it. We can also build any other workflow for your company, including one that runs several steps, in a Workflow Sprint or a scoped implementation. [Talk with us](https://fullypowered.ai/contact/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-support-pet-booking-records-check&from=gh-pet-booking-records-check).
