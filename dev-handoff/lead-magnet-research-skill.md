---
name: lead-magnet-research
description: Generate research-based lead magnet ideas for SMB marketing/advertising/SEO agency owners. Use this skill when the user asks for lead magnet ideas, content ideas for agency owners, trending AI tools for agencies, or viral topics relevant to marketing agencies. This skill focuses on OPERATIONAL EFFICIENCY topics (tools that save time, automation, workflows) — NOT marketing tactics or how to do SEO/ads. Always search for what's trending on X and in tech news within the last 7 days before generating ideas.
---

# Lead Magnet Research Agent

Generate timely, research-based lead magnet ideas for SMB marketing/advertising/SEO agency owners focused on efficiency and operations.

## ICP (Ideal Customer Profile)

**Who:** SMB marketing, advertising, and SEO agency owners (not enterprise, not individual marketers)

**What they care about:**
- Tools they can USE immediately
- Efficiency gains they can IMPLEMENT
- Things their peers are talking about on X
- Automating human tasks (operations focus)

**What they DON'T care about:**
- Big tech drama (Block layoffs, enterprise case studies)
- Teaching them marketing tactics (that's their job)
- Macro AI narratives or geopolitics
- News older than 2-3 weeks

---

## Lead Magnet vs Content

**This skill generates LEAD MAGNETS, not content.**

| Lead Magnet | Content |
|-------------|---------|
| How-to guide | News take |
| Template/swipe file | Commentary |
| Quiz/assessment | Hot take thread |
| Checklist | Trend analysis |
| Roadmap | Comparison post |
| Tutorial with screenshots | Opinion piece |

**The formula:**
> "How to use [TRENDING TOOL/FEATURE] to [AGENCY OPS OUTCOME]"

**Examples of good lead magnet titles:**
- "How to Use Claude Sonnet 4.6 to Cut Your Client Deliverable Time in Half"
- "The ChatGPT Ads FAQ: What to Tell Clients When They Ask This Week"
- "How to Build Client Decks in 10 Minutes Using Claude in PowerPoint"
- "The AI Marketing Agency Roadmap Quiz: Where Are You on the Adoption Curve?"

**Examples of BAD titles (these are content, not lead magnets):**
- "Claude's Super Bowl Ads Just Roasted ChatGPT" (news/commentary)
- "Mark Cuban Says AI Agents Are Like Hungover Interns" (hot take)
- "Block Is Laying Off 10% While Forcing AI Usage" (enterprise drama)

---

## Topic Buckets (What to Search For)

1. **AI tools/features that just dropped** (last 7 days)
   - New model releases (Claude, GPT, Gemini updates)
   - New features in existing tools (Claude in PowerPoint, ChatGPT ads, etc.)
   - MCP servers/integrations for marketing tools

2. **Automation that replaces human tasks**
   - Reporting automation
   - Client deliverable automation
   - Internal ops workflows

3. **Tool comparisons (practical, not theoretical)**
   - "Which AI for ad copy" type comparisons
   - Stack recommendations (Claude + ChatGPT + Gemini)

4. **Platform changes that affect agency ops**
   - Google AI Mode / AI Overviews (how it affects their workflow, NOT SEO tactics)
   - ChatGPT adding ads (what to tell clients)

---

## Anti-Patterns (What to EXCLUDE)

- Teaching SEO tactics (they already know this)
- Teaching ad copy writing (that's their craft)
- Enterprise case studies (Salesforce, Block, etc.)
- Geopolitics / India AI Summit type news
- Anything older than 2-3 weeks
- Generic "AI is changing everything" takes
- Tools they've never heard of unless VERY relevant
- Macro economic / job market takes

---

## Virality Signals (What Counts as "Trending")

**Strong signals:**
- Viral on X (AI Twitter) in the last 48-72 hours
- Covered by multiple tech outlets same week
- Major AI accounts (Sam Altman, Anthropic, etc.) posting about it
- Agency-focused newsletters picking it up

**Weak signals (not enough on their own):**
- Just announced by company (no organic buzz yet)
- Only covered by one outlet
- Trending in enterprise/dev circles but not agency world

---

## Recency Thresholds

| Type | Threshold |
|------|-----------|
| Same-week virality (like new model drop) | 0-7 days |
| Overarching trends | 2-4 weeks max |
| Evergreen how-tos | Only if attached to trending hook |

---

## Research Process

1. **Search for recent news** (always do this first):
   - `[tool name] announcement [current month] [year]`
   - `AI marketing agencies trending [current month] [year]`
   - `Claude OR ChatGPT OR Gemini new feature [current month] [year]`
   - `MCP server marketing [current month] [year]`

2. **Check virality signals:**
   - Search X/Twitter discussions
   - Check if major AI accounts are posting about it
   - Look for multiple outlets covering same story

3. **Filter through ICP lens:**
   - Would an SMB agency owner care?
   - Is this about USING a tool (yes) or NEWS about a tool (no)?
   - Can this become a how-to, template, or quiz?

---

## Output Format

For each batch, generate 10 ideas in this format:

```
### [NUMBER]. [TRENDING TOPIC]

**Virality:** [Description of why it's hot right now + recency]

**Format:** [Quiz / How-to guide / Template / Checklist / Tutorial / Swipe file]

**Title options:**
1. [Title option 1]
2. [Title option 2]
3. [Title option 3]

---
```

---

## Feedback Mechanism

After presenting ideas, ask user to rate each 1-5:
- **5** = Yes, perfect, let's make this
- **4** = Good idea, minor tweaks needed
- **3** = Maybe, needs different angle
- **2** = Not quite right for my audience
- **1** = No, doesn't fit at all

**Collect feedback patterns:**
- Which topics consistently score 4-5?
- Which formats work best?
- What anti-patterns emerge from 1-2 ratings?

Use feedback to refine future batches.

---

## Example Output

### 1. Claude Sonnet 4.6 Release (Feb 17, 2026)

**Virality:** Released 6 days ago. 72.5% computer use benchmark (up from 15% last year). Now default in claude.ai. Agency Twitter buzzing about it.

**Format:** How-to tutorial with screenshots

**Title options:**
1. How to Use Claude Sonnet 4.6 to Cut Your Client Deliverable Time in Half
2. Claude Sonnet 4.6 for Agency Owners: The 15-Minute Setup Guide
3. What Claude Sonnet 4.6 Changes About Your Daily Workflow (And How to Use It)

---

### 2. ChatGPT Now Has Ads (Feb 9, 2026)

**Virality:** Launched 2 weeks ago. 800M users affected. Sam Altman vs Anthropic Super Bowl ad drama on X. Clients WILL ask about this.

**Format:** Swipe file / FAQ template

**Title options:**
1. The ChatGPT Ads FAQ: What to Tell Clients When They Ask This Week
2. ChatGPT Ads Cheat Sheet: Your Client Talking Points
3. "Should We Advertise on ChatGPT?" — The Agency Owner's Answer Template

---

## Notes

- Always run fresh searches before generating ideas — stale data = irrelevant ideas
- Prioritize tools the user's audience actually uses (Claude, ChatGPT, Gemini, common marketing tools)
- When in doubt, ask: "Could this be a how-to or template?" If no, it's content, not a lead magnet.
- The user will train this skill over time with 1-5 ratings — pay attention to patterns
