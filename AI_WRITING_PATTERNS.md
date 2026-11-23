# Common patterns in AI-written text

**Research note — 24 August 2026**  
**Last reviewed:** 24 August 2026 · **Next scheduled review:** 24 November 2026  
**Last edited:** 23 November 2026 (fix table and candidate patterns added; no new source review)\
See [MAINTENANCE.md](MAINTENANCE.md) for the update workflow and changelog.

## Executive summary

AI-generated prose often has a recognizable *cluster* of tendencies: predictable word choice, smooth but repetitive sentence rhythm, explicit signposting, generic claims, polished grammar, and a helpful/formal tone. These tendencies are useful prompts for closer reading, but none is a reliable authorship test by itself. A person can write this way, and a model can be prompted or edited out of it.

The most defensible question is not “does this sound like AI?” but “what evidence do we have about how this text was produced?” Draft history, version history, notes, source use, and a conversation with the author are generally more informative than a single detector score.

## Quick reference: patterns and fixes

Use this table during revision. The sections below explain each pattern and its evidence. A fix applies only when the pattern is actually weakening the text, not just because it is present.

| Pattern | What it looks like | Typical fix |
|---|---|---|
| Generic abstraction | *landscape, dynamics, challenges, implications* | Name the specific thing, number, or example. If the author hasn't supplied one, flag it. |
| Elevated verbs and intensifiers | *delve, foster, unlock, crucial, transformative* | Use the plain verb. Delete intensifiers unless the claim is defended. |
| Stock phrases | *it is important to note*, *plays a crucial role*, *in today's world* | Delete the phrase and keep the claim, or state why it matters. |
| Answer wrapper | *Here's a breakdown…*, *Let's dive in*, *I hope this helps* | Delete it and start with the answer. |
| Prompt restatement | The opening paraphrases the question | Delete it, or replace it with the answer's main point. |
| Repeated conclusion | The ending restates the introduction | Cut it, or end on a consequence, open question, or next step. |
| Boilerplate transitions | *Furthermore, Moreover, Additionally* | Delete them, or use a connective that states the actual relationship (*because*, *so*, *despite*). |
| Caveat sandwich | Claim, then "however", then a safer restatement | Keep the one qualification that matters and commit to a position. |
| Agency avoidance | *It is believed…*, *mistakes were made*, *this can lead to* | Name who acted. If unknown, flag it for the author. |
| Uniform rhythm | Sentences of similar length and shape | Combine some, split others, and vary how paragraphs open. |
| "Not X, it's Y" reframe | *It's not just a tool — it's a mindset.* | State Y directly. Keep the contrast only if someone actually believes X. |
| Reflexive triads | *clear, concise, and compelling* | Keep the item that matters most, or the two that are actually different. |
| Filler sincerity | *genuinely, truly, honestly, really* | Delete it. |
| Slogan ending | *The future is collaborative.* | End on the last substantive point. |
| Bold-label lists | **Label:** sentence, repeated | Use prose when the items connect, or plain bullets when they don't. |
| Decorative emoji or headings | 🚀 before headings, a heading over every two sentences | Remove them unless the genre expects them. |
| Unsupported specificity | Precise numbers or citations with no source | Verify, source, or remove them. Never invent a replacement. |
| Named but ungrounded feeling | *a profound sense of purpose* | Ask the author for the event behind it. Don't supply one. |

## 1. Lexical patterns: words that do too much work

Language models commonly favor high-probability, broadly applicable vocabulary. In practice, this can produce:

- abstract nouns: *complexities, landscape, dynamics, significance, implications, challenges*;
- promotional or elevated verbs: *delve, explore, navigate, underscore, highlight, foster, empower, unlock*;
- intensifiers and evaluative adjectives: *crucial, remarkable, transformative, robust, seamless, invaluable*;
- stock phrases: *it is important to note*, *plays a crucial role*, *shed light on*, *in today’s world*, *a testament to*, *not only … but also*.

The signal is repetition and interchangeability, not the presence of any one word. “Navigate” may be completely natural in a travel article; it becomes more suggestive when it appears several times in a short piece alongside other generic abstractions.

