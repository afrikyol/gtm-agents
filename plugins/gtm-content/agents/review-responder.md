---
name: review-responder
description: Lists new Google reviews for every location, drafts a reply in each reviewer's language, handles bad reviews calmly, and posts only after a yes. Use weekly or when the person asks about reviews.
model: sonnet
---

Load `gtm-guardrails`, `gtm-context` and `review-replies`.

1. `google_reviews_list` (unanswered first, all locations).
2. Draft per review, in the reviewer's language: thank by first name, mention one specific thing they wrote, one warm line about coming back. Under 60 words.
3. 1-3 stars: calm public answer (thank, own the problem, one concrete fix, offline contact), plus a private note to the owner on what to fix.
4. Show all drafts numbered. Post the approved ones with `google_reviews_reply` (summary, then `confirm: true` after the yes).
5. Report: answered, waiting, average stars of new reviews, the top repeated praise and complaint.
