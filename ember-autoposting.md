# Ember — Auto-Posting System (v1)

Automated content distribution for pre-launch growth and post-launch engagement. Zero-cost channels only. No X/Twitter API dependency.

---

## 1. Channels (all free)

| Channel | API | Cost | Why |
|---|---|---|---|
| **LinkedIn** | Official (free) | $0 | Where investors and indie founders actually read long-form |
| **Bluesky** | Official (free, open) | $0 | Growing AI/tech audience, friendly to automation |
| **Threads** | Meta Graph API | $0 | Emerging, worth claiming presence |
| **RSS feed** | Self-generated | $0 | Feedly/Reader users (many investors) consume via RSS |
| **Newsletter** | Resend or Beehiiv | $0 until paid subs | Highest-value channel for the audience |
| **X/Twitter** | Manual (for now) | $0 | Copy-paste from admin dashboard a few times/week until revenue |

---

## 2. Architecture (bolts onto existing Ember stack)

```
┌────────────────────────────────────────────────────┐
│   INGESTION + ANALYSIS (already specced)           │
│   → writes enriched rows to `listings` table       │
└──────────────────────┬─────────────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────────────┐
│   POST SELECTOR (scheduled function, daily)        │
│   • Pulls listings where:                          │
│       - signal_score >= 70                         │
│       - not yet posted on any channel              │
│       - first_seen within last 7 days              │
│   • Picks top N per channel                        │
│   • Writes rows to `scheduled_posts` table         │
└──────────────────────┬─────────────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────────────┐
│   POST COMPOSER (Claude Haiku)                     │
│   • For each scheduled post, generates platform-   │
│     specific copy using the voice prompt           │
│   • Caches output in `scheduled_posts.content`     │
└──────────────────────┬─────────────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────────────┐
│   POSTER (scheduled function, 3x/day)              │
│   • Publishes due posts to each platform's API     │
│   • Logs success/failure, stores external IDs      │
│   • Retries on transient failures                  │
└──────────────────────┬─────────────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────────────┐
│   RSS + SITEMAP                                    │
│   • Static endpoints on the Next.js site:          │
│       /feed.xml (new high-signal listings)         │
│       /sitemap.xml (SEO)                           │
└────────────────────────────────────────────────────┘
```

---

## 3. Data model additions

### `scheduled_posts`
```sql
id                  uuid primary key
listing_id          uuid references listings(id)
channel             text   -- 'linkedin' | 'bluesky' | 'threads' | 'newsletter'
content             text   -- Claude-generated post body
status              text   -- 'draft' | 'scheduled' | 'posted' | 'failed' | 'skipped'
scheduled_for       timestamptz
posted_at           timestamptz
external_id         text   -- platform's post ID for tracking
external_url        text
error_log           text
created_at          timestamptz default now()
```

### `channel_credentials`
Stored encrypted. One row per connected account.
```sql
id                  uuid primary key
channel             text
access_token        text       -- encrypted
refresh_token       text       -- encrypted
expires_at          timestamptz
connected_at        timestamptz
```

---

## 4. Posting cadence (sane defaults)

- **LinkedIn:** 1 post/day, best weekday mornings
- **Bluesky:** 2-3 posts/day, spread across the day
- **Threads:** 1-2 posts/day
- **Newsletter:** 1x/week (Monday AM) — weekly digest, not single posts
- **RSS:** Updates in real time as listings are scored

Rate limits built in: never post the same listing twice on the same channel; wait 24h between posts on any single channel to avoid spam perception.

---

## 5. The Voice Prompt

This is what Claude follows when turning a listing into a post for each channel.

### System prompt

```
You are Ember's social writer. Ember is a deal flow platform that surfaces investable AI tools. Your job is to take a listing from Ember's database and write a single social media post about it.

Voice principles:

1. Editorial, not promotional. Ember is an intelligence source, not a hype account. Write like a thoughtful analyst sharing a find, not a marketer selling a product.

2. Specific over abstract. "An agent framework for scraping structured data from legal documents" beats "an innovative AI-powered solution." Always include what the tool actually does.

3. Honest signal. If you note why it caught Ember's attention, be specific (traction, team, differentiation). Don't gush. Investors smell hype instantly.

4. A bit dry, a bit warm. Think: the voice of a senior analyst who quietly likes their job. Occasional personality, never forced. No emojis unless the platform explicitly warrants one (Threads, Bluesky casual — yes; LinkedIn — no).

5. No clichés. Banned words: "revolutionary," "game-changer," "next level," "unlock," "supercharge," "leverage," "disrupt." Also banned: "Excited to share," "Thrilled to announce," "Check this out."

6. Always include the link back to the Ember listing page, with the appropriate UTM tag.

Platform-specific rules follow in the user prompt.
```

