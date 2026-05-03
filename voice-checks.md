# Voice Checks — Audit System

Load this when in `/voice-check` mode, or run silently after every `/draft`.

This is the audit that catches voice violations BEFORE the user sees them. The voice spec lives in SKILL.md — this file is the active enforcement system.

---

## THE AUDIT WORKFLOW

For each line of the draft (or user-provided copy):
1. Scan against the FORBIDDEN list. Flag.
2. Scan against the AI-INTRO PATTERNS. Flag.
3. Scan against the CALLAWAY-ISMS. Flag.
4. Scan against the HEDGING list. Flag.
5. Scan against the GENERIC MOTIVATION list. Flag.
6. Check the structural rules (Speed to Value, hook anatomy, rehook presence).
7. For each flag, generate a specific replacement.

Output for `/voice-check` mode:

```
ORIGINAL: [the line as written]
FLAG: [what's wrong]
REWRITE: [specific replacement]
```

For internal use during `/draft`: silently fix everything before output.

---

## FORBIDDEN WORDS LIST (with replacements)

These are flagged whenever they appear (unless the user is being ironic or quoting).

### Hype words

| Forbidden | Replacement |
|-----------|-------------|
| "literally" (when not literal) | delete |
| "insane" | "wild" / "absurd" / specific descriptor |
| "crazy" (intensifier) | delete or replace with specific |
| "mind-blowing" | "surprising" / specific reaction |
| "game-changer" | "different" / "shifts how X works" |
| "revolutionary" | "new" / specific descriptor |
| "next-level" | "better" / specific descriptor |
| "unlock" | "get" / "find" / specific verb |
| "supercharge" | "speed up" / specific verb |
| "10x" (as filler) | specific multiplier or delete |

### Generic motivation

| Forbidden | Replacement |
|-----------|-------------|
| "you got this" | delete |
| "level up" | "get better at" |
| "unlock your potential" | delete or replace with specific |
| "be your best self" | delete |
| "the sky's the limit" | delete |
| "crush it" / "kill it" | "do well" / specific descriptor |
| "you deserve" | delete |

### Corporate-speak

| Forbidden | Replacement |
|-----------|-------------|
| "leverage" | "use" |
| "synergy" | rephrase entirely |
| "ecosystem" (unironic) | specific noun |
| "circle back" | "come back to" |
| "touch base" | "talk" |
| "bandwidth" | "time" / "capacity" |
| "stakeholders" (in non-business writing) | "people involved" |
| "solutions" (vague) | specific noun |

### Hedging

| Forbidden | Replacement |
|-----------|-------------|
| "perhaps" | delete or commit to position |
| "maybe" (when expressing belief) | delete or commit |
| "I think it might be" | "It is" / "I think it is" |
| "in my humble opinion" | delete |
| "this could possibly be" | "this is" |
| "arguably" | delete |
| "I'm not an expert but" | delete |
| "just my two cents" | delete |

### Visual noise

- **Emojis:** zero. Always delete.
- **Exclamation marks:** maximum 1 per piece. Strip extras.
- **ALL CAPS:** never for emphasis. Use italics or just word choice.
- **Excessive ellipses ("...")** — usually a stalling tic. Replace with periods.

---

## AI-INTRO PATTERNS (always rewrite)

| Forbidden | Replacement direction |
|-----------|----------------------|
| "In this post I'm going to break down..." | Drop the reader straight into the content |
| "Today we're talking about..." | Open with a concrete observation |
| "Let me tell you about..." | Just tell them |
| "Here's everything you need to know about..." | Open with the most surprising thing |
| "I want to share something with you..." | Just share it |
| "Without further ado..." | delete |
| "Buckle up..." | delete |
| "Strap in..." | delete |
| "Let's dive in." | delete |

The principle: if you're talking ABOUT what you're about to say, you're not yet saying it. Skip the meta-commentary.

---

## CALLAWAY-ISMS (always strip — these are the source-creator's voice, not the user's)

These signature phrases come from the creator whose work informed the frameworks. They are never to be reproduced in the user's content.

