# clear-pages

Claude skills for writing and pages anyone understands in 5 seconds.

## What's here now

**noslop**: the [grenade](https://github.com/rubenhassid1/grenade) skill by Ruben Hassid, copied unchanged (upstream commit `4380989`, v1.5.0). The original README is in [GRENADE-README.md](GRENADE-README.md) and sample pages are in [examples/](examples/).

Next: a version with swappable brand packs. See [PLAN.md](PLAN.md).

## Install in Claude Code

```
/plugin marketplace add torimeglio/clear-pages
/plugin install noslop@torimeglio-skills
```

The repo is private, so GitHub has to be signed in on the machine (`gh auth login`).

## Use it

```
Make an HTML page about [TOPIC] for [WHO WILL READ IT]. Use the noslop skill.
Fix this artifact. Use the noslop skill.
```

## Credit

grenade by [Ruben Hassid](https://github.com/rubenhassid1/grenade), MIT. License in [LICENSE.upstream](LICENSE.upstream).
