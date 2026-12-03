# CloseBot healthcare: which plan covers HIPAA, what does it cost, and can a dental, med spa or chiropractic team actually run it? (Plan table and BAA details)

HIPAA sits on the Growth plan only, and Growth is quote-only: you contact sales to start a trial. Core starts at **$64/month** and does not include HIPAA. Free gives you **100 AI replies a month** at no cost, which is enough to test the conversation quality and your CRM connection before anyone puts a compliance contract in front of you.

What follows is the plan-by-plan breakdown, what the BAA chain actually covers, the overage and storage charges that don't appear in the headline price, and the cases where CloseBot is the wrong purchase for a clinic.

> **Quick pick.** One location, low inbound volume: start on Free, then move to Core at your real message count. You need a signed BAA before a patient conversation touches PHI: Growth, and nothing else will do. Agency running several clinics with white-label and re-billing: Agency at **$397/month**, or **$331/month** on annual billing ($3,970/year).
> 👉 [See CloseBot's current plans and which tier carries HIPAA](https://app.closebot.com/a?fpr=li87)

## All four plans side by side

| Plan | Best for | What you get | Price and billing | Get started |
| --- | --- | --- | --- | --- |
| Free | Testing one clinic's conversations | 100 AI replies/month, 1 agent, 1 seat, 1 MB knowledge library (roughly 1,000 pages of text), unlimited account connections | **$0**, no time limit; $0.08 per message above 100 | [Start on the Free plan](https://app.closebot.com/a?fpr=li87) |
| Core (business) | A single practice or small group with steady inbound | Message ceiling you choose on a slider, 15+ templates, human support, native HubSpot/HighLevel booking | **From $64/month**, billed monthly; extra seats and knowledge storage billed separately | [Open a Core business account](https://app.closebot.com/a?fpr=li87) |
| Core (agency) | Agencies reselling to clinics | Unlimited agents and sources, white-label client portal, re-billing at your own markup | **$397/month**, or **$331/month** billed annually ($3,970/year) | [Set up the Agency plan](https://app.closebot.com/a?fpr=li87) |
| Growth | Practices that need a BAA, SLAs and audits | 50+ templates, HIPAA compliance, quarterly audits, 99.99% priority uptime, priority support, advanced analytics | **Custom quote**; no public price | [Ask sales to open a Growth trial](https://app.closebot.com/a?fpr=li87) |

Reviews still floating around quote $197 for three job flows and $297 for ten. Those describe CloseBot's older structure, where you bought job flows rather than message volume. The current business track is organised around message ceilings and called Core, with the same $64 entry price.

## What the $64 Core tier actually includes is the one number to verify yourself

Two credible descriptions of the same plan disagree, and the difference matters if you're budgeting.

A November 2026 third-party assessment describes Core as "$64 a month with up to 100,000 AI replies, unlimited seats, 15 or more templates and 24/7 human support." A plans-page breakdown describes the same $64 as the entry point with a **500-message** base, additional seats at **$5 each**, and a slider running from 500 up through 1K, 2K, 5K, 20K, 50K, 100K and 100K+, where raising the ceiling earns better bulk pricing. Third-party breakdowns of that slider report figures such as $84 for 1,000 messages and $109 for 2,000.

Both cannot be right about what $64 buys. The safe way to read it: Core starts at $64/month and the message allowance is set by the slider, so open the live plans page and match the tier to your actual monthly conversation count before you budget. A dental office handling 400 new-patient conversations a month and a med spa handling 3,000 land on different tiers of the same plan.

## HIPAA: what Growth actually gives you, and what it doesn't

CloseBot's own healthcare FAQ is blunt about the gating: **"No, HIPAA is available on growth plans only. See the plans page and contact sales to set up your free trial of your growth plan."** If you found CloseBot because the homepage says "HIPAA Compliant," understand that the cheaper tiers don't include it, and Growth has no published price.

The compliance chain is the part worth scrutinising, because a BAA with the chatbot vendor means little if the vendors behind it haven't signed one. CloseBot signs a BAA with you and holds BAAs with each provider in its stack, including the language model and infrastructure providers. CloseBot's own framing of the risk: "an AI chatbot is only as compliant as the least compliant vendor behind it."

On model routing, HIPAA accounts run every message on Anthropic. Non-HIPAA personas can be pointed at OpenAI, Anthropic, Gemini or Grok, so the provider choice you see in the interface is not the one a HIPAA account gets. CloseBot states it does not train AI on your data. Support staff with account access are trained in data protection and pass background checks within the US.

Hosting is Microsoft Azure in the United States, and the product is hosted only. There is no region selection, no private cloud and no self-hosted deployment, which rules CloseBot out for a clinic whose counsel requires EU data residency. EU customers can sign a standard data processing addendum for GDPR purposes. A Vanta-hosted Trust Center lists the controls behind the service, covering HIPAA and GDPR; read it before you sign rather than treating the badge as a certification list.

Two limits that don't show up in the compliance copy. The agent handles scheduling, intake-style questions and follow-up, and it hands off when a patient asks about billing or insurance. For a single clinic that's fine; for a multi-site group expecting one system to replace the front desk, it isn't. And human oversight is partial by design: staff can take over a conversation from the unified inbox, stop the agent on a specific contact, leave notes and roll back a step, and objectives only complete above a confidence threshold your team sets. Bookings, field updates and outbound messages still go out without anyone approving each one.

## Booking into your calendar, including the calendar you already have

CloseBot connects natively to HubSpot and HighLevel, where it checks availability, books, cancels and reschedules on the calendar, updates contact fields, adds tags and list memberships, and sends requested emails. If your practice runs its own scheduling system, you can build custom tools that let the agent book through an API. If you have no CRM at all, there's a standalone HIPAA-compliant chat widget for your site.

The demo on CloseBot's healthcare page shows the shape of a real exchange: a patient asks about dental implants, the agent asks for a full name so it can "pull up or create your patient record," confirms one tooth rather than several, offers a complimentary consultation with Dr. Chen, presents Thursday and Friday openings, and books Thursday at 2:00 PM, with the record written to HubSpot.

The agent replies in more than 40 languages, which matters for med spas and dental offices in metro areas. Platform-wide, CloseBot reports over 1.4 million booked appointments and more than 150,000 messages a day. As of October 2026 it counted more than 12,000 active businesses, with healthcare the largest category at 23.0%. Inside healthcare, dental (26.0%), med spa and aesthetics (22.3%) and chiropractic (21.2%) make up about 70% of the businesses on the platform.

The case study on the healthcare page claims 100 appointments booked in two weeks, and that at one chiropractic office AI-engaged leads were 2.4 times more likely to close. Treat those as vendor-published numbers, not audited results. The pattern they point at is real enough: new-patient questions arrive at night and on weekends, after the front desk has gone home.

## The costs that sit outside the subscription

Free is genuinely free as long as you stay under 100 replies. Past that it's $0.08 per message, and you cannot buy more storage, add user seats or get live chat support on that tier. If you're regularly over 100, the paid plan is cheaper than the overage.

On Core, exceeding your ceiling costs **twice the per-message rate**, drawn from a wallet you top up. It's a safety valve for an unusual month, not a discount, so size the ceiling to a normal month rather than a quiet one. Additional seats run **$5 each**, and knowledge storage is priced from **$0.10 to $3.00 per MB per month** depending on volume. One megabyte is roughly 1,000 pages of text, so a clinic uploading intake forms and service pages usually stays small.

Agency billing is where the margin lives. You pay a flat **$0.012 per message** and re-bill at whatever markup you choose; client wallets top up through your Stripe account, so client payments land with you and your wallet covers your base cost to CloseBot. Storage works the same way at **$0.006 per MB per day**. CloseBot reports agencies charging clients anywhere from $100 to $10,000+ per client per month. One caution: CloseBot's older help documentation lists the agency message rate at $0.006, so confirm the current figure with sales before you build a pricing sheet on it.

Growth carries a billing risk specific to healthcare. Under the Agent Node's "unlimited potential" configuration, with multiple tools and no instruction-size cap, billing shifts from one message equals one segment to token-based costs, where a single reply can consume several segments. Complex clinical intake conversations are exactly the case where that happens. Ask sales to model a realistic month rather than accepting a per-message estimate.

And budget for what sits underneath. CloseBot runs on top of a CRM in most setups, so a practice without one is buying two products. The standalone widget avoids the second subscription but also loses the native HighLevel or HubSpot field mapping that makes tagging, routing and follow-up work properly.

There are no refunds. Paid plans come with a **7-day trial** and run month to month with no contract, so use the trial as a real evaluation: put live conversations through it and get the BAA signed before the window closes, not after.

## Who should buy which plan

A single dental, chiropractic or med spa location with modest inbound volume should start on Free, confirm the CRM integration and the tone of the replies, then move to Core at its actual message count. Buying Growth before you have a compliance requirement means paying custom pricing for audits and uptime guarantees that don't change your day.

A practice that needs a signed BAA before any patient conversation goes through an AI has one option: Growth. There's no add-on that bolts HIPAA onto Core.

An agency serving several clinics should be on Agency. Unlimited sources and agents, a white-label portal and re-billing at your own markup are the whole point, and $331/month on annual billing is the cheaper route if you're staying.

CloseBot is a poor fit if nobody on your team wants to build and tune flows. Third-party commentary is consistent on this: people who configure it carefully tend to like the conversation quality, and people expecting minimal setup report roughness. It's also the wrong tool if you need EU data residency, a private cloud or self-hosted deployment, or a system that answers insurance and billing questions without a human. The agent works through your CRM, messaging channels and its own tools; it doesn't open a browser and click through a portal.

On the comparison that comes up most: CloseBot runs natively on GoHighLevel and HubSpot, so it isn't a replacement for either. A Reddit r/automation user described it as "way better than GHL chat AI," while also mentioning bugs with demo links. G2 shows 4.8, with CloseBot's homepage citing 175+ reviews and an independent comparison citing 124, so the count is still moving. Trustpilot has too few reviews to read anything into.

## Questions clinics ask before signing

**Does CloseBot sign a BAA?** Yes, on Growth, and it holds BAAs with its model and infrastructure providers. It is not automatic on Free, Core or Agency.

**Which plan includes HIPAA?** Growth only, which is quote-only. Contact sales to set up the trial.

**Where is patient data stored?** On Microsoft Azure servers in the United States. There is no region choice, private cloud or self-hosted option; EU customers can sign a standard data processing addendum.

**Can it book into our existing calendar?** Yes, natively on HubSpot and HighLevel, or through custom tools built against your scheduling system's API.

**Is the AI trained on our conversations?** CloseBot states it does not train AI on your data.

**Can we get a refund?** No. There's a 7-day trial on paid plans and month-to-month billing, so cancel before the trial ends if it isn't working.

**Is the Free plan enough for a real clinic?** For a very low-volume practice, possibly, but 100 replies a month goes quickly once you're answering after-hours questions, and Free has no live chat support.

**How does an agency charge clients?** You're billed $0.012 per message and storage at $0.006 per MB per day, and you set your own markup. Client wallets top up through your Stripe account.

## Before you buy

Match the plan to the constraint, not to the feature list. If your only blocker is proving the conversations work, Free costs nothing and answers that question this week. If the blocker is a compliance officer asking for a signed BAA, only Growth clears it, and the conversation with sales should include a modelled month under token-based billing. If you're reselling to clinics, Agency pays for itself on the second or third client.

Two things to confirm before you enter a card: open the live plans page and check what your chosen message tier actually costs, since the $64 entry point and the slider don't tell you the full story on their own, and get the signed BAA in hand before the trial expires rather than after.

👉 [Compare CloseBot's plans and start the tier that matches your practice](https://app.closebot.com/a?fpr=li87)
