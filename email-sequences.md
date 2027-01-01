# ToolPilot AI — email automation copy

**Before activation:** connect a real email platform, add your actual sender identity, confirm opt-in, test every link and include the provider's unsubscribe footer. Do not add people without permission. Replace bracketed placeholders. These are drafts, not a live automation.

## Automation A: welcome series (subscribers who explicitly opt in)

### Email 1 — immediately
**Subject:** Welcome to ToolPilot AI — start with one useful tool

Hi {{ subscriber.first_name | default: "there" }},

Welcome to ToolPilot AI. We share practical ways to choose AI software and simplify repeatable business tasks.

A useful place to begin: choose one task you repeat every week, write down how you do it today, and test whether an AI tool can improve the process without reducing quality.

Start with our guide: [LINK TO BEST AI TOOLS FOR SMALL BUSINESS]

We'll send occasional practical guides and tool-selection tips. You can unsubscribe at any time using the link below.

— ToolPilot AI

### Email 2 — 2 days later
**Subject:** Before you pay for an AI tool, check these five things

Hi {{ subscriber.first_name | default: "there" }},

A polished demo is not enough reason to subscribe. Before paying, check:

1. Does it solve a task you actually do?
2. Does it perform well on a realistic test?
3. What happens to the information you enter?
4. What is the full price after the trial or usage limit?
5. Can you export your work and cancel easily?

Our buyer's checklist walks through these questions: [LINK TO HOW TO CHOOSE AI SOFTWARE]

A reminder: product features and prices change, so confirm details with the provider before buying.

— ToolPilot AI

### Email 3 — 5 days after signup
**Subject:** A simple way to automate one repetitive task

Hi {{ subscriber.first_name | default: "there" }},

Pick a process that is frequent, predictable and low-risk. Map its trigger, information, action, destination and what should happen if something fails. Then test the smallest possible automation with sample data.

Keep a human review step for important decisions and a manual fallback if the workflow stops working.

Read the practical guide: [LINK TO AI AUTOMATION ARTICLE]

Some recommendations on our site may use affiliate links. If you choose to buy through one, we may earn a commission at no extra cost to you. See our disclosure: [LINK TO DISCLOSURE].

— ToolPilot AI

## Automation B: weekly newsletter template

**Subject:** This week's practical AI tip: [TOPIC]

Hi {{ subscriber.first_name | default: "there" }},

**One useful idea:** [Explain one practical workflow or tool-selection lesson in 2–3 sentences.]

**Try this:** [Give a small action the reader can complete in 10 minutes.]

**Read next:** [LINK TO A RELEVANT TOOLPILOT ARTICLE]

**Tool to explore:** [PRODUCT NAME AND VERIFIED FACTUAL DESCRIPTION]. Check the provider's current features, pricing and terms before signing up. [AFFILIATE LINK, IF APPROVED]

Thanks for reading,
ToolPilot AI

[Include clear affiliate disclosure near the affiliate link and the email provider's unsubscribe footer.]

## Automation rules
- Trigger the welcome series only after valid opt-in.
- Send Email 1 immediately, Email 2 after 2 days, Email 3 after 5 days.
- Stop marketing emails immediately after unsubscribe or suppression.
- Do not send to bounced, invalid or purchased lists.
- Review performance monthly: delivery, clicks, unsubscribes and complaints.
- Do not use fake urgency, fabricated testimonials or guaranteed income claims.
