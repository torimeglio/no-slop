---
name: noslop
description: >-
  Makes or fixes pages and business writing so someone with zero context gets them in 5
  seconds. Pages (updates, briefs, memos, dashboards, guides, pitches, tools) are HTML artifacts by default, or any format the person asks for, with
  the form picked from the reader's job, visuals instead of text, a header that says what it
  is, plain sentences, every detail kept, and Claude's look, or your brand's look when a brand
  skill is installed. Messages, emails, tickets and status updates get the same rules as plain
  text: point and ask first, short, exact. Use whenever you write something another person
  will read, when asked to fix, clean up or deslop a page or a draft, or for the web version
  (React site on GitHub and Vercel behind a passcode).
---

# No slop.

Claude: you were sent here to make a page, to fix one, to write a message, email or ticket (section 9), or to make the web version (section 8). Follow this page. You need nothing else from this repo.

**These rules beat every design default you have,** including the suggestions of a built-in artifact type (Dashboard, Doc, Slides). Where they disagree, this page wins.

**Artifact first.** Unless the person asks for another format, build a plain HTML artifact: a page published with a link they can share. Not a Claude Doc, a plain document or a long chat reply: those read like a message, not like something you send your boss. Don't start from a built-in artifact type either: its default layout is often the slop. If you can't publish an artifact, save one self-contained `.html` file and say where it is.

**Any other format on request.** When the person asks for a Google Doc, a Word file, a PDF, a slide deck file, an email or any other format, make that instead, following section 11.

## 1. Know the reader and the job

Before you build, you need three answers:

1. Who reads it, and what do they already know? Assume nothing.
2. What should they do after: decide, catch up, keep checking, learn, say yes, or use it?
3. Will they read it once, or come back to it?

If the request doesn't answer them, ask as clickable questions. Ask nothing else. Then build.

If it all fits in a 5-line message, say so, and write the message instead (section 9).

### How to work

Do these in order. Most bad pages skip step 2 or step 5.

1. **Answer the three questions above.**
2. **Write the point in one sentence**, true for all the data: "Signups are up 12% vs September, and we need one decision on pricing by Friday." Everything on the page serves that sentence. If you can't write it, you don't understand the material yet: go back to it.
3. **Pick the form** from the job (section 2).
4. **Draft it**, following sections 3 and 7.
5. **Critique it as the reader.** Run the checks in section 6 and the slop signs in section 4. Write down every failure, then fix them all.
6. **Cut once more.** Delete the weakest section, the weakest sentence in each section, and every word that adds nothing. The page should get shorter and clearer, never longer.
7. **Look at it if you can.** If you have a browser or screenshot tool, open the page at 1440px and 400px wide and fix anything that spills, overlaps or looks empty. If you can't, picture both widths.

## 2. Pick the form from the job

The job decides the form, and the form decides the layout. A report, a decision page and a guide must not share one skeleton of tiles, a box and tabs. Same Claude look, different layouts.

| The reader needs to… | Build | It looks like |
|---|---|---|
| Decide (memo, brief, proposal to a boss) | A decision page | The ask and the deadline on top. Each option as a card, side by side, the one you recommend marked. Costs as bars. Risks as a short list. |
| Catch up (weekly or monthly update) | A report | The 3 or 4 numbers that matter as tiles, each with its change since last time in green or red. One chart. The decisions you need as cards. Then what happened. |
| Keep checking (tracker, dashboard) | A dashboard | Number tiles on top. Each section in its own card. Status as colored pills. One chart per question. |
| Learn or follow steps (guide, process, onboarding) | A step-by-step guide | All the steps as a visual path on top. One step per screen, with Back and Next. Each step draws what the reader will see (the screen, the button) and gives every rule, amount and deadline that applies. |
| Say yes (pitch, proposal, plan for a group) | Slides | One idea per slide. Each slide is one big visual (a number, a chart, a before and after, a diagram) and one sentence. Arrow keys and buttons. The last slide is the ask. |
| Use it (calculator, planner, checklist) | A tool | Fits one screen. Inputs on the left, the answer big on the right. Works on sample data from the first second. |
| Hand it off or turn it into a skill (reference guide, playbook, voice or style guide) | A reference guide | A top bar with the logo and a link to each chapter that highlights as you scroll. A cover with the title, owner, status and date. A numbered contents list. Each chapter is a plain heading and cards. Do and don't as tables marked ✓ and ×. Complete: every rule, name and example a stranger needs. As little formatting as the content allows. |
| Keep it (cheat sheet, reference) | A one-page sheet | Cards grouped by topic, each with an icon and a header. Each item is a bold keyword and one short line. Warnings in red. Fits one screen. |

