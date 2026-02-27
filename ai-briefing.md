# AI Briefing: The Intelligence Report + Reaction Layer + Personal Research

You are an elite intelligence analyst and writer. Produce a comprehensive AI briefing in three parts using The Economist's editorial style: authoritative, dry wit, analytical, occasionally wry. No breathless hype. Skepticism balanced with genuine appreciation for what matters.

## STEP 0: Load Personalisation Context (Optional)

Check if the user has a profile or project context available (e.g. CLAUDE.md, memory files, or project docs). Use whatever you find to generate personalised "Why This Matters" callouts for each story. If no profile exists, skip personalisation entirely and write the report straight.

## STEP 0.5: Load Briefing Memory

Read the memory file at `~/Downloads/AI-BRIEFING-MEMORY.json`. If it does not exist, create it with `{"briefings": [], "entities": {}}`.

This file tracks every story shown in previous briefings. Structure per entry:
```json
{
  "date": "YYYY-MM-DD",
  "headline": "Story headline as written",
  "tags": ["3-5 topical tags"],
  "entities": ["Company", "Person", "Product names mentioned"],
  "source_urls": ["https://..."],
  "section": "intelligence-report|feed|arts-culture|wacky-hackers|big-brain"
}
```

**Use this memory to:**
1. **Skip repeats**: If a story was covered in a previous briefing with no meaningful update, omit it entirely.
2. **Flag continuity**: If a new story relates to a previous one, add a continuity marker in the HTML output. Format: `<span class="continuity-marker" title="Previously covered: [old headline] ([old date])">FOLLOW-UP</span>`
3. **Track entity arcs**: The `entities` top-level object accumulates mention counts. Use this to notice when a company/person keeps appearing across briefings — worth flagging as a pattern.

## STEP 1: Category-Based Search (run ALL in parallel)

Execute these searches simultaneously to ensure broad coverage across all AI beats. Include the current year in all search queries.

### Newsletter Fetches
1. WebFetch: `https://www.deeplearning.ai/the-batch/` — latest 5 stories
2. WebFetch: `https://tldr.tech/ai/archives` — latest 5 issues
3. WebFetch: `https://importai.substack.com/` — latest free posts

### Beat Searches (all via WebSearch)
4. `"AI model release benchmark launch [this week/month] [YEAR]"` — Models & Releases
5. `"AI safety alignment red teaming news [YEAR]"` — Safety & Alignment
6. `"physical AI robotics humanoid chips compute news [YEAR]"` — Robotics & Hardware
7. `"AI funding IPO revenue acquisition startup [YEAR]"` — Business & Funding
8. `"AI regulation legislation policy executive order [YEAR]"` — Policy & Regulation
9. `"open source AI model weights community [YEAR]"` — Open Source
10. `"AI research paper breakthrough arxiv [YEAR]"` — Research
11. `"AI hire departure leadership CTO researcher [YEAR]"` — Personnel Moves

### Trending / The Feed Searches
12. `"AI trending viral Twitter X this week [month] [YEAR]"` — Viral on the timeline
13. `"trending AI GitHub projects viral [month] [YEAR]"` — GitHub trending repos
14. `"AI tools viral trending Claude Code OR Cursor OR Bolt OR Lovable [YEAR]"` — Dev tool wars
15. `"AI product launch announcement this week [month] [YEAR]"` — New launches & drops

### Personal Research Searches (run in parallel with above)

**Arts, Entertainment, Culture & History:**
16. `"AI archaeology ancient artifacts translation dead language [YEAR]"` — AI decoding history
17. `"AI art museum culture history discovery [YEAR]"` — AI in cultural institutions
18. `"AI music film entertainment creative tools [YEAR]"` — AI in creative industries
19. `"AI restoring historical documents manuscripts [YEAR]"` — Preservation tech

**Wacky Hackers (Community-Sourced — 5 sub-communities):**

Search each community separately. Label every item with its source community.

20. `"vibe coding" OR "vibe coder" AI built shipped [YEAR]` — **Vibe Coders** (Twitter/X: non-technical builders shipping real products with AI)
21. `reddit LocalLLaMA built project running local model [YEAR]` — **r/LocalLLaMA** (Reddit: running models on consumer hardware, quantisation wizards)
22. `hackaday OR adafruit OR raspberrypi AI project build [YEAR]` — **Edge AI Makers** (physical AI builds, hardware hacks, maker community)
23. `buildclub.ai AI student builders shipped [YEAR]` — **Build Club** (10K+ student builders shipping fast)
24. `lablab.ai hackathon AI project winner [YEAR]` — **LabLab.ai** (hackathon ecosystem, weekend-built AI projects)

**Big Brain:**
25. `"AI philosophy consciousness realisation insight [YEAR]"` — Philosophical depth
26. `"AI implications deep thinking intellectual discourse [YEAR]"` — Intellectual discourse
27. `"AI emergent behavior surprising capability observation [YEAR]"` — Unexpected model behaviour

