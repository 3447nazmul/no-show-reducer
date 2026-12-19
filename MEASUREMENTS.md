# no-show-reducer — measurements (2026-11-12)

Re-verified 2026-11-17: Zenoti 2026 platform data (salon no-shows
1-4%) stands; annual figure, no newer edition. Tests 46/46 green.

## Tests

- Suite: `tests/test_no_show_reducer.py`, 46 tests.
- Result: **46/46 OK, 4 consecutive runs**, about 2.0s per run.
- Every expected value is hand-computed from the sample CSVs or from small
  synthetic CSVs built inside the tests. Nothing is copied from the
  script's own output.

## Fix round (what hand-computation caught)

The first full run was 46/46 green, because the expectations were
re-computed by hand before the run (the script was right each time):

1. **The clinic's second Maria Santos row changes five numbers at once.**
   Maria no-shows twice (Nov 4 and Oct 21), so the clinic rate is 5/16 =
   31.2%, not 4/16 = 25.0%; lost revenue is 640, not 520; the cleaning
   segment is 60.0%, not 40.0%; the Wednesday segment is 66.7%; and the
   week of Oct 19 is 20.0%. All five are asserted.
2. **The follow-up window is inclusive.** Alan Turner (Nov 5, exactly 7
   days before Nov 12) is inside the 7-day window; Maria Santos (Nov 4,
   8 days) is outside. The boundary is asserted in both directions.
3. **The reminder rule needs 5 in each group.** The trades sample has
   only 3 unreminded decided appointments, so the reminder rule does
   not fire even though the reminded rate is 0% and the unreminded rate
   is 66.7%. The policy correctly falls through to long-lead.
4. **Three ResourceWarnings** (unclosed files in the safety tests) were
   fixed by using `with open(...)` before the final runs.

No real script bug was found during the build. The script, the tests and
all Markdown files contain no em or en dashes (checked=0).

## Demo results (hand-verified)

### Dental clinic: `samples/clinic-appointments.csv` (20 rows)

- LEAKING, rate 31.2% (5 of 16 decided). Lost 640, average 128 per
  no-show, recoverable scenario 218 (34% of lost revenue).
- With a reminder: 9.1% no-show. Without one: 80.0%.
- Cleaning no-shows at 60.0%, check-ups at 14.3%, fillings at 25.0%.
- Weekly trend: 20.0%, then 50.0%, then 50.0% - getting worse, not
  better.
- Repeat no-shows: Maria Santos, 2 no-shows, 240 lost, put on
  confirmation-required.
- At risk: Omar Farouk, HIGH (score 6); Zoe Adams, LOW (score 0).
- Follow-up: Carla Mendes only (the other no-shows are older than 7
  days).
- Policy: install the reminder ladder.
- Full plan: `samples/sample_output.md`.

### Plumbing trade: `samples/trades-appointments.csv` (13 rows + 1 duplicate)

- LEAKING, rate 20.0% (2 of 10 decided). Lost 630, recoverable
  scenario 214.
- Both no-shows were booked 16 days ahead. Policy: shorten the booking
  window for long-lead bookings.
- 1 problem row: duplicate appointment_id T001, skipped and listed.
- Full plan: `samples/sample_output_trades.md`.

### Tutoring: `samples/tutor-appointments.csv` (12 rows)

- NEEDS WORK, rate 11.1% (1 of 9 decided). Lost 40, recoverable
  scenario 14.
- No segment stands out. Policy: keep the ladder, re-measure monthly.
- Risk: Nina Ross MEDIUM (score 3), Sam Ahmed LOW (score 0).
- All weekday segments folded (fewer than 3 decided per day).

## Files (20)

CHANGELOG.md, LICENSE, README.md, SKILL.md, skill.yaml,
config/fixtures.json, config/no-show-windows.json,
docs/audit-guide.md, docs/evidence.md, docs/reminder-guide.md,
research-notes.md, review-notes.md, MEASUREMENTS.md,
samples/clinic-appointments.csv, samples/trades-appointments.csv,
samples/tutor-appointments.csv, samples/sample_output.md,
samples/sample_output_trades.md,
scripts/no_show_reducer.py (778 lines),
tests/test_no_show_reducer.py (498 lines, 46 tests).

## Integrity

- `scripts/no_show_reducer.py` sha256:
  `c61289f19c3a762eab667e8983ac8fca05c47a7c1e6ffd32c4932293ab702215`
- Standard library only. No network code: the test suite asserts the script
  source contains no socket, urllib, requests or http.client use.
- The CLI writes nothing to disk unless `--out` is given (asserted by a
  test that runs it in an empty directory and checks the directory is
  still empty).
- The input CSV is read-only by design. Nothing is ever written back to it.

## How it beats the closest skill (SkillMedev no-show-reduction)

SkillMedev is a prompt-only playbook: it tells the owner to count the
rate by hand, follow a ladder, take deposits and track repeat offenders
by memory. This skill does the work from the booking CSV: the rate and
cost by segment, a weekly trend, a risk score on every upcoming booking,
a repeat-offender list computed from the data, drafts carrying the real
booking details, and one policy chosen by the numbers. Same audience,
same problem, a tool instead of instructions. The README states the
difference plainly and never claims an empty lane.

## Honest limits (also in the README)

- The skill measures and drafts. It does not send reminders and does not
  connect to any booking system in v0.1.0.
- The 34% reminder effect is a scenario input on the owner's own lost
  revenue, never a promise of what this business will recover.
- The risk score is a ranking aid. It never predicts a single booking.
- The verdict bands follow SkillMedev's red lines and the clinic
  averages, not a clinical standard.
- The Dantas, Hasvold & Wootton, Cochrane and Robotham figures were
  verified through agreeing secondary sources, not the primary papers.
  The evidence doc says so for each one. Cochrane trial counts disagree
  across secondary sources, so the skill quotes the percentages only.
