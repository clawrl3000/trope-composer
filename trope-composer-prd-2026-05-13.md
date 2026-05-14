# PRD: Trope Composer

**Status:** Draft v0.5 - May 13, 2026  
**Owner:** Michael Grande  
**Project type:** Trope-driven movie/show discovery and explanation interface  
**Working name:** Trope Composer  
**Strategic update:** Reframed after user clarification: this is not primarily a writer tool. Core product is selecting tropes, seeing matching movies/shows, and understanding trope embedding, execution quality, pitfalls, and audience/critic response.  

## TL;DR

Pick narrative ingredients — revenge, heist, charismatic villain, fake relationship, mentor betrayal. See movies and shows that use them. Understand what makes the great examples great, where weaker examples stumble, and what to watch next.

The product is not primarily a writing tool. Writers may use it, but the core experience is **trope-driven movie discovery and explanation**: “I picked these story ingredients — show me the films that use them and why they work.”

## Phase 0 Validation Gate Comes First

Before building a real app, Trope Composer must prove one question:

> Does selecting tropes and seeing grounded movie/show examples feel meaningfully better than asking an LLM or browsing a trope wiki?

The first milestone is not auth, a landing page, or a complete database. It is a **50-trope / 100-title manual prototype** that demonstrates whether the result cards and trope-explanation layer are compelling enough to justify the curation labor.

Phase 0 pass criteria:

- 25 representative trope-selection queries return defensible movie/show examples, not vaguely plausible filler.
- Each result explains **how the selected tropes appear in that title** with concise evidence notes.
- At least 20 result cards include a useful “execution note”: why the trope worked, where it felt stale, or what critics/audiences tended to praise/criticize.
- The experience feels fun/useful to Michael as a movie exploration tool, even without assuming the user is writing a script.
- Manual mapping time is measured across at least 50 trope-title mappings so the real MVP labor cost is known before committing.

If Phase 0 fails, the app should not be built yet. Fix the taxonomy, analysis format, or product angle first. Yeah, annoying. Also cheaper than building the wrong thing.

## Core Thesis

Movies and shows are often remembered through recognizable narrative ingredients: revenge, heists, betrayal, mentor-student pressure, charismatic villains, enemies-to-allies, locked-room tension, and so on.

The useful product insight:

> People do not only want a definition of a trope. They want to click a trope, combine it with others, and see concrete movies where those ingredients actually show up.

Most databases answer: "What is this trope?"

Trope Composer should answer: "What happens when I pick these tropes — which movies use them, how are they embedded, did the execution work, and what patterns or pitfalls show up across examples?"

## Why Not Just Ask ChatGPT Or Claude?

This is a major competitor. A user can already ask an LLM:

> "What movies combine charismatic villain, cat-and-mouse, and underdog, and how do those tropes show up?"

Trope Composer only deserves to exist if it beats that workflow on at least four dimensions:

1. **Trust:** examples are tied to reviewed trope-title mappings, evidence notes, confidence levels, and visible coverage caveats instead of unsupported model memory.
2. **Structure:** selected tropes, title matches, watch notes, execution verdicts, and review/audience signals are organized into reusable cards and collections rather than buried in chat scrollback.
3. **Repeatability:** the same query should produce stable, inspectable results from a corpus; a chat answer can drift every time.
4. **Speed of pattern exploration:** users can add, remove, and swap trope chips to explore adjacent movie/show result sets faster than reprompting a general LLM.
5. **Explainability:** every recommendation can answer “why this matches” without forcing the user into a wiki rabbit hole or a vague AI paragraph.

The positioning is not "AI knows tropes." That is commodity sludge. The positioning is:

> A trusted, structured trope-to-title explorer that shows which movies use selected tropes, how they use them, and whether the execution worked.

LLMs remain part of the system, but they are the assistant, not the product moat.

## Target Users

### v0.1 Wedge User

**Entertainment-curious users / film nerds / creators researching story patterns.** The MVP interface, tone, and analysis output are designed around exploration first: select tropes, see matching titles, understand how the tropes are embedded, and compare successful vs weak executions. Writers are an important adjacent user, but the product should not assume every user is trying to write a screenplay.

### Adjacent Users (Phase 2+)

**Producers / development executives**
Need a fast way to understand whether a story pattern has recognizable examples, weak executions, and useful comps. Likely served by the same core plus a "comp set" view.

