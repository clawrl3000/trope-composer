# PRD: Trope Composer

**Status:** Draft v0.2 - May 13, 2026  
**Owner:** Michael Grande  
**Project type:** Creative intelligence tool / entertainment research interface  
**Working name:** Trope Composer  

## TL;DR

Build an interface where writers, filmmakers, producers, and entertainment-curious users can search for and select multiple story tropes, then see:

- movies and shows that use those tropes,
- which trope combinations are common vs underused,
- how those combinations tend to perform with audiences,
- common strengths and pitfalls,
- adjacent trope combinations that may feel fresher.

The product is not just a movie search tool. It is a **trope chemistry engine**: a way to explore how story engines combine, where they become overfamiliar, and where there may be high-upside creative white space.

## Core Thesis

Breakout films are rarely powered by a single trope. They usually combine two to four strong engagement engines:

- a plot engine, such as heist, cat-and-mouse, long con, revenge,
- a relationship engine, such as mentor-student, buddy cop, charismatic adversary,
- a status engine, such as underdog, apprentice-surpasses-master, reluctant hero.

The useful product insight:

> Writers do not only need examples of a trope. They need to understand what happens when tropes are combined.

Most databases answer: "What movies include this trope?"

Trope Composer should answer: "What does this combination usually do to an audience, where does it fail, and what adjacent combination is less exhausted?"

## Target Users

### v0.1 Wedge User

**Screenwriters / fiction writers.** The MVP interface, tone, and analysis output are designed for this user first. They need to test story shapes, avoid stale combinations, and find examples for tone, structure, and pitch language. Every other user comes later — and if a feature serves another audience but adds friction for writers, it waits.

### Adjacent Users (Phase 2+)

**Producers / development executives**
Need a fast way to evaluate whether a premise has a recognizable commercial container and a fresh enough twist. Likely served by the same core plus a "comp set" view.

**YouTube / essay / newsletter creators**
Need fast research on movie patterns, trope clusters, and comparison sets. Likely served by shareable boards and exports.

**Film nerds / casual explorers**
Want a fun discovery interface. Likely served by surfacing surprising combinations without a development brief.

### Secondary Users (later)

**Studios / agencies / coverage readers**
Could use a more advanced version to compare scripts against known story patterns.

**Educators**
Could use the tool to teach genre, structure, and audience psychology.

## Jobs To Be Done

1. "I have two tropes in mind. Show me movies that combine them."
2. "I want to know whether this trope combination is overused or still fresh."
3. "Show me examples of movies with charismatic adversary + cat-and-mouse."
4. "Give me the strengths and pitfalls of this combination."
5. "Suggest adjacent trope pairings that preserve the audience appeal but feel less obvious."
6. "Help me turn a premise into a stronger commercial/prestige hybrid."

## Product Shape

### MVP Experience

The first screen is the working interface, not a landing page.

Core layout:

- Search/autocomplete bar for tropes.
- Selected trope chips with remove controls.
- Results panel showing matching films and shows.
- Combination analysis panel.
- Freshness/rarity panel.
- "Adjacent combinations" suggestions.

Example query:

> charismatic adversary + cat-and-mouse + underdog

Output:

- Example titles: The Dark Knight, Catch Me If You Can, The Fugitive, Heat, Training Day, Whiplash.
- Why it works: admiration + pursuit tension + moral pressure.
- Common pitfall: antagonist becomes more compelling than protagonist.
- Freshness: common in crime/thriller, less common in sports, workplace, political, or romance settings.
- Untapped adjacent combos:
  - underdog sports + charismatic media rival,
  - buddy cop + long con,
  - heist + apprentice-surpasses-master,
  - revenge + charismatic protagonist.

## Functional Requirements

### 1. Trope Search And Selection

Users can search a structured trope library by name, alias, or plain-language description.

Required:

- Autocomplete.
- Multi-select.
- Synonyms and aliases.
- Parent/child hierarchy.
- Related tropes.
- Max selected tropes for MVP: 5.

