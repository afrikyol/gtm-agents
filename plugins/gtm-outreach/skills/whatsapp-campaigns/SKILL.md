---
name: whatsapp-campaigns
description: WhatsApp Business rules for campaigns, templates, the 24-hour window and keyword automations in Workyol. Load before any WhatsApp campaign, template or automation task.
---

# WhatsApp campaigns

- **Opt-in only.** Campaigns go to contact lists of people who agreed to receive messages from this business. Lead lists are never WhatsApp campaign lists.
- **24-hour window.** A free-text reply works within 24 hours of the customer's last message. After that, only an approved template.
- **Templates.** Categories: marketing, utility, authentication. Name the business, keep it short, one clear call to action, a way to stop ("Reply STOP"). Variables like {{1}} need sample values. Meta reviews each template; check `template_status`.
- **Rhythm.** Marketing at most weekly per list. Utility (order ready, booking reminder) when needed.
- **Automations.** Keyword replies (MENU, HOURS, PRICE) and welcome messages. Always `list_automations` first to avoid duplicates.
- Every campaign, template and automation needs the person's yes on the exact summary.