**YouTube / essay / newsletter creators**
Need fast research on movie patterns, trope clusters, and comparison sets. Likely served later by shareable collections and exports.

**Screenwriters / fiction writers**
Can use the same system to test story shapes, avoid stale combinations, and find examples for tone, structure, and pitch language.

### Secondary Users (later)

**Studios / agencies / coverage readers**
Could use a more advanced version to compare projects against known story patterns.

**Educators**
Could use the tool to teach genre, structure, trope execution, and audience psychology.

## Primary Use Case

The user has heard of a trope, remembers a movie they liked, or has a very specific vibe in mind. They want to see great examples without reading a 4,000-word wiki page, trusting a random Reddit thread, or asking an LLM that may invent half the list.

The default mode is not “help me create something.” The default mode is:

> “Show me movies that scratch this story itch, then explain why they fit.”

## Jobs To Be Done

1. "What are the best examples of this trope?"
2. "What movies combine trope A and trope B?"
3. "Why is this movie considered a classic example of that trope?"
4. "I loved this movie — what else scratches the same itch?"
5. "Which movies do this trope really well, and which ones are mixed or controversial?"
6. "What should I watch tonight if I'm in the mood for this story pattern?"

## Competitive Positioning

### Direct / Adjacent Competitors

**General LLM chat: ChatGPT, Claude, Gemini.**  
Best at instant answers and loose brainstorming. Weakness: hallucinated examples, inconsistent structure, no durable corpus, weak confidence/provenance layer, and no browsable result interface where users can add/remove trope chips.

**Trope databases: TVTropes, All The Tropes, DBTropes-derived research datasets.**  
Strong at breadth and entertainment browsing. Weakness: noisy taxonomy, inconsistent work mappings, rights/terms issues, pages designed around trope definitions rather than fast multi-trope title discovery, and little/no evaluation of whether a trope execution worked. TVTropes remains research inspiration only; do not scrape or copy its mappings into the product.

**Movie discovery platforms: IMDb, Letterboxd, JustWatch, Reelgood, Likewise, TasteDive, FilmAffinity.**  
Strong at metadata, watch availability, ratings, lists, reviews, and recommendation graphs. Weakness: discovery is usually by genre, cast, rating, mood, keyword, or user list — not by deliberate combinations of narrative tropes with explanations of how each trope functions inside each title.

**Reddit threads and forum recommendations.**  
Strong at human opinions, enthusiasm, and social proof. Weakness: threads are one-off, noisy, repetitive, and cannot be interactively recomposed. Trope Composer should feel like the structured version of “what are movies with X and Y?” without losing the fun.

**YouTube video essays.**  
Strong at personality, clips, and deep analysis of a film or trope. Weakness: slow for multi-title comparison and not interactive. Trope Composer should not try to out-essay YouTube; it should help users find the examples and understand the pattern quickly.

**Screenwriting / script-analysis tools: Final Draft, WriterDuet, StudioBinder, Celtx, Arc Studio, Sudowrite, Prescene, Scriptreader.AI, Slated, Callaia, ScreenplayIQ.**  
These cluster around drafting, formatting, collaboration, story generation, script notes, coverage, market/packaging analysis, or production workflows. Trope Composer should not compete as another writing editor or “AI writes your screenplay” tool. Writers can be served later by exports and collections, but the MVP should win as a trope-first movie exploration product.

### Why Not Reddit / Letterboxd / YouTube?

**Why not Reddit?** You get opinions, not structure. Threads are one-off; you cannot add/remove story ingredients and instantly see updated results.

**Why not Letterboxd lists?** Lists are static and personal. They can be charming, but they rarely explain how a trope appears, how central it is, or why a given execution works.

**Why not YouTube essays?** Great for deep dives and personality. Bad for fast, filterable comparison across many titles.

**Why not IMDb keywords?** Useful for broad metadata search, but keywords are not a normalized trope system and usually do not explain narrative execution.

### Tavily Research Notes / Implications

Recent market research reinforced the positioning:

- Movie discovery products are good at “what should I watch?” but weak at “show me examples of these narrative mechanics.”
- Trope databases are good at “what does this trope mean?” but weak at fast multi-trope filtering, execution quality, and title-level explanation.
- AI writing/screenwriting tools are converging on broad generation, outline help, script notes, and production workflow. That is crowded and not the cleanest wedge.
- DBTropes-style datasets prove that trope data has been structured before, but rights/provenance are messy enough that MVP value should come from original curation and metadata enrichment.
- The strongest initial product emotion is likely curiosity: “What movies have this combo?” The strongest retention hook is explanation: “Oh, that’s how the combo actually works, and here’s where it usually breaks.”

