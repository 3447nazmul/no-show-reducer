# Changelog

## 0.1.0 - 2026-11-12

First release.

- CLI no-show audit from a booking CSV: rate, verdict (HEALTHY / NEEDS
  WORK / LEAKING), lost revenue, and a 34% recoverable scenario, always
  labelled as a scenario.
- Segments by service, day of week, lead-time bucket and reminder status,
  with a 3-appointment minimum so a single booking cannot look like a
  pattern, plus a weekly trend.
- Risk score on every upcoming booking from the two strongest published
  predictors (long lead time, prior no-shows) plus confirmation and
  reminder status.
- Repeat-offender list computed from the data, with the escalation that
  applies (confirmation-required at 2, plus deposit at 3).
- Drafts from the booking itself: confirm, 24-hour reminder, morning-of
  and same-day no-show follow-up. No placeholders, no fake urgency.
- One policy recommendation from the numbers, in a fixed order, each with
  its evidence.
- Three fabricated sample datasets (dental clinic, plumbing trade,
  tutoring) with full expected values in the test suite.
- 46 tests, hand-computed expectations, all green.