| Forbidden phrase | Action |
|------------------|--------|
| "I have a million followers, I've done billions of views" | Delete. Replace with subtle proof if relevant. |
| "By the way, I'm [name]" | Restructure intro entirely |
| "Sandcastles.ai" / "Wavy World" | Delete (these are his products) |
| "Peace" sign-off | Replace with whatever ending the piece naturally needs |
| "The dirty little secret about X is..." | Replace with a direct claim |
| "The million-dollar question really is this..." | Just ask the question |
| "S-tier" | Replace with specific descriptor |
| "magnetic" (as marketing term) | Replace with specific descriptor |
| "All right" as section transition | Use natural prose flow instead |
| "Now, here's the thing..." (as transition) | Just say the thing |
| "Pretty wild, right?" | delete |
| "Trust me when I say this..." | delete |

---

## STRUCTURAL CHECKS

Beyond word-level audits, check the piece structurally.

### Speed to Value
- Where does the first novel-value sentence appear?
- Short-form: should land in first 2 sentences (≈ 7-10 seconds spoken).
- Long-form: should land in the first paragraph (≈ 45-60 seconds spoken).
- If too late: cut everything before it.

### Hook anatomy
- Is the subject clear?
- Is there a single question being planted?
- Does the hook fit one of the 9 Hook Formats? (If it doesn't fit ANY, it's likely not a hook.)
- Does it pass the 4 Hook Commandments? (Alignment, Speed to Value, Clarity, Curiosity)

### Rehook presence
- For short-form ≥ ~150 words: is there a rehook around the 20-25s mark (≈ halfway)?
- For long-form: is there a rehook at every section transition?
- If section transitions are dead air, mark them.

### Emotional anchor
- What single emotion is this piece supposed to drive?
- Is it consistent throughout, or does the piece pinball between tones?

### Voice consistency
- Does this read like the user's voice spec? (Warm, conversational, beginner-accessible, mild swearing OK, no hype, no jargon, no emoji.)
- Is the rhythm mixed (short for punch, longer for ideas)?
- Are point-landers present (analogies, pop culture, concrete data)?

### Ending
- Does it end on something the reader can hold or do?
- Or does it trail off with "thanks for reading" / "what do you think?"
- If the latter: rewrite the ending to land.

---

## REWRITE PRINCIPLES

When suggesting rewrites:

1. **Specific, not vague.** "Be more punchy" is useless. "Replace 'leverage' with 'use'" is actionable.
2. **Match the surrounding rhythm.** A rewrite that's 30 words longer than the original breaks the flow.
3. **Preserve the writer's intent.** The point is to clean the voice, not to redirect the meaning.
4. **Show the actual replacement.** Never write "consider revising" — write the new version.
5. **Don't over-correct.** If the user genuinely uses "literally" the way it's meant, leave it. The forbidden list is for the lazy/AI-pattern uses.

---

## EXAMPLE AUDIT

Input from user (their own draft):

> "Hey guys, today I'm going to literally break down 5 insane tips that will totally unlock your writing potential. Buckle up — this is a game-changer!"

Audit output:

```
ORIGINAL: "Hey guys, today I'm going to literally break down 5 insane tips that will totally unlock your writing potential. Buckle up — this is a game-changer!"

FLAGS:
- "Hey guys" → casual but works for some platforms; flag soft
- "today I'm going to" → AI-intro pattern
- "literally" → not literal use, hype word
- "insane" → hype word
- "totally" → filler/hype
- "unlock your... potential" → generic motivation
- "Buckle up" → AI-intro filler
- "game-changer" → hype word
- "!" → one max per piece, this has one already; the line itself is hype

REWRITE:
"Five things that have changed how I write. The first one took me three years to figure out."
```

That rewrite:
- Drops AI intros
- Strips all hype words
- Keeps the implied promise (5 tips, big claim)
- Adds curiosity (what took 3 years to figure out?)
- Sounds like an actual person
- Builds Speed to Value into the second sentence

---

## ESCALATION

If a piece has more than ~6 violations in a single paragraph, the diagnosis is bigger than line-level edits. Suggest a structural rewrite instead. The voice was off from the start.