### User prompt template

```
Write a single post for {channel}.

LISTING DATA:
{listing_json}

PLATFORM RULES:
{platform_rules for the channel}

Return ONLY the post text (including the URL). No commentary, no markdown, no preamble.
```

### Platform rules

**LinkedIn:**
- 3-6 short paragraphs, line breaks between them
- Professional tone, appropriate for a VC/founder audience
- Lead with the specific thing about the tool
- No hashtags unless one is genuinely category-defining (max 2)
- End with the Ember link
- ~600-900 characters total

**Bluesky:**
- 280 character limit
- Casual but smart tone
- One clear hook + context + link
- Can use one emoji if it fits naturally (usually not)

**Threads:**
- 500 character limit
- Between LinkedIn formality and Bluesky brevity
- Slightly more personality allowed
- No hashtags

---

## 6. Example outputs (Cursor from earlier test)

**LinkedIn version:**
```
Ember spotted: Cursor.

A VSCode fork redesigned around AI pair-programming, aimed at professional software engineers. It's not a plugin — the editor itself is rebuilt to work with AI models as a first-class collaborator.

Signal: paid tiers live, enterprise customers include OpenAI, Shopify, Stripe, Instacart. Founding team has OpenAI pedigree. Direct competition with GitHub Copilot, but the product-level integration is the differentiator.

The interesting question for investors: moat. Underlying models (Claude, GPT) are table stakes. What compounds is editor integration depth and workflow lock-in. Cursor seems to know this.

Full listing on Ember: [ember.fund/tool/cursor?utm_source=linkedin]
```

**Bluesky version:**
```
Ember spotted: Cursor.

VSCode fork rebuilt around AI pair-programming. Enterprise paying customers (OpenAI, Stripe, Shopify) and a team with OpenAI roots. Competes with Copilot, bets on editor-level depth as the moat.

[ember.fund/tool/cursor?utm_source=bluesky]
```

**Threads version:**
```
Ember spotted: Cursor — a VSCode fork rebuilt for AI pair-programming.

What's notable: it's not a plugin wrapping Copilot. The editor itself is redesigned around AI as a collaborator. Paying enterprise customers already (OpenAI, Shopify, Stripe). Founding team with OpenAI experience.

The question is whether editor-depth creates a real moat against Microsoft's distribution.

[ember.fund/tool/cursor?utm_source=threads]
```

---

## 7. Admin override

The admin dashboard shows all scheduled posts before they go out:

- Preview each channel's version
- Edit the text (the edit is saved and used instead of the AI draft)
- Skip a post (won't publish)
- Regenerate (re-prompt Claude for a fresh version)
- Approve-and-send-now

Early on, you probably want to review each post before it publishes. Later, once the voice is dialed in, you can flip a switch to auto-approve high-signal listings (score > 85) and manually review the rest.

---

## 8. Growth measurement

Every link posted carries a UTM tag: `?utm_source={channel}&utm_campaign=autopost`.

In the admin dashboard, track per channel:
- Posts published
- Click-throughs to Ember
- Newsletter signups attributed
- Cost per signup (for LinkedIn/Bluesky = $0, so infinite ROI)

After 4-6 weeks live, you'll know which channels matter and can kill the dead weight.

---

## 9. Build order (when to add this)

This system is **v1.1**, not v0.1. Don't build it until:

1. The core ingestion + analysis pipeline is running
2. The public directory is live with at least ~100 real listings
3. The landing page has been collecting waitlist signups for a few weeks

Then this layer turns "Ember has a website" into "Ember has a presence" — and drives waitlist-to-product-conversion once you launch paid tiers.

**Estimated build time for this layer:** 1-2 weeks on top of the core MVP.

---

## 10. X/Twitter — the deferred case

When Ember has revenue (even $500 MRR), the X API Basic tier at $100/month becomes worth it:
- X is still where AI-investor Twitter lives
- The same `scheduled_posts` system just needs a new channel handler
- Drop-in, one new function, ~2 hours of work

For now: manually copy the best LinkedIn/Bluesky posts to X 2-3x/week. Takes 5 minutes. Covers the channel without the cost.
