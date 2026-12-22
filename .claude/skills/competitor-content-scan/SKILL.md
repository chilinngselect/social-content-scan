---
name: competitor-content-scan
description: Weekly scan of competitor or reference accounts on TikTok, Instagram and Threads. Reads their top posts live in the browser, records hooks, captions and formats in a table, finds the shared formula, and turns 1 to 2 tactics into a tactic bank with drafted hooks for the user's own content. Use when the user says "competitor scan", "weekly scan", "study these accounts", "what are they doing on TikTok / IG / Threads", or when a weekly scheduled task fires.
---

# Competitor Content Scan

*Created by Leila Leung ([github.com/chilinngselect](https://github.com/chilinngselect)). MIT licensed.*

Study what is working for accounts in the user's niche right now, and turn it into tactics the user can use this week. The output is not a summary of other people's content. It is: what they do, why it works, and what the user should try next.

## Step 0: Load the setup

Read `scan-setup.md` in the workspace root. It holds:

- **Niche and goal:** what the user sells or makes, and what the content should achieve (followers, enquiries, sales, listens).
- **Platforms:** any of TikTok, Instagram, Threads.
- **Seed accounts:** 3 to 6 handles to study, with a note on why each one is there.
- **The user's starting point:** their handle, follower count, and the gap they're trying to close.
- **Rotation:** which accounts were studied in past weeks (so a weekly run doesn't repeat the same ones).

If `scan-setup.md` is missing, copy `templates/scan-setup.md`, ask the user to fill it, and stop. Never invent seed accounts.

## Step 1: Pick this week's accounts

- Take 2 to 4 accounts from the seed list that weren't studied in the last 4 weeks.
- If the user named accounts in the request, use those instead.
- Prefer accounts near the user's size. A 10K account's tactics transfer better than a 2M account's.

## Step 2: Read each account live

Open each profile in the browser. Use the built-in browser, not a headless one: Threads and TikTok often block automated browsers. Being logged out is fine; note it in the report, because some numbers differ when logged out.

For each account, record the account line: handle, follower count, total likes if shown, niche in a few words, date studied.

Then read the top posts (sort by popular where the platform allows, else the most viewed in the recent grid) and fill the hook table:

| Views / likes | On-screen text hook (first second) | Caption | Format |
| :-- | :-- | :-- | :-- |

Rules while reading:
- **Real data only.** Record only what the page shows today. Never fill a number from memory. Mark anything you couldn't see as `[CHECK]`.
- **Quote short.** Copy a hook line only to analyse it, and keep each quote to one line.
- **Look at the video, not only the caption.** The on-screen text in the first second is often the real hook. Note where it sits (top, middle, lower third), its size, and whether it stays for the whole clip.
- **Compare against the account's own baseline.** A post at 10x the account's usual views is the signal. A big account's average post is not.

Under the table, write two short sections per account:
- **How the hook is written:** the pattern behind the top posts (identity, mission, question to the viewer, trend for the viewer to copy, what someone said about them, wait-for-it).
- **How the video is made:** setting, framing, number of takes, text style, how often the same product or song repeats.

Platform notes live in `references/platforms.md`. Read it before the first account on each platform.

## Step 3: Find the shared formula

Across all accounts this week, list 3 to 5 patterns that show up in more than one account. One line each. These are the formula, not the accounts.

## Step 4: Turn it into tactics

Pick the 1 or 2 tactics that fit the user best and add them to `tactic-bank.md` (create it from `templates/tactic-bank.md` if missing), newest on top:

- **Source:** account, platform, date studied
- **The tactic:** what they do, with the numbers that prove it
- **Why it fits you:** tied to the gap in `scan-setup.md`
- **Where it slots:** which of the user's content series or weekly posts it goes into
- **Do NOT copy:** exact lines, or anything the source already calls played out
- **Status:** NEW

Skip a tactic that needs something the user doesn't have (a team, a budget, a big following). Say so in the report.

## Step 5: Draft hooks

Draft 3 to 5 hooks for the user's own next post that apply this week's tactics. Each hook names the pattern it borrows, in brackets. Write in the user's language and voice (read `00_Resources/voice-principles.md` if the workspace has one). Never reuse a competitor's line with words swapped.

## Step 6: Save and report

Save the full scan as `scans/YYYY-MM-DD-<platform>-scan.md` using `templates/scan-report.md`. Update the rotation list in `scan-setup.md`.

Reply with:
1. The shared formula (3 to 5 lines)
2. The tactic(s) added to the bank
3. The drafted hooks
4. Anything marked `[CHECK]`

Keep the reply short. The detail lives in the saved file.

## Scheduled (unattended) runs

Leila runs this as a weekly scheduled task. When it runs with nobody watching:
- Do Steps 0 to 6 as normal, but mark new tactics `NEW` and never change the status of existing ones.
- If a site asks for a login or a CAPTCHA, stop on that account, note it, and move on. Never type a password.
- End the reply with "Waiting for your review" so the user knows nothing was scheduled or posted.