Strategic implication: the MVP should talk less like “help me write a story” and more like “explore movies by narrative ingredients.” Writers can use that, but they are not the only reason the product exists.

### One-Line Differentiation

- **Versus ChatGPT/Claude:** more trusted, structured, repeatable, and explorable.
- **Versus TVTropes:** less encyclopedic, faster multi-trope title discovery, more title-level explanation.
- **Versus Letterboxd/IMDb/Likewise:** less about ratings/lists/availability, more about narrative ingredients and trope execution.
- **Versus Final Draft/WriterDuet/StudioBinder:** not a drafting tool; a discovery and explanation layer.
- **Versus AI script coverage tools:** not dependent on a script existing; starts with tropes and examples.

## Product Shape

### MVP Experience

The first screen is the working interface, not a landing page.

Core layout:

- Search/autocomplete bar for tropes.
- Selected trope chips with remove controls.
- Results panel showing matching films and shows.
- Title cards explaining how each selected trope appears in each movie/show.
- Optional “why it works” expansion for users who want analysis.
- Similar-title and “more like this” paths.
- Save/share collection controls.

The default view should serve watch discovery first. Analysis is progressive disclosure, not a wall of homework.

Example query:

> charismatic adversary + cat-and-mouse + underdog

Output:

- Example titles: The Dark Knight, Catch Me If You Can, The Fugitive, Heat, Training Day, Whiplash.
- For each title: selected trope match badges, confidence, and short “how it shows up” notes.
- Above the fold: poster, title/year, logline, ratings/availability if available, match badges, and a one-line “why this matches.”
- Expanded: trope evidence, spoiler-safe explanation, execution verdict, critic/audience notes, and similar-title paths.
- Cross-title pattern: admiration + pursuit tension + moral pressure.
- Watch-path suggestions:
  - more iconic examples,
  - more underrated examples,
  - similar tension in a different genre,
  - lighter/darker versions of the same story pattern.

### Title Card Spec

The title card is the core product surface. It must not dump the entire data model on the user.

**Collapsed card, above the fold:**

- poster or still,
- title, year, type, runtime/episode count if available,
- short logline,
- selected trope match badges,
- match type: direct / partial / adjacent,
- one-line “why this matches,”
- rating/popularity signal,
- streaming/search link when available,
- spoiler-safe indicator if the selected trope involves a twist.

**Expanded card:**

- per-trope evidence notes,
- centrality: central / major / minor / arguable,
- execution mode: played straight / subverted / parodied / deconstructed / inverted,
- execution verdict: successful / mixed / weak / controversial / unknown,
- critic/audience response note,
- “watch for this” note,
- spoiler-revealing detail hidden behind a click.

**Card rule:** collapsed cards help users choose what to watch; expanded cards help users understand why the match matters.

## Functional Requirements

### 1. Trope Search, Selection, And Browse

Users can search a structured trope library by name, alias, or plain-language description. Users who do not have a query should still be able to browse popular trope recipes and starter collections.

Required:

- Autocomplete.
- Multi-select.
- Synonyms and aliases.
- Parent/child hierarchy.
- Related tropes.
- Browse mode: popular trope recipes, “starter packs,” and genre-specific trope shelves.
- Max selected tropes for MVP: 5.

Interaction states:

- **0 tropes selected:** show browse shelves, trending/popular recipes, and examples.
- **1 trope selected:** show canonical examples, underrated examples, and related tropes.
- **2 tropes selected:** prioritize direct matches and strong partials.
- **3-5 tropes selected:** show direct matches if available, then explain coverage gaps and adjacent examples.
- **Zero direct matches:** do not show an empty dead end; show partial matches, adjacent recipes, and “remove/swap this trope” suggestions.

Mobile requirement: trope chips, filters, and title cards must work as a one-handed phone flow. Movie discovery is not a desktop-only activity, unfortunately for everyone who likes giant monitors.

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

### 3. Trope Execution Analysis

For each returned title, show how the selected tropes are embedded in the movie/show.

Each result card should answer, in order:

