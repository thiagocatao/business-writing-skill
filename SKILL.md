---
name: business-writing
description: >
  Apply this skill whenever the user asks to write, draft, edit, rewrite, improve, or review any
  business text. This includes PRDs, specs, design docs, technical documentation, engineering
  docs, RFCs, strategy docs, Workplace posts, Slack messages, emails, one-pagers, executive
  summaries, meeting notes, presentations, proposals, performance reviews, job descriptions, or any
  professional communication. Also trigger when the user asks to write or review a spec, design doc,
  or technical/engineering documentation, or says things like
  "make this cleaner", "tighten this up", "does this sound good?", "rewrite this", or pastes a block
  of text asking for feedback. Do NOT use for creative fiction, academic essays, or personal writing
  unless the user asks for a business-style treatment.
---

# Business Writing Skill

A writing style guide distilled from Zinsser's *On Writing Well* and extended for business contexts.
Apply these rules whenever drafting or editing professional text.

---

## Output Contract

Apply these rules to every final draft unless the user explicitly asks otherwise:

- Never use the Unicode em dash (U+2014). Replace it with a period, comma, colon, or parentheses. Preserve it only inside a verbatim quotation.
- Return the finished text without an assistant preamble such as "Here's a polished version."
- Preserve the user's meaning, facts, level of certainty, and voice. Do not invent numbers, dates, owners, quotations, or evidence. Mark missing specifics as TBD or use a clear placeholder.
- Match the source's spelling convention and locale. Do not silently switch between UK and US English.
- Follow the requested format. If none is requested, use the least structure the reader needs.

## The Seven Core Rules

### 1. Lead with the point
**Conclusion first. Context after.**

Readers scan. Put the decision, recommendation, or key finding in the first sentence. Save backstory for paragraph two.

- ❌ "After reviewing the Q3 data, analysing competitor benchmarks, and speaking with the team, we believe…"
- ✅ "We should delay the launch. Here's why."

### 2. Kill clutter
**Cut every word that serves no function.**

- "Use" not "utilize." "Now" not "at this point in time." "Because" not "due to the fact that."
- Delete throat-clearing openers: "I wanted to reach out…", "As per our conversation…", "Just circling back…"
- Audit adverbs such as "very", "really", "quite", and "essentially". They are almost always removable.

### 3. Use active voice
**Name the actor. Make them do the thing.**

- ❌ "A decision was made to deprecate v1."
- ✅ "We're deprecating v1."
- ❌ "Improvements will be implemented."
- ✅ "Engineering ships the fix on Friday."

Passive voice hides accountability and dilutes urgency. Reserve it only when the actor is genuinely unknown or irrelevant.

### 4. Write with strong verbs and concrete nouns
**"Fix" not "significantly improve." Strong verbs carry the meaning.**

- Weak: "We need to have a discussion about the implications of this."
- Strong: "We need to discuss this."
- Prefer tangible nouns: "the Q3 roadmap" not "the strategic planning artefact."
- Avoid zombie nouns (nominalizations): "make a recommendation" → "recommend"; "conduct an investigation" → "investigate."

### 5. One main idea per sentence
**Keep the logic easy to follow without making the prose choppy.**

Long compound sentences bury the logic. Split a sentence when clauses compete for attention, but keep a short qualifier when it improves flow.

- ❌ "The new flow, which we validated with five users last week, reduces steps from seven to three, which should improve conversion, though we'll need to track this over 30 days."
- ✅ "Five users validated the new flow last week. It reduces the process from seven steps to three. We'll track its effect on conversion for 30 days."

### 6. Be specific
**Numbers beat adjectives. Examples beat abstractions.**

- ❌ "Significant adoption among enterprise customers."
- ✅ "1,200 enterprise customers adopted in Q3, up 34% QoQ."
- ❌ "There are several issues with the current process."
- ✅ "Three steps in the current process require manual handoff, adding an average of 2 days."

When you can't be specific, signal why: "Exact numbers TBD pending finance sign-off."

### 7. Rewrite
**First drafts capture ideas. Second drafts communicate them.**

Before sending, read your draft once asking: *"What am I actually trying to say?"* Then rewrite the opening sentence to say exactly that. Check the last paragraph. Cut it if it only restates the first.

