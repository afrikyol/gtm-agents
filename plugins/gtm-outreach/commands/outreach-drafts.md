---
description: Write first e-mails and two follow-ups for a qualified Leadyol list, as drafts to send from your own mailbox
argument-hint: "[Leadyol list id or name]"
---

Load `gtm-guardrails`, `gtm-context`, `cold-email-craft`. For list $ARGUMENTS (ask with `leadyol_list_lists` if none is given): if the list has no A/B scores, run **lead-qualifier** first. Then **outreach-writer** for A and B leads, then **follow-up-writer**. Save everything as one CSV (business, e-mail, subject 1, body 1, body 2, body 3) and give its full path. Nothing is sent by this command.