Example aliases:

| User types | Canonical trope |
|---|---|
| "cool villain" | Charismatic Adversary |
| "chess match" | Cat-and-Mouse |
| "student beats teacher" | Apprentice Surpasses Master |
| "twist ending" | Long-Con Reveal |
| "team job" | Heist / Assembling the Team |

### 2. Movie And Show Results

For any selected trope set, return matching titles with:

- title,
- year,
- type: movie / show / limited series,
- genres,
- synopsis,
- matched tropes,
- confidence (per result; see Data Quality Model — query-result confidence is the min of contributing mapping confidences),
- audience rating,
- critic rating where available,
- box office or popularity proxy where available,
- streaming/search link if available.

MVP should allow partial matches. Matching semantics should be explicit rather than inferred:

- exact matches,
- strong two-of-three matches,
- adjacent examples.

For MVP ranking:

- Exact matches appear first when at least one high-confidence title exists.
- Partial matches must match at least 2 selected tropes, or 1 selected trope plus a closely related trope.
- High-confidence manual mappings outrank LLM-suggested or unreviewed mappings.
- Ties are broken by cultural prominence/popularity, rating strength, and recency of review.
- Adjacent examples must be visually separated from direct matches so users do not mistake them for exact evidence.
- If the selected set has poor corpus coverage, the UI should say so instead of implying the combination is truly rare.

### 3. Trope Combination Analysis

For the selected combination, generate or retrieve:

- why the combination works,
- typical audience reward,
- common pitfalls,
- genre fit,
- overuse/staleness risk,
- examples that execute it well,
- examples that fail or feel bloated,
- how to make the combination fresher.

### 4. Freshness / White Space Tagging

The product classifies each combination into one of four qualitative tiers:

- **Established:** many famous examples; commercially legible but less novel.
- **Proven but underused:** enough examples to validate appeal, but still room.
- **High-upside white space:** few clear examples, but strong component tropes.
- **Risky mismatch:** tropes may fight each other structurally.

**MVP approach: qualitative, curated.** For the seed set of ~30 high-value combinations, the tier label and a short justification are written by hand and stored in `combination_analyses`. For uncurated combinations, the tier is shown as "unreviewed — auto-suggested" with an explicit caveat, or omitted entirely.

**Why no numeric score in MVP.** With ~500 seed titles and a few thousand mappings, "few matches" is indistinguishable from "we haven't tagged it yet." A numeric freshness score on small N will be confidently wrong. A formal score is deferred to Phase 2, when mapping density supports it; that score will be defined as a function of match count, component-trope popularity, and rating distribution — specified when the data justifies it.

Every freshness result, curated or auto, must include:

- tier label (one of the four above),
- review state: `curated` or `auto-unreviewed`,
- coverage note: number of direct matches in the corpus,
- strongest evidence: 2–5 titles, or an explicit absence-of-evidence caveat,
- genre caveat where relevant.

Example caveat:

> "This appears underused in the reviewed crime/thriller and sports corpus. Because the MVP corpus is curated, treat this as a prompt for exploration, not proof of market scarcity."

### 5. Adjacent Combination Suggestions

For any selected set, suggest nearby combinations.

Example:

Selected:

> charismatic adversary + cat-and-mouse

Suggestions:

- add underdog to increase emotional rooting interest,
- add reluctant hero to raise moral stakes,
- swap cat-and-mouse for long con if the user wants a twistier structure,
- move charismatic energy from villain to protagonist for a fresher inversion.

**Generation method (MVP), in fallback order:**

1. **Curated nearby combos.** For the ~30 high-value combinations, hand-authored "see also" links live in `combination_analyses.adjacent_combinations`. Used first when available.
2. **Co-occurrence from the mapping table.** Tropes that frequently co-appear in titles matching the current selection are surfaced as additive suggestions ("add X"). Pure SQL — no LLM, no hallucination risk.
3. **LLM suggestion.** Only when (1) and (2) yield nothing useful. Output is labeled "auto-suggested, unreviewed" and cites the trope ontology entries it drew from. LLM-suggested combos can be promoted into the curated layer after review.

