# no-show-reducer - review notes (2026-11-12)

Design decisions locked before the build. The reviewer checks each one
against the script after the build.

## Input

CSV columns. Required: `appointment_id`, `customer_name`, `service`,
`appointment_datetime`, `status`. Optional: `booked_datetime`,
`fee`, `reminders` (count sent, default 0), `confirmed` (yes/no,
default no), `prior_no_shows` (default 0), `first_visit` (yes/no,
default no).

Status values: `attended`, `no-show`, `cancelled`, `booked` (upcoming).
Anything else is a problem row: skipped, counted, never silently
dropped. Duplicate appointment_id: first row wins, counted.

Dates accept `2026-11-12 10:00`, `2026-11-12T10:00`, `2026-11-12`,
`12/11/2026 10:00` (day-first), `12 Nov 2026 10:00`. A row with an
unparseable appointment datetime is skipped and listed. A booked datetime
after the appointment datetime is a problem row (lead time would be
negative), skipped and listed.

## Rate definition (the one the whole report depends on)

- No-show rate = no-shows / (attended + no-shows). Cancelled
  appointments are reported separately and excluded: a cancellation that
  frees the slot in time is not a no-show.
- Upcoming (`booked`) rows are excluded from the rate. They get risk
  scores instead.
- Lost revenue = sum of `fee` on no-show rows. Average fee = lost / number
  of no-shows. If a fee is missing, the row still counts in the rate but
  not in the money. The report says how many no-show rows had no fee.
- Scenario: reminders cut non-attendance by 34% (Hasvold & Wootton 2011).
  Recoverable = lost x 0.34, rounded half-up, labelled "scenario, not a
  forecast". Never presented as income the business will get.

## Verdict bands

- HEALTHY: rate <= 5%.
- NEEDS WORK: rate > 5% and <= 15%.
- LEAKING: rate > 15%.
- Rationale: SkillMedev's red lines (<5% healthy, >10% systemic) plus
  the clinic average of ~23% (Dantas 2018). The report states the bands
  are the skill's own, not a clinical standard.

## Segments

- By service, by day of week (appointment datetime), by lead-time bucket
  (0-1 days, 2-7 days, 8+ days), by reminder status (0 reminders vs 1+).
- A segment is shown only if it has at least 3 decided appointments
  (attended + no-show); smaller segments are folded into the total so a
  single booking cannot look like a pattern.

## Repeat offenders (computed from the data, not tracked by hand)

The file is grouped by customer name. Anyone with 2 or more no-shows is
listed with the count and the fees lost, plus the escalation:
2 no-shows = confirmation-required on every future booking; 3 or more =
confirmation-required plus a deposit. SkillMedev states this rule; the
skill computes the list, so nobody has to remember who the offenders are.

## Trend by week

Decided appointments are grouped by ISO week (Monday start). Weeks with
fewer than 3 decided appointments are folded, like every other segment.
The trend shows whether the rate is getting worse or better; a single
month's rate cannot.

Points, from the Dantas predictors plus confirmation/reminder status:

- +2: not confirmed.
- +2: prior_no_shows >= 2.
- +1: prior_no_shows == 1.
- +1: lead time > 7 days.
- +1: first visit.
- +1: no reminders sent yet.
- Bands: HIGH >= 4, MEDIUM 2-3, LOW 0-1.
- The score is a ranking aid. The report says so. It never predicts a
  single booking.

## Policy recommendation (one, from the data, in this order)

1. If reminded appointments have a no-show rate at most half the
   unreminded rate, with at least 5 decided appointments in each group:
   "reminder timing" - install the confirm + 24h + morning-of ladder.
2. Else if repeat offenders (prior_no_shows >= 2) account for at least
   30% of no-shows: "deposit / confirmation-required for repeat
   offenders".
3. Else if more than 50% of no-shows had lead time 8+ days:
   "shorten the booking window / confirmation call for long-lead bookings".
4. Else if the verdict is LEAKING: "deposit on high-value appointments".
5. Else: "keep the ladder, re-measure monthly".

Each recommendation names the numbers behind it. No recommendation
without its evidence.

## Drafts (from the booking data, never a template with blanks left in)

- Confirm: at booking, name, service, date, time, reply C to confirm.
- Remind 24h: name, service, tomorrow, time, reply C or R.
- Morning-of: name, service, today, time, running late reply.
- No-show follow-up: same day, assume good faith, offer a new slot,
  no blame, no fee threat.
- Rules: no fake urgency, no invented fees, no "last chance". A draft
  never contains a placeholder the user must fill in from memory; every
  field comes from the row. If a field is missing, the draft uses the
  plain form without it.

## Safety

- Read-only on the input file. `--out` writes the plan, `--json` prints
  machine output. Nothing else is written.
- No network code anywhere. Asserted by a test that scans the script
  source for socket, urllib, requests, http.client.
- No em or en dashes anywhere in the script or the tests.
- The script never sends anything. The owner (or their booking tool)
  sends the drafts.

## CLI

`no_show_reducer.py bookings.csv --business "Name" [--as-of YYYY-MM-DD]
[--out plan.md] [--json] [--version]`

`--as-of` defaults to today. Upcoming means appointment datetime on or
after `--as-of` with status `booked`. Past rows with status `booked`
and an appointment datetime before `--as-of` are problem rows
(stale booking, never resolved), counted and listed.

## Tests (hand-computed expectations, verified before the first run)

Three fabricated samples: dental clinic (20 rows), plumbing trade
(14 rows), tutoring (12 rows). Fixtures cover: rate definition,
verdict bands, segment minimums, lead-time buckets, risk-score points
and bands, policy rules in order, draft contents, problem rows
(duplicate id, bad date, bad status, negative lead time, stale booking),
missing fees, cancelled exclusion, the 34% scenario arithmetic.