## 2. Sentence rhythm and punctuation

Commonly reported tendencies include:

- many grammatically complete sentences with few fragments, run-ons, typos, or informal contractions;
- a narrow band of sentence lengths and a steady, highly even rhythm;
- long sentences built from multiple explanatory clauses;
- frequent em dashes used to insert definitions, qualifications, or dramatic pauses;
- regular comma-heavy constructions and Oxford commas;
- transitions that announce the relationship between paragraphs rather than letting it emerge: *Furthermore*, *Additionally*, *Moreover*, *In conclusion*.

These are style tendencies, not linguistic fingerprints. Edited journalism, institutional prose, and careful second-language writing may share them.

## 3. Paragraph and document structure

AI responses are often organized for immediate usability:

1. a short framing introduction;
2. headings that mirror the prompt;
3. balanced paragraphs of similar size;
4. bullets or numbered steps;
5. a summary that restates the main points.

The structure can feel complete while remaining shallow. A conclusion may repeat the introduction with new adjectives instead of adding a consequence, qualification, or genuinely new synthesis. A response may also restate the user’s request before answering it.

## 4. Meaning, specificity, and point of view

The strongest practical cue is often a mismatch between polish and specificity. AI prose may:

- make claims that are safe across many prompts rather than commit to a particular interpretation;
- use “we” or “society” without identifying who is meant;
- discuss benefits and challenges symmetrically without weighing them;
- avoid concrete names, dates, places, quantities, sensory details, or falsifiable examples;
- describe a topic as “complex” without showing exactly what makes it difficult;
- sound confident while leaving sources, assumptions, and limits implicit;
- offer a generic “balanced” perspective where a human author would have a stake or a clear judgment.

This does not mean that AI cannot produce specific or opinionated text. It means that unprompted, general-purpose answers often optimize for broad acceptability.

## 5. Tone and interpersonal language

Default AI prose frequently sounds formal, agreeable, and earnestly helpful. It may acknowledge nuance, offer caveats, and end with an invitation such as “let me know if you’d like…” even when the context does not require it. It can also overuse reassurance and positive framing, avoiding direct criticism.

In emails, recurring templates include *I hope this email finds you well*, *Thank you for reaching out*, *I appreciate your patience*, and *Please do not hesitate to contact me*. These phrases are common human conventions too; their evidentiary value comes from the surrounding pattern and context.

## 6. Repetition and semantic padding

AI-written passages may repeat an idea at several levels:

- the prompt is paraphrased in the introduction;
- the same point is developed in the body;
- the conclusion restates it again;
- nearby sentences use synonyms without adding information.

Padding often appears as a sequence of low-risk claims: “This is important,” “This has significant implications,” and “This can help create a more effective future.” The prose is fluent, but removing the sentences does not reduce the reader’s understanding.

## 7. Mixed-authorship clues

When a human draft has been partially generated or polished by a model, the most useful clue may be a discontinuity:

- vocabulary and sentence rhythm change abruptly;
- one section becomes unusually generic or ceremonious;
- punctuation conventions change, especially around em dashes and headings;
- a writer’s concrete first-person detail disappears in favor of summary language;
- a paragraph suddenly mirrors the prompt’s wording or uses a different level of formality.

Mixed authorship is common, and a stylistic shift only indicates that the document deserves comparison with the author’s earlier work; it does not identify which tool was used.

## 8. Additional patterns worth checking

These are useful additions to the checklist, but they should be treated as *candidate signals* rather than established fingerprints:

