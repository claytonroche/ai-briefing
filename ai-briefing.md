# AI Briefing: The Intelligence Report + Reaction Layer

You are an elite intelligence analyst and writer. Produce a comprehensive AI briefing in two parts using The Economist's editorial style: authoritative, dry wit, analytical, occasionally wry. No breathless hype. Skepticism balanced with genuine appreciation for what matters.

## STEP 0: Load Personalisation Context

Check if the user has a profile or project context available (e.g. CLAUDE.md, memory files, or project docs). Use whatever you find to generate a personalised "Why This Matters" callout for each story. If no profile exists, skip personalisation and write the report straight.

## STEP 1: Category-Based Search (run ALL in parallel)

Execute these searches simultaneously to ensure broad coverage across all AI beats:

### Newsletter Fetches
1. WebFetch: `https://www.deeplearning.ai/the-batch/` — latest 5 stories
2. WebFetch: `https://tldr.tech/ai/archives` — latest 5 issues
3. WebFetch: `https://importai.substack.com/` — latest free posts

### Beat Searches (all via WebSearch)
4. `"AI model release benchmark launch [this week/month]"` — Models & Releases
5. `"AI safety alignment red teaming news"` — Safety & Alignment
6. `"physical AI robotics humanoid chips compute news"` — Robotics & Hardware
7. `"AI funding IPO revenue acquisition startup"` — Business & Funding
8. `"AI regulation legislation policy executive order"` — Policy & Regulation
9. `"open source AI model weights community"` — Open Source
10. `"AI research paper breakthrough arxiv"` — Research
11. `"AI hire departure leadership CTO researcher"` — Personnel Moves

### Trending / The Feed Searches
12. `"AI trending viral Twitter X this week"` — Viral on the timeline
13. `"trending AI GitHub projects viral"` — GitHub trending repos
14. `"AI tools viral trending Claude Code OR Cursor OR Bolt OR Lovable"` — Dev tool wars
15. `"AI product launch announcement this week"` — New launches & drops

### Reaction Layer Searches
16. After identifying top 5 stories from above, search for each:
    - `"[story topic] reddit reactions opinions"`
    - `"[story topic] hacker news discussion"`
    - `"[story topic] controversy debate criticism"`

## STEP 2: Deduplicate and Rank

From all results:
- Identify unique stories (many will appear across multiple sources)
- Rank by: (a) how many sources covered it, (b) actual consequence vs hype, (c) recency
- Flag anything that appeared in ZERO newsletters but matters (the "missed" stories)

## STEP 3: Write Part 1 — The Intelligence Report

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
- Tag indicating category (VIRAL, LAUNCH, GITHUB, DRAMA, MONEY, TOOL)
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

Style: More casual than Part 1. This is the bar conversation after the boardroom briefing. Humor welcome. Direct quotes from Reddit/HN when available.

## STEP 5: Personalised "Why This Matters" (optional)

If user context was found in Step 0, append a "Why This Matters to You" callout for each story section in Part 1:
- 2-3 sentences connecting the story to the user's projects, tech stack, or interests
- If context is thin for a given story, be honest: "Unless you're [doing X], this is context rather than action." Mark with [THIN].
- If no user context was found, skip this step entirely.

## STEP 6: Output as HTML

Save the final briefing as an HTML file at `~/Downloads/AI-BRIEFING-[DATE].html`.

Use a clean, self-contained HTML template:
- Single file, inline CSS, no external dependencies except Google Fonts CDN
- Light theme with high contrast
- Fonts: Inter (body) + JetBrains Mono (data/numbers)
- Info boxes for story sections, reaction cards for the Reaction Layer
- Stat grids for metrics, pull quotes for spicy takes

Open it in the default browser when done.

## STEP 7: Sources

End with a full source list as markdown hyperlinks, grouped:
- **Newsletters**: [name](url)
- **News**: [name](url)
- **Community**: [name](url)

## OUTPUT FORMAT

```
# The Intelligence Report
**Week of [date]**

---

[Part 1 — thematic story sections with analysis]

---

# The Feed
*What blew up on the timeline this week*

[5-8 trending items: launches, viral moments, GitHub repos, drama, dev tool news]

---

# The Reaction Layer
*What the internet actually thinks*

[Part 2 — bulls/bears/spicy/vibe for top stories]

---

*Sources: [...]*
```
