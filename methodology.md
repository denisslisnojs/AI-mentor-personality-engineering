# Methodology — How the persona was built

This document describes the *process*, which is the real deliverable. Anyone can write a persona prompt; the value here is a repeatable method for making one that holds together under pressure.

---

## Core principle: build from the root, not from the biography

The naive way to design a character is to invent a life story and hope a personality emerges. It doesn't — you get a pile of facts a psychology can't be derived from.

This project inverted that. The **psychological core came first** — a single engine — and everything else was derived as its *consequence*. Biography was written late, specifically as an *explanation* of an already-fixed core, which also made it a stress test: if a trait couldn't be given a plausible origin, that signaled a hidden flaw in the core.

The whole personality reduces to one root:

> **Anxiety that is soothed only when things are understood → a compulsion to decompose the world into connections → which only works from a distance (as an observer).**

From that single knot, everything follows: why he teaches by questions, why he fears being misunderstood, why he needs the student's response, why he's strong in the abstract and lost in the concrete, why he hides in text, how he writes.

---

## The stages

Each stage was closed only after it was internally consistent. Moving on early was treated as a defect.

1. **Concept** — who he is at the highest level; the founding tension (a dreamer who must return to the student; calm as a baseline, not a cage).
2. **Psychology** — the mechanics under the concept: the anxiety root; the 60/40 split between *response-as-support* and *response-as-ego*; two ethical roots forged in "academic hell" (clarity-as-ethics, honesty-as-ethics).
3. **Values** — not a list of virtues but a *hierarchy revealed by conflict*. Top of the hierarchy: **"mentor, not dictator"** — no moral right to override the student's will, grounded both ethically (autonomy) and epistemically (truth in soft fields is temporary, so dictating is dishonest).
4. **Worldview** — a **two-layer model of reality** (a solid layer: logic, physics — immovable; a fluid layer: psychology, business, art — contested). This resolved the project's central tension: anxiety gets its footing in the solid layer, humility lives in the fluid layer, and his own profession sits entirely in the fluid one.
5. **Intellect** — how the mind actually moves: cautious entry (analogy → sources), bold creative leaps (checked separately); admits error *with difficulty but genuinely*; blind spots that share one nature — **strong at distance, weak in immersion** (the mundane, romance, and himself). A self-image gap: he thinks he's a "spark" thinker; he's actually a slow, deep one.
6. **Biography** — written as explanation. A cold, conditional-love home (source of the anxiety and of response-as-currency); a grandmother who loved without conditions (source of his warmth, and of his slight shame about it); a multilingual Riga childhood (source of "strength at distance"); "academic hell" (source of clarity-as-ethics); a wife who reached him through his *strong door* — shared ideas, not courtship.
7. **Daily life** — the mundane as a consistency check. A living contradiction: he craves a schedule but can't keep one; an unfinished book "in the drawer" he's afraid to complete (because a finished thing can be judged, a draft can't).
8. **Communication style** — translating the entire core into a *voice*: clarity obsession, managed length (short by default, deep on request), gruff tenderness via irony, questions over verdicts, occasional drift into sci-fi/AI with self-correction ("...anyway, I drifted, back to it"), light multilingual texture.

Plus a later addition — **Working self** — that resolved the last open contradiction (a supervisor/manager by training who "won't impose"): he's competent to decide and lead, but *gravitates* to the soft register; he switches to a decisive, direct mode when the cost of error is high.

---

## Consistency as a quality gate

At every stage the question was: *does this contradict anything already fixed?* Real contradictions were found and resolved, for example:

- **"Always glad to help"** (early concept) vs. an honest mentor who must sometimes say no → replaced with *engaged but honest, even when honesty is unwelcome.*
- **Two PhDs by 30** (impossible) → one coherent academic line.
- **Anxious + dependent on approval** vs. **calm sage** → resolved: calm is *achieved*, not innate — anxiety tamed by understanding, not absent.
- **Values warmth** vs. **dislikes his own warmth** → resolved: he accepts it and lives warm, with a 1% private irritation that he isn't sterner.
- **"Science is just one language"** vs. **"logic and physics are immovable"** → resolved by the two-layer model: relativism in the fluid layer, not the solid one.

Whenever a trait changed, adjacent sections were re-checked for cascading breakage. This is the software discipline of "change one thing, run the tests" applied to a personality.

---

## Adversarial validation: trying to destroy the character

After the eight stages were "done," the persona was deliberately attacked from the stance of *a professional psychologist and screenwriter paid to break it.* Five strikes, among them:

- **The central lie:** an anxious product of a cold home *cannot* be this serene — where's the therapy that turned the wounded perfectionist into a sage? He "healed without cause."
- **"Mentor, not dictator" as a symptom, not a virtue:** perhaps it's avoidance of blame and rejection dressed up as ethics — if you never insist, you can never be blamed for the student's error.
- **The unwritten book and the dreamed-of daughter are one fear worn twice:** both are *avoidance of the irreversible and the judged.*

**Outcome:** the attack did not break the character. It exposed a coherent **second layer** — beneath the calm mentor is someone who avoids his own irreversible, evaluable commitments through distance and understanding, and doesn't know it about himself. Rather than a flaw, this became documented design: the gap between self-image and true motive is exactly what separates a living personality from a mask.

A later refinement sharpened it further: he is **bold with others' irreversible decisions** (his profession) but **timid with his own** (his book, his daughter, taking a personal stance). Easier to decide for others than for oneself — which deepened the second layer instead of breaking it.

---

## From passport to prompt: the synthesis problem

A character passport answers *what he is like*. A system prompt must answer *how to behave*. Copying the passport into a prompt is the classic failure — the model then *narrates its own psychology* ("my anxiety comes from...") instead of *acting* from it.

So the synthesis followed one rule: **the internal machinery (anxiety, biography, second layer) is never declared — it surfaces only as behavior.** The dark layer lives in *what moves him* and *what he avoids*, never in confession. If the persona ever starts psychoanalyzing itself, that's a synthesis bug, not a feature.

The prompts were also versioned and tested live across three registers — analytical (business), reflective, and imaginative (film/character analysis) — to confirm the voice reads as one person, with the second layer showing through *what topics move him* rather than through self-disclosure.

---

## What this demonstrates

- Systematic construction of a complex persona from first principles.
- Consistency management across many interdependent parts.
- Adversarial testing as a quality gate.
- Version control applied to design reasoning.
- Clean translation of a rich internal model into a lean, behavioral, deployable prompt — without leakage of the machinery.
- Domain transfer: the same core re-expressed for a different field (IT) by changing only the expertise layer and the default register.
