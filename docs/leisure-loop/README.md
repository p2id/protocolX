# Leisure schedule organizer

A dependency-free, editable static HTML tool for organizing participant-chosen leisure into a schedule. Leisure can support mood regulation, attention restoration, and mental balance.

## Run locally

Open index.html in a modern browser. No build step, server, analytics, remote script, or account is required. Inputs stay in the browser; no input is sent to a server. The contribution action only downloads a local Markdown draft. Any later submission or sharing is a separate, deliberate action. The tool can be copied and adapted outside this repository.

## Schedule organization

- Configure schedule length, available minutes, structure, output format, a shared minute-based weekly digital maximum, an optional shared percentage maximum, and the number of digital sessions to try to include. Both limits are applied independently to each week. If minute or percentage limits differ by week, use the standalone template for per-week values.
- The tool organizes session count, type, and duration only. It does not invent, prescribe, rank, or prefer activity content. The participant supplies an activity label or leaves it blank.
- Exactly two session types: real-world and digital, using those exact lowercase labels. Real-world is the default; where practical, reduce planned digital minutes and shift that time to participant-chosen real-world sessions or leave it unplanned.
- Every digital session requires a short reason and an offline/real-world alternative.
- Every session includes exactly these post-session prompts: “What did it take?”, “What did it give?”, and “Would you repeat it?” (yes / no / with conditions).
- Live validation shows planned digital minutes, total planned leisure minutes, the share formula, the 20% ceiling, any lower percentage limit converted separately for each week, the applicable cap, and compliance. Plans shorter than seven days and final incomplete weeks are labelled and calculated as partial weeks.
- Weekly review recalculates the actual 20% ceiling and actual applicable cap from actual leisure minutes, and records mood/restoration and offline alternatives.
- The 20% cap is mandatory. The effective cap is the lowest of the 20% ceiling, the core protocol's 480-minute weekly maximum, and any lower participant/configured limit.
- Public export includes blank review prompts but excludes entered private reflections and weekly-review answers. Review participant-entered labels and digital reasons for identifying details before sharing.

## Digital-cap arithmetic

Planned digital minutes ÷ total planned leisure minutes × 100 = digital share. The 20% ceiling in minutes is floor(total planned leisure minutes × 0.20). Any lower percentage limit is converted separately for each week to minutes using floor(weekly total × percentage ÷ 100). The optional organizer accepts one minute-based maximum and one percentage-based maximum shared across weeks; each is applied or converted separately to every week. If a configured limit differs by week, use the standalone template. Confirm the share is at most 20% and planned digital minutes are within the lowest applicable cap. The weekly review recalculates the actual 20% ceiling and applicable cap from actual totals. Revise any over-cap plan before export or proposal. The cap is a neutral planning constraint, not a judgment about digital leisure.

## Community publication

Canonical approved schedules belong in 01-KITS/community-schedules/. The process is **Propose → Review → Approve → Publish**. The contribution button downloads a standalone Markdown draft for submission through a pull request; it does not create an issue or PR, write to the repository, or publish to the canonical folder. An authorized human maintainer must explicitly approve the exact proposed version before merge. See [the community folder guide](../../01-KITS/community-schedules/README.md).

## Public hosting

The repository's GitHub Pages workflow is configured to deploy this folder, but GitHub Pages must be enabled under Settings → Pages with GitHub Actions selected. Do not claim the Pages URL is live before a successful deployment is verified.

Interim public browser preview: [Open the generator via raw.githack](https://raw.githack.com/p2id/protocolX/main/docs/leisure-loop/index.html). This third-party service has no formal uptime guarantee. The first-party Pages address https://p2id.github.io/protocolX/ is not considered live until a successful deployment is verified. The public source at [GitHub](https://github.com/p2id/protocolX/blob/main/docs/leisure-loop/index.html) can be downloaded and run locally.