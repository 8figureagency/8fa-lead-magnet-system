# API Architecture

## Overview

The system runs in 4 stages. Each stage calls specific APIs.

```
[1. RESEARCH] → [2. GENERATE IDEAS] → [3. RATE & LEARN] → [4. PRODUCE PDF]
```

---

## Stage 1: Research (Trending Topic Discovery)

**Goal:** Gather raw trending data from the last 7 days.

### APIs to Call (in parallel)

**1a. Web Search — Perplexity API (preferred) or Google Custom Search**
Run these queries (replace `{month}` and `{year}` with current):
- `AI tools agency operations trending {month} {year}`
- `Claude OR ChatGPT new feature {month} {year}`
- `AI automation marketing agency {month} {year}`
- `MCP server marketing tools {month} {year}`

```
POST https://api.perplexity.ai/chat/completions
{
  "model": "sonar",
  "messages": [
    { "role": "user", "content": "What AI tools and features have launched or gone viral in the last 7 days that would matter to marketing agency owners? Focus on operational efficiency tools, not marketing tactics. Include specific dates, data points, and virality signals." }
  ]
}
```

**1b. Reddit API (optional, adds virality signal)**
Subreddits to monitor:
- r/digital_marketing
- r/SEO
- r/agency
- r/artificial
- r/ChatGPT
- r/ClaudeAI
- r/marketing

Pull top posts from last 7 days, sorted by score. Look for:
- Posts with 100+ upvotes about specific tools
- Comments mentioning agency use cases
- Repeated tool names across subreddits

```
GET https://oauth.reddit.com/r/{subreddit}/top?t=week&limit=25
```

**1c. X/Twitter (optional, requires API access)**
Search for engagement signals:
- `"agency" AND ("AI tool" OR "Claude" OR "ChatGPT") min_faves:50`

### Output
Combine all results into a single `search_results` string passed to Stage 2.

---

## Stage 2: Generate Ideas

**Goal:** Feed research + feedback history into Claude to generate ideas.

### API Call — Claude API (Anthropic)

```python
import anthropic

client = anthropic.Anthropic(api_key=ANTHROPIC_API_KEY)

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=4096,
    system=SYSTEM_PROMPT,  # From system-prompt.md
    messages=[
        {
            "role": "user",
            "content": f"""Generate {num_ideas} lead magnet ideas.

Today's date is {today}.

## Feedback History
{feedback_history_from_db}

## Trending Topics (Fresh Research)
{search_results_from_stage_1}

## Topics Already Covered (Do NOT repeat)
{list_of_past_topics_from_db}
"""
        }
    ]
)
```

### Output
Structured list of ideas with titles, virality data, format, and coaching hook.

---

## Stage 3: Rate & Learn

**Goal:** Collect Jordan's 1-5 ratings, store patterns.

### Data Model

```sql
-- Ideas table
CREATE TABLE ideas (
    id SERIAL PRIMARY KEY,
    batch_date DATE NOT NULL,
    topic TEXT NOT NULL,
    format TEXT NOT NULL,
    title_options TEXT[] NOT NULL,
    virality_description TEXT,
    coaching_hook TEXT,
    rating INTEGER CHECK (rating BETWEEN 1 AND 5),
    rated_at TIMESTAMP
);

-- Learned patterns (auto-generated from ratings)
CREATE TABLE patterns (
    id SERIAL PRIMARY KEY,
    pattern_type TEXT NOT NULL,  -- 'positive' or 'negative'
    description TEXT NOT NULL,
    confidence FLOAT,  -- based on number of supporting ratings
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

### Pattern Extraction
After each batch is rated, call Claude to analyze:

```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": f"""Analyze these ratings and extract patterns.

## New Ratings
{new_batch_ratings}

## Existing Patterns
{current_patterns_from_db}

Output:
1. New patterns to add (with confidence score 0-1)
2. Existing patterns to update (strengthen or weaken)
3. Any patterns to remove (contradicted by new data)

Format as JSON."""
        }
    ]
)
```

---

## Stage 4: Produce PDF

See `pdf-generation.md` for this stage.

---

## Environment Variables

```env
ANTHROPIC_API_KEY=sk-ant-...
PERPLEXITY_API_KEY=pplx-...
REDDIT_CLIENT_ID=...          # Optional
REDDIT_CLIENT_SECRET=...      # Optional
```

---

## Rate Limits & Costs

| API | Cost Estimate Per Run | Rate Limit |
|-----|----------------------|------------|
| Claude Sonnet 4.6 | ~$0.10-0.30 per generation | 4000 RPM |
| Perplexity Sonar | ~$0.01-0.05 per search | 50 RPM |
| Reddit API | Free (read-only) | 100 QPM |

**Estimated cost per weekly run: ~$0.50-1.00**
