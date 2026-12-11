# Daily and weekly leisure schedule: prompt and template

**Leisure is a biological and psychological necessity.** It can support mood regulation, attention restoration, and mental balance.

This standalone, editable template works on paper or in any text editor or text-based assistant; no app, account, or repository is required. It organizes timing and review, not activity content. The participant chooses what leisure means for them; do not prescribe, rank, recommend, or prefer any activity.

## Schedule-organizing instructions

Organize participant-chosen leisure into a daily or weekly plan. Exclude work, study, chores, errands, and obligations disguised as leisure.

1. Use exactly two session types with these exact labels: **real-world** and **digital**. Real-world uses the physical world as its main medium; digital uses a screen, device, or internet. Split a session if its medium changes. Each session has exactly one type.
2. Real-world is the default. Where practical, reduce planned digital minutes and shift that time to participant-chosen real-world sessions; if no suitable session is chosen, leave the time unplanned. Do not prescribe, rank, or prefer activity content. Digital leisure is not inherently harmful; the cap is a neutral planning constraint, not a judgment.
3. Organize session count, timing, and duration only. Keep the activity field optional and participant-controlled. Where practical, keep sessions self-sufficient and feasible with resources already available; do not assume spending, subscriptions, special equipment, or another person's participation.
4. Adapt the structure to time, energy, access, safety, and context without publishing sensitive details.
5. Every digital session needs a short reason and an offline/real-world alternative. Leave these fields blank for real-world sessions.
6. Every session must have a post-session evaluation with exactly these three prompts: “What did it take?”, “What did it give?”, and “Would you repeat it?” The answer to the last prompt must be yes / no / with conditions. Do not add extra post-session evaluation prompts.
7. Include a weekly review of mood/restoration, digital-cap compliance, and possible offline/real-world alternatives.
8. Keep personal constraints and reflection answers private. Public copies exclude identifying or sensitive details and private reflections.

## Weekly digital-cap calculation

Calculate the cap separately for each consecutive seven-day week. A plan shorter than seven days is a partial first week: calculate using all planned leisure sessions in that period and label it as a partial week. For plans spanning multiple weeks, show a separate calculation for each seven-day week and any final partial week. Never combine multiple weeks into one calculation to hide an over-cap week.

- Total planned leisure minutes (T) = minutes for **all** planned leisure sessions in that week, both types.
- Planned digital minutes (D) = minutes for **all** digital sessions in that same week.
- Digital share = planned digital minutes ÷ total planned leisure minutes × 100 = D ÷ T × 100.
- 20% ceiling = floor(T × 0.20) minutes.
- If a lower participant/configured limit is expressed as a percentage p, convert it separately for each week to minutes: floor(T × p ÷ 100). If both a minute limit and a percentage limit apply, use the lower converted minute value.
- Applicable cap = the lowest of the 20% ceiling, the core protocol's 480-minute weekly digital maximum, any lower participant/configured minute limit, and any lower percentage limit converted to minutes. The core protocol's 50% allowance must never raise this stricter 20% ceiling.
- Show T, D, the formula with substituted numbers, the percentage, and the applicable cap. Confirm D is within the applicable cap and the digital share is no more than 20%.
- If a plan exceeds the cap, revise it before presenting it. Count every planned session consistently; do not omit sessions from T or D.
- If T is zero, the share is undefined and that week cannot pass validation; add planned leisure minutes before use. Do not plan digital minutes until T is positive.

**Arithmetic illustration only:** if T = 120 and D = 10 minutes, then 10 ÷ 120 × 100 = 8.3%. The 20% ceiling is floor(120 × 0.20) = 24 minutes. If no stricter limit applies, the applicable cap is 24 minutes; 10 ≤ 24 and 8.3% ≤ 20%, so the plan is within the cap.

## Editable schedule

Use one row per session, not one row per day if there are multiple sessions. Add rows as needed. The activity field is optional; the participant chooses the content.

| Day/date | Window | Activity label (optional) | Type (real-world/digital) | Minutes | Digital reason | Offline/real-world alternative |
|---|---|---|---|---:|---|---|
| | | | real-world | | | |
| | | | real-world | | | |
| | | | real-world | | | |

For every digital row, choose type **digital** and fill in both the reason and offline/real-world alternative. Keep the total and cap calculation below aligned with every row in the same week.

## Post-session evaluation

Complete this for every session. These are the only post-session evaluation prompts.

| Day/date and session | What did it take? | What did it give? | Would you repeat it? (yes / no / with conditions) |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

## Weekly cap check

- Week/date range: ____________________
- Total planned leisure minutes (T): ______
- Planned digital minutes (D): ______
- Calculation: D ÷ T × 100 = ______ ÷ ______ × 100 = ______%
- 20% ceiling: floor(T × 0.20) = ______ minutes
- Any stricter applicable minute limit and source: ____________________
- Any stricter applicable percentage limit and source: ______% → floor(T × ______ ÷ 100) = ______ minutes
- Applicable cap (lowest limit): ______ minutes
- Compliance: D ≤ applicable cap? Yes / No. Digital share ≤ 20%? Yes / No.
- If either answer is No, revise the plan and recalculate before using it.

## Weekly review

- What helped mood or restoration? ____________________
- Actual total leisure minutes: ______ · Actual digital minutes: ______
- Actual digital share (if actual total > 0): actual digital minutes ÷ actual total leisure minutes × 100 = ______ ÷ ______ × 100 = ______%
- Actual 20% ceiling: floor(actual total leisure minutes × 0.20) = ______ minutes
- Any lower actual/configured minute limit: ______ minutes
- Any lower actual/configured percentage limit: ______% → floor(actual total leisure minutes × ______ ÷ 100) = ______ minutes
- Actual applicable cap = lowest of the actual 20% ceiling, 480 minutes, and any lower configured limits = ______ minutes
- Was actual digital time within the actual applicable cap? Yes / No / With conditions
- If actual total leisure minutes are zero, the share is undefined and actual cap compliance cannot be determined.
- What could replace digital time with an offline/real-world option, if useful? ____________________
- What small adjustment, if any, would support restoration next week? ____________________

Keep this review private. If sharing a template or example, remove personal reflections and identifying or sensitive details.

## Propose → Review → Approve → Publish

Prepare an anonymized, editable Markdown draft in the configured proposal workflow. Review leisure-only scope, participant choice, exact session types, digital reasons and alternatives, visible weekly cap arithmetic, all three evaluation prompts for every session, weekly review, privacy, portability, and standalone usability. An authorized human maintainer must explicitly approve the exact proposed version. Opening a PR, passing checks, or an automation run is not approval. Publish only after verified approval; never auto-publish or write an unapproved draft into the canonical community collection.

## Standalone and portability check

- [ ] Usable as copied plain text or Markdown without an app, account, repository, or network.
- [ ] Editable by the participant; activity content is not prescribed or ranked.
- [ ] Exactly two session types are used: real-world and digital.
- [ ] Every digital session has a reason and an offline/real-world alternative.
- [ ] Each session has the exact three evaluation prompts.
- [ ] Every week shows total minutes, digital minutes, formula, percentage, ceiling, applicable cap, and compliance.
- [ ] Weekly mood/restoration review and possible offline alternatives are included.
- [ ] No sensitive personal reflections are required or published.
- [ ] Canonical publication requires explicit approval of the exact version.

Keep private notes local and share only deliberately anonymized content.
