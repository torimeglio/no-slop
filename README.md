# no-slop

My Claude skill for pages people understand in five seconds.

Give Claude your notes and say who will read the page. It builds the right kind of page for that reader: an update, a decision memo, a dashboard, a step-by-step guide, slides, a small tool or a cheat sheet. Give it a messy page and it rebuilds it.

## What it does

| Step | What Claude does |
|---|---|
| **Starts with the reader** | Asks who reads it, what they need to do next, and whether they'll come back to it |
| **Picks the form** | Uses a decision page for decisions, a report for updates, a guide for steps. Never one template for everything |
| **Shows instead of tells** | Uses numbers, charts, timelines and cards. Words only label them |
| **Puts the point first** | The first screen covers what this is, who it's from, the point and the ask |
| **Keeps the detail** | Keeps every amount, date, owner and exception the reader needs to act |
| **Checks before sharing** | Runs a checklist for walls of text, repeated numbers, clever headings and layouts that break on a phone |

## Install

In Claude Code:

```
/plugin marketplace add torimeglio/no-slop
/plugin install noslop@torimeglio-skills
```

No GitHub account needed.

To update later:

```
/plugin marketplace update torimeglio-skills
```

## With your brand

On its own, noslop pages use Claude's look. If you also have a brand skill installed (one that owns your company's colors, fonts and logo), noslop uses that look instead and keeps all its other rules. If you have a voice or copy skill, noslop follows it for the words.

## Use it

```
Make an HTML page about [TOPIC] for [WHO WILL READ IT]. Use the noslop skill.
```

```
Fix this page. Use the noslop skill.
```

Say "HTML page", or Claude may write a plain doc instead.

## Examples

[examples/](examples/) has one sample page for each form, plus a messy dashboard and its fixed version. Download one and open it in a browser.

## What's next

A version where the look and language can be swapped for any brand. See [PLAN.md](PLAN.md).

## Credit

Built on [grenade](https://github.com/rubenhassid1/grenade) by Ruben Hassid, under the MIT license. His original README is in [GRENADE-README.md](GRENADE-README.md).