1. **Where is the trope?** Specific scene, structural role, character dynamic, or repeated pattern.
2. **How central is it?** central / major / minor / arguable.
3. **How is it played?** straight / subverted / parodied / deconstructed / inverted.
4. **Did it work?** successful / mixed / weak / controversial / unknown.
5. **Why?** Short execution reason grounded in the title, not generic trope theory.
6. **What did critics/audiences respond to?** Brief sourced or clearly caveated signal.
7. **What should the user notice?** A watch note or pattern insight.

For the selected combination overall, generate or retrieve:

- cross-title pattern summary,
- typical audience reward,
- common pitfalls,
- genre fit,
- overuse/staleness risk,
- examples that execute it well,
- examples with mixed or weak execution,
- adjacent combinations or similar-title paths.

### 4. Corpus Coverage And Discovery Labels

Avoid industry-ish “freshness” language in the default consumer UI. Users looking for movies do not usually think in market white-space quadrants. They want to know whether the app found strong matches, partial matches, or rabbit holes worth exploring.

The product classifies selected trope sets into consumer-friendly labels:

- **Classic lane:** many famous examples; easy to browse.
- **Deep-cut lane:** fewer obvious examples, but interesting partials and cult/underrated titles.
- **Sparse lane:** few direct matches in the reviewed corpus; show adjacent paths.
- **Odd mix:** selected tropes may clash, or the corpus has weak support.

**MVP approach: qualitative, curated.** For the seed set of ~30 high-value combinations, the label and short justification are written by hand and stored in `combination_patterns`. For uncurated combinations, show a plain coverage note rather than pretending certainty.

**Why no numeric score in MVP.** With ~500 seed titles and a few thousand mappings, “few matches” is indistinguishable from “we haven't tagged it yet.” A numeric rarity score on small N will be confidently wrong. A formal score is deferred to Phase 2, when mapping density supports it.

Every coverage result, curated or auto, must include:

- coverage label,
- review state: `curated` or `auto-unreviewed`,
- number of direct and partial matches in the corpus,
- strongest evidence: 2–5 titles, or an explicit absence-of-evidence caveat,
- genre caveat where relevant.

Example caveat:

> “We found few direct matches in the reviewed crime/thriller and sports corpus. That may mean the combo is rare, or just that the MVP corpus is still small. Here are the closest paths.”

### 5. Similar Paths And Adjacent Recipes

For any selected set, suggest nearby watch paths.

Example:

Selected:

> charismatic adversary + cat-and-mouse

Suggestions:

- more iconic examples of this exact tension,
- lighter versions with more comedy,
- darker versions with more psychological pressure,
- same pursuit dynamic but with a less villain-centered story,
- swap cat-and-mouse for long con if the user wants twistier movies.

**Generation method (MVP), in fallback order:**

1. **Curated nearby recipes.** For the ~30 high-value combinations, hand-authored "see also" links live in `combination_patterns.adjacent_recipes`. Used first when available.
2. **Co-occurrence from the mapping table.** Tropes that frequently co-appear in titles matching the current selection are surfaced as additive suggestions ("add X"). Pure SQL — no LLM, no hallucination risk.
3. **LLM suggestion.** Only when (1) and (2) yield nothing useful. Output is labeled "auto-suggested, unreviewed" and cites the trope ontology entries it drew from. LLM-suggested combos can be promoted into the curated layer after review.

Swap-style suggestions ("swap X for Y") are curated-only in MVP; they require taste judgments the data can't support yet.

### 6. Similar Paths And Optional Creator Mode

Phase 1 should include lightweight “where to go next” suggestions, but not turn the product into a writing assistant by default.

For any selected combination, show:

- adjacent trope combinations,
- similar-title paths,
- “more like this but…” filters,
- optional creator-mode prompts only if the user asks for them.

Examples:

- “More like this, but comedic.”
- “Same betrayal engine, less violent.”
- “Charismatic adversary, but in romance instead of crime.”
- “Played as parody instead of straight thriller.”

Rules:

- Similar paths are discovery-first, not premise-first.
- Creator prompts are secondary and must be visually separated from the main movie/show exploration experience.
- For curated combinations, suggestions are hand-authored or human-reviewed.
- For uncurated combinations, suggestions may be LLM-generated but must be labeled `auto / unreviewed`.

### 7. Watch Collections

Users can save trope recipes as watch collections, not development boards.

A collection contains:

