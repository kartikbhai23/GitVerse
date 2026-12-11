# Starstruck Achievement Guide & Open Source Star Growth Playbook

The **Starstruck** achievement on GitHub celebrates maintainers and creators whose open-source repository earns sustained community interest through stars.

---

## Starstruck Tiers

Starstruck has **4 milestone tiers**, all evaluated on a **single non-forked repository**:

| Tier | Multiplier | Stars Required |
|---|---|---|
| Base | x1 | **16** |
| Bronze | x2 | **128** |
| Silver | x3 | **512** |
| Gold | x4 | **4096** |

> Tiers: `16 · 128 · 512 · 4096`

---

## Important GitHub Rules

1. **Single-Repository Thresholds:**
   Star counts do **not** sum across multiple repositories. You must reach 16, 128, 512, or 4096 stars on **one** repository to unlock the corresponding tier.
2. **Forked Repositories Do Not Count:**
   Stars on forked repositories are excluded from Starstruck eligibility (this rule is also enforced in GitVerse's counter logic in `internal/counters/counters.go` and catalog definitions in `internal/catalog/catalog.go`).

---

## How GitVerse Tracks Starstruck

GitVerse tracks your Starstruck progress by:
- Querying the **live GitHub API** for the highest star count among your **non-forked** repositories.
- Comparing that live star count against the `16 · 128 · 512 · 4096` tier thresholds to show your current tier and how many stars remain until the next milestone.
- Distinguishing between your live API star count and GitHub's named milestone repository on your profile.

---

## Ethical Open Source Star Growth Playbook

Growing stars sustainably comes down to making your project easy to discover, understand, and adopt:

- **Write a Clear, Actionable README:** Lead with a one-sentence summary of what the project does, who it is for, and a quickstart command or installation snippet.
- **Include Visuals & Demos:** Add screenshots, GIFs, or short terminal recordings so visitors immediately see the value before cloning.
- **Add Beginner-Friendly Issues:** Label approachable tasks with `good first issue` and `help wanted`, and include clear acceptance criteria so new contributors can succeed.
- **Share in Developer Communities:** Post thoughtful write-ups or release announcements on relevant forums (e.g., Hacker News, Reddit, Dev.to, Lobsters, or language-specific Discords) when you ship meaningful features.
- **Maintain Responsiveness:** Acknowledge issues and review pull requests promptly—active maintenance builds trust and organic word-of-mouth.
