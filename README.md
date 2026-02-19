# /ai-briefing

A Claude Code slash command that generates a comprehensive weekly AI intelligence report.

Runs 15+ parallel web searches across newsletters, beat reporting, trending repos, and community reactions — then writes it up in The Economist's editorial style and outputs a self-contained HTML file.

## What you get

- **The Intelligence Report** — The 5-8 most consequential AI stories of the week, grouped by theme, with real analysis
- **The Feed** — What blew up on the timeline: viral moments, GitHub repos, product launches, drama
- **The Reaction Layer** — Bulls vs bears vs spicy takes for each top story, sourced from Reddit and Hacker News
- **Why This Matters** (optional) — If you have a CLAUDE.md or user profile, it connects each story to your specific projects and interests

Output: a single HTML file saved to `~/Downloads/AI-BRIEFING-[DATE].html`.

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

That's it. Takes a few minutes to run all the searches and write the report.

## Personalisation

The command checks for user context (CLAUDE.md, memory files) and will tailor a "Why This Matters" section to your projects if it finds anything. If not, it just writes the report straight. No configuration needed.

## Customisation

It's a markdown file — edit it however you want:

- **Add search queries**: Drop new WebSearch lines into Step 1 for topics you care about (crypto, biotech, whatever)
- **Change the style**: Swap "The Economist" for any editorial voice
- **Change the output path**: Edit Step 6
- **Add newsletters**: Add more WebFetch URLs to the newsletter section
- **Remove sections**: Don't want The Feed? Delete Step 3.5

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (the CLI tool from Anthropic)
- A Claude plan that supports web search (Pro, Team, or Enterprise)

## Sample output

The HTML output includes:
- Thematic story sections with analysis
- Colour-tagged trending items (VIRAL, LAUNCH, GITHUB, DRAMA, MONEY, TOOL)
- Reaction cards with bulls/bears/spicy/vibe format
- Full source attribution with links

## License

MIT
