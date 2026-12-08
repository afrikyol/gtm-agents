---
description: Connect Workyol + Leadyol, check the channels, and write your company context into CLAUDE.md by short interview
---

Set up the GTM kit for this person. Load the `gtm-guardrails` and `gtm-context` skills first.

1. **Connection.** Call `check_setup` and `get_overview` from the workyol connector.
   - If the connector is not signed in, tell the person: type `/mcp`, choose **workyol**, sign in with the licence key (Workyol or Leadyol app → Connections → AI assistants → Copy my licence key). The app must be open on their computer with its AI assistant switch on. No licence yet: free 7-day trial at https://workyol.com/?ref=gtm-agents and https://leadyol.tr/?ref=gtm-agents
   - Report in a short table which channels are connected (WhatsApp, Instagram, Messenger, Facebook, Threads, LinkedIn, YouTube, Telegram, Google Business Profile) and whether Leadyol answers (`leadyol_get_overview`).
2. **Context.** If `CLAUDE.md` has no `## GTM context` section, interview the person with at most 7 short questions, one at a time: offer and price, who buys (up to 3 segments), countries and cities, languages, voice (3 words + words to avoid), real proof (or "none yet"), claims never to make.
3. Write the answers into `CLAUDE.md` using the structure of `templates/CLAUDE.md` from this kit. Show the section and ask for a yes before saving.
4. End with the three commands to try next: `/gtm-prospecting:prospect`, `/gtm-content:content-week`, `/gtm-pipelines:weekly-ops`.

$ARGUMENTS
