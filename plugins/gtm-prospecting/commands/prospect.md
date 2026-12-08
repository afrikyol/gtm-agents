---
description: Build a qualified lead list - ICP, categories, places, search, contacts, e-mail check, A/B/C scoring, export
argument-hint: "[who] in [where], e.g. bakeries and coffee shops in Dublin"
---

Build a qualified lead list for: $ARGUMENTS

Load `gtm-guardrails` and `gtm-context`. Then run these agents one after the other, passing each result on:

1. **icp-researcher** - only if the request has no clear category and place; otherwise map the request straight to Leadyol category and place ids.
2. **list-builder** - search, wait until finished, remove duplicates.
3. **contact-enricher** - website contacts and e-mail check (skip if the person said no website contacts).
4. **lead-qualifier** - A/B/C scores and hooks.

Finish with: list id, rows, A/B/C counts, the A table, and the choice of `leadyol_export_list` (Excel on this computer), `leadyol_excel_phone_link` (24-hour link) or `leadyol_send_list` (to a connection they added, after a yes). Remind once: open data is not 100% complete.
