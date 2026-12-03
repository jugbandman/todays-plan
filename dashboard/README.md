# Today Dashboard

**The problem this solves.** Your plan lives in a text file, your email lives in another app, and your stray thoughts live nowhere. By noon you have lost track of which five things mattered.

One page for your day. It turns the `today.md` this repo already builds into something you can tick, sort and talk to from your phone or your desk. Copy it as is, hand it to Claude with the build prompt, or borrow the look for a system you already run.

## What it holds

| Lane | What it does |
|---|---|
| **High 5** | The five things that make today a win. Tick them off, block time, comment on why one is wrong or stale. The picture on top fills as you go |
| **Quick hits** | Small tasks under 15 minutes, so they stop nagging you |
| **By lane** | Everything else, grouped by where it lives (a client, a project, home). Promote any item to the High 5 |
| **Inbox** | Emails that need you, sorted Reply now and Reply today. Read the original, edit the draft, copy it, mark it replied, later or skipped. A red strip flags anything waiting past your limit |
| **Draft rules** | Rate a draft Good or Off, and teach rules ("sign with first name only"). Claude follows them on every draft, with Undo on each |
| **Waiting on** | What others owe you, with a one-tap nudge draft |
| **Capture** | Thoughts as they come, timestamped. Tag them Thought, Idea, Task or Follow up. Make any one a task |
| **Talk to Claude** | Say what is done, what moved, what to draft. Claude changes the page with tools (tick, add, move, block time, capture, write a draft, teach a rule). It cannot send email |
| **Calendar** | Today's meetings with a live Now line and a Next up strip |

Two looks ship in the same file. **Summit** draws your High 5 as a mountain ridge, each peak flags when done. **Brewhouse** is a 5 BBL brite tank that fills one fifth per High 5, and at five of five the valve opens and pours a 16 oz pint. Switch between them at the top of the page.

## Three ways to use it

**1. Try it in two minutes.** Open `template.html` in a browser. It runs on the example day built into the file. Ticks and edits stay in that browser.

**2. Make it yours with Claude.** Open [BUILD-PROMPT.md](BUILD-PROMPT.md), copy Prompt A into Claude Code (or Claude with file access), and point it at your notes folder. Claude fills the page from your `today.md`, your inbox and your calendar, and publishes it as a private Claude artifact so Talk to Claude, voice and saving all work.

**3. Already have a system.** Use Prompt B. It tells Claude to study this page and bring its look and best features to what you already run, keeping your files and your rules. It never pastes this page over yours.

## How saving works

The page never edits your files on its own. Every tick, edit and capture is a small change record.

- **Opened in Claude** (a published artifact), changes save to the artifact's store and follow you across phone and desktop. Your morning run, or a "pull my changes" ask in Claude Code, reads them and writes them into `today.md`.
- **Opened in a plain browser**, changes stay in that browser. The bar at the bottom offers **Copy changes**, a Markdown block you paste into Claude next to your `today.md` with "apply these".

Changes are saved under `days/<date>`, so yesterday's never land in today's file.

## The data block

Everything the page shows lives in one JSON block near the end of `template.html`, inside `<script id="data">`. Swap that block and the page is yours. Dates can be `"auto"` (today) and times can be relative (`"-3h"`, `"-90m"`, `"-2d"`), which keeps the example fresh.

```json
{
  "owner": "Sam",
  "date": "auto",
  "skin": "summit",
  "staleHours": 4,
  "direction": "One sentence on what today is for.",
  "highFive": [{"id": "f1", "text": "...", "lane": "Client work", "time": "09:30", "notify": "Priya Shah", "done": false}],
  "quick": [{"id": "q1", "text": "..."}],
  "lanes": [{"name": "Client work", "color": "#3B6FA0", "items": [{"id": "l1", "text": "..."}]}],
  "inbox": [{"id": "m1", "bucket": "now", "from": "...", "org": "...", "subject": "...", "received": "-6h", "ask": "...", "original": "...", "draft": "..."}],
  "waiting": [{"id": "w1", "who": "...", "what": "...", "since": "-3d"}],
  "calendar": [{"start": "09:30", "end": "11:00", "text": "Focus, ..."}],
  "rules": ["Short. Three sentences or fewer."],
  "captures": [{"at": "-90m", "kind": "idea", "text": "..."}]
}
```

| Field | Notes |
|---|---|
| `time` on a High 5 | Already on the calendar. Leave it off and the card offers Block time |
| `notify` on a High 5 | When ticked, the card offers "Draft a done note to <name>" |
| `bucket` on an email | `now` or `today` |
| `staleHours` | How long an open email waits before the red strip calls it out |
| `skin` | `summit` or `brew`, the starting look |
| `timezone` | Optional IANA name such as `America/Denver`. Defaults to the viewer's |
| `example` | `true` shows an Example data tag. Remove it for your real day |

## Change records

Each change is one object in a list. Your write-back step reads these.

| `type` | Fields | Means |
|---|---|---|
| `tick` | `target`, `done` | Task done or undone |
| `slot` | `target`, `time` | Time blocked for a High 5 |
| `add` | `where` (five, quick, lane), `lane`, `text` | New task |
| `move` | `target`, `where`, `lane` | Promoted or demoted |
| `steer` | `target`, `reason`, `text` | Your comment on a task (done, wrong, stale, not-today, other) |
| `mail` | `target`, `status` | replied, later, skipped or open |
| `draft` | `target`, `text` | Your edited draft. Feeds voice learning |
| `rate` | `target`, `value` | good or off |
| `rule` / `unrule` | `text` / `target` | Draft rule added or removed |
| `capture` | `kind`, `text` | A thought from the day |

Every record carries `id`, `at` (ISO time) and a short `label`.

## Make your own skin

A skin is two things in the file.

1. A token block, `:root[data-skin="yours"]`, plus its dark twin. Colors and the display font.
2. A draw function that turns the High 5 into a picture. `drawSummit` and `drawBrew` are the patterns. Draw once, then update levels and classes so transitions play.

Ideas that fit the same five-step fill: a coffee pot that brews, a progress trail with five campsites, a hockey scoreboard that lights five goals, a playlist that adds a track per win.

## Files

| File | What |
|---|---|
| `template.html` | The page. One file, no build step |
| `BUILD-PROMPT.md` | Prompt A builds it from your files. Prompt B brings the look to a system you already run |

Talk to Claude, voice dictation and synced saving need the page opened in Claude (claude.ai or the Claude app). Everything else works in any browser.

## License

MIT, see [LICENSE](../LICENSE).

---

Free and open source under the MIT License. Questions? Email andy@remixsystems.co · [remixsystems.co](https://remixsystems.co)
