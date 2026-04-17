# CLAUDE.md — LLM Wiki Schema
## Closed Loop Small Farm Research

> This file is the operating manual for this wiki. Read it at the start of every session before doing anything else.

---

## Project Mission

Research and plan a **closed loop small farm** in **Australia** (Queensland preferred). The ideal system integrates:
- Fish ponds (food + nutrient cycling)
- Ducks (pest control + eggs + nutrients into pond)
- Plants / food forest (food + duck/fish feed + shade)
- Water harvesting systems (self-sufficient water supply)
- Chickens / rabbits (eggs, meat, manure)

The goal is a fully self-sustaining property on a small acreage (1–5 acres), ideally low-cost to establish, that produces food with minimal ongoing inputs — a true **closed loop** where outputs from each element feed inputs to another.

**Location focus:** Queensland, Australia. Affordable rural land. Off-grid capable. Sub-tropical to tropical climate.

---

## Directory Structure

```
Closed Loop Small Farm/         ← vault root
├── CLAUDE.md                   ← this file (schema + tracker)
├── Introduction.md             ← immutable project brief
├── raw/                        ← IMMUTABLE source transcripts (do not edit these)
│   └── *.md                    ← YouTube transcript clippings (Obsidian Web Clipper format)
└── wiki/                       ← Claude-owned knowledge base (you write and maintain this)
    ├── index.md                ← content catalog (update on every ingest)
    ├── log.md                  ← append-only activity log
    ├── overview.md             ← master synthesis + evolving thesis
    ├── sources/                ← one summary page per ingested raw source
    ├── land/                   ← land buying, locations, assessment
    ├── water/                  ← water harvesting, ponds, passive systems
    ├── animals/                ← per-animal system pages
    ├── plants/                 ← food forests, feed plants, protein plants
    ├── farm-design/            ← layouts, closed-loop integration, permaculture
    └── economics/              ← income, costs, profitability
```

**Rules:**
- `raw/` is **read-only**. Never modify any file inside it.
- `wiki/` is **Claude-owned**. Create, update, and link pages freely.
- `wiki/index.md` and `wiki/log.md` must be updated on **every ingest**.

---

## Page Format — Wiki Pages

All pages in `wiki/` (except `index.md` and `log.md`) should use this YAML frontmatter:

```yaml
---
title: "Page Title"
tags: [category, subtopic]
sources: ["[[../raw/Source File Name]]"]
last_updated: YYYY-MM-DD
---
```

**Body structure:**
1. **Summary** — 2–4 sentence overview of what this page covers
2. **Key Findings** — bullet points of the most important facts, numbers, methods
3. **Connections** — `[[wikilinks]]` to related pages in `wiki/`
4. **Contradictions / Tensions** — where sources disagree or qualify each other
5. **Open Questions** — gaps, things to research further
6. **Sources** — list of raw sources that contributed to this page

Use `[[wikilinks]]` for all internal references (Obsidian resolves these).
Use `[[../raw/Filename]]` to reference a raw source from a wiki page.

---

## Source Summary Pages — wiki/sources/

For every ingested raw source, create a page at `wiki/sources/<slug>.md`. Format:

```yaml
---
title: "Original Video Title"
tags: [source-summary, category]
raw_file: "[[../../raw/Exact Filename]]"
source_url: "https://..."
author: "Channel Name"
published: YYYY-MM-DD
ingested: YYYY-MM-DD
topics: [water, animals, farm-design, etc.]
---
```

Body:
- **Key Takeaways** — 5–10 bullet points extracting the most useful information
- **Relevance to Closed Loop Farm** — how does this apply to the project mission?
- **Specific Data / Numbers** — any concrete figures, quantities, costs, measurements
- **Cross-references** — which wiki pages were updated based on this source

---

## Workflows

### Ingest a Source

1. Read the raw file in `raw/`
2. Create a source summary page at `wiki/sources/<slug>.md`
3. Identify which wiki category pages are touched (typically 2–4)
4. Update or create each category page:
   - Add new findings under Key Findings
   - Update Connections with new `[[wikilinks]]`
   - Note any Contradictions with existing content
