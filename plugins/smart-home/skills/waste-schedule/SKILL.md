---
name: waste-schedule
description: Import the yearly waste collection schedule of the house from a photo of the collection company's leaflet - read the photo into a table of dates and fractions, check it, show it to the user and, only after their acceptance, write the whole year to database-service and read it back. Use whenever the user shows or mentions the waste leaflet, asks to enter or renew the collection dates of a year, or to check the stored schedule against the leaflet ("harmonogram odbioru śmieci", "wpisz harmonogram odpadów na 2028", "mam nową ulotkę śmieci", "zaimportuj terminy wywozu", "import the waste schedule").
---

# waste-schedule

The collection company prints one leaflet a year. Its dates are stored in `database-service` as
dated days, never as a rule of recurrence; `notification-service` reminds the household from
them and the dashboard shows them. This skill turns a photo of the leaflet into that year.

**The one hard rule: nothing is written before the user has seen the whole table in this
conversation and accepted it.** A misread digit means a missed collection, in winter a month
without one - so what cannot be read is asked about, and what looks odd is shown, never fixed
silently. An earlier agreement (a Jira task, a note) does not replace the acceptance.

Read `references/leaflet.md` first: how the leaflet is laid out and what each icon means.

## 1. Get the photo

Ask the user for a photo of both sheets if they gave none: the calendar and the segregation
rules. The photo stays out of every repository, and so do the address, the sector, the street
names and the collection point it shows - `claude-tooling` and most repositories are public.
The same holds for Jira comments.

Establish the year from the header of the leaflet, not from today's date, and say it.

## 2. Read it into a table

One row per collection day: the date, the weekday, the fractions. Read column by column, month
by month, zooming into each month rather than reading the whole sheet at once. The fractions are
the values of `WasteFraction` in `smart-home-sdk/swagger/waste.yaml` - read them there, the enum
can have grown since this was written.

- **A digit or an icon that cannot be read with certainty goes on a list for the user**, with
  the month, the readings that are possible and which of them the checks favour. Never fill it in
  from the rhythm.
- **An icon that has no value in `WasteFraction` stops the import.** The SDK gets the value
  first, then `database-service`, `notification-service` and the dashboard; a day stored
  with a fraction one of them does not know breaks its read of the whole range.

## 3. Check it

Compute with a small `node` script in the scratchpad, not in your head:

- Every date exists and lies in the year of the leaflet, and no date occurs twice; every day has
  at least one fraction and none twice. `database-service` refuses the year otherwise
  (`400 INVALID_WASTE_SCHEDULE`).
- **The weekday is computed from the date**, never copied from the leaflet. Where the leaflet
  prints one, the two must agree.
- The rhythm seen in 2027: regular collections (`mixed`, `selective`, `bio`) on Mondays, every
  two weeks from April to October and every four weeks from November to March; `selective` every
  four weeks the whole year; `bulky` twice a year on a Saturday; `textiles` twice a year;
  `christmas trees` once, on a regular day after the holidays.

The rhythm is a way to find misreadings, not a rule the company follows. Flag every deviation
with its likely reason - a holiday moves a collection, as Monday 2027-05-03 went to Saturday
2027-05-08 - and leave the decision to the user. If the rhythm of the whole year changed, say
that once instead of flagging every row.

## 4. Read what is stored

The API is reached through the gateway on the dashboard host (the Ingress of
`deployment-tools/workshop/web-application.yaml`), LAN or VPN only:

```
GET /home/household/waste/collections?from=<year>-01-01&to=<year+1>-01-01
```

The end of the range is not included. `[]` means the year is empty. If days are stored already -
the administrator can enter them in the dashboard - show how they differ from the table (added,
removed, changed fractions), because the write replaces the whole year.

## 5. Show the table and wait

Show, in this order: the unreadable places, the deviations with their reasons, the difference
from what is stored (if anything is), and then **every** day of the year:

| # | Date | Weekday | Fractions |
|---|---|---|---|

Then ask whether these days may be written as the schedule of that year, naming the number of
days. After a correction show the corrected table again and ask again.

## 6. Write once, read back, compare

Repeat the read of step 4 right before the write; if it changed since the table was shown, stop
and show the difference. Then one call with the whole year, the body in a file of the scratchpad:

```
PUT /home/household/waste/schedule/<year>
Content-Type: application/json

[ { "date": "2027-01-11", "fractions": ["mixed", "selective", "bio"] }, ... ]
```

- `204` is the success. The year is replaced in one statement: a stored day the body leaves out
  is removed, a day that stays keeps its marks (put out, reminded). **An empty list clears the
  year** - never send a body you have not counted.
- `400` writes nothing; the reason is in `details`. Correct the table, show it, ask again.
- No answer means the write may have happened: read before sending it again.
- A call refused by the permission check is reported to the user, not worked around.

Read the year back and compare it with the accepted table by script: the number of days, every
date, the fractions of every day in their order. Only an equal result is a finished import.

## 7. Recipients

The import does not touch who is reminded. Read `GET /home/household/waste/recipients` and name
them in the report: with an empty list nobody gets a reminder. The list is changed only when the
user asks, and accepted separately - `PUT` of the same path takes the whole list of names, spelt as
the household registry (`GET /home/household`) has them.

## 8. Report

The year, the number of days written and read back, the first collection and the day its first
reminder is due (two days before for a regular collection, the weekend before for `bulky` and
`textiles`), the recipients, and every place the user decided. If the new leaflet looks different
from `references/leaflet.md`, or its segregation rules differ from the dashboard's
(`web-application/src/app/i18n/en.ts`, `waste.guide`), list the differences and ask what to
update - both are changed only on the user's word.