Swap-style suggestions ("swap X for Y") are curated-only in MVP; they require taste judgments the data can't support yet.

### 6. Saved Boards

Users can save a trope board containing:

- selected tropes,
- title examples,
- notes,
- generated analysis,
- premise ideas,
- comparison set.

MVP can be local-only or account-free using browser storage. Account-based saving is post-MVP.

## Non-Goals

- Not a full scriptwriting app.
- Not a legal clearance tool.
- Not a replacement for IMDb, Letterboxd, TMDB, or TVTropes.
- Not a definitive academic taxonomy of all narrative patterns.
- Not a tool that claims causation between tropes and box office.
- Not a greenlight engine that predicts commercial success with certainty.

## Data Strategy

### The Hard Part

Movie metadata is easy. Trope-to-title mapping is the real asset.

The product needs three layers:

1. **Title metadata:** names, years, genres, summaries, ratings, popularity.
2. **Trope ontology:** normalized trope names, aliases, hierarchy, relationships.
3. **Trope-title mapping:** which movies use which tropes, with confidence.

### Candidate Sources

| Source | Use | Notes |
|---|---|---|
| TMDB API | Metadata, genres, popularity, images | Good MVP default; free/community-driven with API terms to review |
| OMDb API | IMDb-linked ratings and basic metadata | Simple API; useful for ratings enrichment |
| IMDb datasets | Basic non-commercial title/name/rating datasets | Official non-commercial datasets exist; commercial use needs review |
| IMDb API | Enterprise/commercial metadata | Official API via AWS/Data Exchange; likely not MVP-default |
| TVTropes | Research inspiration only | Conceptually useful, but no simple official API; do not scrape or copy trope-title mappings into the product |
| Wikidata | Open structured title metadata | Useful for identifiers and crosswalks |
| Manual curation | Seed high-quality trope examples | Best way to make MVP feel smart quickly |
| LLM analysis | Generate summaries and classify candidate matches | Needs citations/confidence and human-review layer |

### MVP Data Approach

Start with a curated seed database rather than trying to ingest the whole world.

Seed scope:

- 100-200 tropes.
- 500-1,000 movies, limited series, and selectively included shows.
- 2,000-5,000 trope-title mappings.
- Manual examples for the top 30 high-value trope combinations.

Use APIs for metadata enrichment, not for the core trope intelligence.

MVP title scope:

- Include movies and limited series in the first interactive MVP.
- Include ongoing TV shows only when they are culturally central examples for a trope combination.
- Store title type explicitly so users can filter movies vs shows.
- Do not let the inclusion of TV expand the seed target; it should be used selectively to improve example quality.

Trope intelligence rights posture:

- The MVP trope taxonomy and trope-title mappings should be original/manual curation.
- Public databases, criticism, reviews, and user knowledge can inform research, but copied TVTropes pages or scraped trope-title mappings are not an acceptable product dependency.
- TMDB, OMDb, Wikidata, and similar sources should be used for metadata enrichment only, subject to their terms.
- IMDb data should not be a core commercial dependency until licensing is reviewed.

### Data Quality Model

Every trope-title mapping should include:

- source: manual / licensed-imported / LLM-suggested / user-submitted,
- confidence: low / medium / high,
- evidence note,
- last reviewed date.

**Confidence — canonical definition.** Confidence is a property of a single trope-title mapping. It answers: "How sure are we this trope genuinely applies to this title?"

- **High:** manually reviewed by a film-literate editor with a clear evidence note. Default for curated seed mappings.
- **Medium:** manually authored but uncertain, OR an LLM suggestion that a human has skimmed but not deeply verified.
- **Low:** LLM-suggested or user-submitted, not yet reviewed.