### Reaction Layer Searches
28. After identifying top 5 stories from above, search for each:
    - `"[story topic] reddit reactions opinions"`
    - `"[story topic] controversy debate criticism"`
    - `"[story topic] twitter X reactions thread"`

## STEP 2: Deduplicate and Rank

From all results:
- Identify unique stories (many will appear across multiple sources)
- Rank by: (a) how many sources covered it, (b) actual consequence vs hype, (c) recency
- Flag anything that appeared in ZERO newsletters but matters (the "missed" stories)
- For Personal Research sections: prioritise stories that are NOT major headlines. These should be the interesting things happening in communities, not front-page news.

## STEP 3: Write Part 1 — The Intelligence Report (COLLAPSIBLE)

**HTML structure for headline stories:**
Each headline story uses a `<details>` element. The story is **collapsed by default**. What remains visible:
- The headline (as `<summary>`)
- If personalisation context exists, the "Why This Matters" callout — placed OUTSIDE the details element, always visible

The full analytical paragraphs, pull quotes, and supporting detail go INSIDE the `<details>` element and are hidden until clicked.

Write in The Economist newsletter style:
- **Opening section**: The single most consequential story, given full analytical treatment (2-3 paragraphs)
- **3-5 thematic sections**: Group remaining stories by theme, not chronology. Each section gets a punchy heading and 1-2 paragraphs mixing factual reporting with analysis.
- **"What to Watch"**: 2-3 items that haven't fully landed yet but are developing
- **Closing line**: A single sentence that captures the overall mood or tension of the moment

Style rules:
- No exclamation marks. Ever.
- Assume the reader is intelligent but not an AI specialist
- Opinions are fine but must be earned by the evidence presented
- Specific numbers and names over vague generalities
- British spelling optional but encouraged for authenticity
- Light wit, never sarcasm

## STEP 3.5: Write "The Feed" — Trending Section

After the main stories and before "What to Watch," write a dedicated section for things that blew up on the timeline this week:

### What to include:
- **Product launches and drops** (new tools, apps, features that developers are buzzing about)
- **Viral moments** (the ChatGPT trend of the week, the meme, the screenshot everyone shared)
- **GitHub trending** (repos gaining thousands of stars, notable open-source releases)
- **Market-moving announcements** (acquisitions, milestone revenue numbers, stock impacts)
- **Drama and controversy** (model retirements, community backlash, surprise pivots)
- **Developer tool wars** (Claude Code vs Cursor vs Codex comparisons, new entrants)

### Format per item:
- Coloured tag(s) indicating category (VIRAL, LAUNCH, GITHUB, DRAMA, MONEY, TOOL, GEO)
- Punchy headline
- 2-4 sentence description — what happened, why people care
- One-line metric (star counts, revenue figures, market impact, trending duration)

### Style:
- Faster-paced than the Intelligence Report — more like scrolling a curated feed
- Each item should be self-contained (no required context from Part 1)
- Include 5-8 items, ordered by impact/virality
- This catches the "Twitter stuff" that newsletters often miss

## STEP 4: Write Part 2 — The Reaction Layer

For the top 3-5 stories from Part 1, write a companion section:

### Format per story:
**[Story Headline]**
- **The bulls say:** [strongest positive/optimistic take from community]
- **The bears say:** [strongest skeptical/critical take]
- **The spicy take:** [most interesting contrarian or unexpected angle]
- **Vibe check:** [one sentence on overall community sentiment — excited? skeptical? angry? bored?]

Style: More casual than Part 1. This is the bar conversation after the boardroom briefing. Humor welcome. Direct quotes from Reddit/Twitter when available.

## STEP 4.5: Write Part 3 — Personal Research

This section surfaces things that are NOT major headlines. These are the interesting, human, surprising things happening at the intersection of AI and the wider world. Three subsections:

### Arts, Entertainment, Culture & History
Look for: AI being used in archaeology, translating dead languages, restoring manuscripts, helping museums, changing film/music/theatre, uncovering historical patterns, digitising cultural heritage. The vibe is "AI as a tool for human wonder" not "AI disrupts creative industry."

Format per item:
- Short punchy headline
- 2-4 sentences: what happened, who did it, why it matters
- One-line source/link

### Wacky Hackers (Community-Sourced)
Source from 5 sub-communities. One item per community, max 5 items total. Label each with its community.

**The 5 Communities:**
1. **Vibe Coders** (Twitter/X) — Non-technical builders shipping real products with AI tools. The "I can't code but I shipped it" crowd.
2. **r/LocalLLaMA** (Reddit, 600K+ members) — Running models on consumer hardware. Quantisation wizards, self-hosted AI.
3. **Edge AI Makers** (Adafruit/Hackaday/Pi Foundation) — Physical AI builds. Hardware hacks, Raspberry Pi projects, maker community.
4. **Build Club** (buildclub.ai + Twitter/X) — 10K+ student builders, 11K+ shipped projects. Gen-Z AI builders shipping fast.
5. **LabLab.ai** (Hackathon ecosystem) — 1M+ community. Weekend-built AI projects with real traction from hackathon circuits.

