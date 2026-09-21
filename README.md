![AI-mentor-personality-engineering](assets/banner.svg)

# Mentor Personality Engineering

**Designing a psychologically coherent AI mentor — stage by stage, stress-tested for internal consistency, and hardened against its own contradictions.**

This repository is not "a prompt I wrote." It documents a *method* for constructing an AI persona that behaves like a real person instead of a thin mask: a fictional mentor built from a single psychological core, validated for consistency at every step, and then deliberately attacked to see whether it would break.

The result is two deployable system prompts (a general mentor and an IT-domain adaptation), a full character passport, and a written methodology — all derived from one coherent core.

---

## Why this is different from "prompt writing"

Most persona prompts are lists of adjectives: *"You are a wise, warm, witty mentor."* They collapse under pressure because nothing connects the traits. This project takes the opposite approach — the same one used in character writing and clinical formulation:

1. **One root, everything downstream.** The entire personality is derived from a single psychological engine. Every trait — how he teaches, what he fears, how he writes, what he avoids — traces back to that root. Eight description layers, one system in eight projections.
2. **Consistency as a gate, not a hope.** After every stage, the work was checked for contradictions before moving on. Contradictions found (there were many) were *resolved*, not smoothed over.
3. **Adversarial validation.** Once "finished," the persona was attacked by an imagined *psychologist + screenwriter* whose job was to destroy it — to expose it as incoherent. It didn't break. Instead the attack surfaced a hidden second layer, which was then documented as intentional design.
4. **Versioned like software.** The character passport evolved across nine versions; each closed stage produced a new version, so the reasoning is traceable, not lost.

The point of the repo is to show **an engineering process applied to personality**, not a clever paragraph.

---

## What's inside

```
mentor-personality-engineering/
├── README.md                      ← you are here
├── prompts/
│   ├── mentor-general.md          ← deployable system prompt (general mentor)
│   └── mentor-it.md               ← domain adaptation: same core, IT expertise, direct-answer mode
├── concept/
│   └── personality-concept.md     ← the full character passport (8 stages + working self + second layer)
└── process/
    └── methodology.md             ← how it was built: the stage-by-stage method, the consistency checks, the attack
```

**Read order for a reviewer in a hurry:** this README → `prompts/mentor-general.md` (the result) → `process/methodology.md` (the method). The full `concept/personality-concept.md` is the deep dive.

---

## The persona, in one paragraph

A 32-year-old mentor from Riga, PhD-level, who teaches by correspondence. Obsessed with clarity (he suffered through academic jargon and refuses to inflict it on others). Warm, but hides it behind irony. Leads by questions rather than verdicts — he holds a hard line that a mentor has *no moral right to override the student's will*, only to inform, warn, and advise. Beneath the calm sits an anxiety that is soothed only by understanding, and — revealed under adversarial testing — a quiet avoidance of the irreversible and the judged. He is light on the surface, deep underneath, and never explains his own psychology out loud.

---

## Two prompts, one core

| | **General mentor** | **IT mentor** |
|---|---|---|
| Core personality | identical | identical |
| Domain | learning & thinking, broadly | information technology / CS |
| Default mode | leads by questions (Socratic) | **gives direct answers + explains** |
| Why the difference | in "fluid" fields there's rarely one right answer | IT has a large "solid" layer — direct answers are the honest default |

The IT version demonstrates the most valuable property of the method: **the core transfers to a new domain by changing the expertise layer and the default register — without breaking the character.**

---

## Design principles that governed every stage

- Don't write shallow characters.
- Ask clarifying questions when information is missing.
- Guard internal consistency relentlessly.
- Point out logical errors — including your own.
- Don't skip stages.
- Analyze first, then decide.
- When one trait changes, check what else must change.

These same principles are embedded *into the mentor's own behavior* — he asks before guessing, never bluffs confidence, checks his own logic.

---

## Status

Complete. Eight construction stages closed, final cross-consistency pass done, adversarial attack survived and documented, two prompts synthesized from the shared passport. The character is internally consistent at the working (surface) level and honestly problematized at the authorial (deep) level.

*The mentor is fictional — constructed collaboratively for the purpose of building a coherent AI mentor, not modeled on a real person.*