5. Update `wiki/index.md` — add the source summary and any new category pages
6. Update `wiki/overview.md` if the source changes the overall thesis
7. Append an entry to `wiki/log.md`:
   ```
   ## [YYYY-MM-DD] ingest | Source Title
   - Summary page: [[sources/slug]]
   - Pages updated: [[page1]], [[page2]]
   - Key new insight: one sentence
   ```
8. Mark the source as `[x]` in the **Ingestion Tracker** below

### Query the Wiki

1. Read `wiki/index.md` to find relevant pages
2. Read the relevant pages
3. Synthesize an answer with `[[citations]]`
4. If the answer is a valuable synthesis, file it as a new wiki page (e.g., `wiki/farm-design/integration-analysis.md`)
5. Update index.md and log.md if a new page was created

### Lint the Wiki

Periodically check for:
- Pages with no inbound links (orphans) — add links or consolidate
- Claims in one page contradicted by another — flag in Contradictions section
- Concepts mentioned but lacking their own page — create stubs
- Sources in tracker marked `[x]` but not appearing in index.md
- Open Questions that now have answers from newer sources

---

## Obsidian Conventions

- Internal links: `[[page-name]]` or `[[folder/page-name]]`
- Raw source refs: `[[../raw/Exact Filename]]` (from a wiki page)
- Tags: use lowercase hyphenated tags in YAML frontmatter
- Attachments: stored under `.obsidian/` (do not touch)

---

## Log Entry Format

Each entry in `wiki/log.md` must start with:
```
## [YYYY-MM-DD] action | description
```
Where `action` is one of: `ingest`, `query`, `lint`, `create`, `update`.

This makes entries grep-parseable:
```bash
grep "^## \[" wiki/log.md | tail -10
```

---

## Ingestion Tracker

Status: **47 / 47 ingested** ✅ COMPLETE as of 2026-04-19.

To continue ingestion in a new session: read this file, check the tracker below, and process the next unchecked source following the Ingest workflow above.

### Priority 1 — Core Closed Loop (pond + animal + water integration)
- [x] `FREE Protein for 10 Years The Backyard Pond System.md` (2026-04-17)
- [x] `This Backyard Pond Quietly Produces Food for Years.md` (2026-04-17)
- [x] `7 Ways this Farm Harvests FREE Water.md` (2026-04-17)
- [x] `How a 18 Acre Garden Feeds a Family of 6 ALL YEAR!.md` (2026-04-17)
- [x] `Man grows ALL of his food on 750m2.md` (2026-04-17)

### Priority 2 — Farm Design & Layout
- [x] `1 Acre Homestead FREE Food All Year With This Layout.md` (2026-04-17)
- [x] `1 Acre, 5 Animals, $25K Profit - Here's the Math.md` (2026-04-17)
- [x] `How Much Land Do You Need To Be Self-Sustaining?.md` (2026-04-18)
- [x] `I Built a Food Forest For My Chickens (That Regrows Itself).md` (2026-04-18)
- [x] `The "Lost" Farming Manual That Replaces the Grocery Store.md` (2026-04-18)
- [x] `5 Reasons 2026 Is THE Time To Start An Off Grid Homestead.md` (2026-04-18)

### Priority 3 — Water Systems
- [ ] `7 Ways this Farm Harvests FREE Water.md` ← also in P1
- [x] `FREE water forever.  LEGALLY!!!!.md` (2026-04-18)
- [x] `The Complete Guide to Water Independence.md` (2026-04-18)
- [x] `Desert Fog Nets Catch 10,000 Liters Of Water Daily.md` (2026-04-18)
- [x] `How I Extract 150,000 Liters of Pure Water from Bone-Dry Air (Using Just Rocks).md` (2026-04-18, duplicate cluster)
- [x] `How I Turn Dry Air Into 150,000 Liters of Water Using Only Rocks.md` (2026-04-18, duplicate cluster)
- [x] `Construct a $12 Passive Water Trap — The 2,000-Year-Old Desert Mystery.md` (2026-04-18)
- [x] `Infinite Water for $12 — The Forgotten Engineering Trick.md` (2026-04-18, duplicate cluster)
- [x] `Infinite Water for $12 — The Forgotten Engineering Trick 1.md` (2026-04-18, duplicate cluster)
- [x] `My Grandpa's Free Off Grid Water Method (Still Working After 70 Years).md` (2026-04-18)
- [x] `This $12 Setup Pulls Drinking Water Out of Thin Air.md` (2026-04-18, duplicate cluster)
- [x] `This FREE Amish Water Trick Replaces Tanks Forever. Why Hide It?.md` (2026-04-18)
- [x] `Turn $12 Into a Self-Sustaining Garden The Lost Art of Capillary Watering.md` (2026-04-18)
- [x] `The Amish Have Never Bought Water. The $12 System They've Used for 200 Years.md` (2026-04-19)