- selected tropes,
- saved title examples,
- short “why it matches” notes,
- spoiler-safe watch notes,
- personal notes,
- optional expanded analysis for users who want it.

Default collection language should feel like “movies to watch,” not “briefs to present.” MVP can be local-only or account-free using browser storage. Account-based saving is post-MVP.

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
| PicTropes / DBTropes-derived data | Possible research/bootstrap reference | Public research dataset linking 5,925 films with 18,270 tropes; useful for ontology/mapping inspiration, but old and rights/provenance need review before product use |
| DW movie-tropes dataset | Possible research/bootstrap reference | Analyzed TVTropes entries for 6,637 Oscar-eligible movies; useful for understanding distribution and common trope/title edges, not a clean commercial dependency |
| Wikidata | Open structured title metadata | Useful for identifiers and crosswalks |
| Manual curation | Seed high-quality trope examples | Best way to make MVP feel smart quickly; also the main labor bottleneck |
| LLM analysis | Generate summaries and classify candidate matches | Needs citations/confidence and human-review layer |

### MVP Data Approach

Start with a curated seed database rather than trying to ingest the whole world.

Research datasets can help identify candidate trope/title edges and taxonomy gaps, but they should feed a review queue, not the user-facing corpus. The product’s trust comes from reviewed mappings and clear evidence notes, not from dumping an old trope graph into a shiny UI and hoping nobody notices. People notice.

Seed scope:

- 100-200 tropes.
- 500-1,000 movies, limited series, and selectively included shows.
- 2,000-5,000 trope-title mappings.
- Manual examples for the top 30 high-value trope combinations.

Use APIs for metadata enrichment, not for the core trope intelligence.

### Research Source Notes

- **IMDb Advanced Search** already supports broad filtering across titles, people, collaborations, topics, and exclusions. Trope Composer should learn from the filter power but make tropes first-class structured query primitives instead of plain keywords.
- **Letterboxd Lists** prove users enjoy niche movie groupings, but lists depend on individual authors and are not composable. Trope Composer can generate/save/share trope recipes as structured lists.
- **StoryGraph** is the strongest UX analog even though it is for books: user-controlled facets, mood/pace/theme-style discovery, and explainable filters. Borrow the spirit, not the category.
- **PicTropes / DBTropes-derived research** shows trope graphs can be structured at scale, but also reveals long-tail messiness and ontology problems. This supports a curated seed strategy.
- **DW movie-tropes dataset** shows public trope/movie analysis is possible, but because it derives from TVTropes, it should be treated as research input, not a product dependency without licensing review.

### Curation Labor Estimate

The seed mapping target is the biggest cost in the product. Treat it like the budget, because it is.

Working estimate:

| Task | Low estimate | Conservative estimate |
|---|---:|---:|
| Review title/trope fit + write evidence note | 5 min/mapping | 10 min/mapping |
| 2,000 mappings | ~167 hours | ~333 hours |
| 5,000 mappings | ~417 hours | ~833 hours |

That means the MVP mapping target is not "some seed data." It is weeks to months of editorial work if done solo.

Phase 0 must include a calibration run:

- build 50 real trope-title mappings,
- time the work honestly,
- classify each mapping as high/medium/low confidence,
- note whether the evidence note is actually useful during retrieval,
- project the true hours for 2,000 and 5,000 mappings.

If the calibrated rate is too slow, reduce MVP scope before reducing quality. A smaller trusted corpus beats a huge mush pile. Obviously.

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
- trope_embedding_note: how/where the trope appears,
- centrality: central / major / minor / arguable,
- execution_mode: played_straight / subverted / parodied / deconstructed / inverted / mixed,
- execution_verdict: successful / mixed / weak / controversial / unknown,
- execution_reason,
- critic_response_note,
- audience_response_note,
- pitfalls_observed,
- notable_scenes_or_beats,
- source_refs / citation URLs where available,
- spoiler_level: none / mild / major,
- last reviewed date.

Important distinction: `confidence` answers “does this trope apply?” while `execution_verdict` answers “was this a good or notable execution?” Do not collapse those into one field.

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

### Execution Verdict Rubric

Execution verdicts are subjective unless constrained. Use this rubric:

