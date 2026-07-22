# AI Humanizer / Writing Clarity Coach

A [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that helps students — especially non-native English speakers and less experienced writers — improve clarity and natural phrasing in their **own** academic writing, and teaches them to recognize AI-flavored prose patterns so they can self-edit in the future.

This is a coaching tool, not a ghostwriting tool. It exists to build a skill in the student, not to launder text. If that distinction matters to you, read [Scope and Integrity](#scope-and-integrity) before you use or distribute this.

**A note on the name.** The pattern-detection catalog this skill is built on originates from the same "AI humanizer" pattern-analysis techniques used by tools designed to make AI text undetectable — hence half the name, for discoverability and honest provenance. This project deliberately repurposes that detection layer for a different end: teaching students to recognize and self-edit those patterns, with an explanation-first output and a gate that refuses to just polish a wholesale AI-generated essay. Same underlying pattern catalog, different tool. See below for how that's enforced structurally, not just claimed.

## What it does

- Flags AI-flavored writing patterns (filler hedges, false ranges, copula avoidance, inflated significance language, rule-of-three padding, and 25 others) using a calibrated catalog, not vibes.
- Explains *why* a passage reads as generic or AI-flavored before it offers a rewrite — the explanation is not optional scaffolding, it's the point.
- Applies a "cluster rule": a single instance of formal or precise language is never flagged alone. Only patterns that co-occur several times in the same passage get treated as a real signal. This exists specifically to protect careful, correct writing by non-native speakers from being misdiagnosed as "sounding like AI."
- Comes with a second calibration file (`references/academic.md`) tuned for academic writing specifically, where required hedging, precise terminology, and labeled limitations sections would otherwise cause false positives.
- Includes an integrity gate: if the input looks like a complete, uniformly polished, wholesale AI-generated essay rather than an edited student draft, the skill says so and redirects toward outlining and coaching instead of quietly polishing it further.

## What it deliberately does not do

- It does not rewrite a student's argument, claims, evidence, or citations. Editing for clarity is not editing for content.
- It does not try to defeat a specific AI-detection product's scoring algorithm. The overlap between "sounds more natural" and "scores lower on a detector" is real and unavoidable, which is exactly why the integrity gate and explain-first output exist — see below.
- It does not compress or shorten a student's work under the banner of "clarity."

## Installation

Skills are just a folder with a `SKILL.md` file plus supporting reference files. Drop this repo's contents into your skills directory:

**Claude Code / Claude project skills:**
```bash
git clone https://github.com/<your-username>/ai-humanizer-writing-clarity-coach.git
cp -r ai-humanizer-writing-clarity-coach ~/.claude/skills/
```

**Claude.ai (if your workspace supports custom skills):**
Zip the folder and upload it via your workspace's skill upload interface. Check `https://support.claude.com` for the current upload flow, since this has changed over time.

Once installed, the skill triggers automatically when a student asks to "improve," "polish," "tighten," or "make this sound more natural," or asks why writing they wrote themselves "sounds like AI."

## Usage example

> **Student:** Can you help me tighten this paragraph? It sounds too stiff.
>
> *[pastes a paragraph they wrote]*

The skill will:
1. Identify which specific patterns are present (not just "this sounds off")
2. Explain each one in a sentence a student can actually reuse
3. Show a revision alongside the original
4. Close with a short "watch for this in your next draft" summary

## Scope and Integrity

**This tool is for editing a student's own substantively-authored draft. It is not for taking a fully AI-generated essay and dressing it up to pass as original student work for submission.**

Those are different tasks, even though the editing mechanics look similar on the surface. The skill handles this with two structural safeguards, not just a promise in this README:

1. **An integrity gate before editing.** The skill distinguishes an uneven, real student draft from a uniformly polished, wholesale AI-generated essay, and refuses to just clean up the latter — it redirects to actual coaching instead.
2. **Explain-then-revise output.** Every edit comes with a plain-language reason before the rewrite. A transcript of this tool in use looks like a tutoring session, not a laundering pass, because it is one.

Neither safeguard is airtight. A determined user can still ask for "just the clean version" and get one with the explanation attached but easy to ignore. If you're deploying this in an institutional setting (writing center, class, tutoring program), **loop in whoever owns academic integrity policy before wide distribution** — this repo does not substitute for that review, and the maintainers make no claim that it does.

If you're an instructor or writing center director evaluating this: the most useful adoption pattern found so far is a small pilot with direct feedback, tracking whether the "watch for this" summary changes a student's *next independent draft* — that's a real learning-outcomes signal, distinct from just producing cleaner one-off text. See `references/academic.md` for the academic-writing calibration notes if you want to extend the pattern catalog for a specific discipline.

## Repo structure

```
ai-humanizer-writing-clarity-coach/
├── SKILL.md                 # Core skill logic, scope, and output format
├── references/
│   ├── patterns.md          # 29-pattern catalog of AI-flavored writing tells
│   └── academic.md          # Calibration for academic writing specifically
├── LICENSE                  # MIT
└── README.md
```

## Contributing

Issues and PRs welcome, particularly:
- False-positive reports (patterns flagged in genuinely human, especially non-native-speaker, writing)
- Additional discipline-specific calibration notes (STEM, law, etc.) to extend `references/academic.md`
- Evidence from real pilot use — if you've tried this with actual students and have before/after data on whether it changed their independent writing, that's more valuable than another pattern rule

Please do not submit changes intended to make the skill better at evading AI detectors specifically, as opposed to improving actual writing clarity. PRs along those lines will be declined regardless of framing.

## License

MIT — see [LICENSE](LICENSE).
