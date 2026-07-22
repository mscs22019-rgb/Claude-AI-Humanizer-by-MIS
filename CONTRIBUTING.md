# Contributing

Thanks for considering a contribution. A few ground rules to keep this useful and defensible for the people it's meant to serve:

## What's welcome

- **False-positive reports.** If the skill flagged a passage that was genuinely human-written — especially from a non-native English speaker writing carefully and correctly — open an issue with the passage (or a close paraphrase if it's not yours to share) and which pattern(s) fired. This is the single most valuable kind of feedback: over-flagging correct writing is the main way this tool could cause harm to exactly the students it's meant to help.
- **New discipline calibrations.** `references/academic.md` currently covers general academic writing. STEM, law, and other discipline-specific calibration notes (where does required hedging or terminology in that field get misread as an AI tell?) are welcome as additions.
- **Pilot data.** If you've used this with real students, before/after evidence on whether the "watch for this" summary changed their independent writing is more useful than another pattern tweak.
- **Bug fixes and clarity improvements to `SKILL.md` itself.**

## What will be declined

- Any change whose primary purpose is making output score lower on a specific AI-detection product, rather than making writing genuinely clearer. This includes changes framed as "improving naturalness" where the actual test case in the PR is a detector score. The distinction matters for what this tool is allowed to be used for; see the Scope and Integrity section in the README.
- Changes that weaken or remove the integrity gate (the check for wholesale AI-generated input) without a clearly better replacement mechanism.
- Changes that remove or make skippable-by-default the explanation step in the output format. The explanation is the point of the tool, not optional scaffolding.

## Process

1. Open an issue first for anything non-trivial, so we can agree on direction before you put in the work.
2. Keep PRs scoped to one change.
3. If you're adding or modifying pattern entries in `references/patterns.md`, include a before/after example, matching the existing format.
