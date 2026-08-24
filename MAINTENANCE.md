# Keeping the AI-writing-patterns analysis current

## Review status

- **Analysis:** `AI_WRITING_PATTERNS.md`
- **Last reviewed:** 2026-08-24
- **Next scheduled review:** 2026-11-24
- **Review cadence:** quarterly, plus an ad hoc review after major model or detector changes

## Update workflow

### 1. Monitor sources

At each review, check:

- ACL Anthology and *Computational Linguistics* for peer-reviewed detection research;
- arXiv for recent preprints, clearly labeled as preprints;
- official documentation and evaluation reports from detector providers;
- major model release notes when they may affect style or editing behavior;
- new evidence about false positives, language variety, translation, and mixed authorship.

Record candidate sources in the table below before changing the analysis.

| Date found | Source | Type | Main finding | Action | Confidence |
|---|---|---|---|---|---|
| 2026-08-24 | Kim et al., “Threads of Subtlety” | Peer-reviewed paper | Human writing showed greater discourse-level structural variability in the studied data | Added as supporting context | Medium |
| 2026-08-24 | Yen & Chung, “Stance and Cohesion” | Peer-reviewed paper | Connective placement can shape AI-generated argument structure | Added as a candidate pattern | Medium |

### 2. Classify each proposed pattern

Before adding a pattern, label it as one of:

- **Observed tendency:** reported in a source or repeated across a controlled sample;
- **Contextual clue:** useful for human review but strongly dependent on genre, language, or editing;
- **Detector feature:** a statistical property used by an automated system;
- **Unsupported claim:** anecdotal, commercial, or not sufficiently tested.

Only the first three categories belong in the analysis, and each should be described as probabilistic. Do not promote an individual word into a detection rule.

### 3. Test against comparison samples

For important additions, compare at least:

- raw model output from more than one model;
- human writing from the same genre;
- human writing edited for grammar and clarity;
- AI output substantially revised by a human;
- translated or second-language writing;
- mixed human/AI samples, where available.

Keep the examples anonymized and do not treat a detector score as ground truth. A pattern is worth retaining when it remains informative across multiple samples and does not simply describe polished, formal, or second-language writing.

### 4. Update the analysis

For every change:

1. add or revise the pattern in `AI_WRITING_PATTERNS.md`;
2. add the source to the “Sources and further reading” section;
3. state whether the evidence is peer-reviewed, preliminary, or anecdotal;
4. update the review date at the top of the analysis;
5. add a short entry to the changelog below;
6. run `git diff --check`.

### 5. Retire weak claims

Remove or soften a claim when it is contradicted by stronger research, fails across genres, or creates a meaningful risk of false accusation. Keep the history in the changelog rather than silently rewriting the record.

## Update log

### 2026-08-24

- Created the initial analysis from Pangram, OpenAI, detector-bias research, detector-robustness research, and an ACL survey.
- Added discourse structure, answer wrappers, instruction residue, agency avoidance, unsupported specificity, and register-flattening patterns.
- Added explicit warnings that stylistic patterns cannot establish authorship.

## Reusable review entry

Copy this template for future updates:

```markdown
### YYYY-MM-DD

- **Sources reviewed:**
- **Patterns added or revised:**
- **Claims softened or removed:**
- **Fairness/reliability check:**
- **Comparison samples tested:**
- **Reason for change:**
```