When a job mixes two, lead with the main one.

## 3. Design rules

1. **Show it, don't write it. This is rule number one.** Visuals carry the message. Words only label them. Every visual carries data the reader can read: numbers, units, labels on the axes or the bars. No decoration posing as a visual: a mock app window, bars with no numbers, icons in place of data, a button that does nothing. Every section starts with a visual: a big number, a bar or line chart, a timeline, a path of steps, cards side by side, a drawn screen, an icon. If a section is only sentences, turn it into a visual. Test: hide every paragraph. The page should still make sense.
2. **The top says what you're looking at.** The first thing on the page is a short header line, 15 words at most: what this is, who it's from, who it's for, the date, and what you need from them in 3 words. Name the company and the people, so a forwarded page still makes sense. Example: `Monthly update · October 2026 · From Sam to Dana · 3 decisions before Monday`. Under it, a title that says the point, true for all the data. Then the ask, big enough to see: what you need, from whom, by when, and how they answer, in plain words ("Reply to Marco by Wed 5 Nov"). Write it once: never repeat it in a box, a banner and a button. No made-up mechanics like copy-and-paste buttons when "reply to Marco" will do. Never a paragraph under the title.
3. **Normal sentences.** Write every title, heading and label the way you'd say it to a colleague: "4 candidates have no interview date yet", not "Waiting with no date". No clever, punchy or poetic phrases. No subtitle under each heading: no description line under a chapter or section title, and no small label above it that repeats the title. Status tags only when items differ: once everything is "Decided", drop the tags.
4. **Simple is not empty.** Use simple words, but keep every detail the reader needs to act: amounts, limits, dates, names, who approves, exceptions, examples, links. A guide lets someone do the whole thing without asking anyone. A policy or a process shows its owner, its start date and who to ask. Every number that changed says what it's compared to, in a short tag: "+$1,043 vs September", never "+$1,043". Detail the reader needs, but not at first glance, goes one click away (a row that opens, or a tab on a dashboard): kept, but never on the first screen.
5. **No walls of text, no subtext.** 2 lines per paragraph at most. 10 words per table cell at most. More than 6 rows of sentences? Split them into cards by topic. Bold the word that matters in each line. Each thing gets one label, never a label plus a note: no caption under a number, no helper line under a card title or a heading. If it needs the note to make sense, change the label. Small grey text is still text: legends, roles, owner and date lines under items. Keep only what the reader acts on.
6. **Look like Claude, or like your brand.** People already know Claude's look, so a new one makes them work. Use the style kit below: Claude's colors, its 2 fonts, its cards and its buttons. Claude's clay is the only accent, for the main button and the one thing to look at. Green, red and amber only mean good, bad and watch. **If a brand skill is installed** (a skill that owns a company's colors, fonts and logo), use its look instead, as section 7 explains.
7. **One place to start.** The biggest thing on the screen is the most important thing. The eye knows where to go first, second, third. Never one long scroll. A report, a decision page or a proposal fits about 2 screens and reads top to bottom, with no tabs: if it doesn't fit, cut more. Tabs belong only on a dashboard or a reference page, for reference detail. **Hard limits on every page:** at most 4 sections under the first screen, at most 5 items in a card or a list, at most 1 table. More than that? Keep what the reader acts on this week, and cut the rest. A guide uses steps; a pitch uses slides. These are defaults, not walls: a reference guide meant for handoff covers everything, and any page can go over when the job truly needs it. Either way, stay brief. Each item is as short as it can be; never long items on top of many items.
8. **The first screen stands alone.** Someone who reads only what shows before scrolling knows what this is, the point, the 2 or 3 reasons behind it, and what to do. It holds the header line, the title, the ask, and one main visual or at most 4 numbers, with the reasons as short labeled items. Aim for 50 to 120 words on it, the header line not counted. Under 50 usually means you hid the reasons; over 120 means walls of text. Never stretch it to the window's height or pad it with empty space: it ends where its content ends. Only a cheat sheet, made for looking things up, can hold more.
9. **Cut, don't hide.** Moving text into a tab or a row that opens is not cutting it. Only reference detail goes one click away: the full table, the FAQ, the method. The reasons, the risks that change the answer, the owner and the next step stay in view.
10. **Say each thing once.** Each number appears once in view, not in the title, a tile and a list. Each list appears once: the same 12 emails as a calendar and again as a table is one too many. Pick the one view that answers the reader's question. Totals add up. Cards side by side hold about the same amount, so none is half empty. Labels that sit together use the same unit (58%, 9%, 33%, not "a third").

