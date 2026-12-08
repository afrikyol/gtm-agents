---
description: "Pipeline: the Monday routine - answer the inbox, answer Google reviews, last week's report, next week's posts"
---

Use the **gtm-orchestrator** agent to run this pipeline. $ARGUMENTS

1. inbox-responder → drafts for every new message and comment
2. review-responder → drafts for every new Google review
3. Gate: approve replies → send
4. performance-analyst + report-writer → last 7 days report with three actions
5. content-planner → next 7 days, using the three actions
6. Gate: approve posts → post-scheduler
7. Summary: replies sent, reviews answered, report path, scheduled ids
