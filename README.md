# /ai-briefing

A Claude Code slash command that generates a comprehensive weekly AI intelligence report.

Runs 25+ parallel web searches across newsletters, beat reporting, trending repos, maker communities, and cultural research — then writes it up in The Economist's editorial style and outputs a self-contained interactive HTML file.

## What you get

- **The Intelligence Report** — The 5-8 most consequential AI stories of the week, grouped by theme, with real analysis. Each story is collapsible — headline visible, full analysis one click away.
- **The Feed** — What blew up on the timeline: viral moments, GitHub repos, product launches, drama, geopolitics.
- **The Reaction Layer** — Bulls vs bears vs spicy takes for each top story, sourced from Reddit and Twitter.
- **Personal Research** — Three sections covering the interesting stuff that isn't front-page news:
  - *Arts, Culture & History* — AI decoding dead languages, restoring manuscripts, changing film and music
  - *Wacky Hackers* — Real things real people built and shipped, sourced from 5 communities (Vibe Coders, r/LocalLLaMA, Edge AI Makers, Build Club, LabLab.ai)
  - *Big Brain* — Deep intellectual discourse, surprising model observations, philosophical implications
- **Briefing Memory** — Tracks every story across sessions. Skips repeats, flags follow-ups, and notices when entities keep recurring.
- **Why This Matters** (optional) — If you have a CLAUDE.md or user profile, it connects each story to your specific projects and interests.

Output: a single interactive HTML file saved to `~/Downloads/AI-BRIEFING-[DATE].html`.

## Install

Copy the command file into your Claude Code commands directory:

```bash
# Create the directory if it doesn't exist
mkdir -p ~/.claude/commands

# Copy the file
cp ai-briefing.md ~/.claude/commands/ai-briefing.md
```

Or as a one-liner using curl:

```bash
mkdir -p ~/.claude/commands && curl -o ~/.claude/commands/ai-briefing.md https://raw.githubusercontent.com/claytonroche/ai-briefing/main/ai-briefing.md
```

## Use

In any Claude Code session:

```
/ai-briefing
```

Takes a few minutes to run all the searches and write the report.

## Personalisation

The command checks for user context (CLAUDE.md, memory files) and will tailor a "Why This Matters" section to your projects if it finds anything. If not, it writes the report straight. No configuration needed.

## Briefing Memory

After each run, the command saves a JSON file at `~/Downloads/AI-BRIEFING-MEMORY.json` tracking:
- Every story headline, tags, and entities mentioned
- Source URLs for each story
- Entity mention counts across briefings

On subsequent runs, the memory is used to skip stories already covered, flag follow-ups with continuity markers, and surface "recurring characters" (entities appearing 3+ times).

## Customisation

It's a markdown file — edit it however you want:

- **Add search queries**: Drop new WebSearch lines into Step 1 for topics you care about (crypto, biotech, whatever)
- **Add communities**: Add more sub-communities to the Wacky Hackers section
- **Change the style**: Swap "The Economist" for any editorial voice
- **Change the output path**: Edit Step 6
- **Add newsletters**: Add more WebFetch URLs to the newsletter section
- **Remove sections**: Don't want Personal Research? Delete Step 4.5 and the related searches

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (the CLI tool from Anthropic)
- A Claude plan that supports web search (Pro, Team, or Enterprise)

## Sample output

The HTML output includes:
- Collapsible story sections (headline visible, analysis on click)
- Stat grid with key weekly numbers
- Colour-tagged trending items (VIRAL, LAUNCH, GITHUB, DRAMA, MONEY, TOOL, GEO)
- Reaction cards with bulls/bears/spicy/vibe format
- Community-labelled Wacky Hacker items with distinct colours per community
- Continuity markers (FOLLOW-UP badges) linking to previously covered stories
- Full source attribution with grouped links

## License

MIT