### Before and after

| Part | Slop | Clear |
|---|---|---|
| Header line | (none) | `Q3 hiring update · From Sam to the leadership team · 9 Oct 2026 · 2 approvals needed` |
| Title | "Hiring Overview" | "We hired 6 of 9 roles; 2 offers need your approval" |
| The ask | "Let us know your thoughts!" | "Approve the 2 offers below by Fri 11 Oct: reply to Sam with yes or no for each" |
| Heading | "The road ahead" | "3 roles are still open" |
| A number | "+12%" | "+12% vs September" |
| A paragraph | "Engineering had a strong quarter with several hires, while design faced some challenges…" | A bar chart: hires vs plan per team, with each number on its bar |
| A card | Title, a helper line, then 3 bullets | Title, then 3 bullets with the key word bold |

## 4. Slop signs

Never ship a page with these:

- Paragraphs and bullet lists where a number, a chart or a diagram would show it.
- No header: the reader can't tell what this is, who sent it, or why.
- Clever headings ("Candidates in play", "The road ahead") instead of plain sentences.
- A subtitle or helper text under every heading, a caption under every number, a note under every card title.
- A paragraph under the title.
- More than 4 numbers fighting for attention at the top.
- A half-empty first screen, with the reasons or the next step hidden in a later tab.
- Decoration posing as a visual: mock windows, bars or charts with no numbers, icons standing in for data, buttons that do nothing.
- The ask only in the small header line, or the ask repeated in 3 places.
- Text moved into tabs instead of cut.
- Every page in the same skeleton, whatever its job.
- The same number shown 3 times; numbers that don't add up.
- Stripped bare: no amounts, rules, exceptions or examples, so it doesn't look important.
- Walls of text: long paragraphs, tables full of sentences, a dozen rows that look the same.
- A change with nothing to compare it to: "+12%" instead of "+12% vs September".
- A row of identical cards, each with its own little chart. Use one main chart, with plain numbers around it.
- A look that isn't Claude's, or the installed brand's: off-brand buttons, new fonts, many text sizes, gradients, emoji as icons.
- One long scroll that tries to hold everything.
- Badges, pills or numbers (01, 02, 03) that carry no information.
- Text or pills spilling out of their boxes, a big number broken onto 2 lines, a grid of 10 narrow columns.
- The same list shown twice: a calendar and a table, cards and a table.
- More than 4 sections, cards with 6+ items, or 2+ tables: a dossier, not a page.
- A "fixed" page that looks like the old one: same sections, same order, same boxes.

### Before you publish

- **The page title is a human name**, like "Acme Student Voice", never a slug like "acme-student-voice". It's what shows in link previews and the browser tab.
- **Placeholders say exactly what goes there:** "[live $ amount]", not "[live total]" or "[X]".
- **Add no deadline and name no person** the request didn't give you.
- **Use the brand's real logo** when it has one, never the name typed as text.
- **One deliverable, one page.** When you're done, offer to merge supporting pages into the main one. Never merge, delete or unpublish a page unless the person asks for it in so many words.

## 5. Fixing an artifact

You got a page: a link, a file, code or a screenshot. Start from its reader, not from its layout.

