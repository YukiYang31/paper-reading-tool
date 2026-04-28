# AI Paper Reading Tool

A Human-AI Interaction research project exploring inline AI assistance for academic paper reading.

## Motivation

Existing tools fall into two camps:
- **Chat-with-PDF** (NotebookLM, ChatPDF, Explainpaper): scrape the paper into a chat interface, breaking the reading context
- **Library tools** (Zotero): excellent highlighting and organization, but no AI — any question requires copy-pasting into a separate AI tool

This project explores what it looks like to bring AI *into* the reading experience, at the point of reading, without breaking flow.

## Research Questions

1. Does inline AI assistance (vs. chat-based) reduce friction during paper comprehension?
2. Do researchers prefer AI integrated into their existing tool (Zotero) vs. a purpose-built reader?
3. What AI actions — explain, summarize, relate-to-prior-work — are most useful at the point of reading?

## Approach Options (TBD)

**Option A: Zotero Plugin**
Extend Zotero's PDF reader with an AI sidebar. Users stay in their existing workflow. Hooks into text selection via `renderCustomSelectionPopupSection`.

**Option B: Standalone Browser Tool**
Custom PDF viewer (PDF.js-based) with inline AI panel that appears on text selection. No Zotero dependency.

See [docs/literature-review.md](docs/literature-review.md) for a full comparison.

## Project Structure

```
paper-reading-tool/
├── README.md
├── project-requirements.txt
├── docs/
│   ├── literature-review.md     # Related work and gap analysis
│   └── presentation/            # Class presentation slides
└── src/                         # Implementation (TBD)
```

## Class Project Info

- Course: Human-AI Interaction
- Deliverables: 5-minute presentation + 4-page final report
- Format: Prototype or empirical study
