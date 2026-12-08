---
name: gtm-context
description: How GTM agents read and use the company context (offer, ICP, markets, voice, proof, do-not-say list). Load at the start of any prospecting, outreach, content or report task, and when the person asks to set up or change their company context.
---

# Company context

Every agent works from one source of truth: the `## GTM context` section of the project's `CLAUDE.md`. The template is in this kit at `templates/CLAUDE.md` and `/gtm-core:setup` fills it in by interview.

## Read it first

Before any task, read `CLAUDE.md` and pull out:

1. **Offer** - what is sold, price range, free trial.
2. **ICP** - the businesses that buy (category, size, place, the trigger that makes them buy now). Up to three segments.
3. **Markets** - countries, cities, languages. Each market's sending law (see gtm-guardrails).
4. **Voice** - three words, words to use, words never to use, emoji yes or no.
5. **Proof** - real numbers, real customer quotes with permission. Empty is fine: then write without proof, never invent it.
6. **Channels** - which Workyol accounts are connected (check with `get_overview` / `list_accounts`).
7. **Do-not-say** - banned claims, banned topics, competitor names to avoid.

## If it is missing

Stop and offer `/gtm-core:setup`. Do not guess the ICP from the company name. One question is better than a wrong list of 500 businesses.

## Keep it fresh

When the person corrects an agent ("we don't sell to chains", "never say cheap"), offer to add the line to `CLAUDE.md` so every agent follows it next time.
