# Example Output — Full Pipeline

## What the Dev Should Expect at Each Stage

---

## Stage 1: Research Output (raw)

```json
{
  "search_date": "2026-02-24",
  "sources": [
    {
      "source": "perplexity",
      "query": "AI tools agency operations trending February 2026",
      "results": "Claude Code Security launched Feb 20. Found 500+ unknown vulnerabilities in open-source code. Cybersecurity stocks dropped — CrowdStrike -10%, JFrog -25%. Agency owners discussing on X..."
    },
    {
      "source": "reddit",
      "subreddit": "r/digital_marketing",
      "top_posts": [
        { "title": "Anyone using Claude Code Security for client sites?", "score": 234, "comments": 87 },
        { "title": "ChatGPT ads showing on first prompt now", "score": 189, "comments": 62 }
      ]
    }
  ]
}
```

---

## Stage 2: Generated Ideas Output

```json
{
  "batch_date": "2026-02-24",
  "ideas": [
    {
      "number": 1,
      "topic": "Claude Code Security for Client Site Audits",
      "virality": "Launched Feb 20. Found 500+ unknown vulns. CrowdStrike -10%, JFrog -25%. Agency Twitter buzzing.",
      "format": "Checklist",
      "title_options": [
        "How to Audit Your Agency's Client Sites for Vulnerabilities Using Claude Code Security",
        "The Agency Website Security Checklist: What Claude Code Security Can Catch That You're Missing",
        "Claude Code Security for Agencies: How to Scan Every Client Site in an Afternoon"
      ],
      "coaching_hook": "Security audits are a new value-add for your clients — we help you build this into your agency's service offering and ops workflow.",
      "rating": null
    }
  ]
}
```

---

## Stage 3: After Rating

```json
{
  "idea_id": 1,
  "rating": 5,
  "notes": null,
  "patterns_extracted": {
    "positive": [
      { "description": "Specific trending tool solving agency ops problem", "confidence": 0.9 }
    ],
    "negative": []
  }
}
```

---

## Stage 4: Generated PDF Content (markdown before conversion)

```markdown
# How to Audit Your Agency's Client Sites for Vulnerabilities Using Claude Code Security

**By 8 Figure Agency**

---

## Why This Matters Right Now

On February 20, 2026, Anthropic released Claude Code Security — and it broke the internet.

Not because of hype. Because it found over 500 previously unknown high-severity
vulnerabilities in production open-source codebases during testing. Flaws that had
been hiding for *decades*.

CrowdStrike stock dropped 10%. JFrog tanked 25%. The cybersecurity industry panicked
because an AI tool just outperformed their entire scanning stack.

Here's what this means for you as an agency owner: **your clients' sites probably
have vulnerabilities that traditional tools have never caught.** And now you have
a tool that can find them in an afternoon.

---

## The Checklist

### Before You Start
- [ ] Ensure you have Claude Code access (Team or Enterprise plan)
- [ ] Get client permission for security scanning
- [ ] Document current security tools in use (if any)

### Running the Audit
- [ ] Clone or access the client's codebase
- [ ] Run Claude Code Security scan on the full repository
- [ ] Review flagged vulnerabilities by severity (Critical → Low)
- [ ] Cross-reference with OWASP Top 10 categories
- [ ] Screenshot each finding with Claude's explanation

### After the Audit
- [ ] Create a prioritized fix list (Critical first)
- [ ] Draft a client-facing summary report
- [ ] Present findings with recommended remediation timeline
- [ ] Offer ongoing monthly scans as a retainer add-on

### Bonus: Turn This Into Revenue
- [ ] Add "AI Security Audit" as a line item in your proposals
- [ ] Price at $500-2,000 per audit (takes ~2 hours with Claude)
- [ ] Bundle with monthly monitoring for recurring revenue

---

## Implementation Tips

This checklist looks simple — and the tool IS simple to use. But the real challenge
is building this into your agency's operations consistently:

- Which clients get scanned first?
- How do you present findings without scaring clients?
- How do you price this as a service vs. a value-add?
- How do you train your team to run these audits?

These are operations questions, not technical ones.

---

## Want Help Implementing This?

You just read the playbook — but building a security audit service into your
agency's operations requires more than a checklist.

We help agency owners like you:
- Build new AI-powered services into your existing delivery model
- Price and position new offerings without undercutting your core services
- Train your team to run these workflows without you

→ Book a free strategy call: [8FA BOOKING LINK]

---
8 Figure Agency | [website] | [social links]
```

---

## Final PDF

The markdown above gets converted to a branded PDF:
- 8FA logo on cover
- Clean typography (Inter or similar)
- Checkbox styling for checklists
- Brand colors on headers
- CTA section with contrasting background
- 8-12 pages total
