# API Architecture & Integration Spec

## Overview
The system has 3 stages: Research, Generate, and Produce. Each stage uses different APIs.

---

## Stage 1: Research (Data Collection)

### Search APIs (run in parallel)

**1. Web Search — Perplexity API (preferred) or Tavily**
Purpose: Find trending AI tools/features from the last 7 days.

Queries to run each cycle:
```
- "[tool name] announcement [current month] [year]"
- "AI marketing agencies trending [current month] [year]"
- "Claude OR ChatGPT OR Gemini new feature [current month] [year]"
- "AI agency operations automation [current month] [year]"
- "AI tools agency owners [current month] [year]"
```

Recommended: Perplexity Sonar API (`sonar` model)
- Endpoint: `https://api.perplexity.ai/chat/completions`
- Returns: search results with citations
- Pricing: ~$1/1000 requests on sonar

Alternative: Tavily Search API
- Endpoint: `https://api.tavily.com/search`
- Returns: structured search results with content
- Pricing: 1000 free searches/mo, then $0.01/search

**2. Reddit API**
Purpose: Check what agency owners are actually discussing.

Subreddits to monitor:
```
r/digital_marketing
r/SEO
r/marketing
r/agency
r/artificial
r/ChatGPT
r/ClaudeAI
```

Endpoint: Reddit JSON API (no auth needed for read-only)
- `https://www.reddit.com/r/{subreddit}/hot.json?limit=25`
- `https://www.reddit.com/r/{subreddit}/search.json?q={query}&sort=new&t=week`

Or use authenticated Reddit API for higher rate limits:
- Register app at https://www.reddit.com/prefs/apps
- OAuth2 flow for `read` scope

**3. X/Twitter (optional, adds cost)**
Purpose: Check virality signals from AI Twitter.

Options:
- X API v2 (Basic tier $100/mo, 10k tweets/mo read)
- Or skip and use Perplexity to search for "trending on X" + topic

---

## Stage 2: Generate (Idea Creation)

### Claude API (Anthropic)
Purpose: Generate lead magnet ideas from research data.

```
POST https://api.anthropic.com/v1/messages

{
  "model": "claude-sonnet-4-6",
  "max_tokens": 4096,
  "system": "{{SYSTEM_PROMPT from system-prompt.md}}",
  "messages": [
    {
      "role": "user",
      "content": "Generate 5 lead magnet ideas based on the research data provided."
    }
  ]
}
```

- Use `claude-sonnet-4-6` for idea generation (fast, cheap, good enough)
- Use `claude-opus-4-6` only for final PDF/ebook writing (higher quality)
- Pricing: Sonnet ~$3/$15 per 1M tokens in/out

### Feedback Loop
After Jordan rates ideas:
1. Store ratings in database (see `feedback-schema.json`)
2. On next run, inject top-rated patterns + anti-patterns + covered topics into system prompt
3. The system prompt already has placeholders for this: `{{FEEDBACK_HISTORY}}`, `{{COVERED_TOPICS}}`

---

## Stage 3: Produce (PDF/Ebook Generation)

### Claude API → Markdown → PDF

**Step 1: Generate content**
```
POST https://api.anthropic.com/v1/messages

{
  "model": "claude-opus-4-6",
  "max_tokens": 8192,
  "system": "You are a lead magnet copywriter for 8FA...",
  "messages": [
    {
      "role": "user",
      "content": "Write the full lead magnet based on this idea: {{SELECTED_IDEA}}. Output as markdown."
    }
  ]
}
```

**Step 2: Convert to PDF**
Options (pick one):
- **Puppeteer/Playwright** — Render markdown as HTML, print to PDF. Most control over design.
- **md-to-pdf** (npm package) — Simple, supports custom CSS.
- **WeasyPrint** (Python) — CSS-based PDF generation, good for branded templates.
- **React-PDF** — If building in React, render components directly to PDF.

**Step 3: Apply branding**
- Use a base HTML/CSS template with 8FA branding (logo, colors, fonts)
- Inject the generated markdown content into the template
- Render to PDF

---

## Recommended Tech Stack

| Component | Recommendation | Why |
|-----------|---------------|-----|
| Backend | Node.js or Python | Both have good SDK support for all APIs |
| LLM | Anthropic Claude API | Already using Claude, best for this use case |
| Search | Perplexity Sonar API | Real-time search, cheaper than running your own |
| Reddit | Reddit JSON API | Free, no auth needed for read-only |
| Database | PostgreSQL or Supabase | Store feedback, history, generated content |
| PDF | Puppeteer or WeasyPrint | Most control over branded output |
| Hosting | Vercel / Railway / Fly.io | Simple deployment |
| Scheduling | Cron job or Inngest | Weekly automated runs |

---

## API Keys Needed
1. **Anthropic API key** — https://console.anthropic.com/
2. **Perplexity API key** — https://docs.perplexity.ai/
3. **(Optional) Reddit API credentials** — https://www.reddit.com/prefs/apps
4. **(Optional) X API key** — https://developer.x.com/

---

## Cost Estimate (per weekly run)
| API | Est. Cost |
|-----|-----------|
| Perplexity (5 searches) | ~$0.01 |
| Claude Sonnet (idea gen) | ~$0.05 |
| Claude Opus (PDF writing) | ~$0.50 |
| Reddit API | Free |
| **Total per run** | **~$0.56** |
| **Monthly (4 runs)** | **~$2.25** |
