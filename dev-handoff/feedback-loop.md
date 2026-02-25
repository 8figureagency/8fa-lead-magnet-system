# Feedback Loop System

## How It Works

```
Generate Ideas → Jordan Rates 1-5 → Extract Patterns → Store in DB → Feed Back Into Next Generation
```

## Rating Scale

| Rating | Meaning | Action |
|--------|---------|--------|
| 5 | Perfect, let's make this | Queue for PDF generation |
| 4 | Good, minor tweaks | Save topic, note what to adjust |
| 3 | Maybe, needs different angle | Save topic as "explored", try new angle later |
| 2 | Not right for audience | Add to negative patterns |
| 1 | Doesn't fit at all | Add to strong negative patterns |

## What Gets Stored After Each Batch

### Per Idea
- Topic name
- Format used
- All title options
- Rating (1-5)
- Jordan's notes (if any)

### Extracted Patterns (auto-generated)
After each batch, the system calls Claude to compare new ratings against existing patterns:

**Positive patterns** (from 4-5 ratings):
- What topic types work
- What formats work
- What framing/angles work
- What hooks resonate

**Negative patterns** (from 1-2 ratings):
- What topic types to avoid
- What formats fall flat
- What framing to skip

### Topic Deduplication
Every topic that's been generated (regardless of rating) gets added to a "covered topics" list. The system prompt includes this list and instructs Claude to never repeat them.

## Current Learned Patterns (as of Feb 24, 2026)

### Positive (Do More)
- Specific trending tool → specific agency ops problem
- Checklists, swipe files/templates, quizzes/assessments
- Claude tools that directly solve agency tasks
- "What to tell clients" angle tied to a SPECIFIC trending tool
- Self-assessment / "where do you stand" angle
- Actionable same-day implementation
- Must create "I need help implementing this" feeling

### Negative (Avoid)
- Model comparison guides
- Platform-specific niche tools (not universal)
- Enterprise/abstract product overviews
- "Here's a new model, go learn about it" framing
- News/commentary disguised as lead magnets
- Broad "what this means" explainers
- Generic "tools in a category" roundups
- New revenue stream / reselling angles
- Broad platform changes without a specific tool hook

## Confidence Scoring

Each pattern has a confidence score (0-1) based on how many ratings support it:
- 1 supporting rating = 0.3
- 2 supporting ratings = 0.6
- 3+ supporting ratings = 0.9

Patterns with confidence < 0.3 get removed after 30 days.
Patterns with confidence > 0.6 get included in the system prompt.

## UI Requirements

The rating interface should be simple:
1. Display all ideas from the batch
2. Each idea has a 1-5 star/number selector
3. Optional text field for notes per idea
4. "Submit Ratings" button triggers pattern extraction
5. Show updated patterns after submission (optional)
