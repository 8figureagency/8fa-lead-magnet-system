# 8FA Lead Magnet System — Dev Handoff Package

## What This Is
A system that automates 8FA's weekly lead magnet pipeline:
1. **Research** — Searches for trending AI tools/features from the last 7 days
2. **Generate** — Produces lead magnet ideas filtered through ICP + scoring patterns
3. **Rate & Learn** — Jordan rates ideas 1-5, system learns preferences over time
4. **Produce** — Generates the actual PDF/ebook from the winning idea

## Business Context
- **8FA sells:** Coaching/consulting to SMB marketing/advertising/SEO agency owners
- **Lead magnets goal:** Make agency owners feel "I need help implementing this" → book coaching call
- **NOT a content tool** — outputs are downloadable how-to guides, checklists, templates, quizzes

## Files in This Package
- `README.md` — This file
- `system-prompt.md` — The full system prompt for the research agent (use as Claude API system prompt)
- `feedback-loop.md` — How the rating/learning system works
- `api-architecture.md` — Which APIs to call, in what order, with what params
- `pdf-generation.md` — How to turn a winning idea into a formatted PDF/ebook
- `example-output.md` — What the final product looks like