**Query-result confidence.** When a user selects multiple tropes, the confidence shown next to a result title is the **minimum** of the contributing mappings' confidences. A title is only as confident as its weakest required mapping. This is referenced in §2 (Movie and Show Results) and in `combination_analyses` (which inherits the min confidence of the example titles it cites).

Example:

| Title | Trope | Confidence | Source | Note |
|---|---|---|---|---|
| The Dark Knight | Charismatic Adversary | High | Manual | Joker drives the central appeal |
| The Dark Knight | Cat-and-Mouse | High | Manual | Repeated reversals and traps |
| Whiplash | Underdog | Medium | Manual | Sports-like structure applied to music |

### LLM Usage Policy

LLMs are useful in this product but easy to misuse. The policy is structured to keep the most user-facing, taste-sensitive outputs human-reviewed, while letting LLMs scale the long tail.

**Combination analyses.**
- For the ~30 curated combinations: written by a human (Michael, MVP), optionally drafted by an LLM but always edited and saved with `source = manual`, `reviewed_at` set.
- For uncurated combinations: an LLM may generate analysis live, but the UI must label it "auto-generated, unreviewed" and visually de-emphasize it. Cached for reuse; promoted to curated status only after human review.

**Trope-title mappings.**
- Never live-LLM at query time. The mapping table is authoritative.
- LLMs may propose new mappings offline, but they land in a `pending_review` queue with `confidence = low` and never appear in user results until a human promotes them.

**Adjacent suggestions.**
- Fallback order defined in §5: curated → co-occurrence → LLM. LLM is the last resort and is always labeled.

**Aliases and trope descriptions.**
- LLM can draft aliases and descriptions; a human signs off before they go live. The trope ontology is a permanent product asset and shouldn't drift.

**Universal rules.**
- Every LLM-originated output carries a visible badge: `reviewed` or `auto / unreviewed`.
- Every LLM output cites the data it drew from (trope IDs, title IDs) so a reviewer can audit.
- No live LLM call is on the user's critical search path for curated combos — those are served from cache/DB.

## MVP Trope Set

Prioritize high-signal, audience-legible tropes:

- Charismatic Adversary
- Cat-and-Mouse
- Long-Con Reveal
- Heist / Assembling the Team
- Underdog
- Reluctant Hero
- Revenge
- Mentor-Student
- Apprentice Surpasses Master
- Buddy Cop / Odd Couple
- Fish Out of Water
- Fall From Grace
- Redemption Arc
- Chosen One
- Monster in the House
- Locked Room / Contained Thriller
- Tournament Arc
- Rivalry
- Secret Identity
- Double Life
- Betrayal
- Enemies to Allies
- Power Corrupts
- Faustian Bargain
- Found Family

## Example MVP Queries

### Query 1: Charismatic Adversary + Cat-and-Mouse

Expected results:

- The Dark Knight
- The Silence of the Lambs
- Heat
- Se7en
- Catch Me If You Can
- The Fugitive
- American Gangster

Analysis:

- Strength: gives the audience admiration and pursuit tension at once.
- Pitfall: villain can eclipse the protagonist.
- Freshness: crowded in crime/thriller; fresher in sports, politics, workplace, and comedy.

### Query 2: Heist + Apprentice Surpasses Master

Expected results:

- likely sparse or partial matches,
- adjacent examples from heist betrayals and mentor-student crime films.

Analysis:

- Strength: the heist becomes a test of mastery, not just a job.
- Pitfall: can feel mechanically twisty if the emotional relationship is thin.
- Freshness: high-upside white space.

### Query 3: Underdog + Long Con

Expected results:

- sparse exact matches,
- adjacent examples from sports, gambling, and con films.

Analysis:

- Strength: blends sincerity with deception.
- Pitfall: can betray the emotional contract of the underdog genre if the reveal makes the audience feel tricked instead of delighted.
- Freshness: very high.

## User Flow

1. User lands on the app and sees the trope search interface.
2. User types "cool villain."
3. App suggests "Charismatic Adversary."
4. User selects it.
5. App shows strong examples and related tropes.
6. User adds "Cat-and-Mouse."
7. Results update to show exact and partial matches.
8. Analysis panel explains why the combo works.
9. User adds "Underdog."
10. App updates rarity/freshness score and suggests fresher settings.
11. User saves the board or exports a brief.

