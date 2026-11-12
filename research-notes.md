# no-show-reducer - research notes (2026-11-12)

## What it is

An appointment no-show audit for a small service business. The owner drops
in a booking CSV and gets: their own no-show rate and its cost, the rate
broken down by service, day of week, lead time and reminder status, a risk
flag on each upcoming booking, the confirm/remind/reschedule messages to
send, and one policy recommendation that fits the numbers. Audit first;
reminders are the output, not the product.

Scope: clinics, dentists, physiotherapists, tutors, tradespeople. NOT
salons: salon no-shows run 1-4% (Zenoti 2026 platform data), so building
for salons would solve a 2% problem.

## The numbers (all verified live, 2026-11-12, secondary sources)

### How common no-shows are

- **Dantas et al. 2018, Health Policy** - systematic review of **105
  studies**: average no-show rate about **23%** across specialties,
  ranging from 13.2% in Oceania to 43% in Africa. Dental 15-25%,
  primary care 19%, specialist 10-12%, behavioral health 30-40%.
  (Verified via 4 agreeing secondary pages: easyclinic.io,
  skdul.ai, avaritcall.com, helpware.com.)
- **Kheirkhah et al. 2016, BMC Health Services Research** - **18.8%**
  mean across 10 US clinics; average cost **$196 per no-show** (2008
  dollars); gastroenterology 25.7%, audiology 12.6%. (Secondary page,
  morning run.)

### What cuts them

- **Hasvold & Wootton 2011, J Telemed Telecare** - systematic review of
  **29 studies**: reminders cut non-attendance by a weighted mean **34%
  relative** reduction. Automated reminders 29%, manual phone calls 39%.
  (Verified via 3 agreeing secondary pages.)
- **Gurol-Urganci et al., Cochrane 2013** - text reminders raised
  attendance from **67.8% to 78.6%**. Trial counts disagree across
  secondary sources (7 trials/5,841 patients vs 8 trials/6,615), so the
  skill quotes the percentages only, never the trial count.
- **Robotham et al., BMJ Open 2016** - meta-analysis of 21 RCTs: text
  reminders 15% no-show vs 21% without (25% relative reduction).

### The two strongest predictors

Dantas 2018: **long lead time** and **a previous no-show** are the
strongest predictors of a future no-show. The risk score is built on
exactly these two, plus no confirmation and no reminder sent.

## The lane (fresh, 2026-11-12 - the morning "0 results" check was wrong)

The morning replacements file said "GitHub query total 0". That query was
a repo search for "claude skill appointment no-show reminder". A code
search for "no-show in:path SKILL.md" returns 28 results. The lane is NOT
empty. The closest skills:

1. **SkillMedev/skills `skills/no-show-reduction/SKILL.md`** (repo 25
   stars, created 2026-07-05, read in full). A prompt-only playbook for a
   local service business: measure the rate by hand (red line >10%
   systemic, <5% healthy), a three-rung reminder ladder with full scripts
   (booking confirmation, day-before SMS, morning-of SMS with the tech's
   name and photo), confirmation-required vs assumed by slot value,
   deposit rules (4+ tech-hours or ordered materials, 10-20% or flat
   $100), a reschedule-not-cancel script, same-day no-show SMS, repeat
   offender escalation (2 no-shows = confirmation-required permanently,
   3 = deposit required), monthly re-measure. Worked example Summit
   Plumbing, 14% no-show. One SKILL.md file, no CLI, no CSV input, no
   tests, no per-booking risk flags, no segment breakdown.
2. **Chili-Piper/mcp-assets `skills/no-show-analyzer/SKILL.md`** -
   analyzes Chili Piper sales-meeting no-shows by trigger, route, rep or
   workspace. Needs the Chili Piper MCP and Salesforce. Enterprise sales
   meetings, not local service businesses. Adjacent only.
3. **CALLE-AI/awesome-phone-call-agents `skills/no-show-shield`** -
   phone-call agents. Adjacent only.
4. **samber/dev-event-organizer-skills
   `skills/event-no-show-management`** - events, not appointments.
   Adjacent only.
5. **hugrowth98/superfounder-os cold-call no-show sub-skill** - cold
   calls. Adjacent only.

Agensi, site search 2026-11-12: no dedicated no-show skill. Nearest:
"Appointment Keeper" bundle ($39, personal logistics, not business
no-shows); "AI Sales & Appointment Automation Architect" (a blueprint,
needs integrations). General web: "Salon and Spa Operations" (mcpmarket)
does no-show RECOVERY sequences for salons; "No-show Killer" (Makani
Tech, free n8n + Claude workflow, Oct 2026) sends WhatsApp reminders at
24h/2h, needs WhatsApp Business API + Anthropic key - a workflow, not a
skill. Zavis is a SaaS product.

## The difference (why this skill still gets built)

SkillMedev is guidance: it tells the owner what to do. This skill is a
tool that works from the owner's own booking data:

- **Computed from the CSV, not counted by hand.** Rate and cost by
  service, day of week, lead-time bucket and reminder status. The owner
  sees WHERE the no-shows come from, not just how many.
- **Risk flags on upcoming bookings, before they happen.** A score from
  the Dantas predictors (lead time, prior no-shows) plus no confirmation
  and no reminder sent. SkillMedev has no per-booking risk scoring.
- **Drafts from data.** Confirm, remind and reschedule messages carry the
  customer's name, service, date, time and fee from the booking itself.
- **One policy recommendation from the numbers.** Deposit, card-on-file
  or reminder timing, chosen by which pattern the data shows - not a
  fixed ladder for every business.
- **Tested, deterministic, stdlib only.** 40+ tests with hand-computed
  expectations. SkillMedev ships no code and no tests.

The README states SkillMedev plainly. The skill never claims an empty
lane.

## Honest limits

- The skill measures and drafts. It does not send reminders and does not
  connect to any booking system in v0.1.0. The owner exports a CSV.
- The 34% reminder effect is a scenario input from the owner's own lost
  revenue, never a promise of what this business will recover.
- The risk score is a ranking aid from two published predictors plus
  confirmation/reminder status. It is not a prediction for any single
  booking.
- The verdict bands (HEALTHY up to 5%, NEEDS WORK 5-15%, LEAKING above
  15%) follow SkillMedev's red lines and the clinic averages, not a
  clinical standard.
- Cancelled appointments are reported separately and excluded from the
  no-show rate: a cancellation that frees the slot in time is not a
  no-show.
