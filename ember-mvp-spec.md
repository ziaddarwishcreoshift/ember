# Ember — MVP Technical Specification (v0.1)

*AI deal flow platform. Directory + weekly newsletter. Next.js + Supabase.*

---

## 1. Scope

### In scope (v0.1)
- Automated ingestion of AI tools from public data sources
- AI-powered analysis pipeline (Claude API) that categorizes, scores, and summarizes each tool
- Public directory with search and filters
- Individual tool detail pages
- Free newsletter signup
- Weekly automated newsletter generation (Claude-assisted)
- Basic admin dashboard for manual review/curation
- Landing page with value prop for both sides

### Out of scope (saved for v1.0 / v2.0)
- Paid investor subscriptions / Stripe
- Maker claim flow
- Messaging / intros
- Deal tracking / success fees
- Firm/multi-seat tier
- API access

### Success criteria for v0.1
- **Technical:** platform runs automated ingestion daily without manual intervention
- **Quality:** 80%+ of listings have accurate categorization and a useful summary
- **Volume:** ~500-1,000 AI tools indexed within first month
- **Audience:** 500+ newsletter signups in first 60 days post-launch
- **Signal:** measurable investor interest (inbound inquiries, high open rates on newsletter, qualitative feedback)

---

## 2. Architecture overview