- **Successful:** the trope is widely praised, structurally effective, iconic, or strongly supports the title’s appeal.
- **Mixed:** the trope works for some viewers but creates visible complaints, tonal issues, pacing issues, or split critic/audience response.
- **Weak:** the trope is present but thin, clichéd, underdeveloped, confusing, or commonly cited as a flaw.
- **Controversial:** the trope execution is intentionally provocative, ethically debated, politically/socially loaded, or polarizing.
- **Unknown:** not enough reviewed evidence yet.

Every non-unknown verdict needs an `execution_reason`. Critic/audience notes must distinguish between sourced review consensus and editorial interpretation. No fake precision, no pretending Rotten Tomatoes caused the trope to work. This is analysis, not astrology with charts.

### Spoiler Handling

Trope discovery can spoil movies by accident. The product must treat spoiler safety as a first-class UX rule, especially for twist, betrayal, secret identity, long-con reveal, unreliable narrator, death, and ending-type tropes.

Rules:

- Every trope-title mapping has `spoiler_level`: none / mild / major.
- Collapsed title cards are spoiler-safe by default.
- Major-spoiler explanations are hidden behind an explicit “show spoiler” action.
- Users can set a global spoiler mode: hide major spoilers / allow mild spoilers / show everything.
- Search results can show that a title matches a spoiler-sensitive trope without revealing the specific beat.
- Example: for a Long-Con Reveal title, collapsed card says “uses a late structural reversal” rather than naming the reveal.

If spoiler handling is sloppy, the product will train users not to trust it. Great way to kill a movie app. Don’t do that.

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

- Cross-title pattern: gives the audience admiration and pursuit tension at once.
- Execution lens: strongest examples make the adversary central without fully displacing the protagonist.
- Pitfall: villain can eclipse the protagonist.
- Corpus note: crowded in crime/thriller; less represented in sports, politics, workplace, and comedy.

### Query 2: Heist + Apprentice Surpasses Master

Expected results:

- likely sparse or partial matches,
- adjacent examples from heist betrayals and mentor-student crime films.

Analysis:

- Cross-title pattern: the heist becomes a test of mastery, not just a job.
- Execution lens: works best when the mentor/student relationship is emotionally legible before the reversal.
- Pitfall: can feel mechanically twisty if the emotional relationship is thin.
- Corpus note: likely sparse; treat as under-covered until mapped.

### Query 3: Underdog + Long Con

Expected results:

- sparse exact matches,
- adjacent examples from sports, gambling, and con films.

Analysis:

- Cross-title pattern: blends sincerity with deception.
- Execution lens: the reveal has to make the audience feel delighted, not conned by the movie itself.
- Pitfall: can betray the emotional contract of the underdog genre if handled cheaply.
- Corpus note: likely sparse; useful as a discovery path, not proof of market whitespace.

## User Flow

1. User lands on the app and sees the trope search interface.
2. User types "cool villain."
3. App suggests "Charismatic Adversary."
4. User selects it.
5. App shows strong examples and related tropes.
6. User adds "Cat-and-Mouse."
7. Results update to show exact and partial matches.
8. Title cards explain where the selected tropes appear and how central they are.
9. User opens a title card and sees execution verdict, review/audience notes, and watch notes.
10. User adds "Underdog."
11. App updates direct/partial/adjacent matches and corpus-coverage notes.
12. User saves the collection, shares the trope recipe, or opens a streaming/search link.

## Output Formats

### On-Screen Discovery

Concise sections:

- Best matching titles
- Trope match badges
- One-line “why this matches”
- Watch links / search links where available
- Spoiler-safe watch notes
- Optional expanded execution notes
- Audience/critic signal summary
- Corpus-coverage note
- Similar-title paths

### Shareable Collection

Share page or markdown-style copy:

- Selected tropes
- Saved titles
- Short “why each matches” notes
- Spoiler-safe watch notes
- Optional expanded analysis only if the user includes it

## Success Criteria

### MVP Success

Within first 2 weeks of private use:

- User can select 2-4 tropes and get useful examples.
- Top title cards explain where/how the tropes appear, not just that they appear.
- At least 30 core trope combinations have strong curated pattern analysis.
- At least 80% of top returned examples feel defensible to a film-literate user.
- At least 70% of reviewed title cards have useful execution notes, not generic filler.
- The app can identify sparse/undercovered combinations without pretending certainty.
- User can save/share a useful trope recipe or watch collection.

Evaluation loop:

