# GPT Strategy Pass: Trope Composer

**Date:** 2026-05-13  
**Role in loop:** GPT planning/synthesis pass before Claude critique  
**Scope:** Strategic PRD hardening only — not implementation planning

## Executive Read

Trope Composer has a strong core insight: writers do not need another database of films; they need a way to reason about **trope combinations** as story engines. The current PRD is already unusually thoughtful about hallucination risk, data quality, and MVP boundaries. The main issue is not whether the idea is interesting. It is whether the first product can prove usefulness before the curation burden eats the project.

The strategic recommendation is: **prototype as an internal creative research tool first, with an aggressively narrow wedge around screenwriters testing combinations for premise development.** Do not launch as a broad public movie-discovery product yet.

## What Is Already Strong

- The PRD correctly identifies the asset: original trope-title mappings and combination analysis, not generic metadata.
- The wedge user is clearer than most early PRDs: screenwriters / fiction writers first.
- The LLM policy is sane: no live LLM mapping on the critical search path; unreviewed outputs are labeled.
- The freshness-score caution is excellent. A numeric rarity score on a tiny corpus would be fake precision.
- The Phase 0 gate is the right instinct: validate the taste layer before building the UI.

## Main Strategic Problem

The PRD is still too close to describing a full product instead of a test of whether the magic exists.

The magic claim is:

> A curated trope-combination engine can help a writer find stronger, fresher story shapes faster than IMDb, TVTropes, Reddit, Letterboxd, or ChatGPT alone.

Everything in Phase 0 should be designed to prove or disprove that sentence.

## Recommended Narrower Phase 0

Reduce Phase 0 from a mini database to a **concierge-style strategy prototype**.

Instead of starting with:

- 50 tropes
- 100 titles
- 20 combination analyses

Start with:

- 25 high-value tropes
- 75 highly legible titles
- 10 curated combinations
- 15 test prompts / writer scenarios
- 3 exportable brief formats

The first validation question is not “can the database return results?” It is:

> Would a writer actually use this output while shaping a premise?

## Wedge Use Case

The current PRD says the wedge user is screenwriters / fiction writers. Good. Now it needs one sharper starting moment.

Recommended wedge moment:

> “I have a premise or two tropes in mind, but I’m worried it feels stale. Help me find the fresher version.”

This is more compelling than pure search.

Less compelling:

- “Show me movies with X and Y.”

More compelling:

- “I’m writing an underdog long-con story. What makes that combo work, what examples are close, and how do I avoid betraying the audience?”

## Product Positioning

Working positioning:

> Trope Composer is a creative research tool that helps writers pressure-test trope combinations, find useful comps, and discover fresher adjacent story engines.

Avoid positioning it as:

- a movie database
- a trope encyclopedia
- a box-office prediction tool
- a generic AI writing assistant

The phrase “story electricity” is good branding language, but the practical promise should be “better comps and fresher premise decisions.”

## What To Cut From Early Scope

For the strategy prototype, cut or defer:

- saved boards as product infrastructure
- account-based anything
- broad public app thinking
- too many title metadata fields
- audience/critic scores unless they clearly support a judgment
- user-submitted mappings
- large TV scope
- numeric scoring
- full admin UI

Keep:

- trope search/multi-select concept
- exact vs partial vs adjacent labeling
- confidence/evidence notes
- curated combination analysis
- exportable brief
- strong caveats around corpus coverage

## Missing Strategic Decisions

### 1. What is the minimum “wow” output?

The PRD needs a golden example that makes the product undeniable.

Example candidate:

- Input: “underdog + long con”
- Output: examples, adjacent comps, why it works, betrayal risk, fresher settings, premise prompts

This should be the product’s demo spine.

### 2. Who is the first external reviewer?

The PRD names Michael as evaluator, then 1–2 outside reviewers later. For this kind of taste product, outside review should happen before serious build.

Ideal reviewer:

- screenwriter
- film essayist
- fiction author
- script coverage reader
- serious film nerd who writes

### 3. What is the curation workflow?

The PRD defines data quality fields, but not the human workflow for producing them.

Need decisions:

- How long does one mapping take to review?
- What is the source material for evidence notes?
- What is “good enough” evidence?
- How are disagreements handled?
- How are obvious omissions discovered?

### 4. Is this personal tool, SaaS, or media/content wedge?

Possible strategic paths:

- Internal tool first → use it to generate content and validate quality
- Public free tool → attract film/writing traffic
- Paid writer tool → small but direct monetization
- Studio/research product → later, much harder sales path

Recommendation: internal tool first, then content/public demo.

## Stronger Validation Plan

### Phase 0A: Static Brief Test

Create 10 high-quality trope-combination briefs manually.

For each:

- selected tropes
- direct examples
- partial examples
- adjacent examples
- why it works
- common failure mode
- freshness caveat
- 3 premise directions

Then show these to 3–5 target users.

Pass criteria:

- They say it gives them examples they would use in development.
- They copy/save the output without being prompted.
- They ask for another combination.
- They can name a current project where this would help.

### Phase 0B: Prompted Use Test

Ask users for one premise or trope combo they are actually thinking about.

Produce a Trope Composer brief manually or semi-manually.

Pass criteria:

- They find at least one comp useful.
- They find at least one pitfall or adjacent suggestion non-obvious.
- They would use it again before drafting/pitching.

### Phase 0C: Interface Only After Proof

Only after 0A/0B should the interactive MVP matter.

The UI should automate a proven brief format, not invent the value from scratch.

## Monetization Hypothesis

The most plausible early monetization is not a generic Pro tier. It is:

- paid exports / saved research boards for writers
- a small subscription for serious writers and creators
- custom reports later

But monetization is premature until users prove the output belongs in their writing workflow.

## Recommended PRD Changes

1. Add a “Magic Claim” section near the top.
2. Add a “Golden Demo Query” section with one unforgettable example.
3. Replace broad Phase 0 data targets with a concierge validation phase.
4. Add a curation workflow section.
5. Add an “Initial Distribution” section: writing communities, film Twitter/X, Substack essays, Reddit writing groups, screenwriting Discords, etc.
6. Add “What would kill this idea?” criteria.
7. Defer saved boards from MVP unless user testing proves repeat sessions.
8. Make “exportable brief” more central than “database results.”

## Kill Criteria

Kill or park if:

- target users treat it as trivia rather than a writing tool,
- users prefer asking ChatGPT directly and do not value curated evidence,
- curation takes too long per useful output,
- examples repeatedly feel obvious or debatable in an unhelpful way,
- the output does not change a user’s premise, comps, or pitch language.

## Build / Park Recommendation

**Build only a strategy prototype first.**

Do not build the full app yet. Build enough artifact quality to test whether the “trope chemistry” output is genuinely valuable. If the manual briefs create repeat demand, then the interactive MVP makes sense.

The current PRD is promising, but the next move should be validation by artifact, not engineering.
