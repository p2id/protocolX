# Leisure schedule: prompt and optional interactive tool

**Leisure is a biological and psychological necessity, not a luxury.** It can support mood regulation, attention restoration, and mental balance. This method organizes schedules for restoration, not productivity.

The prompt/template works in any text editor or text-based assistant, on paper, or outside this repository. The browser tool is optional.

- [Portable daily and weekly prompt/template](01-KITS/daily-and-weekly-leisure-schedule.md)
- [Optional interactive schedule organizer](docs/leisure-loop/index.html)
- [Generator documentation and hosting status](docs/leisure-loop/README.md)
- [Canonical community schedule folder and review process](01-KITS/community-schedules/README.md)
- [Legacy activity-suggestion scope note](01-KITS/activity-suggestion-refresh.md)

## Schedule rules

- Leisure only: no work, study, chores, errands, or obligations disguised as leisure.
- Exactly two session types, using these exact lowercase labels: real-world and digital. Real-world is the default; where practical, reduce planned digital minutes and shift that time to participant-chosen real-world sessions or leave it unplanned.
- The template and generator organize schedule structure only. They do not invent, prescribe, rank, or prefer activity content; the participant chooses a label or leaves it blank.
- Every digital session needs a short reason and an offline/real-world alternative.
- Every session includes exactly these prompts: “What did it take?”, “What did it give?”, and “Would you repeat it?” (yes / no / with conditions).
- Every schedule includes a weekly review of mood/restoration, cap compliance, and possible offline/real-world alternatives.
- Digital minutes must be no more than 20% of total planned leisure time, or any lower applicable participant/configured/core-protocol limit. If a lower limit is expressed as a percentage, convert it separately for each week to minutes using floor(weekly total × percentage ÷ 100).
- Show the arithmetic: planned digital minutes ÷ total planned leisure minutes × 100 = digital share. The applicable cap is the lowest of the 20% ceiling, the core protocol's 480-minute weekly maximum, and any lower applicable limit. Revise an over-cap plan before presenting it.
- The cap is a neutral planning constraint, not a judgment that digital leisure is inherently harmful.
- Keep personal constraints and reflections private. Public proposals exclude identifying details and private reflection answers.

## Publication and community review

The required path is **Propose → Review → Approve → Publish**. The interactive tool downloads a local Markdown PR draft only; a person must submit it in a GitHub pull request. An authorized human maintainer must explicitly approve the exact proposed version before merge and publication in 01-KITS/community-schedules/.

## Public access

The static app source is available at [docs/leisure-loop/index.html](docs/leisure-loop/index.html). Interim public browser preview: [Open the generator via raw.githack](https://raw.githack.com/p2id/protocolX/main/docs/leisure-loop/index.html). This third-party service has no formal uptime guarantee. The intended first-party address is https://p2id.github.io/protocolX/; GitHub Pages must be enabled with GitHub Actions selected, and the URL must not be called live until a successful deployment is verified. The source can also be downloaded and run locally.

The prompt and tool are free to copy, edit, translate, and adapt. Keep personal constraints and reflections private unless deliberately anonymized for sharing.