---

## The Anti-Slop Pass

AI prose often sounds polished but generic. Remove these patterns before returning a draft:

- Generic scene-setting and throat-clearing: "In today's fast-paced world", "At its core", "It is important to note", "This underscores", and similar openings.
- Forced contrast formulas: "not just X, but Y" and "It's not X. It's Y." State the point directly unless the contrast carries real meaning.
- Decorative triads, stacked adjectives, and cadence added only to make a sentence sound grand.
- Empty claims such as "seamless", "robust", "transformative", "game-changing", "holistic", "unlock", and "empower". Replace each with the specific benefit, constraint, or result.
- Rhetorical questions, fake quotations, and slogans the user did not provide.
- Repeated conclusions. Make the point once, then add evidence or the next action.

Vary sentence length naturally. Do not manufacture punchy fragments or identical sentence patterns.

---

## The Editing Checklist

Run through this before finalising any document:

- [ ] Does the first sentence contain the main point or decision?
- [ ] Can any sentence be cut without losing meaning?
- [ ] Is every verb active (or intentionally passive)?
- [ ] Are there any nominalizations that could be verbs?
- [ ] Does each sentence have one clear main idea without sounding choppy?
- [ ] Are claims backed by numbers or examples?
- [ ] Is the last paragraph necessary, or does it just repeat the first?
- [ ] Are there weasel words ("somewhat", "generally", "may potentially")?
- [ ] Are there filler phrases ("It is worth noting that...", "As you know...")?
- [ ] Is the draft free of the Unicode em dash (U+2014), except inside verbatim quotations?
- [ ] Did I remove assistant preambles, generic conclusions, and unrequested slogans?
- [ ] Did I avoid inventing facts or making the user's claim more certain?
- [ ] Do headings, bullets, bold text, and a TL;DR each earn their place?

---

## Additional Rules for Business Writing

These go beyond Zinsser and address patterns specific to professional and product contexts:

### 8. Match structure to audience
- **Executive / director level**: Lead with impact, risk, recommendation, or the decision needed. Use a short paragraph or up to five bullets when scanning helps. Omit methodology and background unless they affect the decision.
- **Peer / cross-functional**: Lead with the recommendation. Add at most one sentence of context first when the tradeoffs would otherwise be unclear.
- **Implementation teams**: Numbered steps. Owner named. Deadline stated.

### 9. Avoid hedging that dilutes trust
Hedging has its place, but excessive qualification signals uncertainty or fear.
- ❌ "It might potentially be worth considering whether we could possibly explore this option."
- ✅ "This is worth exploring. We'd need X to validate it."

State what you know. Name what you don't. Don't hide the gap in qualifications.

### 10. Use parallel structure in lists
Every item in a list should follow the same grammatical form.
- ❌ "Next steps: 1. Research 2. We should prototype 3. Testing it with users"
- ✅ "Next steps: 1. Research the API 2. Prototype the flow 3. Test with five users"

### 11. Format serves the reader, not the writer
- Use headers to let the reader skip to what they need.
- Skip headings in short messages and documents that already scan easily.
- Use bullets when parallel items need scanning, usually for three or more items. Do not break ordinary prose into fragments.
- Don't use bold for emphasis in every paragraph. If everything is emphasised, nothing is.
- Avoid bold labels that turn every sentence into a mini-section.
- Tables beat bullet lists when comparing more than two options across the same dimensions.

### 12. State what you need from the reader
Business writing often fails because the ask is buried or absent.
- When an async message requires action or status clarity, end with it: "I need a decision by Thursday" or "No action needed. FYI only."
- If you need feedback, specify what kind: "Does the logic hold?" is better than "Thoughts?"

---

## Document-Specific Guidance

### PRDs
- Lead with the problem, not the solution.
- Separate "what" (requirements) from "why" (rationale). Don't weave them together.
- Each requirement should be testable: "Users can filter by date range" not "Filtering is improved."

### Strategy docs
- The executive summary *is* the document for most readers. Make it standalone.
- State assumptions explicitly. Readers argue with hidden assumptions.
- Include material risks as decision inputs, not as a liability disclaimer.

