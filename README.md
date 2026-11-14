# Awesome-Email-Newsletter-Software

## Top Email Newsletter Software Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Newsletter Publishing, Paid Subscriptions & Self-Hosted Sending*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Email Newsletter Software**. These tools help writers, creators, and media companies publish newsletters, grow subscriber lists, and monetize content—covering everything from discovery-driven platforms like Substack to self-hosted publishing platforms like Ghost that eliminate platform revenue cuts.

**Examples** include Substack, beehiiv, Ghost, Kit (ConvertKit), MailerLite, Mailchimp, Campaign Monitor, Brevo, AWeber, and open-source alternatives like Listmonk, Keila, and MailCheap (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted newsletter publishing, open-source sending infrastructure, and community-driven subscriber management—ideal for writers and organizations seeking data sovereignty and avoiding platform revenue cuts. The open-source landscape is genuinely functional: **Ghost** is a fully MIT-licensed publishing platform with built-in memberships and newsletters , **Listmonk** provides a high-performance single-binary sender , and **MailCheap** charges only for emails sent, not dormant subscribers .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting) | Free Tier / Trial Limits |
|---------|-------------|-------------------|--------------------------|
| **[Substack](https://substack.com/)** | Newsletter platform with built-in discovery network. **10% take rate on paid subscriptions** plus Stripe fees. Free to start, no monthly platform fee. **Break-even against beehiiv Lite ($49/mo) is ~$490/month in paid revenue**—below that, Substack's cut costs less . | **$0** platform fee; 10% of paid subscription revenue + Stripe fees | **Free to publish**: unlimited subscribers, full publishing tools, email delivery included |
| **[beehiiv](https://www.beehiiv.com/)** | Newsletter platform with **0% take rate on paid subscriptions** (Stripe fees only). Free Launch plan covers up to **2,500 subscribers**. Paid plans: Scale at **$43/month** (annual) for paid subscriptions and advanced features . | Launch: **$0** (2,500 subs); Scale: **$43/month** (annual, 0% take rate) | **Free (Launch)**: up to 2,500 subscribers; no paid subscriptions on free tier |
| **[Ghost (Pro)](https://ghost.org/)** | Managed hosting for the open-source Ghost publishing platform. **0% platform fee** on paid subscriptions. Starter plan: **$18/month** (annual, 1,000 members) excludes paid subscriptions; **Publisher: $29/month** (annual) includes paid subscriptions . | Starter: **$18/month** (annual); Publisher: **$29/month** (annual) | **14-day free trial**; no permanent free tier for Pro |
| **[Kit (ConvertKit)](https://convertkit.com/)** | Creator-focused platform with **free up to 10,000 subscribers** but only **one automation**. Creator ($33–39/month at 1,000 subs) unlocks visual automations and sequences . | Free: **$0** (10,000 subscribers, 1 automation); Creator: **$33–39/month** (1,000 subs) | **Free**: 10,000 subscribers, unlimited broadcasts, 1 automation, Kit branding |
| **[MailerLite](https://www.mailerlite.com/)** | **Restructured June 2026**: Free plan limited to 250 subscribers and 2,500 emails/month. Comfort from **$12/month**; Power removes limits. No opting out of new structure . | Free: **$0** (250 subscribers); Comfort: **from $12/month** | **Free**: 250 subscribers, 2,500 emails/month, limited features |
| **[Mailchimp](https://mailchimp.com/)** | Industry-standard email marketing with automation flows. Free plan capped at **500 contacts/1,000 sends**. Essentials from **$13/month** (500 contacts); phone support only on Premium ($350/month) . | Essentials: **$13/month** (500 contacts); Standard: ~$20/month | **Free**: 500 contacts, 1,000 sends/month, 4-step automation; **14-day trial** for paid |
| **[Campaign Monitor](https://www.campaignmonitor.com/)** | Polished campaign creation for agencies and teams. **No permanent free plan**—30-day trial only. Lite ($47/month, 1,000 contacts) has send cap; Essentials ($74/month) unlocks unlimited sends . | Lite: **$47/month** (1,000 contacts); Essentials: **$74/month** | **30-day trial**: up to 500 contacts, 500 emails (not a free plan) |
| **[Brevo](https://www.brevo.com/)** | Low-cost email/SMS platform with **genuine free plan: 300 emails/day, unlimited contacts**. Standard tier unlocks unlimited automation at ~$31.50/month (annual, 1,000 contacts) . | Free: **$0** (300 emails/day); Starter: **$9/month**; Standard: ~$31.50/month | **Free**: 300 emails/day forever, unlimited contacts |
| **[AWeber](https://www.aweber.com/)** | Email marketing with automation and landing pages. Positioned for small businesses and creators. | Quote-only (tiered by subscribers) | Free trial available |

## Open-Source GitHub Projects

| Project | Star Badge | Description |
|---------|------------|-------------|
| **[Ghost](https://github.com/TryGhost/Ghost)** | [![Stars](https://img.shields.io/github/stars/TryGhost/Ghost?style=social&color=white)](https://github.com/TryGhost/Ghost/stargazers) | **The best open-source choice for a publishing business with newsletters and paid memberships.** **Fully MIT licensed**—nothing locked to a paid edition. Includes posts, email newsletters, and paid memberships with **Stripe payments built in** (no plugin). **0% platform fee** on paid subscriptions. Fast, clean editor. **Self-hosting costs ~$15–$30/month** for VPS + Mailgun (free to 1,000 emails, then $35/month for 50,000 sends). **Requirements**: Ubuntu 22.04/24.04, 1 GB+ RAM, MySQL 8, Node.js 22/24, NGINX. Docker Compose setup is labeled preview; official Docker image tested and working. **Trade-offs**: MySQL only in production, no custom content types beyond posts/pages, no SSO for staff . **Best for media companies, creators, and B2B teams running a blog with newsletter and paid memberships.** |
| **[Listmonk](https://github.com/knadh/listmonk)** | [![Stars](https://img.shields.io/github/stars/knadh/listmonk?style=social&color=white)](https://github.com/knadh/listmonk/stargazers) | **The most popular open-source newsletter and mailing list manager for high-volume sending.** AGPL-3.0, Go. **Single binary** with PostgreSQL as the only dependency. High-performance architecture sends millions of emails from your own SMTP relay (SES, SendGrid, Mailgun, Postmark, or any SMTP). Supports transactional and bulk campaigns, public API, and dynamic templates. **No subscriber limits, zero recurring cost**. **Trade-offs**: no drag-and-drop template builder (code templates), **no drip/automation engine**—you write automation against the API and run from cron. **AGPL network copyleft** applies if you host modified versions as a service . **Best for developers and technical teams wanting a fast, lightweight newsletter sender with full relay flexibility and no per-subscriber fees.** |
| **[Keila](https://github.com/pentacent/keila)** | [![Stars](https://img.shields.io/github/stars/pentacent/keila?style=social&color=white)](https://github.com/pentacent/keila/stargazers) | **Modern EU-based newsletter tool with GDPR-first design.** AGPL-3.0, Elixir/Phoenix. **Polished interface**—the most modern UX among open-source email tools. Sends through SES, SendGrid, Mailgun, Postmark, or any SMTP. **One welcome email per signup form**; multi-step automations are on the roadmap but not shipped as of late 2026. Segments can filter on opens and clicks. Docker image available. **Integration documentation is limited**—expect to read source modules for custom setups. **Best for EU teams prioritizing data sovereignty and a clean interface over complex automation.** |
| **[MailCheap](https://github.com/marclou/mailcheap)** | [![Stars](https://img.shields.io/github/stars/marclou/mailcheap?style=social&color=white)](https://github.com/marclou/mailcheap/stargazers) | **Open-source newsletter platform where you pay only for emails sent, not dormant subscribers.** MongoDB + Amazon SES (or PostShiba) + QStash for background sending. **10,000 readers and 4 issues/month = 40,000 emails, ~$4–6 on Amazon SES**. Vercel/Railway deployable. Features: up to 3 newsletters per account, team collaboration (5 admins/members), image uploads via S3/Blob, and API keys. **Setup takes ~1 hour** (DNS + provider production access). **No support**—issues are off. **Best for technical operators wanting minimal per-email costs without subscriber-based pricing.** |

### Additional Strong Open-Source Options

| Project | Star Badge | Description |
|---------|------------|-------------|
| **[Buttondown](https://buttondown.com/)** | — | **Newsletter-native SaaS with a free tier for 100 subscribers and $9/month at 1,000**. Handles subscribe, opt-in, unsubscribe, and archives natively—no need to build subscriber management. GDPR-compliant double opt-in built in. **Not open-source**—included as a low-cost commercial alternative for teams wanting simplicity without self-hosting . |
| **[phpList](https://github.com/phpList/phplist3)** | [![Stars](https://img.shields.io/github/stars/phpList/phplist3?style=social&color=white)](https://github.com/phpList/phplist3/stargazers) | **Veteran open-source newsletter tool, actively maintained since 2000.** AGPL-3.0, PHP. Handles lists, campaigns, bounce processing, and basic scheduled autoresponders. Extremely mature and stable with low resource footprint. **UI is dated** and advanced features require plugins . **Best for non-profits and community organizations wanting proven reliability with basic automation.** |

**Frameworks for building custom systems**: Choose **Ghost** for a fully MIT-licensed publishing platform with built-in paid memberships and 0% platform fee , **Listmonk** for the fastest, most reliable high-volume sender with no subscriber limits , **Keila** for EU data sovereignty and a polished UI , or **MailCheap** for per-email pricing that doesn't penalize list growth —all without platform revenue cuts.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Newsletter platforms handle subscriber PII and sending reputation; enforce double opt-in, clear unsubscribe mechanisms, and compliance with CAN-SPAM, GDPR, and applicable anti-spam regulations. **Self-hosted sending requires proper domain authentication (SPF, DKIM, DMARC) and IP warm-up**—misconfiguration leads to deliverability failures.
- **Platform revenue models differ fundamentally.** **Substack's 10% take rate** on paid subscriptions is the highest in the category—at $1,000/month in paid revenue, Substack takes **$100 vs. beehiiv Lite's $49** or **Ghost Publisher's $29** . **beehiiv and Ghost both charge 0% platform fees** on paid subscriptions . **Self-hosted Ghost has the same 0% fee structure as Ghost(Pro)** but requires you to manage Mailgun for bulk email (free to 1,000 emails, then $35/month for 50,000 sends) and infrastructure (~$15–30/month) . **Listmonk and MailCheap eliminate subscriber-based pricing entirely**—Listmonk is free to self-host with no limits, and MailCheap charges only for emails sent (~$4–6 per 40,000 emails on SES) . **Choose based on whether you prioritize discovery (Substack), paid-subscription economics (beehiiv, Ghost), or raw sending efficiency (Listmonk, MailCheap).**

---

**Made for writers, creators, newsletter operators, and developers building publishing infrastructure.**  
Let's make email newsletter software more open, sustainable, and creator-friendly.
