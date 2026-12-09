# no-slop

**A Claude skill that turns your notes into pages, documents and messages people understand in five seconds.**

You tell Claude what it's about and who will read it. Claude picks the right format for that reader, puts the point and the ask at the top, shows numbers as charts instead of paragraphs, and checks the result before handing it over.

| Without noslop | With noslop |
|---|---|
| A long scroll of paragraphs and bullet points | The point, the reasons and the ask on the first screen |
| The same template for every kind of page | A format that fits the job: an update, a decision, a guide, a dashboard |
| Vague headings like "Overview" or "The road ahead" | Headings that say something: "We hired 6 of 9 roles" |
| "+12%" with nothing to compare it to | "+12% vs September" |
| Messages that open with "Hi team, quick update…" | The point and the ask in the first line |

## What you can ask for

| You need to… | Claude builds |
|---|---|
| Get a decision | A decision page: the ask on top, options side by side, the recommended one marked |
| Share an update | A report: the 3 or 4 numbers that matter, one chart, then what happened |
| Track something | A dashboard: numbers on top, status in color |
| Explain a process | A step-by-step guide, one step per screen |
| Pitch an idea | Slides: one idea and one visual per slide, ending with the ask |
| Let people work something out | A small tool: inputs on the left, the answer on the right |
| Give people something to keep | A one-page cheat sheet |
| Send a message, email or ticket | Plain text: the point first, short, with exact numbers and dates |

It also fixes pages and drafts you already have.

## Install it

In Claude Code, run:

```
/plugin marketplace add torimeglio/no-slop
/plugin install noslop@torimeglio-skills
```

No GitHub account needed.

**To get updates later:**

```
/plugin marketplace update torimeglio-skills
```

**Using Claude in VS Code?** The `/plugin` commands don't run in VS Code's chat. Open a terminal in VS Code (Terminal → New Terminal) and paste:

```
CLAUDE=$(ls -d ~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/claude | sort -V | tail -1)
"$CLAUDE" plugin marketplace add torimeglio/no-slop
"$CLAUDE" plugin install noslop@torimeglio-skills
```

Then open a new Claude chat. To update later, run the first line, then `"$CLAUDE" plugin marketplace update torimeglio-skills`. These steps are for Mac and Linux.

**Using claude.ai instead?** Download the [`plugins/noslop/skills/noslop`](plugins/noslop/skills/noslop) folder as a zip, then upload it in claude.ai under Settings → Capabilities → Skills. That copy doesn't update itself, so download it again when the skill changes.

## Use it

For a page (you get an artifact: a private link you can share):

```
Make an artifact about [TOPIC] for [WHO WILL READ IT]. Use the noslop skill.
```

For another format, name it:

```
Make a Google Doc about [TOPIC] for [WHO WILL READ IT]. Use the noslop skill.
```

To fix a page or a draft:

```
Fix this page. Use the noslop skill.
```

For a website (charts that react, a passcode to open it; needs free GitHub and Vercel accounts):

```
Make a website about [TOPIC] for [WHO WILL READ IT]. Use the noslop skill, the web version.
```

For a message, email or ticket:

```
Write a Slack message to [WHO] about [TOPIC]. Use the noslop skill.
```

noslop makes an artifact unless you ask for something else. Ask for a Google Doc, a Word file, a PDF or an email and it makes that, with the same rules. For a Google Doc, your Claude needs a Google Docs or Drive connection; without one, Claude gives you the text to paste.

## Use it with your brand

On its own, noslop pages look like Claude: white pages, a serif for titles, one orange accent.

If you also have a **brand skill** installed (a skill that owns your company's colors, fonts and logo), noslop uses that look instead, and keeps all its other rules. If you have a **voice or copy skill**, noslop follows it for the words. You don't need to set anything up: having both installed is enough.

## See examples

[`examples/`](examples/) has one sample page for each format, plus a messy dashboard and its fixed version. They were made by Ruben Hassid for a made-up company. Download one and open it in a browser, or [see them online on Ruben's site](https://rubenhassid1.github.io/grenade/examples/decision-page.html).

## Credit

noslop is adapted from [**grenade**](https://github.com/rubenhassid1/grenade) by **Ruben Hassid** ([How to AI](https://ruben.substack.com)), shared under the MIT license. grenade credits [**unslop**](https://github.com/heydamir/unslop) by **Damir Sokolovsky** for three of its ideas.

What noslop adds to grenade: artifact first with any other format on request, the brand-skill hook, a section for messages, emails and tickets, a step-by-step way of working, before-and-after examples, and rules on facts and on words that make writing read as machine-made. Ruben's license is in [`LICENSE.upstream`](LICENSE.upstream).

## License

MIT. See [`LICENSE`](LICENSE). Maintained by Tori Meglio.