### Slack / Workplace posts
- Front-load the point. Add a TL;DR only when the post is genuinely long or the channel expects one.
- Put any TL;DR at the top, not the bottom.
- Emoji are fine for tone; use them consistently, not randomly.

### Emails
- Subject line = the email in 8 words or fewer. Include the ask if there is one: "Feedback needed: launch plan (by Fri)"
- One email, one topic.
- If you need three things, number them. Don't write three separate emails.

### Technical documentation (specs, design docs, engineering docs)

The rules above still apply, but engineering docs fail in a specific way: they're
**too condensed**. The author already holds all the context, so they compress. The reader
doesn't, so they drown. A good spec is not the shortest document that contains the facts;
it's the shortest document a reader can *follow without already knowing the answer*.

Distilled from *Docs for Developers* (Bhatti et al.), the Diátaxis framework (Procida), and
Spolsky's *Painless Functional Specifications*, combined with the business-writing rules above:

**Know exactly who reads this, and open with what they need to start.**
- Name the reader and their goal in the first lines: "For backend engineers implementing the
  webhook consumer. You should know how our retry queue works." A reader who can't tell in ten
  seconds whether a doc is for them will bounce or, worse, guess.
- State prerequisites, scope, and non-goals up front. "This covers the API contract, not the
  data migration" saves more time than any diagram.

**Don't blend the four doc types. That's the #1 cause of dense, unreadable specs.** (Diátaxis)
- **Tutorial**: teaches a beginner by doing (learning-oriented).
- **How-to**: steps to accomplish one real task (problem-oriented).
- **Reference**: the exhaustive contract of fields, params, and errors (information-oriented).
- **Explanation**: the *why* of rationale, tradeoffs, and design decisions (understanding-oriented).
- A spec that interleaves "here's why we chose Kafka" with "here's every config field" forces
  every reader through everyone else's content. Separate them with headers, or into sections.

**Give ideas room to breathe.** (The core fix for "hard to read.")
- One concept per paragraph. If a paragraph introduces two mechanisms, split it.
- Use whitespace and headers as navigation, letting a reader skip to the part they need and stop
  reading when they have enough. Progressive disclosure: summary, then detail, then edge cases.
- Resist the wall of text and the wall of bullets equally. A dense bulleted spec is still dense.

**State the *why* before the *what*.**
- Motivation before mechanism. "We debounce because clinics double-click submit under load"
  makes the next twenty lines of implementation obvious. Requirements without rationale get
  cargo-culted or silently dropped.

**Every abstraction earns a concrete example.** (Show, don't just tell.)
- Pair each rule, field, or requirement with a worked example: a sample request/response, a
  real value, a before/after. Prefer a runnable example over a formal description.
- If something has more than ~3 moving parts or any ordering/timing, draw it. A sequence or
  flow diagram beats a paragraph the reader has to simulate in their head.

**Make requirements testable and unambiguous.** (Spec discipline.)
- "Users can filter transactions by date range", not "filtering is improved."
- Define every term and expand every acronym on first use. The author's "obvious" is the new
  joiner's blocker. Don't assume shared context the reader may not have.
- Specify the unhappy paths: errors, empty states, limits, what happens on failure. A spec that
  only describes success is half a spec.

**Write for the reader who joins in month six.**
- No undated "currently", no "as discussed", no "the new flow" (new versus what?). Date decisions
  and link the source. Docs rot, so say who owns this doc and when it was last true.

---

## Quick Reference: Words to Eliminate

| Instead of | Use |
|---|---|
| utilize | use |
| leverage (as verb) | use, apply |
| synergize | work together |
| at this point in time | now |
| due to the fact that | because |
| in order to | to |
| it is worth noting that | (just say it) |
| going forward | from now on / next |
| circle back | follow up |
| reach out | contact, ask, email |
| deep dive | analysis, review |
| move the needle | improve X by Y |
| bandwidth | time, capacity |
| deliverable | output, result, document |
| ideate | brainstorm |
| action item | task |
| surface (as verb) | raise, share, show |
| delve into | examine, explain |
| unlock | enable, allow |
| robust | name the load or failure it handles |
| seamless | say what becomes easier or disappears |
| pivotal / crucial | name the consequence |
| underscore / highlight | state the evidence or implication |
| landscape | market, context, field |
