# PDF / Ebook Generation

## Overview

Once Jordan rates an idea as a 5, the system generates the actual lead magnet as a downloadable PDF/ebook.

## Two-Step Process

### Step 1: Generate Content (Claude API)

Take the winning idea and generate the full lead magnet content.

```python
response = client.messages.create(
    model="claude-opus-4-6",  # Use Opus for long-form quality
    max_tokens=8192,
    system="""You are a lead magnet writer for 8 Figure Agency (8FA), a coaching/consulting business for SMB marketing agency owners.

Write lead magnets that:
- Are immediately actionable (reader can implement today)
- Position 8FA as the expert ("If you want help implementing this, book a call")
- Use simple, direct language (no fluff, no filler)
- Include specific steps, screenshots placeholders, and templates where relevant
- End with a clear CTA to book a coaching call with 8FA

Tone: Peer-to-peer. You're an agency owner who figured this out, talking to another agency owner.""",
    messages=[
        {
            "role": "user",
            "content": f"""Write the full lead magnet for this idea:

**Topic:** {topic}
**Format:** {format}
**Title:** {chosen_title}
**Virality context:** {virality_description}
**Coaching hook:** {coaching_hook}

Output the complete lead magnet with:
1. Cover page title and subtitle
2. Introduction (why this matters RIGHT NOW — 2-3 paragraphs)
3. Main content (the how-to, checklist, template, or quiz — this is the meat)
4. Implementation tips (make it feel doable but complex enough to want help)
5. CTA section ("Want help implementing this? Here's how 8FA can help")

Format in clean markdown with clear headers."""
        }
    ]
)
```

### Step 2: Convert to PDF

**Option A: Simple — Use a Markdown-to-PDF library**
```python
# Python
import markdown
from weasyprint import HTML

html = markdown.markdown(content)
styled_html = f"""
<html>
<head><style>
    body {{ font-family: 'Inter', sans-serif; max-width: 700px; margin: 0 auto; padding: 40px; }}
    h1 {{ color: #1a1a1a; font-size: 28px; }}
    h2 {{ color: #333; font-size: 22px; margin-top: 32px; }}
    h3 {{ color: #555; font-size: 18px; }}
    p {{ line-height: 1.6; color: #444; }}
    ul, ol {{ line-height: 1.8; }}
    .cta {{ background: #f0f0f0; padding: 24px; border-radius: 8px; margin-top: 40px; }}
</style></head>
<body>{html}</body>
</html>
"""
HTML(string=styled_html).write_pdf("lead-magnet.pdf")
```

**Option B: Branded — Use a template engine**
- Pre-design 3-4 PDF templates in Figma (one per format: checklist, guide, quiz, swipe file)
- Use a tool like `reportlab`, `pdfkit`, or a service like DocRaptor
- Inject generated content into the branded template
- Include 8FA logo, brand colors, footer with CTA

**Option C: Use Claude's native file creation (simplest)**
- If building on top of Claude.ai (not API), Claude can generate the PDF directly
- Limitation: less control over branding

### Recommended Approach

Start with **Option A** for MVP, move to **Option B** when you want branded templates.

## Output Specs

| Field | Value |
|-------|-------|
| Format | PDF |
| Page size | Letter (8.5 x 11) |
| Length | 5-15 pages depending on format |
| Branding | 8FA logo, brand colors, CTA on last page |
| File name | `{slugified-title}.pdf` |

## CTA Section Template

Every PDF ends with:

```
---

## Want Help Implementing This?

You just read the playbook — but implementing it across your agency
is a different game. That's where 8FA comes in.

We help agency owners like you:
- [Benefit 1 specific to this lead magnet topic]
- [Benefit 2 specific to this lead magnet topic]
- [Benefit 3 specific to this lead magnet topic]

→ Book a free strategy call: [8FA BOOKING LINK]

---
8 Figure Agency | [website] | [social links]
```