## Output Formats

### On-Screen Analysis

Concise sections:

- Best examples
- Why it works
- Common pitfalls
- Audience reward
- Freshness score
- Better inversions

### Exported Brief

Markdown or PDF:

- Selected tropes
- Top examples
- Combination analysis
- Pitfalls
- White-space opportunities
- Premise prompts

## Success Criteria

### MVP Success

Within first 2 weeks of private use:

- User can select 2-4 tropes and get useful examples.
- At least 30 core trope combinations have strong curated analysis.
- At least 80% of top returned examples feel defensible to a film-literate user.
- The app can identify sparse/underused combinations without pretending certainty.
- User can save or export a useful creative brief.

Evaluation loop:

- Evaluator for v0.1: Michael, solo. Add 1–2 outside film-literate reviewers before claiming the 80% bar is met.
- Test at least 25 representative queries across crime/thriller, comedy, romance, sci-fi/fantasy, horror, sports, and workplace stories.
- For each query, review the top 10 returned examples.
- "Defensible" rubric: the reviewer can name a specific scene, structural beat, or character function that justifies the trope assignment. "Vibes match" does not count. Adjacent/partial matches count as defensible only if the UI labeled them as such.
- Blind eval: at least one round where the reviewer judges outputs without knowing which were curated vs LLM-suggested. Target: ≥80% of curated outputs and ≥40 of 50 (any provenance) judged defensible.
- Track false positives, missing obvious examples, weak confidence notes, and freshness claims that overstate the data.
- Any LLM-generated analysis used in a top result must be reviewed before it counts toward the 80% defensibility target.

### Product Success

Within 60 days:

- Users run multiple searches per session.
- Users save boards or export briefs.
- Users use the app for premise development, not just movie trivia.
- Users report that the tool helps them find combinations they would not have thought of.

## Monetization Options

### Free Tool

Free search over public trope examples, limited saved boards.

### Pro Tier

Potential paid features:

- unlimited saved boards,
- deeper combination analysis,
- exportable development briefs,
- premise generator,
- script/pitch comparison,
- private notes,
- team boards.

### Studio / Pro Research Tier

Higher-value later version:

- custom trope taxonomy,
- internal slate comparison,
- script upload and trope extraction,
- white-space analysis by genre,
- competitive comp reports.

## Risks

### Data Rights Risk

TVTropes and IMDb are tempting but not clean as default commercial dependencies. Use APIs/datasets according to their terms and make the first product valuable through curation, metadata enrichment, and original analysis.

### Hallucination Risk

LLM-generated trope mappings can be wrong or overconfident. Use confidence labels and keep high-value mappings manually reviewed.

### Novelty Risk

If the app only returns "movies with tropes," it becomes trivia. The wedge is combination analysis and creative white-space detection.

### Taste Risk

Trope analysis is subjective. The product should show confidence and reasoning rather than pretending there is one canonical answer.

### Overbuilding Risk

The first version should not require a complete film database. Start narrow, smart, and curated.

## Technical Shape

### Suggested MVP Stack

- Next.js app.
- Postgres or SQLite for trope/title mappings.
- TMDB API for metadata enrichment.
- Optional OMDb API for ratings enrichment.
- LLM endpoint for structured summaries.
- Manual admin screen or simple seed files for curation.

### Core Tables

**tropes**

- id
- name
- slug
- description
- aliases (JSON array of strings)
- parent_id
- category: plot / relationship / status / setting / theme / device

**titles**

- id
- title
- year
- type (movie / limited_series / show)
- tmdb_id
- imdb_id
- genres (JSON array of strings)
- summary
- poster_url
- audience_rating
- critic_rating
- popularity_score

**title_tropes**

- title_id
- trope_id
- confidence (low / medium / high — see Data Quality Model)
- source
- evidence_note
- reviewed_at