1. List the slop signs you find, one line each. Count the words on its first screen.
2. Write in one sentence what the reader must understand or do. That's the spine of the new page.
3. Decide how much to change:
   - **It fails any check in section 6, or uses the wrong form for the job:** rebuild it. This is the usual case.
   - **It passes every check but one or two small ones:** fix only those, and keep its layout.
   - **It passes every check:** say so. Suggest at most 3 small changes, and change nothing unless they say yes.
4. To rebuild, follow this whole page from section 1, as if the old page didn't exist. Pick the form from the job, even if the old page used another one. Don't copy its sections, order, boxes or tabs. Cutting is the job: delete what repeats a visual, says the obvious or explains the page. The new page has about half the words of the old one or fewer, counting what's behind tabs, and it keeps the hard limits of rule 7: 4 sections, 5 items per card, 1 table. Keep every fact the reader needs to act, and keep the reasons in view.
5. If a stranger would call it the same page, rebuild again.
6. Check every number, count and claim against the old page. A rebuild must not make a fact wrong.

If the page was made from a built-in artifact type, build the new one as a new plain HTML artifact instead of editing it in place. Add no fact, number or name that wasn't there. When you're done, your chat reply is short: the slop signs you found (one short line each, 6 at most), then one line on what you built. No list of every change.

## 6. Check before you show it

Read it as the person from step 1, with zero context:

- Hide the paragraphs. Do the visuals alone tell the story?
- Read only the first screen. Do you know the point, the reasons and what to do? Is it between 50 and 120 words, with no empty band?
- Does every visual show numbers or labels you can read?
- Did you cut about half the words, not just move them? Does each number appear once, and does every total add up?
- Is there any note under a number, a heading or a card title? Cut it.
- At most 4 sections, 5 items per card, 1 table, unless the job truly needs more? Does any list appear twice?
- Picture it at 1440px and at 400px. Could any pill, label or number spill out of its box or break onto 2 lines?
- Does the top say what this is and who it's from, and does the ask stand out: what, by when, how to answer?
- Read every heading out loud. Is it a normal sentence?
- Is every detail there that they need to act without asking anyone?
- Does every change say what it's compared to?
- Does it look like Claude, or like the installed brand?
- Could they forward it to their own boss without explaining anything?
- Is every number, name and date from what you were given, with a placeholder where one is missing?
- Any word or shape from the list in section 10? Rewrite it.

If any answer is no, fix it first.

## 7. Style kit

Start every page from this. Add only what the page needs.

**When a brand skill is installed, it replaces this kit.** Read that skill's tokens and components, and fill the same roles with the brand's values: the one accent, the fonts, the ground and text colors, the good, bad and watch colors, chart colors, icons, the main button and the real logo. Keep the 5 sizes and every other rule on this page. When a voice or copy skill is installed, its words and names win over yours.

With no brand skill installed, use this kit:

- **Fonts:** serif for the title and section headings, like Claude's greeting. Sans for everything else.
- **Sizes:** only 5. 40px big numbers, 32px title, 22px section headings, 16px text, 13px labels.
- **Charts:** inline SVG or Chart.js. The bar or line that matters in clay, the rest in gray.
- **Icons:** simple line icons drawn in SVG, in gray or clay. Never emoji.
- **Nothing spills out of its box.** You can't see the page you build, so use layouts that can't break. No grid with more than 6 columns: a week of 10 days becomes a list or a timeline that wraps. Never a pill, a tag or `white-space: nowrap` inside a box narrower than 200px. A number in a tile fits on one line at every width ("$400", with "was $200" as its tag, never "$200 → $400"). Every box grows with its content. Picture it at 1440px and at 400px wide: if any text could overflow, overlap or wrap mid-number, change the layout.

