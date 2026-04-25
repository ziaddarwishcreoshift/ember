# AI Tools Investor Platform — Business Plan (Lean)

*Working document — v0.1. Name TBD.*

---

## 1. One-line pitch

**For investors hunting AI deal flow and makers seeking capital, [Platform] is an AI-powered intelligence feed that surfaces investable AI tools across all stages — from pre-revenue indie projects to revenue-generating startups — before the rest of the market sees them.**

---

## 2. The problem

**For investors:**
AI is the hottest investment category of the decade, but deal flow is chaotic. Serious deals are fragmented across Twitter/X, Product Hunt, GitHub, IndieHackers, AngelList, private Slack groups, and warm intros. Mid-tier angels and micro-acquirers — not top-tier VCs with established networks — struggle to find high-quality, stage-appropriate AI deals without spending hours per week on manual sourcing. They either over-pay (chasing hyped rounds) or miss gems (never find the indie tool doing $15k MRR quietly).

**For makers:**
Thousands of indie developers and small teams are shipping AI tools right now. Most have no network access to investors. They don't know which angels specialize in AI, don't have warm intros, and find AngelList overwhelming. Getting a first check or acquisition offer remains a game of who-you-know. Meanwhile, solid products with real revenue go un-funded or get sold for a fraction of their value on generic marketplaces like Flippa.

**Current alternatives and why they fall short:**
- **MicroAcquire / Acquire.com** — acquisitions only, requires real revenue, not AI-specific
- **AngelList / Wellfound** — dominated by established startups, hard for indie makers to surface
- **Product Hunt** — great discovery, zero investor connection
- **Twitter/IndieHackers** — organic discovery but no structure, luck-based
- **Warm intros** — the closed loop most deals still happen in

There's no platform built specifically for **"AI-native deal flow, stage-agnostic, indie-friendly."** That's the gap.

---

## 3. The solution

An AI-powered intelligence platform that:

1. **Automatically tracks** AI tools across Product Hunt, GitHub trending, X/Twitter launches, IndieHackers milestones, and Hacker News Show HN posts
2. **Uses Claude** to analyze each tool — categorizes by niche (dev tools, vertical SaaS, consumer, etc.), estimates stage and traction, scores investment signals
3. **Publishes curated feeds** — a public directory, weekly investor newsletter, rankings, and trend reports
4. **Lets makers claim listings** — verify their product, add details, signal interest in investment/acquisition, upgrade for featured placement
5. **Lets investors subscribe to theses** — pre-revenue indie tools, $1k-10k MRR AI SaaS, dev-tools only, vertical AI, etc. — and get matched deal flow
6. **Facilitates intros** — private messaging between verified investors and makers, with deal tracking and optional success fee on closed deals

### Key capabilities (v1)
- Automated AI tool discovery + enrichment pipeline
- Claude-powered analysis and categorization
- Public directory with filters and search
- Maker claim/verification flow
- Investor subscription with thesis-based filtering
- Weekly curated newsletter
- Direct messaging + intro tracking

---

## 4. Target customer

