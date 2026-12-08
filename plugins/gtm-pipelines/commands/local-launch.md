---
description: "Pipeline: win customers in a new city - ICP, lead list, contacts, A/B/C, first e-mails + follow-ups, a week of local posts, Google offer"
argument-hint: "[segment] in [city], e.g. coffee shops in Cork"
---

Use the **gtm-orchestrator** agent to run this pipeline for: $ARGUMENTS

1. icp-researcher → segment, Leadyol category and place ids
2. list-builder → list, deduplicated
3. contact-enricher → website contacts, e-mail check
4. lead-qualifier → A/B/C + hooks
5. outreach-writer + follow-up-writer → CSV of drafts (the person sends from their own mailbox)
6. content-planner → 7 days of posts about the city (local proof, local language)
7. gbp-manager → one Google offer or event with a button
8. Gate: approve posts and the Google offer → post-scheduler
9. Summary: list id, A/B/C counts, CSV path, scheduled ids