- Evaluator for v0.1: Michael plus at least 3 outside testers before claiming validation: one casual movie fan, one heavy Letterboxd/film nerd type, and one creator/researcher.
- Test at least 25 representative queries across crime/thriller, comedy, romance, sci-fi/fantasy, horror, sports, and workplace stories.
- For each query, review the top 10 returned examples.
- "Defensible" rubric: the reviewer can name a specific scene, structural beat, or character function that justifies the trope assignment. "Vibes match" does not count. Adjacent/partial matches count as defensible only if the UI labeled them as such.
- Blind eval: at least one round where the reviewer judges outputs without knowing which were curated vs LLM-suggested. Target: ≥80% of curated outputs and ≥40 of 50 (any provenance) judged defensible.
- Track false positives, missing obvious examples, weak confidence notes, spoiler mistakes, and corpus-coverage claims that overstate the data.
- Any LLM-generated analysis used in a top result must be reviewed before it counts toward the 80% defensibility target.

### Product Success

Within 60 days:

- Users run multiple searches per session.
- Users add/remove trope chips to explore adjacent result sets.
- Users click into multiple title cards to read how the tropes are embedded.
- Users save/share collections or click watch/search links.
- Users report that the tool helps them discover movies or story patterns they would not have found through IMDb/Letterboxd/LLM chat.

## Monetization Options

### Free Tool

Free search over public trope examples, limited saved collections.

### Pro Tier

Potential paid features:

- unlimited saved collections,
- advanced filters by decade, genre, rating, popularity, execution verdict, spoiler level, and streaming availability,
- richer review/audience signal summaries,
- personalized trope taste profile,
- alerts when new titles match saved trope recipes,
- private notes,
- shared collections.

### Possible Affiliate / Partner Revenue

If the product helps users decide what to watch, monetization should not rely only on saved collections. Explore:

- streaming affiliate/referral links where available,
- JustWatch/Reelgood-style availability partnerships,
- paid placement is risky and should be avoided unless clearly labeled,
- newsletter or editorial sponsorship around trope collections.

### Creator / Research Tier Later

Higher-value later version, only if demand appears:

- custom trope taxonomy,
- project/script upload and trope extraction,
- competitive comp reports,
- exportable research packs.

## Risks

### Data Rights Risk

TVTropes and IMDb are tempting but not clean as default commercial dependencies. Use APIs/datasets according to their terms and make the first product valuable through curation, metadata enrichment, and original analysis.

### Hallucination Risk

LLM-generated trope mappings can be wrong or overconfident. Use confidence labels and keep high-value mappings manually reviewed.

### Novelty Risk

If the app only returns "movies with tropes," it becomes trivia. The wedge is the explanation layer: how the trope is embedded, why the execution worked or failed, what audiences/critics responded to, and what patterns emerge across multiple titles.

### Taste Risk

Trope analysis is subjective. The product should show confidence and reasoning rather than pretending there is one canonical answer.

### Overbuilding Risk

The first version should not require a complete film database. Start narrow, smart, and curated.

## Technical Shape

### Public vs Internal Decision Gate

This must be decided before finalizing the tech spec, because it changes the system in annoying-but-real ways:

**Internal/private prototype**
- fastest path,
- lower legal and moderation exposure,
- can use rougher admin tooling,
- better for validating the curation workflow and analysis quality.

**Public app**
- requires cleaner terms/privacy posture,
- stricter source attribution and data licensing review,
- auth, abuse controls, rate limits, analytics, and support paths,
- clearer positioning and pricing from day one.

Recommendation: **Phase 0 and early Phase 1 should be internal/private.** Go public only after the tool beats a good LLM prompt in blind tests and the data provenance model is clean enough to defend. Otherwise we burn time making a shiny public interface for an unproven corpus. Beautiful waste of effort, very on-brand for software, but still waste.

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
- category: plot_device / character_dynamic / romance_pattern / genre_convention / ending_type / tone_mood / moral_theme / setting / theme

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
- trope_embedding_note
- centrality (central / major / minor / arguable)
- execution_mode (played_straight / subverted / parodied / deconstructed / inverted / mixed)
- execution_verdict (successful / mixed / weak / controversial / unknown)
- execution_reason
- critic_response_note
- audience_response_note
- pitfalls_observed (JSON array)
- notable_scenes_or_beats (JSON array)
- source_refs (JSON array)
- spoiler_level (none / mild / major)
- reviewed_at

**combination_patterns**

Precomputed only for high-value curated combinations. Do not pretend every possible 2-5 trope combo can be hand-authored.