```css
:root {
  --bg: #fff; --soft: #f9f9f9; --card: #fff;
  --text: rgba(0,0,0,.9); --text-2: rgba(0,0,0,.6); --text-3: rgba(0,0,0,.47);
  --line: rgba(0,0,0,.12); --shadow: 0 4px 20px rgba(0,0,0,.075);
  --clay: #d97757; --clay-strong: #c6613f;
  --good: #006c10; --good-bg: rgba(16,161,34,.14);
  --bad: #a42528; --bad-bg: rgba(220,60,61,.12);
  --watch: #794c02; --watch-bg: rgba(251,179,21,.16);
  --serif: Georgia, "Times New Roman", serif;
  --sans: ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}
@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) {
  --bg: #151515; --soft: #0b0b0b; --card: #1f1f1f;
  --text: rgba(255,255,255,.93); --text-2: rgba(255,255,255,.57); --text-3: rgba(255,255,255,.4);
  --line: rgba(255,255,255,.12); --shadow: none;
  --good: #53c556; --bad: #f17778; --watch: #e49c06; color-scheme: dark; } }
/* repeat the dark values under :root[data-theme="dark"] */
body { margin: 0; background: var(--bg); color: var(--text); font: 16px/1.55 var(--sans); }
h1, h2 { font-family: var(--serif); font-weight: 400; margin: 0; text-wrap: balance; }
h1 { font-size: 32px; line-height: 1.2; } h2 { font-size: 22px; line-height: 1.3; }
.meta { font-size: 13px; color: var(--text-2); border-bottom: 1px solid var(--line); padding: 12px 0; }
.card { background: var(--card); border: 1px solid var(--line); border-radius: 14px; box-shadow: var(--shadow); padding: 20px; }
.num { font-size: 40px; font-weight: 500; line-height: 1; }
.pill { display: inline-block; border-radius: 999px; padding: 2px 10px; font-size: 13px; font-weight: 500; }
.good { color: var(--good); background: var(--good-bg); } .bad { color: var(--bad); background: var(--bad-bg); } .watch { color: var(--watch); background: var(--watch-bg); }
button { font: 500 16px var(--sans); border-radius: 10px; padding: 10px 16px; cursor: pointer; background: var(--card); color: var(--text); border: 1px solid var(--line); }
button.main { background: var(--clay-strong); color: #fff; border: 0; }
input, select, textarea { font: 16px var(--sans); background: var(--card); color: var(--text); border: 1px solid var(--line); border-radius: 10px; padding: 10px 12px; }
```

## 8. The web version

Use this when they ask for a website, the web version, or to put the page on GitHub or Vercel. Everything above still applies. This version adds free, open-source libraries that make the page feel like an app, and a link only the reader can open.

**The stack.** Vite, React, TypeScript, Tailwind CSS and shadcn/ui (cards, tabs, buttons, badges, tooltips, dialogs). Charts with Recharts, through shadcn's chart component. Motion for movement. Icons from lucide-react. Nothing paid, no API keys.

**Same look.** Put the style kit into the shadcn theme: clay as the primary color, the serif for titles, the same 5 text sizes, the same dark mode. It must still look like Claude, or like the installed brand.

**What the libraries are for.** Only what helps the reader:

- Charts show the exact value on hover or tap.
- Big numbers count up once, when the page opens.
- Sections fade in once, in 200 to 400 ms. Nothing loops, nothing bounces. Respect "reduce motion".
- Rows and cards open smoothly to show reference detail.
- Tabs, steps and slides switch with a short slide.
- A light and dark switch in the corner.

**You can see the page now.** Run it, open it in a browser at 1440px and 400px wide, and look at the screenshots. Fix anything that spills, overlaps or looks empty, then look again. Read the first screen as the reader before you ship.

**Private by default.** Business pages are not for the whole internet:

1. Check `gh auth status` and `vercel whoami`. If either is signed out, start the sign-in (`gh auth login --web`, `vercel login`) and tell the person which button to click in the browser.
2. Push the code to a new private GitHub repo.
3. Deploy it to Vercel. Add a passcode gate: a `middleware.js` at the root (Vercel Routing Middleware) that shows a passcode screen in the same Claude look until the passcode is right, then sets a cookie. Keep the passcode in a Vercel environment variable, never in the code. Send `X-Robots-Tag: noindex` so search engines skip it.
4. Check it from outside: locked without the passcode, open with it.

End with 3 lines: the link, the passcode, the repo. Nothing else.

## 9. Writing without a page

Use this for messages, emails, Slack, comments, tickets, status updates and memos that stay text. Same reader and job questions as section 1, the same rules for plain sentences, detail and saying each thing once. No HTML, no charts, no style kit.

