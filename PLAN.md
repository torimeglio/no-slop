# Plan: a "clear pages" skill with swappable brand packs

**Status:** draft plan · November 2026 · Owner: Tori Meglio

## What we're building

One Claude skill that makes writing and pages anyone understands in 5 seconds. It's adapted from Ruben Hassid's [grenade / noslop](https://github.com/rubenhassid1/grenade) skill (MIT).

grenade gets two things right that we keep: **the method** (who reads it, what they do next, pick the form from that job) and **the slop checklist**. It gets one thing wrong for our needs: everything is hard-wired to look like Claude. We replace that with a **brand pack** slot, so the same method can produce plain internal writing or on-brand external pieces.

| Mode | Used for | Look and language come from |
|---|---|---|
| **Plain** (default) | Updates, memos, plans, guides, trackers, messages | The built-in neutral pack |
| **Branded** | Anything public or customer-facing | An installed brand pack (look + language) |

## What we keep from grenade, unchanged

1. **Know the reader and the job.** Three questions before writing: who reads it, what they do after, once or recurring. Ask only if the request doesn't answer them.
2. **Pick the form from the job.** Decision page, report, dashboard, step-by-step guide, slides, tool, one-page sheet. Different jobs get different layouts.
3. **The 10 design rules.** Show, don't write. A header line that says what this is. Normal sentences. Simple is not empty. No walls of text. One place to start. First screen stands alone. Cut, don't hide. Say each thing once.
4. **Slop signs** and the **fix procedure** (diagnose, one-sentence spine, rebuild with about half the words, re-check every fact).
5. **The pre-ship checklist**, read as the reader with zero context.

## What we change

| grenade does | We do instead | Why |
|---|---|---|
| "Look like Claude": fixed clay accent, Georgia + system sans | **Brand pack** supplies colors, fonts, accent and status colors | Same rules, any look |
| Always a plain HTML artifact | **Output target is a setting:** local HTML file (default), artifact, or doc | People share in different places |
| Pages only; "if it fits in 5 lines, write a message" and stops | **Add a messages reference:** Slack posts, emails, ticket text | Most writing is short. It needs the same rules. |
| One voice for everything | **Branded mode loads the pack's language guide** and its rules win on words | External copy has locked terms and banned words |
| Web version (Vite + Vercel) is built in | Keep it, but as an **optional reference** loaded only when asked | Keeps the main skill short |
| 5 fixed type sizes in px | Keep the **limit of 5 sizes**; take the values from the pack | Brand scales differ |

### Rule precedence when they disagree

1. The brand pack's **non-negotiables** (legal, locked terms, accessibility).
2. This skill's **clarity rules** (header, first screen, limits, one accent).
3. The brand pack's **style preferences**.
4. Any built-in artifact type's defaults.

## Brand pack contract

A pack is a folder. Anything missing falls back to the neutral pack.

```
brands/<name>/
  tokens.css      required — maps the brand onto the skill's fixed variable names
  language.md     optional — voice, say-this-not-that, locked terms, retired words
  rules.md        optional — non-negotiables and a pre-handoff checklist
  logo.svg        optional
```

**Fixed variable names** in `tokens.css`, so the rules never change per brand:
`--bg --soft --card --text --text-2 --text-3 --line --shadow --accent --accent-strong --good --good-bg --bad --bad-bg --watch --watch-bg --display --sans --mono` plus `--size-1` … `--size-5`. Light and dark values both required.

**A pack can live outside this repo.** The skill looks in its own `brands/` folder first, then at a path or another installed skill named in the request ("use the Acme brand pack"). That lets a company keep its pack in its own private repo while sharing this core.

## Repo layout

```
no-slop/
  .claude-plugin/marketplace.json
  plugins/clear-pages/
    .claude-plugin/plugin.json
    skills/clear-pages/
      SKILL.md                 short: the 3 questions, form table, rules, precedence, where to look
      references/
        forms.md               what each of the 7 forms looks like
        rules.md               the 10 design rules, in full
        slop-signs.md
        fixing.md
        checklist.md
        messages.md            new: Slack, email, ticket text
        web-version.md         optional: React + Vercel + passcode
      brands/neutral/
        tokens.css
        language.md
  examples/                    one page per form, plus a before/after fix
  evals/                       test prompts + what a pass looks like
  LICENSE                      MIT, with grenade credit
  README.md                    install + 3 example prompts
```

## Build steps

| Step | What | Done when |
|---|---|---|
| **1. Core** | Port grenade's rules into `SKILL.md` + `references/`. Swap Claude-specific lines for brand-pack variables. Keep the MIT notice. | Skill makes all 7 forms with the neutral pack |
| **2. Neutral pack** | Write `brands/neutral/`. Plain, high-contrast, system fonts, one accent. | Light and dark pass WCAG AA contrast |
| **3. Messages** | Write `messages.md`: bottom line first, compare every number, no headers on short posts. | 5 sample messages pass the checklist |
| **4. Pack loading** | Add the lookup order and the precedence list. Test with one outside pack. | Same prompt, two packs, two correct looks |
| **5. Evals** | One prompt per form, plus 2 fix-this prompts. Screenshot at 1440px and 400px. | Every eval passes the checklist, nothing overflows |
| **6. Install + share** | Plugin marketplace files. README with install steps. | `claude plugin marketplace add torimeglio/no-slop` works |

## Open questions

- **Name.** Repo is "no-slop"; the skill inside is still named "noslop" to match grenade.
- **Public or private.** Starts private. Going public is fine under MIT as long as no company pack is committed here.
- **Neutral look.** Keep a Claude-like look as the neutral default (familiar), or a plainer one?

## Credit

Method and checklists adapted from [grenade](https://github.com/rubenhassid1/grenade) by Ruben Hassid (MIT), which credits [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky.