- trope_ids (JSON array, **stored in canonical sorted order** so {A,B} and {B,A} are the same row; enforce via a unique index on the sorted array or a derived `trope_ids_key` column)
- summary
- common_rewards
- common_failure_modes
- best_example_title_ids
- mixed_or_controversial_example_title_ids
- coverage_note
- corpus_version
- review_state (curated / auto_unreviewed)
- generated_at
- reviewed_at

**similar_title_edges**

Supports “more like this” paths without pretending similarity is magic.

- source_title_id
- target_title_id
- relation_type (shared_tropes / similar_tone / same_subgenre / curated)
- shared_trope_ids
- reason
- confidence
- source
- reviewed_at

**collections**

- id
- local_storage_key or user_id (depending on auth mode)
- name
- selected_trope_ids
- saved_title_ids
- notes
- created_at
- updated_at

**trope_versions**

Tracks taxonomy changes so renamed/merged tropes do not break old collections and mappings.

- trope_id
- version
- name
- aliases
- description
- change_type (created / renamed / merged / deprecated / split)
- supersedes_trope_ids
- changed_at
- changed_by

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

- Generate output for 25 trope-combination queries against the Phase 0 seed.
- Michael reviews outputs without seeing which were curated vs auto-generated.
- Add at least 3 outside film-literate testers before claiming validation: one casual movie fan, one heavy Letterboxd/film nerd type, and one creator/researcher.
- Pass bar: ≥80% of curated outputs and ≥40 of 50 example titles across all queries judged defensible per the §Success Criteria rubric.
- Discovery bar: testers can find something they want to watch in under 2 minutes for at least 60% of test queries.
- Analysis bar: expanded cards feel useful, not overwhelming, for at least 60% of opened cards.
- If the gate fails, the problem is the analysis quality, trope taxonomy, or card UX — iterate on those before building more UI.

### Phase 1: Interactive MVP

Build:

- trope search,
- multi-select,
- ranked title results,
- title cards with trope evidence and execution notes,
- combination pattern summary,
- filters for title type / genre / centrality / execution verdict / critic-audience split,
- adjacent suggestions and similar-title paths,
- save/share collections.

Phase 1 should expand toward the MVP data target: 100-200 tropes, 500-1,000 movies/limited series/select shows, 2,000-5,000 trope-title mappings, and 30 curated combination analyses.

### Phase 2: Better Data

Add:

- larger title library,
- ratings/popularity enrichment,
- user-submitted corrections,
- confidence filters,
- genre-specific analysis.

### Phase 3: Personalization, Sharing, And Optional Creator Mode

Add only after the discovery loop works:

- personalized trope taste profile,
- better watch availability,
- public/shareable collections,
- community-submitted corrections,
- creator mode as a secondary lane,
- project/script upload and trope extraction only if creator demand is real.

## Open Decisions

1. Should the first version be a public app or an internal/private research tool?
2. Should the tone be playful film-nerd explorer, serious analysis layer, or both with progressive disclosure?
3. Should the app show audience/critic scores, or avoid implying false precision?
4. Should user-generated trope mappings be accepted early?
5. Should the initial dataset be manually curated from personal taste, public lists, or a formal taxonomy?

**Resolved in v0.5:**
- Wedge user: entertainment-curious users / film nerds / creators researching story patterns. Writers are adjacent, not primary.
- TV scope: movies and limited series in MVP; ongoing TV only when culturally central.
- Default UI uses consumer-friendly corpus coverage labels; numeric rarity/freshness score deferred to Phase 2.
- Core promise: select tropes → see matching titles → understand embedding, execution, pitfalls, and response.

## Current Verdict

This is worth prototyping because the wedge is clear:

> Existing movie databases organize titles. This tool organizes story ingredients.

The MVP should not chase a complete IMDb replacement or pretend to be a screenwriting suite. It should prove that selecting multiple tropes and getting grounded title matches plus execution analysis feels immediately useful.

Start with a curated seed database, make the interface fast and tactile, and let the "trope chemistry" output be the reason people come back.

## Source Notes

- IMDb currently offers non-commercial datasets for personal/non-commercial use and a fuller official API through AWS/Data Exchange, so commercial use needs licensing review before relying on IMDb as a core data source.
- TMDB/OMDb can cover much of the metadata layer for MVP, but neither solves the main product problem: high-quality trope-to-title mapping.
