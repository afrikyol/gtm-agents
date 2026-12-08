---
description: Build a press list (newspapers, magazines, TV, radio) by country and topic, with an angle per outlet
argument-hint: "[country] [topic], e.g. Ireland food and small business"
---

Run the **press-scout** agent for: $ARGUMENTS. Load `gtm-guardrails` first. Make the list only after a yes, then offer the **outreach-writer** agent (gtm-outreach plugin) for one short pitch per outlet.
