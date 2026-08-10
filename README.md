# Business Writing Skill

A reusable agent skill for clear, concise professional writing without generic AI phrasing.

It helps draft and edit emails, Slack posts, PRDs, specs, design docs, engineering documentation, strategy documents, executive summaries, proposals, meeting notes, and other business communication.

## What it does

- Leads with the decision, recommendation, or key finding.
- Removes clutter, weak verbs, hedging, buzzwords, and repeated conclusions.
- Preserves the writer's meaning, facts, certainty, voice, and spelling convention.
- Avoids invented details and unnecessary formatting.
- Removes em dashes from generated writing, except inside verbatim quotations.
- Checks for common AI patterns such as generic openings, forced contrasts, decorative triads, and empty claims.
- Applies a separate set of rules to technical documentation, which fails for the opposite reason to most business writing.

## Technical documentation

Business writing usually fails because it is padded. Engineering docs usually fail because they are **too condensed**. The author already holds the context, so they compress. The reader doesn't, so they drown. A good spec is not the shortest document that contains the facts. It's the shortest document a reader can follow without already knowing the answer.

So specs, design docs, and RFCs get their own rules:

- **Name the reader, and open with what they need to start.** State prerequisites, scope, and non-goals up front. A reader who can't tell within ten seconds whether a doc is for them will bounce, or guess.
- **Don't blend the four documentation types.** Tutorial, how-to, reference, and explanation each answer a different need. A doc that interleaves "why we chose Kafka" with every config field forces every reader through everyone else's content.
- **Give ideas room to breathe.** One concept per paragraph. Headers as navigation. Summary, then detail, then edge cases. A wall of bullets is still a wall.
- **State the why before the what.** "We debounce because users double-click submit under load" makes the next twenty lines of implementation obvious. Requirements without rationale get cargo-culted or silently dropped.
- **Every abstraction earns a concrete example.** A sample request and response beats a formal description. Anything with more than about three moving parts, or any ordering or timing, gets a diagram.
- **Make requirements testable and unambiguous.** Define every term and expand every acronym on first use. Specify the unhappy paths: errors, empty states, limits, failure. A spec that only describes success is half a spec.
- **Write for the reader who joins in month six.** No undated "currently", no "as discussed", no "the new flow". Date decisions, link the source, name the owner.

## Sources

| Source | What it contributes |
|---|---|
| William Zinsser, *On Writing Well* (1976) | The seven core rules: lead with the point, cut clutter, active voice, strong verbs and concrete nouns, one main idea per sentence, be specific, rewrite. |
| Jared Bhatti, Sarah Corleissen, Jen Lambourne, David Nunez, Heidi Waterhouse, *Docs for Developers: An Engineer's Field Guide to Technical Writing* (Apress, 2021) | Reader-first technical writing: name the audience and their goal, state prerequisites and non-goals, prefer worked examples to description, treat a doc as something that rots and needs an owner. |
| Daniele Procida, [Diátaxis](https://diataxis.fr) (2020) | The four documentation types (tutorial, how-to, reference, explanation) and the rule against blending them in one document. |
| Joel Spolsky, [Painless Functional Specifications](https://www.joelonsoftware.com/2000/10/02/painless-functional-specifications-part-1-why-bother/) (2000) | Spec discipline: testable requirements, defined terms, and specifying the unhappy paths rather than only the happy one. |

The Output Contract and the Anti-Slop Pass come from no book. They come from patterns that recur in AI-generated drafts.

## Install

Copy this repository into the skills directory recognised by your AI agent or harness. The exact location and reload process depend on the tool you use.

## Use

Ask your agent to draft, rewrite, tighten, or review business text. In harnesses that support automatic skill discovery, it activates for professional and technical writing tasks.

Examples:

- "Tighten this executive update."
- "Draft an email asking for a decision by Friday."
- "Rewrite this PRD so the requirements are testable."
- "Review this design doc before I send it to engineering."
- "Remove the AI tone from this Slack post."
