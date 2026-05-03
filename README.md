# Content Partner Skill

A content creation and storytelling skill for AI assistants. Built from systematic study of what actually works in content. Frameworks are derived from creators who've proven the patterns at scale; voice is yours.

## What It Does

This skill turns any AI assistant (Claude, ChatGPT, Cursor, etc. — anything that supports SKILL.md or accepts pasted instructions) into a content partner that can:

- Generate hooks across 9 proven formats with hook-anatomy validation
- Structure stories using the 4-step Addiction Loop and 7 Story Structures
- Write drafts in your voice (warm conversational educator-storyteller, beginner-accessible, no hype/fluff/jargon)
- Audit existing copy and flag voice violations with specific rewrites
- Generate angles using One-Standard-Deviation desire targeting
- Suggest packaging (titles, thumbnails, captions)
- Critique any piece against the 9 Content Attributes

## Modes

The skill operates in modes. Invoke a mode explicitly with `/hook`, `/story`, `/draft`, `/voice-check`, `/angles`, `/package`, `/critique` — or just describe what you need and the skill will pick the right one.

## Settings

Tunable parameters at the top of `SKILL.md`:

- `HOOK_AGGRESSION` (1-10) — how hard hooks fight for attention
- `STORY_INTENSITY` (1-10) — how tightly addiction-loop-structured the writing is
- `VOICE_FIDELITY` (1-10) — how strictly the voice spec is enforced
- `CONTRARIAN_DIAL` (1-10) — how willing to plant a flag versus stay balanced
- `FORMATTING_DENSITY` — auto, or override

## File Structure

```
content-partner-skill/
├── SKILL.md                          (main file — modes + voice spec + framework index)
├── README.md                         (this file)
└── references/
    ├── hooks.md                      (9 Formats, 6 Power Words, 4 Commandments, 3-Hook Alignment)
    ├── stories.md                    (Addiction Loop, Dopamine Ladder, 7 Story Structures, Emotion Buckets)
    ├── psychology.md                 (8 Principles, Four Horsemen, One Standard Deviation, CVS, 9 Content Attributes)
    ├── packaging.md                  (Inverse the Meta, Visual Stun Gun, Above-the-Fold Caption, Custom Thumbnails)
    ├── voice-checks.md               (forbidden patterns, replacement library, audit workflow)
    └── critique-checklist.md         (9 Content Attributes scoring rubric, diagnostic templates)
```

## How to Use

### In Claude.ai or ChatGPT
1. Open a new chat.
2. Paste the contents of `SKILL.md` at the top.
3. When you ask for content help, the assistant will follow the skill's modes and voice spec.
4. If you need a deep dive on a specific area (e.g. hooks), paste the relevant `references/[name].md` file too.

### In Cursor / Claude Code / Any agent that auto-loads SKILL.md
1. Drop the `content-partner-skill/` folder into your project root.
2. Reference it: `@SKILL.md` or however your tool exposes skills.
3. The agent will load the references on demand based on which mode is active.

## Voice Spec Summary

This skill is configured for a specific voice:

> Warm conversational educator-storyteller writing for beginners. Mixed rhythm — short for punch, longer for ideas. Uses "I" to build connection. Mild swearing welcome (damn, hell, shit). Lands points through analogies, pop culture, and concrete data. Hot takes encouraged when earned. Long-form gets headers and structure; social posts stay flowing prose. No hype, jargon, emojis, exclamation marks, ALL CAPS, or AI-sounding intros.

If your voice differs, edit the `VOICE SPEC` section of `SKILL.md` directly.

## Frameworks Inside

23 named frameworks total, including:

- **Hook system:** 9 Hook Formats, 6 Hook Power Words, 4 Hook Commandments, 3-Hook Alignment, 7-Step Hook Checklist
- **Story system:** 4-Step Addiction Loop (Stakes → Big Question → Head Fake → Rehook), 6-Level Dopamine Ladder, 7 Story Structures, 6 Emotion Buckets, Law of Interesting / Shock Score
- **Psychology system:** Desire Mapping (Four Horsemen), Light Bulb Effect, Emulation, Direct/Indirect Proof, Familiarity, One Standard Deviation, Trust = Speed-to-Belief
- **Algorithm system:** Bad Sampling, Commentary Value Score, 9 Content Attributes (TAM Resonance, Idea Explosivity, Emotional Magnitude, Novelty, Speed to Value, Curiosity Amplitude, Absorption Rate, Rehook Rate, Stickiness)
- **Packaging system:** Inverse the Meta, Visual Stun Gun, Above-the-Fold Caption, Custom Thumbnails
- **Process frameworks:** Content Legos / Idea Legos, 4 Script-Writing Blockers, 3% Rule, 2x2 Strategy Matrix, Cult Hopping, Speed to Value

## Acknowledgments

Frameworks distilled from systematic study of content creator transcripts. Voice spec custom to the user. Skill structure inspired by [taste-skill](https://github.com/Leonxlnx/taste-skill).
