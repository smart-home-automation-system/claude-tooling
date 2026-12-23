# The leaflet of the collection company

As the leaflet of 2027 looked (recorded on 2026-12-23). When a new one differs, the leaflet wins:
tell the user what changed and propose the update of this file.

This file is public. The leaflet also names the sector, its streets and the address of the
collection point - none of that is written here, in a commit or in a Jira comment.

## Sheet 1 - the calendar

- **The header** carries the year. Below it the **months as Roman numerals** (I to XII), and the
  days of collection below each month.
- **One column per collection day**; the icons in the column say what is collected that day. A
  day has one icon or several.
- The day is a bare number: its month comes from the numeral above it. Digits that are easily
  confused on a photo: 1 and 7, 3 and 8, 5 and 6.
- The sheet is glossy: a reflection wipes out digits and icons (in 2027 the 9 of August). Enlarge
  the photo there; a digit confirmed only by the rhythm of the other days is reported as such.

### The legend

| Icon | `WasteFraction` | Collection |
|---|---|---|
| black bin | `mixed` | regular |
| yellow, green and blue bags together (the legend shows only a yellow field with the words) | `selective` | regular - metals and plastics, glass, paper: one collection, one value |
| brown bag with a green leaf | `bio` | regular |
| red armchair | `bulky` | unusual - announced a weekend ahead |
| orange T-shirt | `textiles` | unusual - announced a weekend ahead |
| tree | `christmas trees` | rides on a regular day |

The fractions of a day are written in the order of this table.

### The notes

- The bins and bags stand outside **by 07:00** of the collection day; a complaint is made within
  3 days of it.
- What the bulky collection takes and what it does not.
- Bio is kitchen and garden waste; a household with the composting relief has it not collected.
- Christmas trees come without film, pots and artificial decorations.
- The bags with textiles are labelled "Odzież/Tekstylia".

They are texts for people: nothing of them goes into the schedule.

## Sheet 2 - the segregation rules

One row per bag: paper, metals and plastics, glass, bio, textiles, mixed - what to remember, what
goes in, what does not. The dashboard has them as `/waste/segregation` in its own words (HAS-628),
with bulky and Christmas trees added from the notes of sheet 1. They are compared with a new leaflet, never
completed from memory.

One item of 2027 - the third of the "does not go in" list of the mixed waste - was wiped out by a
reflection: it is "chemikaliów" (chemicals), confirmed by the owner on 2026-12-23. HAS-628 left it
out, so check whether the dashboard has it by now.

## The year 2027 as the pattern

24 days. Useful to compare a new year with, not a rule:

- Regular collections on Mondays: 11 January, 8 February, 8 March, then every two weeks from
  5 April to 18 October, then 15 November and 13 December.
- `selective` every four weeks, `mixed` and `bio` on every regular day.
- One regular collection moved by a holiday: Monday 3 May to Saturday 8 May.
- `christmas trees` on 8 February.
- `bulky` on two Saturdays (24 April, 4 September); `textiles` on Thursday 18 March and
  Monday 11 October.