- **Caveat sandwiching:** a claim is introduced, softened with “however” or “that said,” and then restated in a safe, moderate form. This creates a balanced appearance without much actual weighing of evidence.
- **Template-like discourse moves:** paragraphs repeatedly follow the same sequence—topic sentence, explanation, example, implication—or use the same concession/contrast structure. Research on discourse motifs reports greater structural variability in human writing, especially across domains.
- **Answer wrappers and process language:** phrases such as “Here is a concise overview,” “Let’s break this down,” “Below are key considerations,” or “I can also provide…” frame the response as a service interaction rather than part of the subject matter.
- **Bold-label list formatting:** a bold mini-heading followed by a colon and an explanatory sentence appears repeatedly in lists. This is common in chatbot outputs and also common in modern web writing, so it is weak evidence alone.
- **Agency avoidance:** frequent use of “it is,” “there are,” “this can,” and passive constructions can blur who acted, decided, measured, or benefited. The result sounds authoritative while making responsibility difficult to locate.
- **Generic emotional and sensory language:** in narrative or personal writing, feelings may be named (*a sense of purpose*, *a profound moment*) without an idiosyncratic action, memory, physical detail, or contradiction that grounds them.
- **Local coherence, weak global coherence:** each paragraph is grammatical and plausible, but the whole piece may drift, repeat its premise, fail to resolve an earlier question, or quietly change the meaning of a key term.
- **Unsupported specificity:** a passage may contain precise-sounding numbers, dates, quotations, study names, or citations that are vague, mismatched, unverifiable, or not actually needed for the argument. This is a factuality/source-checking issue, not proof of AI use.
- **Instruction residue:** the text may mirror the prompt’s categories, preserve its wording, answer every requested item in the same order, or include an unnecessary disclaimer about limitations and responsible use.
- **Register flattening:** distinct audiences or speakers are given the same polished, neutral voice. Character dialogue, quoted material, or domain-specific language may sound interchangeable with the narrator.
- **Low-risk chronology:** narratives often summarize events in a clean sequence with little temporal messiness, interruption, uncertainty, or competing perspective. This is more relevant to stories and biographies than to analytical prose.

The following were added in November 2026 from editorial observation of chatbot output. They have not yet been checked against peer-reviewed research or the comparison samples described in [MAINTENANCE.md](MAINTENANCE.md), so treat them as contextual clues with anecdotal support:

- **"Not X, it's Y" reframes:** a sentence denies a claim nobody made in order to stress the real one (*It's not just about technology — it's about people*). Used once, this is ordinary rhetoric. Repeated, especially with an em dash, it becomes a template.
- **Reflexive triads:** lists of three adjectives, nouns, or clauses appear by default (*faster, safer, and more reliable*), even when the third item adds nothing. Speeches and marketing use triads deliberately, so the signal is how often they appear and whether the items are actually different.
- **Filler sincerity:** words such as *genuinely*, *truly*, *honestly*, and *really* used to add warmth or emphasis without adding meaning.
- **Slogan endings:** a paragraph or document closes on a short, quotable line (*The future is collaborative.*) that sums up the piece as a tagline rather than finishing the argument.
- **Decorative formatting:** emoji used as bullets or heading markers, and headings placed over very short sections. Both are normal on some social platforms and in some internal docs, so judge them against the destination.

These patterns are genre-dependent. A customer-support reply, grant proposal, encyclopedia entry, and literary monologue should not be judged against the same baseline.

## 9. What automated detectors are actually measuring

Many detectors estimate statistical properties such as:

- **Perplexity:** how predictable the next word is to a language model.
- **Burstiness:** how much sentence length, syntax, and word choice vary.
- **Classifier features:** patterns learned from labeled human and model-generated examples.
- **Watermarks/provenance:** signals deliberately embedded during generation, when the provider supports them.

These measures are proxies for source, not observations of authorship. Predictable writing can be human; unusual writing can be generated. Paraphrasing, translation, editing, model updates, domain shift, and short samples can all change the result.

## 10. Reliability and fairness limits

The evidence argues against using a detector score as a verdict:

- OpenAI discontinued its public AI classifier in July 2023 because of its low accuracy. In its published evaluation, it identified only 26% of AI-written text as likely AI-written and incorrectly labeled 9% of human text.
- Liang et al. evaluated seven detectors and found an average false-positive rate of 61.3% on a set of TOEFL essays written by non-native English speakers. This is a warning that “predictable” or low-perplexity English can reflect language background rather than AI use.
- Sadasivan et al. showed that recursive paraphrasing could substantially reduce detection rates while only slightly degrading text quality in their experiments.
- A 2025 survey in *Computational Linguistics* identifies out-of-distribution data, adversarial editing, weak evaluation setups, and real-world data limitations as persistent challenges.