```
┌─────────────────────────────────────────────────────────────┐
│                    DATA SOURCES                              │
│  Product Hunt API • GitHub API • HN API • Manual (admin)    │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│    INGESTION JOBS (Supabase Scheduled Functions, daily)     │
│  • Fetch new items daily from each source                   │
│  • Deduplicate by URL/name                                  │
│  • Stage raw data in Supabase `raw_listings` table          │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│            AI ANALYSIS PIPELINE (Claude API)                │
│  • Category tagging (dev tool, consumer, vertical, etc.)    │
│  • Stage estimation (pre-revenue, early, growth)            │
│  • Summary generation (2-3 sentence investor pitch)         │
│  • Signal scoring (growth indicators, differentiation)      │
│  • Write to Supabase `listings` table                       │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              NEXT.JS APP (Netlify-hosted)                   │
│  • Public directory (SSR, fast, SEO-optimized)              │
│  • Individual listing pages                                 │
│  • Newsletter signup                                        │
│  • Admin dashboard (gated via Supabase Auth)                │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│         WEEKLY NEWSLETTER GENERATION                         │
│  • Pull top N listings from past 7 days                     │
│  • Claude-assisted edition writeup                          │
│  • Send via Resend or similar                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Tech stack

| Layer | Choice | Why |
|-------|--------|-----|
| Framework | **Next.js 14+ (App Router)** | SSR for SEO, great DX, works well on Netlify |
| Hosting | **Netlify** (Next.js app) | Solid Next.js support, predictable pricing, clean DX |
| Database | **Supabase (Postgres)** | All-in-one: DB + auth + scheduled functions + storage in one service |
| Auth | **Supabase Auth** | Built-in, for admin dashboard in v0.1 |
| AI | **Anthropic Claude API** (Haiku for ingestion, Sonnet for newsletter) | Quality/cost balance |
| Email | **Resend** | Clean API, cheap, reliable |
| Scraping / jobs | **Supabase Edge Functions** (scheduled) + `fetch` / `cheerio` | Server-side, rate-limit friendly, runs on Supabase's cron |
| Analytics | **Plausible** or **Netlify Analytics** | Privacy-friendly, lightweight |
| Monitoring | **Sentry** (free tier) + Supabase logs | Error tracking |

### Estimated monthly operating cost
- Netlify: $0 (starter) or $19 (pro, recommended once you have traffic)
- Supabase: $0 (free tier) or $25 (pro)
- Claude API: $50-200 depending on volume
- Resend: $0 (free up to 3k/mo) or $20
- Domain: $10-100/year
- **Total: ~$80-280/mo at modest scale**

---

## 4. Data model

Core tables in Supabase (Postgres). Only the essentials for v0.1.

### `raw_listings`
Staging table for scraped data before AI processing.
```sql
id              uuid primary key
source          text  -- 'product_hunt' | 'github' | 'hacker_news' | 'manual'
source_id       text  -- original ID from source (for dedup)
source_url      text
name            text
description     text
raw_data        jsonb -- full source payload for reference
fetched_at      timestamptz default now()
processed       boolean default false
processed_at    timestamptz
```

### `listings`
Cleaned, enriched, investor-facing records.
```sql
id                  uuid primary key
slug                text unique
name                text
tagline             text
description         text             -- Claude-generated investor summary
url                 text
logo_url            text
category            text             -- from enum
subcategories       text[]
stage_estimate      text             -- 'pre_revenue' | 'early_revenue' | 'growth' | 'unknown'
signal_score        int              -- 0-100, internal ranking
signals             jsonb            -- {stars, launch_date, comments, etc.}
source              text
source_url          text
first_seen_at       timestamptz
last_updated_at     timestamptz
featured            boolean default false
status              text             -- 'active' | 'hidden' | 'duplicate'
raw_listing_id      uuid references raw_listings(id)
```

### `newsletter_subscribers`
```sql
id                  uuid primary key
email               text unique
role                text             -- 'investor' | 'maker' | 'both' | 'unknown'
subscribed_at       timestamptz default now()
confirmed_at        timestamptz
unsubscribed_at     timestamptz
preferences         jsonb            -- future: thesis filters
```

### `newsletter_editions`
```sql
id                  uuid primary key
sent_at             timestamptz
subject             text
content_html        text
content_markdown    text
listings_included   uuid[]
stats               jsonb            -- opens, clicks (synced from Resend)
```

### `admin_users`
Small table (or use Supabase Auth's built-in user table with a role column) for admin access. In v0.1, just you.
```sql
id              uuid primary key references auth.users(id)
email           text
role            text default 'admin'
created_at      timestamptz default now()
```

### Enumerations / taxonomy (stored in code, not DB)
Categories (Claude uses these): `dev_tools`, `consumer_ai`, `vertical_saas`, `infrastructure`, `agents`, `content_creation`, `data_analytics`, `creative`, `productivity`, `other`

---

## 5. Data sources — specifics

### Product Hunt
- **Method:** Official GraphQL API (requires free dev key)
- **Cadence:** Daily job, fetch posts from last 24 hours filtered by AI-related topics
- **Fields to capture:** name, tagline, description, URL, image, upvotes, maker info, launch date

### GitHub trending
- **Method:** GitHub API (`/search/repositories` with filters: created in last 30 days, sorted by stars, AI-related keywords)
- **Cadence:** Daily
- **Fields:** repo name, description, stars, forks, topics, homepage URL, owner, created date
- **Filter:** focus on repos that look like products (have homepage URL, not just libraries)

### Hacker News
- **Method:** HN Algolia API (free, no auth)
- **Cadence:** Daily
- **Fields:** title, URL, points, comment count, submitter, posted date
- **Filter:** Show HN posts tagged or keyword-matched to AI

### X/Twitter (deferred / manual only for v0.1)
- Admin dashboard has a "Quick Add" form where you paste a tweet URL or product URL and it enters the ingestion pipeline
- Revisit automated ingestion once revenue justifies the API cost

### Deduplication
- Primary key: `source` + `source_id`
- Secondary dedup: fuzzy match on domain + name across sources (one tool might appear on PH, HN, and GitHub)
- Admin can manually merge duplicates from dashboard

---

## 6. AI analysis pipeline

For each `raw_listing` that hasn't been processed:

### Step 1: Fetch additional context (optional)
- Scrape the tool's landing page (title, meta description, hero copy) to enrich raw data
- If GitHub, fetch README excerpt

### Step 2: Claude analysis
Single API call per listing using Claude Haiku for cost. Prompt returns structured JSON:

```
{
  "is_ai_product": true/false,  // filter out false positives
  "name": "...",                  // cleaned
  "tagline": "...",               // 1 sentence
  "description": "...",           // 2-3 sentence investor-facing summary
  "category": "dev_tools",        // from enum
  "subcategories": ["agents", "productivity"],
  "stage_estimate": "pre_revenue",
  "signal_score": 62,             // 0-100
  "signal_reasoning": "...",      // short explanation
  "red_flags": ["..."],           // optional
  "investability_notes": "..."    // what an investor would care about
}
```

### Step 3: Write to `listings` table
- If `is_ai_product` is false, mark as hidden (keeps the table clean)
- Otherwise, insert/update the listing

### Cost management
- Haiku at ~$0.25/M input + $1.25/M output tokens
- Each listing ~= 2-4k tokens in, 500-1k tokens out
- Rough cost: ~$0.002 per listing. 1000 listings = $2. Very affordable at v0.1 scale.

---

## 7. Public site — pages & routes

| Route | Purpose |
|-------|---------|
| `/` | Landing page — value prop, newsletter signup, "latest" preview |
| `/directory` | Full searchable directory, filter by category/stage/date |
| `/tool/[slug]` | Individual tool detail page |
| `/newsletter` | Past editions archive |
| `/about` | About Ember, the mission, the curation philosophy |
| `/admin` | Gated admin dashboard |

### Landing page structure (draft)
1. Hero: "Deal flow for the AI era. Every investable AI tool, surfaced and summarized — delivered weekly."
2. Visual: animated/screenshot of directory
3. Three value props (one for investors, one for makers, one for "stay in the loop")
4. Social proof section (empty at launch — placeholder for future logos/testimonials)
5. Newsletter signup CTA
6. "Latest additions" strip — 6-8 recent high-signal listings
7. FAQ
8. Footer

### Directory page
- Filters: category, stage, source, date range
- Sort: newest, highest signal, most discussed
- Each card: logo, name, tagline, category badge, stage badge, signal score, "View" button
- Pagination or infinite scroll

### Tool detail page
- Name, tagline, logo, CTA to visit site
- Claude-generated investor summary
- Category and stage tags
- Signal score with reasoning
- Signals/data from sources (launch date, stars, upvotes, etc.)
- "Spotted via" (source attribution)
- Share buttons

---

## 8. Admin dashboard

Gated via Supabase Auth (just you for now — add more admins later by adding their user IDs to `admin_users`).

Pages:
- **Pending review** — newly ingested listings awaiting approval
- **All listings** — search/edit/hide any listing
- **Manual add** — paste URL, triggers ingestion manually
- **Newsletter editor** — compose next edition, pick featured listings, auto-generate draft via Claude
- **Subscribers** — basic view of newsletter list, export CSV
- **Analytics** — signups per day, top-clicked listings, etc.

---

## 9. Weekly newsletter

### Flow
1. Sunday evening: system generates draft for Monday send
2. Admin reviews in dashboard, edits as needed
3. Monday morning: send via Resend
4. Stats auto-sync back over following 48 hours

### Content structure (standard template)
- **Intro (2-3 lines)** — theme of the week, maybe a notable trend
- **5-8 featured listings** — handpicked from this week's highest-signal ingests
- **"Also spotted"** — 5-10 more, shorter format
- **One meta-insight** — "what we noticed this week" (trend, category heating up)
- **Footer** — share/forward CTA, unsubscribe

### Claude's role
Generate the first draft: pick featured listings by signal score, write the intro and meta-insight, format everything. Admin polishes.

---

## 10. Build phases & timeline

Now that timeline isn't a hard constraint, but having milestones helps.

### Phase 1 — Foundation (~1 week)
- Next.js project setup, Supabase connected, schema deployed
- Basic auth for admin
- Landing page (static, no data yet)
- Newsletter signup working (email → Supabase → Resend)

### Phase 2 — Ingestion pipeline (~1-2 weeks)
- Product Hunt integration
- Hacker News integration
- GitHub integration
- Dedup logic
- Scheduled jobs running

### Phase 3 — AI analysis (~1 week)
- Claude prompt designed and tested
- Pipeline: raw → analyzed → listings
- Quality checks: manual spot-check 50 listings for accuracy

### Phase 4 — Public site (~1-2 weeks)
- Directory page with filters
- Tool detail pages
- Polished landing page
- SEO basics (meta tags, sitemap, robots)

### Phase 5 — Admin + newsletter (~1 week)
- Admin dashboard functional
- Newsletter generation flow
- First manual newsletter sent to seed list

### Phase 6 — Pre-launch polish (~1 week)
- Final design pass
- Analytics
- Legal pages (privacy, terms, unsubscribe)
- Test ingestion with 500+ real listings

**Total realistic build time: 6-8 weeks at reasonable pace.** Can be faster with intense focus, slower if fitting around client work.

---

## 11. Launch checklist

- [ ] Domain secured (even a placeholder — `getember.app`, `ember.deals`, etc.)
- [ ] 500+ listings ingested and reviewed
- [ ] Landing page live and looking clean
- [ ] Newsletter system tested end-to-end
- [ ] Privacy policy + ToS published
- [ ] Analytics tracking
- [ ] Seed list of 50-100 interested investors (from your existing network / pre-launch outreach)
- [ ] First newsletter edition drafted and sent to seed list for feedback
- [ ] Product Hunt launch page prepared
- [ ] Twitter/X announcement thread drafted

---

## 12. Known risks & open questions

### Risks
- **Quality control at scale:** Claude analysis is good but not perfect. Plan for manual spot-checking early to catch systematic errors before they pollute the directory.
- **Source ToS:** some sources (especially Twitter) have ToS restrictions. Stick to official APIs where possible. Document what's scraped and why.
- **False positives:** lots of "AI" in names that aren't real AI products. The `is_ai_product` filter + admin review catches this.
- **Cost creep:** Claude API usage can spike if ingestion runs away. Add daily budget caps and monitoring from day one.

### Open questions to resolve during build
- Do we want to show signal scores publicly, or keep them internal?
- How aggressive should the auto-hide filter be? Better to over-filter (miss some real AI tools) or under-filter (show noise)?
- What's the right balance between automated ingestion and manual curation in newsletter picks?

---

## 13. What's next after v0.1 ships

Once v0.1 is live and generating signal (newsletter signups, directory traffic, inbound maker interest), the roadmap to v1.0 is:

1. Paid investor tier (Stripe, gated features — thesis alerts, contact unlock, advanced filters)
2. Maker claim flow (verification, profile management)
3. Messaging / intro system (basic first)
4. Featured listing upgrades
5. Search improvements (embeddings-based semantic search)
6. More data sources (IndieHackers, Reddit, specific Slack communities via partnerships)

But: don't build any of this until v0.1 proves the audience exists.