### Priority 4 — Animals
- [x] `How We Raise and Store a Year's Supply of Chicken for a Family of 6 (start to finish).md` (2026-04-19)
- [x] `6 Free Plants That Replace Chicken Feed and Grow Forever (Why did They Hide It?!).md` (2026-04-19)
- [x] `Why 50 Hens Generate More Income Than Many Businesses.md` (2026-04-19)
- [x] `Homesteading Why Rabbits Are BETTER Than Chickens!.md` (2026-04-19)
- [x] `He Makes $82,000Day Selling Honey!.md` (2026-04-19)
- [x] `Grow Unlimited Protein in A Bucket In 48 Hours! Why The USDA Wants This Plant Gone?.md` (2026-04-19)
- [x] `FREE Protein for 10 Years The Backyard Pond System.md` ← also P1
- [x] `Why Smart Farmers Are Planting Trees Instead of Corn.md` (2026-04-19)

### Priority 5 — Land Buying in Australia
- [x] `10 Most Affordable Places to Buy Land in Australia in 2026.md` (2026-04-19)
- [x] `10 Most Affordable Places to Buy Land in Australia in 2026 1.md` (2026-04-19)
- [x] `10 Dirt-Cheap Rural Properties in Queensland With A LOT OF LAND  Hidden Gems For Sale Right Now!.md` (2026-04-19)
- [x] `10 Queensland Towns Where Home Prices Are So Low... You'll Think It's a Scam.md` (2026-04-19)
- [x] `12 Australian Towns Offering Money and Land to New Residents.md` (2026-04-19)
- [x] `5 Australian Towns With Dirt-Cheap Land in 2026 (Still Available).md` (2026-04-19)
- [x] `7 Australian Beach Towns Where You Can Retire on $1,000 a Month (Nobody Talks About These).md` (2026-04-19)
- [x] `I Found 10 DIRT-CHEAP Queensland Properties With LAND… Here's What Nobody Tells You..md` (2026-04-19)
- [x] `Don't Get BLINDSIDED By The Cost of Buying Land.md` (2026-04-19)
- [x] `6 Mistakes to AVOID when Buying Raw Land {for a HOMESTEAD}.md` (2026-04-19)
- [x] `How To Spot BAD LAND In 60 Seconds.md` (2026-04-19)
- [x] `How to BUY LAND without being RICH  Real Farmer's Simple Advice that Worked!.md` (2026-04-19)
- [x] `One Way Poor People Can Buy Land With No Money.md` (2026-04-19)
- [x] `Buy Raw Land & Live in an RV for Cheap? Here's What No One Tells You.md` (2026-04-19)

### Priority 6 — Economics & Income
- [x] `1 Acre, 5 Animals, $25K Profit - Here's the Math.md` (2026-04-17, also P2)
- [x] `He Makes $82,000Day Selling Honey!.md` (2026-04-19, also P4)
- [x] `Why 50 Hens Generate More Income Than Many Businesses.md` (2026-04-19, also P4)
- [x] `The EPIC Failure of Vertical Farms - What Happened?.md` (2026-04-19)
- [x] `How America's Farms Became Inferior To Europe's.md` (2026-04-19)

---

## Session Startup Checklist

At the start of every session involving this wiki:

1. Read this file (`CLAUDE.md`) fully
2. Read `wiki/log.md` (last 10 entries) to understand recent activity
3. Read `wiki/index.md` to orient to current wiki state
4. If user says "continue ingestion": find the first unchecked `[ ]` item in the tracker above and begin there
5. If user asks a question: run the Query workflow
6. If user says "lint": run the Lint workflow

---

*Schema version: 1.0 — 2026-04-17*
