# GTM agents with hands, for Claude Code

Most GTM agent kits stop at a draft. This one connects Claude Code to two apps that do the work: **Leadyol** finds real businesses to sell to, and **Workyol** posts, replies and reports. Every send, post and reply waits for your yes.

**6 plugins · 16 agents · 7 skills · 14 commands · 4 multi-agent pipelines.** Free, MIT.

![Architecture](docs/architecture.png)

## Install (2 minutes)

In Claude Code:

```
/plugin marketplace add afrikyol/gtm-agents
/plugin install gtm-core@afrikyol-gtm
/plugin install gtm-pipelines@afrikyol-gtm
```

Install the rest the same way, or only the ones you need: `gtm-prospecting`, `gtm-outreach`, `gtm-content`, `gtm-analytics`.

Then connect the hands:

1. Open the **Workyol** app (and/or **Leadyol**) on your computer. No licence yet? Free 7-day trial: [workyol.com](https://workyol.com/?ref=gtm-agents) · [leadyol.tr](https://leadyol.tr/?ref=gtm-agents)
2. In the app: **Connections → AI assistants**, switch it on, and press **Copy my licence key**.
3. In Claude Code type `/mcp`, choose **workyol**, and sign in with that key. One address (`https://mcp.workyol.com/mcp`) reaches both apps.
4. Run `/gtm-core:setup`. It checks your channels and writes your company context (offer, ICP, markets, voice, proof) into `CLAUDE.md` in seven short questions.

The app must stay open on your computer while the agents work.

## The plugins

| Plugin | Agents | What you get |
|---|---|---|
| **gtm-core** | - | Connector, `/gtm-core:setup`, `/gtm-core:check`, skills `gtm-guardrails` (yes-before-send, consent law, tool map) and `gtm-context` |
| **gtm-prospecting** | icp-researcher, list-builder, contact-enricher, lead-qualifier, press-scout | `/gtm-prospecting:prospect`, `/gtm-prospecting:press-list`. Business lists by category and city from 1,800 categories and Overture + Foursquare 100M+ places, website contacts, e-mail cleaner, live check on Google Maps, Press finder, Excel export |
| **gtm-outreach** | outreach-writer, follow-up-writer, inbox-responder, whatsapp-campaigner | `/gtm-outreach:outreach-drafts`, `/gtm-outreach:inbox`, `/gtm-outreach:whatsapp-campaign`. First e-mails and follow-ups as drafts, replies on WhatsApp, Instagram and Messenger, WhatsApp campaigns to opted-in lists |
| **gtm-content** | content-planner, post-scheduler, review-responder, gbp-manager | `/gtm-content:content-week`, `/gtm-content:reviews`. Posts on Instagram, Facebook, Threads, LinkedIn, Telegram, YouTube (upload, schedule, description, thumbnail, playlist, first comment), Google Business Profile posts, events and offers with buttons, Google review replies |
| **gtm-analytics** | performance-analyst, report-writer | `/gtm-analytics:weekly-report`. Every channel against the period before, best and worst posts, three actions |
| **gtm-pipelines** | gtm-orchestrator | `local-launch`, `press-launch`, `weekly-ops`, `new-market` |

Model routing: judgement steps (ICP, scoring, writing, analysis, orchestration) run on Sonnet; fast repetitive steps (list building, enrichment, scheduling, report layout) run on Haiku.

## The pipelines

```
/gtm-pipelines:local-launch coffee shops in Cork
```
ICP → Leadyol list → website contacts + e-mail check → A/B/C scores with a true hook each → first e-mails + 2 follow-ups (CSV) → 7 days of local posts + a Google offer → your yes → scheduled.

```
/gtm-pipelines:weekly-ops
```
Every Monday: inbox replies, Google review replies, last week's report, next week's posts. Two approval stops.

```
/gtm-pipelines:press-launch our new weekend bakery workshop, Ireland
```
Press list by country and topic → a pitch per outlet → launch week on every channel.

```
/gtm-pipelines:new-market France
```
Three ICP options, a sample list, the sending rules for that market, 50 drafts in French, a two-week test plan.

## Make it yours

Everything is Markdown. Agents live in `plugins/*/agents`, skills in `plugins/*/skills`, commands in `plugins/*/commands`. Fork the repo, change the words, and add your marketplace instead of ours. The better your `CLAUDE.md` context (see `templates/CLAUDE.md`), the better every agent works.

## Safety, honestly

- **Nothing goes out without your yes.** Tools return a summary first; agents act only on what you approve.
- **Cold e-mail stays a draft.** You send from your own mailbox. Each draft names who is writing and has an opt-out. GDPR, PECR, CAN-SPAM, CASL and KVKK notes are in the `cold-email-craft` skill. This is not legal advice.
- **WhatsApp campaigns: opted-in contacts only.** Instagram and Messenger: answers to people who wrote first.
- **Public business data only.** No private persons, no guessed personal e-mails. Google Maps is a live look for you, never an export.
- **Strong defaults, not guarantees.** Agents check structure and rules; you judge the result. Open data is not 100% complete.

## Also from your phone

The same Workyol and Leadyol connector works in Claude, ChatGPT and, where Google offers it, Gemini, on the web and on the phone. Google Sheets, Gmail, your CRM and thousands of apps connect through Zapier, Make and n8n.

More free skills: [workyol-skill](https://github.com/afrikyol/workyol-skill) · [leadyol-skill](https://github.com/afrikyol/leadyol-skill) · [google-reviews-skill](https://github.com/afrikyol/google-reviews-skill)

## Licence

The kit is MIT, Copyright (c) 2026 Afrikyol, LLC. Workyol and Leadyol have their own licences. Workyol and Leadyol are not made or endorsed by Anthropic, Meta, Google or OpenAI.
