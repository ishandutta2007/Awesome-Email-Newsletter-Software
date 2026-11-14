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
- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## Sector Overview & Market Dynamics

The global email marketing and newsletter software market is valued at approximately **$13 billion** (with forecasts projecting growth beyond $25 billion by the early 2030s at a ~10–15% CAGR). The sector is **moderately fragmented**—anchor platforms and martech conglomerates command significant market share, yet no single platform dominates entirely as creator-centric publishers, self-hosted tools, and specialized niche ESPs maintain a thriving competitive long tail.

## SaaS/Hosted Platforms

| Product | Scale (Valuation / Revenue) | Description | Pricing (Starting) | Free Tier / Trial Limits |
|---------|-----------------------------|-------------|-------------------|--------------------------|
| **[Mailchimp](https://mailchimp.com/)** | **$12B valuation** (Acquired by Intuit; ~$800M+ revenue) | Industry-standard email marketing and automation platform for businesses and creators. | Essentials: **$13.00/month** (for 500 contacts); Standard: **$20.00/month** | **Free forever plan**: up to 500 contacts and 1,000 email sends/month (1 audience, 4-step automation); 14-day free trial on paid plans |
| **[Brevo](https://www.brevo.com/)** | **$1B+ (€1B+) valuation** (~$215M+ / €200M+ ARR) | Omnichannel email, SMS, and automation platform with unlimited contact storage. | Starter: **$9.00/month** (5,000 emails/month); Standard: **$31.50/month** (1,000 contacts, annual) | **Free forever plan**: 300 emails/day forever with unlimited contact storage |
| **[Substack](https://substack.com/)** | **$1.1B valuation** (~$45M revenue; ~$450M GMV) | Newsletter publishing platform with built-in recommendation and discovery network. | **$0 platform fee**; takes a **10% cut** of paid subscription revenue (+ Stripe processing fees) | **Free forever plan**: unlimited free subscribers, full publishing features, and email sending included |
| **[Campaign Monitor](https://www.campaignmonitor.com/)** | **$470M revenue** (Marigold SMB Email Suite) | Professional email marketing campaign builder and automation platform for teams and agencies. | Lite: **$47.00/month** (up to 1,000 contacts, 5,000 sends); Essentials: **$74.00/month** | **30-day free trial**: up to 500 contacts and 500 email sends (trial mode, no permanent free tier) |
| **[beehiiv](https://www.beehiiv.com/)** | **$225M valuation** (~$40M ARR) | Creator and media-focused newsletter platform with monetization tools and ad network. | Launch: **$0/month**; Scale: **$43.00/month** (billed annually, 0% subscription take rate) | **Free forever plan (Launch)**: up to 2,500 subscribers and unlimited email sends (excludes paid subscription paywall) |
| **[MailerLite](https://www.mailerlite.com/)** | **$90M valuation** (Acquired by Vercom for €84M) | Clean and intuitive email marketing software with landing page builders and automations. | Comfort: **$12.00/month** (up to 500 subscribers); Advanced: **$25.00/month** | **Free forever plan**: up to 250 subscribers and 2,500 emails/month (1 user, core features); 30-day free trial for premium features |
| **[Kit (ConvertKit)](https://convertkit.com/)** | **~$45M ARR** (Bootstrapped / Profitable) | Creator marketing platform built for professional bloggers, authors, and newsletter creators. | Creator: **$33.00/month** (billed annually for 1,000 subscribers; $39/mo monthly) | **Free forever plan**: up to 10,000 subscribers, unlimited email broadcasts, 1 visual automation, Kit badge |
| **[AWeber](https://www.aweber.com/)** | **~$20M–$50M revenue** (Bootstrapped) | Long-standing email marketing platform offering landing pages, list management, and autoresponders. | Lite: **$12.50/month** (billed annually for up to 500 subscribers; $15/mo monthly) | **Free forever plan**: up to 500 subscribers, 3,000 email sends/month, 1 email list profile, 1 landing page |
| **[Ghost (Pro)](https://ghost.org/)** | **~$11M ARR** ($900K+ MRR; Non-profit foundation) | Fully managed hosting for the open-source Ghost publishing and newsletter platform. | Starter: **$18.00/month** (billed annually, up to 1,000 members); Publisher: **$29.00/month** | **14-day free trial**: full feature access, no permanent free tier on hosted Ghost(Pro) |
| **[Buttondown](https://buttondown.com/)** | **~$1M ARR** (Bootstrapped / Indie) | Minimalist, Markdown-first newsletter service focused on simplicity and developer friendliness. | Basic: **$9.00/month** (up to 1,000 subscribers, 0% platform transaction cut) | **Free forever plan**: up to 100 subscribers, rich-text/Markdown sending, web archives, custom domain support |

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
