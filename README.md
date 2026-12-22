# Social Content Scan

Leila Leung's two Claude Code skills that do the research before you post: a weekly competitor scan on TikTok, Instagram and Threads, and a search check for each new content idea.

Most small accounts post, wait, and guess. This turns "what's working in my niche?" into a weekly habit that ends in something you can use: a tactic, where it fits, and hooks for your next post.

## What's inside

```
.
├── .claude/skills/
│   ├── competitor-content-scan/   # Weekly: study 2 to 4 accounts, find the formula, bank 1 to 2 tactics
│   │   └── references/platforms.md
│   └── search-demand-scan/        # Per post: is anyone searching for this, and what's the gap?
├── templates/
│   ├── scan-setup.md              # Your niche, goal, gap, seed accounts, rotation
│   ├── scan-report.md             # Format of each weekly scan
│   ├── tactic-bank.md             # Where tactics live: NEW → SCHEDULED → IN USE
│   └── weekly-scheduled-task-prompt.md
└── examples/
    └── 2026-01-05-tiktok-scan.md  # Fictional example of a finished scan
```

## How it works

**Competitor content scan (weekly)**
1. Reads your `scan-setup.md`: niche, goal, the gap you're trying to close, and your seed accounts.
2. Picks 2 to 4 accounts you haven't studied in the last 4 weeks.
3. Opens each one live in the browser and records the top posts: views, the on-screen hook in the first second, caption, format.
4. Finds the patterns that show up across accounts.
5. Adds the 1 or 2 tactics that fit you to your tactic bank, with why it fits and where it slots.
6. Drafts 3 to 5 hooks for your next post.

**Search demand scan (per post)**
1. Drafts 3 to 4 ways people would search for your topic.
2. Searches each live on Instagram, Threads and TikTok and reads what ranks.
3. Drops phrasings that pull up a different topic, and parks the ones where only big accounts rank.
4. Finds what the top 3 results all miss, so your hook has an angle.
5. Lists the keywords that must be spoken, in the first caption line, and in the Threads post.

## Rules built in

- **Real data only.** Numbers come from the page on the day. Nothing from memory. Anything unclear is marked `[CHECK]`.
- **Learn the pattern, don't copy the line.** Every tactic has a "Do NOT copy" field.
- **Compare against each account's own baseline.** A post at 10x its usual views is the signal.
- **Unattended runs never post.** The weekly task saves files and waits for your review.

## Quick start

1. Copy `.claude/skills/` and `templates/` into your workspace (or open Claude Code in this folder).
2. Copy `templates/scan-setup.md` to `scan-setup.md` and fill it in.
3. Ask Claude: "run a competitor scan". Review the scan file and the tactic bank.
4. Before your next post, ask: "search scan for [topic]".
5. To make it weekly, create a scheduled task with the prompt in `templates/weekly-scheduled-task-prompt.md`.

The skills use Claude's built-in browser to read pages, because TikTok and Threads often block headless browsers.

## Who it's for

Small businesses, solo creators and indie musicians who post on short-video and text platforms and want each week's content to start from evidence, not guesses. No coding needed: everything is plain markdown.

## License

MIT. Use it, change it, sell it. Just keep the [LICENSE](LICENSE) file, with my name, in your copy.

## Credit

Created by **Leila Leung**, a Business Analyst who builds AI workflows for SMEs in Hong Kong and Taiwan. I run the same scans for my own content every week.

[GitHub](https://github.com/chilinngselect) · [LinkedIn](https://www.linkedin.com/in/leila-leung/)