### Investor side (primary revenue)
- **Angel investors** writing $5k-$100k checks specifically into AI
- **Micro-acquirers** looking for indie tools to buy in the $10k-$500k range (MicroAcquire-style buyers)
- **Early-stage fund scouts and solo GPs** at AI-focused funds
- **Strategic buyers** — existing SaaS companies looking to acqui-hire or buy complementary AI tools
- **Where they hang out:** Twitter/X (#buildinpublic, AI VC Twitter), IndieHackers, MicroAcquire, AngelList, niche Slack communities, Substack investor newsletters

### Maker side (supply)
- **Indie AI tool builders** (solo devs, 1-3 person teams)
- **Small AI SaaS operators** ($500-$50k MRR range)
- **Early-stage AI startups** (post-MVP, pre-Series A)
- **Where they hang out:** Twitter/X, IndieHackers, Product Hunt, Hacker News, r/SideProject, WIP.co, small-bets communities

---

## 5. Market

### Size (rough, honest estimates)
- **AI investment activity:** Global AI startup funding was estimated at $80-100B in 2024-2025. Even if 1% of deal flow happens at indie/micro-acquisition scale, that's $800M-$1B in annual deal value in the target range.
- **Active angel investors globally:** ~300,000+, with a growing subset focused on AI
- **Active AI tool makers:** harder to count, but Product Hunt alone sees 50-100 AI launches weekly; GitHub has millions of AI-related repos

### Competitors
| Platform | Focus | Gap vs. this product |
|----------|-------|---------------------|
| MicroAcquire / Acquire.com | Acquisitions, revenue-generating | Not AI-specific, requires established revenue, no pre-revenue side |
| AngelList / Wellfound | Startup fundraising | Dominated by established names, indie makers don't surface, not AI-specific |
| Flippa | Websites/app sales | Low-quality, generic, not AI-focused |
| Product Hunt | Launch discovery | No investor layer, no deal flow |
| There's An AI For That / Futurepedia | AI tool directories | Consumer discovery, not investor-oriented |

**Positioning:** "The AI-native deal flow platform — where every listing is an AI tool, and every subscriber is actively looking for AI deals."

### Why now
- AI investment activity at all-time highs
- Explosion of indie AI makers (thousands launching monthly via AI wrappers, agents, vertical tools)
- Infrastructure for automated discovery has matured (Claude API, web scraping tools, cheap compute)
- Existing platforms (AngelList, MicroAcquire) are generalist — window for AI-specialist player to claim the category

---

## 6. Business model

### Revenue streams

**1. Investor subscriptions (primary day-one revenue)**
- **Free tier:** public directory browse, weekly newsletter, basic filters
- **Pro tier ($49/mo or $490/yr):** full deal flow, advanced filters, thesis-based alerts, maker contact unlocks, historical data, deal tracker
- **Firm tier ($149/mo or $1,490/yr):** multi-seat access, API access, custom thesis matching, priority intros

**2. Maker featured listings**
- Free basic listing (after claim + verification)
- Featured placement: $99 one-time for 30-day homepage feature, or $29/mo for persistent "Verified" badge + priority in investor feeds

**3. Success fees on closed deals**
- 3-5% on deals closed through intros made via the platform
- Enforced via Terms of Service (subscribers agree) + self-reporting + optional deal verification service
- Treat this as upside, not base revenue

### Pricing rationale
- Investor subs priced below typical VC tools ($149+/mo norm) to attract mid-tier angels
- Maker fees low enough that indie makers will pay, high enough to self-select serious listings
- Success fees benchmarked against platforms like Acquire (5-10% range)

### Unit economics (early-stage estimates)
- **Investor CAC:** ~$50-150 via content/SEO, higher if paid ads
- **Investor LTV:** ~$500-1,500 (assuming 12-24 month avg retention at Pro tier)
- **Gross margin:** 85%+ (software, some Claude API costs)
- **Main costs:** Claude API (~$100-500/mo at early scale), hosting ($20-100/mo), scraping infra, domain/email

---

## 7. Go-to-market

### Phase 1 — Stealth build + content seeding (months 1-2)
- Build the platform's automated discovery engine first (no public site yet)
- Start publishing a free Substack/X account: "AI tools worth watching this week" — based on data the platform generates
- Build an email list of investors interested in AI deal flow (target: 500 signups pre-launch)
- Soft-launch to pre-list

### Phase 2 — Public launch (month 3)
- Launch on Product Hunt (irony is, your target audience lives there)
- Launch on Hacker News (Show HN)
- Launch threads on X/Twitter, targeting AI investor and indie maker hashtags
- Reach out to AI-focused newsletters for cross-promotion (Ben's Bites, The Rundown, etc.)

### Phase 3 — Growth (months 4-12)
- **Content engine:** weekly AI-tool teardowns, "deals that closed" recaps, trend reports, rankings
- **SEO:** target long-tail queries ("buy AI SaaS", "invest in AI startups", "AI tools for sale")
- **Partnerships:** integrate with or cross-promote to MicroAcquire, Product Hunt, indie newsletters
- **Community:** free Slack/Discord for verified investors and makers — drives retention

### First 100 investors (concretely)
- 30 from pre-launch email list (via content)
- 20 from Product Hunt / Hacker News launch
- 20 from Twitter outreach (AI-focused angels, posted publicly)
- 20 from referrals / cross-promotion with niche newsletters
- 10 inbound from SEO content

### Retention strategy
- Weekly newsletter drives habit loop
- Alerts on matching deals = "checked again this week" behavior
- Historical data (trend reports) = reason to stay subscribed even in slow weeks
- Community = social lock-in

---

## 8. Roadmap

### v0.1 — MVP (first build phase)
- Automated discovery pipeline (1-2 data sources: start with Product Hunt + GitHub trending)
- Claude analysis pipeline (categorization, scoring)
- Public directory with filters
- Email list + weekly newsletter generation
- Simple maker claim form
- Stripe integration for paid tier (even if empty at first)
- Goal: validate that investors will subscribe for this

### v1.0 — Public launch
- Full data sources (PH, GitHub, X, IndieHackers, HN)
- Maker dashboard (claim, update, upgrade)
- Investor dashboard (thesis setup, saved searches, alerts)
- Messaging / intro flow
- Featured listing upgrade flow

### v2.0 — Post product-market fit (months 6-12)
- Deal tracking / success fee enforcement flow
- API access for firm tier
- Deal rooms (document sharing, basic DD support)
- Expanded data: private scraping, API partnerships, estimated revenue data
- International expansion (non-US investors)

---

## 9. Team

**Solo founder:** web and e-commerce developer, technical build capacity, AI-assisted development via Claude ecosystem.

**Gaps to address:**
- Investor network / industry credibility: will need to build via content and cold outreach; potential to bring on an advisor with VC/angel credibility
- Marketing/content: will need to commit to weekly content cadence — this is the primary growth lever
- Legal/ToS for success fee enforcement: one-time consultation needed before launching paid tiers

**Compensation for gaps:**
- Content: commit to 1 high-quality piece per week, use AI to assist drafting
- Advisors: offer small equity grants (0.25-0.5%) to 1-2 AI investors willing to advise
- Legal: budget $500-1,500 for one-time ToS/contracts review

---

## 10. Risks & unknowns

**1. Chicken-and-egg liquidity**
- *Risk:* Investors don't subscribe because listings feel thin; makers don't claim because no investor attention
- *Mitigation:* Automated listings solve the "ghost town" problem at launch. Content-first approach builds investor audience before the marketplace needs liquidity.

**2. Scraping / ToS risks**
- *Risk:* Data sources (Product Hunt, Twitter) change APIs or enforce ToS restrictions
- *Mitigation:* Diversify sources from day one. Use official APIs where available. Treat scraped data as enrichment, not core value.

**3. Success fee enforcement**
- *Risk:* Users close deals off-platform to avoid fees
- *Mitigation:* Don't build business around success fees. Treat as upside. Main revenue = subs.

**4. Existing players pivot to this**
- *Risk:* MicroAcquire adds AI-specific filters; AngelList launches AI-native product
- *Mitigation:* Move fast. Build specialist reputation and content moat. Data advantage (historical tracking) compounds over time.

**5. Solo founder burnout / bandwidth**
- *Risk:* Client work + this + content + community = unsustainable
- *Mitigation:* Use AI aggressively. Automate everything possible. Set clear weekly time budget. Don't over-scope v1.

**6. AI hype cycle cools**
- *Risk:* AI investment enthusiasm wanes, addressable market shrinks
- *Mitigation:* Even in a cooler market, AI will remain a significant investment category. Platform can expand to adjacent categories (dev tools, vertical SaaS) if needed.

---

## 11. What we need next

### Immediate next steps
1. **Name and domain** — lock in before building
2. **Pick initial niche scope** — decide on starting data sources (recommend: Product Hunt AI + GitHub trending AI for v0.1)
3. **MVP spec** — detailed feature list for the 4-6 week build
4. **Content plan** — start Twitter + newsletter in parallel with build, even before public launch
5. **Legal basics** — ToS, privacy policy, success fee terms

### Milestones (next 6 months)
- **Month 1-2:** Build MVP, seed content begins
- **Month 3:** Public launch, target 500 free + 25 paid investor subs by end of month
- **Month 4-6:** Grow to 2,000 free + 150 paid subs, first closed deal, iterate based on usage data

### Success signals to watch
- **Investor sub conversion rate** (free → paid): healthy is 3-7%
- **Weekly active investors:** aim for 40%+ of paid subs checking weekly
- **Maker claim rate:** % of auto-listed tools that get claimed by their makers — sign of reach and credibility
- **Deal velocity:** intros made per week, closed deals per quarter