**combination_analyses**

- trope_ids (JSON array, **stored in canonical sorted order** so {A,B} and {B,A} are the same row; enforce via a unique index on the sorted array or a derived `trope_ids_key` column)
- summary
- strengths
- pitfalls
- audience_rewards
- freshness_tier (established / proven_underused / white_space / risky_mismatch)
- review_state (curated / auto_unreviewed)
- coverage_note
- corpus_version
- example_title_ids
- adjacent_combinations (JSON: ordered list of trope_id arrays + label)
- generated_at
- reviewed_at

**boards**

- id
- user_id (nullable; MVP is local/anonymous via browser storage — proper auth deferred to Phase 2)
- name
- selected_trope_ids
- notes
- created_at
- updated_at

**pending_mappings** (LLM/user suggestions awaiting review; never queried by user-facing search)

- id
- title_id
- trope_id
- proposed_confidence
- source (LLM / user_submission)
- evidence_note
- created_at
- reviewed_at (null until acted on)
- decision (promoted / rejected / null)

## Phase Plan

### Phase 0: Manual Prototype

Create a spreadsheet or JSON seed with:

- 50 tropes,
- 100 titles,
- 20 manually written combination analyses.

Validate whether the outputs feel useful before building a full interface. Phase 0 is a learning prototype, not the full MVP data target.

**Phase 0 eval gate.** Before committing to Phase 1, run a blind judgment pass:

- Generate output for 25 trope-combination queries against the Phase 0 seed (mix of the 20 curated analyses and 5 uncurated combos to test the auto-suggested path).
- Michael reviews outputs without seeing which were curated vs auto-generated.
- Pass bar: ≥80% of curated outputs and ≥40 of 50 example titles across all queries judged defensible per the §Success Criteria rubric.
- If the gate fails, the problem is the analysis quality or trope taxonomy, not the interface — iterate on those before building UI.

### Phase 1: Interactive MVP

Build:

- trope search,
- multi-select,
- title results,
- combination analysis,
- adjacent suggestions,
- save/export.

Phase 1 should expand toward the MVP data target: 100-200 tropes, 500-1,000 movies/limited series/select shows, 2,000-5,000 trope-title mappings, and 30 curated combination analyses.

### Phase 2: Better Data

Add:

- larger title library,
- ratings/popularity enrichment,
- user-submitted corrections,
- confidence filters,
- genre-specific analysis.

### Phase 3: Creative Development Tools

Add:

- premise generator,
- "make this fresher" mode,
- comp-set builder,
- pitch brief export,
- script/premise upload and trope extraction.

## Open Decisions

1. Should the first version be a public app or an internal creative research tool?
2. Should the tone be serious development tool, playful film-nerd explorer, or both?
3. Should the app show audience/critic scores, or avoid implying false precision?
4. Should user-generated trope mappings be accepted early?
5. Should the initial dataset be manually curated from personal taste, public lists, or a formal taxonomy?

**Resolved in v0.2:**
- Wedge user: screenwriters / fiction writers (was: open).
- TV scope: movies and limited series in MVP; ongoing TV only when culturally central (was: open).
- Freshness scoring: qualitative tiers in MVP; numeric score deferred to Phase 2 (was: heuristic 2x2).

## Current Verdict

This is worth prototyping because the wedge is clear:

> Existing movie databases organize titles. This tool organizes story electricity.

The MVP should not chase a complete IMDb replacement. It should prove that selecting multiple tropes and getting smart combination analysis feels immediately useful.

Start with a curated seed database, make the interface fast and tactile, and let the "trope chemistry" output be the reason people come back.

## Source Notes

- IMDb currently offers non-commercial datasets for personal/non-commercial use and a fuller official API through AWS/Data Exchange, so commercial use needs licensing review before relying on IMDb as a core data source.
- TMDB/OMDb can cover much of the metadata layer for MVP, but neither solves the main product problem: high-quality trope-to-title mapping.