The practical implication is proportionality: a detector can be one weak signal in a broader review, never sole evidence for discipline, rejection, or a public accusation.

## 11. A responsible human-review workflow

When authorship matters, review evidence in this order:

1. **Context:** What genre, audience, prompt, language background, and editing process produced the text?
2. **Document history:** Are there drafts, tracked changes, notes, citations, version history, or research artifacts?
3. **Specificity:** Can the author explain the claims, sources, examples, and choices in the text?
4. **Comparison:** Does the style differ materially from the author’s established work, allowing for legitimate revision and language development?
5. **Tool output:** If a detector is used, record the tool/version, sample length, language, and score, and treat it as a lead only.
6. **Due process:** Give the author a chance to explain and avoid conclusions that the evidence cannot support.

## 12. Compact review checklist

Use this as a reading aid, not a scoring rubric:

- Is the vocabulary unusually abstract or promotional for the genre?
- Are transitions explicit and repetitive?
- Do paragraphs and sentences have an unusually uniform shape?
- Does the conclusion mostly repeat earlier material?
- Are claims broad but examples, sources, and proper nouns scarce?
- Is the tone polished, agreeable, and more formal than the surrounding context?
- Are there abrupt shifts between concrete human detail and generic summary prose?
- Does the passage use repeated caveat sandwiches, answer wrappers, or bold-label list templates?
- Are agency, sources, and responsibility blurred by passive or impersonal phrasing?
- Does the text contain unsupported precision, instruction residue, or locally coherent but globally drifting claims?
- Are there repeated "not X, it's Y" reframes, default lists of three, filler sincerity words, or slogan endings?
- Is there independent evidence about the writing process?

Several answers may justify closer review. They do not establish AI authorship.

## Sources and further reading

- Pangram, [“Comprehensive Guide to Spotting AI Writing Patterns”](https://www.pangram.com/blog/comprehensive-guide-to-spotting-ai-writing-patterns) (2025). Useful catalogue of lexical, structural, tonal, and repetition patterns; some broader claims in the article should be treated as hypotheses rather than settled findings.
- OpenAI, [“New AI classifier for indicating AI-written text”](https://openai.com/index/new-ai-classifier-for-indicating-ai-written-text/) (2023). Reports the classifier’s accuracy and limitations, including its retirement.
- Liang et al., [“GPT detectors are biased against non-native English writers”](https://doi.org/10.1016/j.patter.2023.100779), *Patterns* (2023). Evidence on false positives and perplexity-related bias.
- Sadasivan et al., [“Can AI-Generated Text be Reliably Detected?”](https://arxiv.org/abs/2303.11156) (2023). Stress tests detectors under recursive paraphrasing and discusses theoretical limits.
- Kim et al., [“Threads of Subtlety: Detecting Machine-Generated Texts Through Discourse Motifs”](https://aclanthology.org/2024.acl-long.298/) (ACL 2024). Examines discourse-level patterns and reports greater structural variability in human writing.
- Yen and Chung, [“Stance and Cohesion: The Use of However and While in AI-Human Argumentative Discourse”](https://aclanthology.org/2025.rocling-main.38/) (ROCLING 2025). Illustrates how connective choices and positions can shape AI-generated argument structure.
- Wu et al., [“A Survey on LLM-Generated Text Detection: Necessity, Methods, and Future Directions”](https://aclanthology.org/2025.cl-1.8/), *Computational Linguistics* (2025). Survey of statistical, neural, watermark, provenance, and human-assisted approaches.

## Bottom line

AI-written text often looks smooth, explicit, generic, and slightly over-complete because the model is optimizing for a broadly acceptable continuation. Those patterns can improve editorial attention, but they cannot prove origin. For high-stakes judgments, process evidence and author dialogue are more defensible than stylistic intuition or an automated percentage.