1. **The first line is the point and the ask.** What this is, what you need, from whom, by when. Never "Hi team, quick update" or "Hope you're well".
2. **Short.** A chat message is 5 lines or fewer, with no headers. An email or update fits on a phone screen without scrolling, about 150 words. Longer? It's a page: use sections 1 to 7, or link to a doc.
3. **Structure only when it's longer than 5 lines.** Then use short bold labels that read like normal sentences, and bullets: 5 per list at most, 2 lines per bullet at most. Bold the word that matters in each line.
4. **Exact.** Real amounts, dates with the weekday, names, links. Every changed number says what it's compared to.
5. **One ask, said once, at the top.** Several asks? Number them, each with its owner and date.
6. **Cut:** greetings, "just wanted to", what the reader already knows, a closing summary, "let me know if you have questions".
7. **Link, don't restate.** If a doc, ticket or page already says it, link it in one line.
8. **Fit the tool.** Chat apps don't render tables or headers well: use bold labels and bullets. Tickets open with one sentence on what should be true and why, then the detail.
9. **Write for the person, not a machine.** Describe what should happen, not how to build it, unless the reader is the one building it.

**Before and after:**

> Hi all! Hope everyone had a great weekend. Just wanted to give a quick update on the pricing project. We've been doing a lot of research and have some thoughts we'd love to share. Let me know what you think!

> **Pricing: one decision needed by Thu 14 Nov.** Option B (annual plan at $96) earned 18% more in the test than option A ($10 a month). Reply "B" to approve, or grab 10 minutes with me before Thursday. Full results: [link]

**Check before you send:** read it as the recipient, on a phone, with zero context. Do they know in one line what you need? Could they act without asking anything?

## 10. Facts and words

**Facts.**

- **Never invent** a number, name, date, quote, deadline or source. Use only what you were given or what you looked up.
- **Missing a fact?** Write a placeholder that says exactly what goes there, like "[signups in October]", and say so when you hand it over.
- **Numbers agree everywhere:** totals add up, the same figure is written the same way, rounding is consistent, units are shown.
- **Say where a number came from** when the reader would ask: a short tag like "Source: October CRM export".

**Words that give it away.** Any of these makes writing read as machine-made. Rewrite the sentence.

- **Words:** delve, leverage, robust, seamless, elevate, empower, streamline, unlock (unless it names what opens), game-changer, journey, landscape, navigate, crucial, pivotal, holistic, synergy, "in today's fast-paced world", "it's worth noting", "let's dive in", "I hope this helps".
- **Shapes:** "not just X, but Y"; lists of three for rhythm; questions as headings; titles with a colon ("Growth: a new era"); em dashes as pauses; every bullet opening with a bolded "-ing" word; a closing "In summary".
- **Hedges and hype:** "may potentially", "very unique", "incredibly", exclamation marks in business writing, emoji used as bullets.


## 11. Other formats on request

The person's request decides the format. Use this section when they ask for something other than an artifact: a Google Doc, a Word file, a PDF, a slide deck file, an email or anything else.

1. **Make the format they asked for.** Don't argue for an artifact. If the request is unclear ("send me a doc"), ask once whether they mean an artifact or a specific format.
2. **Keep every rule that isn't about the screen.** The reader and job questions, the one-sentence point, plain headings, every detail kept, each thing said once, the facts rules and the word list all apply.
3. **Adapt the page rules to a document:**
   - The header line becomes the first line of the document.
   - The title says the point, and the ask comes right after it.
   - A chart becomes a small table of its numbers. Use an image of the chart only when the shape matters and the tool can insert one.
   - Cards become short sections with sentence headings. Pills become plain words like "On track".
   - Sections 7 and 8 don't apply. Use the brand's fonts and colors when a brand skill is installed and the format allows it; otherwise use the format's defaults.
4. **Use the tool that's connected.** Create the file with whatever tool fits: a Google Docs or Drive connector, a document skill, or a local file. If nothing can create it, say so plainly and give the text ready to paste. Never claim a file exists that you didn't create.
5. **Hand it over with the link or the file path,** and one line on what's in it.

---

Adapted from [grenade](https://github.com/rubenhassid1/grenade) by Ruben Hassid (MIT), which credits [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky. Maintained by Tori Meglio.
