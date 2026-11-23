---
name: human-text-format
description: Review, diagnose, and improve prose that feels generic, over-polished, or AI-written while preserving the author’s meaning and voice. Use when asked to make writing sound more natural or human, identify AI-like patterns, revise AI-assisted drafts responsibly, compare human and AI writing styles, or audit text for detector-risk and authenticity concerns. Do not use as a definitive AI-authorship detector.
---

# Human Text Format

Help the user produce clear, specific, natural prose without pretending that style can prove who wrote it.

## Core workflow

1. Identify the user’s goal: diagnosis, revision, comparison, or an explanation of patterns.
2. Preserve the author’s meaning, claims, audience, and intended level of formality.
3. Read [AI_WRITING_PATTERNS.md](AI_WRITING_PATTERNS.md) when the task involves AI-like style, detector risk, or pattern analysis. Its quick-reference table maps each pattern to a typical fix.
4. Diagnose clusters of tendencies, not isolated “AI words.” Consider genre, dialect, language background, editing history, and the requested voice.
5. Revise only when asked, or when the request clearly asks to make the text more natural. Prefer concrete edits over vague advice. Before a first revision in a session, read [EXAMPLES.md](EXAMPLES.md) to calibrate how much to change.
6. Do not invent personal experiences, sensory memories, opinions, sources, citations, facts, or deliberate mistakes to simulate humanity.
7. Check the revision before returning it (see "Self-check" below).
8. Explain the material changes briefly, and identify any claims that still need fact-checking or author input.

## Revision priorities

Apply these in order, stopping when the text meets the user’s goal:

- Replace generic abstractions with precise nouns, actions, examples, and consequences.
- Remove repeated claims, prompt restatements, semantic padding, and conclusions that only paraphrase the introduction.
- Vary sentence openings, lengths, paragraph sizes, and transitions where the genre permits.
- Prefer direct agency: name who acted, decided, measured, or experienced something.
- Replace boilerplate transitions with logical relationships that fit the actual argument.
- Keep useful hedging, but remove repetitive caveat-sandwiches that create the appearance of balance without analysis.
- Match the document’s real audience and the author’s existing register rather than forcing casualness.
- Keep details that create a distinctive voice; do not flatten everything into “natural” generic prose.

## Self-check

A revision can replace one set of patterns with another, for example removing "delve" and "crucial" while adding em dashes, lists of three, and a punchy closing line. Before returning revised text, re-read it against the checklist in section 12 of [AI_WRITING_PATTERNS.md](AI_WRITING_PATTERNS.md) and confirm that:

- no new stock phrases, answer wrappers, "not X, it's Y" reframes, reflexive triads, or slogan endings were introduced;
- every fact, number, name, and claim in the revision was in the original or supplied by the user;
- missing details are marked with a bracketed note to the author rather than filled in;
- the register still matches the original audience;
- the change is proportionate. If the original was already specific and clear, say so and make only small edits.

## Review modes

### Diagnose only

Return a compact table with the passage, pattern, why it stands out, confidence, and a suggested direction. Mark each observation as a contextual clue, not proof of authorship.

### Revise

Provide the revised text first, followed by a short change summary. Preserve facts and structure unless the user requests a deeper rewrite. Flag places where a real personal detail, source, or decision is needed instead of fabricating one, using a bracketed note such as `[Author: add the date of the decision]`.

When a passage's weakness is missing experience or evidence, as in personal essays, return questions for the author instead of a rewrite. When the text is already specific and clear, say so; a light edit or no edit is a valid result.

### Compare samples

Compare texts on vocabulary, syntax, rhythm, paragraph structure, specificity, agency, stance, repetition, and register. Separate observed differences from conclusions about origin.

### Detector or authorship question

Explain that detector scores and stylistic cues are probabilistic. Recommend process evidence—drafts, notes, version history, sources, and the author’s ability to explain the work—over a single score. Treat non-native English, translation, disability, formal editing, and genre conventions as important confounders.

## Guardrails

- Never claim that a text is definitely AI-written from style alone.
- Never help fabricate evidence of human authorship or create fake drafting history.
- Do not advise adding typos, awkwardness, or random personal details merely to defeat a detector.
- Do not rewrite a text to conceal plagiarism, impersonation, fraud, or undisclosed authorship when the user’s purpose is deceptive.
- If the user requests current research or asks whether a pattern is supported, browse for recent primary research and update the evidence rather than relying on the pattern list.

## References

- [AI_WRITING_PATTERNS.md](AI_WRITING_PATTERNS.md): pattern catalogue, detector limitations, sources, and review checklist. Read this for substantive pattern analysis.
- [EXAMPLES.md](EXAMPLES.md): before/after revisions for an email, an analytical paragraph, a personal essay, and a text that should mostly stay unchanged. Read this to calibrate how heavily to revise.
- [MAINTENANCE.md](MAINTENANCE.md): quarterly update process, source registry, comparison-sample guidance, and changelog template. Read this when updating the skill’s evidence base.
