# Build prompts for the Today Dashboard

**The problem this solves.** A dashboard template is only useful once it shows your own day. These prompts have Claude fill it from your files, or bring its look to a system you already run.

Two prompts. Prompt A builds the dashboard from your own files. Prompt B brings its look and its best features to a system you already run. Paste either one whole into Claude Code (or Claude with access to your notes folder), with `dashboard/template.html` from this repo in the folder or attached.

Change the lines in `<angle brackets>` first.

---

## Prompt A. Build my Today dashboard

```
Read this whole message before you act. Then build. Do not write a plan for me to approve, and do not stop between steps unless you need a login, a key, or a yes from me.

## Goal
One page for my day that I can open on my phone and my laptop. It shows my High 5, my quick hits, my to-dos grouped by lane, the emails I need to answer with drafts in my voice, what I am waiting on, my calendar, and a place to capture thoughts through the day. It has Talk to Claude so I can say "that's done, move this, draft that" and the page changes.

## Start from the template
dashboard/template.html is the page. Use its layout, its lanes, its Talk to Claude tools and its change records as they are. Replace only the JSON inside <script id="data"> with my real day. Keep the Summit and Brewhouse skins. Set "skin" to <summit or brew>. Remove "example": true.

## Where my day lives
- My notes folder: <path, for example ~/Documents/Notes>
- Today's plan: <path to today.md>. If it does not exist, run the start-my-day routine in this repo first.
- High 5: the top priorities in today.md. Five at most. If today.md has a Top 3, use those and ask me once for two more.
- Quick hits: open tasks under 15 minutes.
- Lanes: <my lanes, for example Client A, Client B, Sales, Admin, Home>. Put every other open task in its lane. If a task fits no lane, put it in Other.
- Calendar: today's events from <my calendar connector or the Calendar section of today.md>.
- Inbox: from <my Gmail connector>, the last 24 hours. Only real people writing to me who need an answer. Skip newsletters, receipts, calendar mail and automated alerts. Bucket "now" when it blocks someone or has a deadline today, "today" for the rest. For each one write a one-line ask, keep the original text, and draft a reply in my voice. Learn my voice from 20 of my sent emails first and save it to <notes>/voice.md so the next run is faster.
- Waiting on: threads where I sent the last message 3 or more business days ago with no answer, plus anything today.md lists as waiting.
- Draft rules: start from <notes>/draft-rules.md if it exists. Otherwise start with two rules from my sent mail.
- Direction: one sentence from today.md on what today is for.
- Owner: <my first name>. Timezone: <for example America/Denver>.

## Publish
Publish the page as a private Claude artifact with capabilities db, sample and dictation, so changes sync, Talk to Claude works, and the mic works. On later days, republish to the same link. Never make a second artifact. Do not pass capabilities again on a republish.

## Write-back
My changes on the page save to the artifact's store under days/<date> as a list of change records (types tick, slot, add, move, steer, mail, draft, rate, rule, unrule, capture). When I say "pull my changes", and at the start of every morning run before the page is rebuilt:
1. Read days/<date> for yesterday and today.
2. Write each record into today.md (ticks as [x], new tasks in the right section, captures under Brain Dump with their time, comments under a Comments heading).
3. Append new draft rules to draft-rules.md and edited drafts to <notes>/voice-edits.md, so the next drafts sound more like me.
4. Keep a list of record ids you already applied so a second run changes nothing.

## Rules
- Never send email. The page has no send tool, and you do not send either. You may create Gmail drafts if I ask.
- Never invent a meeting, a person or a task. If a field is empty, leave it empty.
- No personal email in the inbox lane unless I say so.
- Check it yourself before you tell me it works. Open the page, tick one High 5, and confirm the change shows in the store.

When done, give me the link and three lines: what it pulled, what it skipped, and what you need from me.
```

---

## Prompt B. Put this look on what I already run

Use this when you already have a daily system, an inbox command center, or your own HTML page, and you want it to look and work like the Today Dashboard. The point is to borrow the look and the features that earn their keep, not to replace what works.

```
Read this whole message before you act.

I already run a daily system in this folder: <describe it in one line, for example "today.md plus an inbox command center page that drafts replies">. My files are the record and my page is a view of them. Keep that.

dashboard/template.html is a reference, not a replacement. Do not paste it over my page and do not change my data files to match its JSON. Study it, then bring its look and its best features to my page, built on my data.

## Step 1. Map, then build
Read my page, my build script and my data files. Write a short map in <folder>/DASHBOARD-UPGRADE.md: each feature below, where my data for it already lives, and what is missing. Then build without waiting for me. Stop only for a login, a key, or a yes on anything that sends.

## Step 2. Bring over the look
- A hero picture that fills as my top priorities get done. Use the template's Summit (mountain ridge) or Brewhouse (brew tank that pours a pint at five of five) skin, or make one that fits me: <idea, or "pick for me">.
- The stat strip under the hero: priorities done, quick hits, replies to send (red when some are waiting too long), open tasks, captures.
- The type, spacing, cards and light and dark themes from the template's token block. Keep my colors if I have a brand. Phone first, two columns on a laptop.

## Step 3. Bring over the features that fit
Add each one that fits my data. Skip any that does not, and say why in the map.
- High 5: no more than five top priorities, with Block time and a Comment (done, wrong, stale, not today, other) that tomorrow's plan reads.
- Quick hits and to-dos grouped by lane, with "To High 5" to promote.
- Inbox cards: sender, age, the ask in one line, the original email folded, an editable draft, Copy, Replied, Later, Skip.
- A red "still waiting on you" strip for replies past <hours> hours.
- Draft feedback: Good draft and Off on each card, plus a Teach box that saves a rule with Undo. Every draft follows the rules.
- When a priority is ticked and someone is waiting on it, offer to draft a done note.
- Waiting on others, with a one-tap nudge draft.
- Capture: timestamped thoughts through the day, tagged, with Make task.
- Talk to Claude with page tools (tick, add, move, block time, comment, capture, write draft, set email status, teach rule). Copy the tool list and the page-state block from the template. No send tool.

## Step 4. Keep my rules
- Anything I already gate (sending, deleting, a person or topic I never draft for) stays gated. Nothing sends without my click.
- My page's existing buttons keep working the way they do now.
- Changes made on the page are written back to my files the way my system already does it. If it has no write-back, save change records like the template does and add one "pull my changes" step.

When done, show me the page, the map, and the three features you think I will use most.
```

---

## Tips

- Run Prompt A once by hand. When it looks right, schedule it for every weekday morning in Claude Code or Cowork, so the page is fresh when you sit down.
- Start with the inbox lane off if your email connector is not set up. Add it later with one line in the prompt.
- Keep the High 5 at five. The picture on top only works because the number is small.

---

Free and open source under the MIT License. Questions? Email andy@remixsystems.co · [remixsystems.co](https://remixsystems.co)