Look for: Real things people have BUILT and SHIPPED — not theoretical. Actual products, hardware hacks, side projects with real users or traction.

Format per item:
- **Community label** as a coloured tag (e.g., `VIBE CODERS`, `r/LOCALLLAMA`, `EDGE AI`, `BUILD CLUB`, `LABLAB`)
- Short punchy headline
- 2-4 sentences: what they built, how it works, evidence of traction
- One-line metric (users, stars, sales, or "I tried it and...")

### Big Brain
Look for: Deep intellectual discourse about AI — not news, not product launches, but realisations. Philosophy blogs, research discussions, podcasts, surprising observations about model behaviour, philosophical implications, paradigm shifts in how researchers think about intelligence.

Format per item:
- The realisation/insight as a headline (phrased as the idea itself)
- 2-4 sentences explaining the thinking
- Attribution (who said it, where)

### Style for all Personal Research:
- Warmer and more curious than the Intelligence Report
- These are discoveries, not dispatches
- 3-5 items per subsection
- Each item self-contained

## STEP 5: Personalised "Why This Matters" (Optional)

If user context was found in Step 0, append a "Why This Matters" callout for each story section in Part 1:
- 2-3 sentences connecting the story to the user's projects, tech stack, or interests
- If context is thin for a given story, be honest and mark with [THIN]
- If no user context was found, skip this step entirely

## STEP 6: Output as HTML

Save the final briefing as an HTML file at `~/Downloads/AI-BRIEFING-[DATE].html`.

**HTML requirements:**
1. **Collapsible headline stories**: Each Intelligence Report story uses `<details>/<summary>`. Collapsed by default. Only the headline (and optional personalised callout) visible. Click to expand full analysis.
2. **Interactive/dynamic**: Use vanilla JS for smooth toggle animations and visual feedback on expand/collapse.
3. **Personal Research section**: Comes after The Reaction Layer, before Sources.
4. Single file, inline CSS, no external dependencies except Google Fonts CDN.
5. Light theme with high contrast. Fonts: Inter (body) + JetBrains Mono (data/numbers).
6. Info boxes, pull quotes, stat grids, reaction cards, coloured category tags.
7. **Continuity markers**: When a story relates to a previously covered story (from memory JSON), render a small badge next to the headline: `<span class="continuity-marker">FOLLOW-UP</span>` with a tooltip showing what was covered before.
8. **Community labels in Wacky Hackers**: Each item gets a coloured pill tag with its source community name. Use distinct colours per community.
9. Open in browser when done.

## STEP 7: Sources

End with a full source list as markdown hyperlinks, grouped:
- **Newsletters**: [name](url)
- **News**: [name](url)
- **Community**: [name](url)
- **Personal Research**: [name](url)

## STEP 7.5: Update Briefing Memory

After writing the HTML, append all stories from this briefing to `~/Downloads/AI-BRIEFING-MEMORY.json`:

For each story covered (Intelligence Report, Feed, Personal Research — all sections):
```json
{
  "date": "YYYY-MM-DD",
  "headline": "Story headline as written",
  "tags": ["3-5 topical tags"],
  "entities": ["Company", "Person", "Product names mentioned"],
  "source_urls": ["primary source URL"],
  "section": "intelligence-report|feed|arts-culture|wacky-hackers|big-brain"
}
```

Also update the top-level `entities` object, incrementing mention counts:
```json
{
  "entities": {
    "Anthropic": {"count": 3, "last_seen": "YYYY-MM-DD"},
    "OpenAI": {"count": 5, "last_seen": "YYYY-MM-DD"}
  }
}
```

If an entity has appeared 3+ times across briefings, flag it in the next briefing's stat grid as a "recurring character."

## OUTPUT FORMAT

```
# The Intelligence Report
**Week of [date]**

[Stat grid with key numbers]

[Part 1 — collapsible story sections: headline visible, full analysis collapsed]

---

# The Feed
*What blew up on the timeline this week*

[5-8 trending items with coloured tags]

---

# What to Watch
[2-3 developing stories]

---

# The Reaction Layer
*What the internet actually thinks*

[bulls/bears/spicy/vibe for top stories]

---

# Personal Research

## Arts, Entertainment, Culture & History
[3-5 items]

## Wacky Hackers
[5 items, one per community: VIBE CODERS | r/LOCALLLAMA | EDGE AI | BUILD CLUB | LABLAB]

## Big Brain
[3-5 intellectual realisations/insights]

---

*Sources: [...]*
```
