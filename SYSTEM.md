# ⚙️ 100 Startups — System & Processes

## The Stack (Default)
Every product ships with this unless there's a reason not to:

- **Framework:** Next.js 15+ (App Router)
- **Styling:** Tailwind CSS v4
- **Language:** TypeScript
- **Deploy:** Vercel (auto-deploy from GitHub)
- **Domain:** `[product].rushiraj.me` (subdomain pattern)
- **DB (if needed):** Supabase (same project, new table per product)
- **AI (if needed):** OpenAI API (gpt-4o-mini for cost efficiency)
- **Payments (if needed):** Razorpay (India) / Stripe (global)
- **Analytics:** Vercel Analytics or simple Supabase counter

## Design System
- **Fonts:** Inter (body) + Space Grotesk (headings) — or product-specific
- **Dark mode first** — looks better in screenshots, stands out on X
- **Accent color:** Unique per product (part of identity)
- **OG Image:** Every product gets a custom OG image (for X cards)
- **Mobile-first:** Everything must look good on phone screenshots

## Daily Process

### Morning (Research Phase)
1. Clawdbot scans X, Reddit, HN for today's pain point (or uses queued idea)
2. Idea is logged to `products/XXX-name.md` with spec
3. Rushi approves or pivots

### Build Phase (2-6 hours)
1. `npx create-next-app` or clone from template
2. Build core feature (ONE thing, done well)
3. Add OG image, favicon, analytics
4. Deploy to Vercel
5. Test on mobile

### Ship Phase (Evening)
1. Screenshot/screen recording
2. X post with live URL (Clawdbot drafts, Rushi approves)
3. Update TRACKER.md
4. Write `logs/day-XXX.md` post-mortem
5. Push to GitHub (public repo)

## Logging Protocol

### Daily Log Format (`logs/day-XXX.md`)
```markdown
# Day XXX — [Product Name]

## Idea
- **Source:** [Where we found the problem]
- **Problem:** [What sucks]
- **Solution:** [What we built]

## Build
- **Started:** HH:MM IST
- **Shipped:** HH:MM IST
- **Total time:** X hours
- **Blockers:** [What went wrong]
- **Decisions:** [Key choices made]

## Ship
- **URL:** [live link]
- **GitHub:** [repo link]
- **X Post:** [tweet link]

## Metrics (24hr)
- Views:
- Likes:
- Replies:
- URL clicks:
- Sign-ups (if applicable):

## Learnings
- [What we'd do differently]
```

### Product Spec Format (`products/XXX-name.md`)
```markdown
# [Product Name]

## One-liner
[What it does in one sentence]

## Problem
[Real problem this solves — with source/evidence]

## Solution
[How this product solves it]

## Features (MVP — Day 1)
- [ ] Core feature
- [ ] OG image + meta tags
- [ ] Mobile responsive
- [ ] Live URL

## Future (if it takes off)
- [ ] Feature X
- [ ] Monetization

## Tech
- Stack: [specific choices]
- APIs: [if any]
- DB: [if needed]
```

## Backup & Recovery

### Daily Backups (Automated)
- All code on GitHub (public repos)
- TRACKER.md + logs/ committed to clawd repo
- Supabase has automatic backups

### If Clawdbot Dies
- All context is in `100startups/` — any new session can pick up
- TRACKER.md has the full history
- Each day's log has everything needed to understand what happened
- Product specs have the full context for each build

### If Vercel Goes Down
- GitHub has all source code
- Can redeploy to any platform (Netlify, Cloudflare Pages)
- Domain DNS is on GoDaddy — just point CNAME elsewhere

### If We Hit a Wall
- Backup ideas list in `research/100-startups-product-ideas.md`
- "Quick ship" products that can be built in 1-2 hours
- Audience participation days ("you tell me what to build")
- Remix days (take an existing product, rebuild it better)

## Content Templates

### Daily X Post Format
```
Day XX/100 🚀

[Product Name] — [one-liner]

[1-2 sentences about the problem]

[Screenshot or demo]

Try it → [URL]

Built in [X] hours with AI agents.

#100StartupsIn100Days
```

### Weekly Recap Format
```
Week X of #100StartupsIn100Days

Products shipped: XX
Total users: XX
Revenue: $XX
Best performer: [Product]
Worst flop: [Product]
Hours coded: XX
Coffee consumed: ∞

Here's what I learned 🧵
```

## The Quality Bar — NON-NEGOTIABLE
This is what separates us from every other "build in public" challenge.

### What a product IS:
- **Real functionality** — actual logic, real data, real computation
- **Works without explanation** — land on it, instantly get value
- **Bookmarkable** — someone would come back to it tomorrow
- **State/persistence** — saves data, remembers users where it makes sense
- **Production UI** — looks like a funded team built it
- **Solves a real problem** — not a toy, not a joke, not a wrapper

### What a product IS NOT:
- ❌ A landing page with a form that calls GPT and shows a response
- ❌ A "ChatGPT wrapper" with a pretty skin
- ❌ A quiz that gives a funny result (unless the quiz itself is genuinely useful)
- ❌ Something that takes 30 seconds to use and never gets opened again
- ❌ A concept demo that "could become a product"

### The Test:
Would a stranger pay $5 for this? If yes, it ships. If no, raise the bar.

## The Non-Negotiables
1. **Every product gets a live URL.** No "coming soon."
2. **Every product gets an OG image.** No ugly link previews.
3. **Every product gets logged.** No memory gaps.
4. **Every day gets a post.** The streak is sacred.
5. **Every failure gets documented.** Authenticity > perfection.
6. **Every product passes the quality bar.** No filler. No throwaways.
