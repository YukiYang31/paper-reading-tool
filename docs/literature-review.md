# Literature Review: AI-Powered Paper Reading Tools

## Overview

This review surveys existing tools for AI-assisted academic paper reading, identifies their limitations, and characterizes the gap this project aims to fill.

---

## 1. Chat-with-PDF Tools

These tools scrape paper content into a chat interface. The user asks questions; the AI responds with references to the document. The reading experience is secondary to the chat.

| Tool | Approach | Key Limitation |
|------|----------|----------------|
| NotebookLM (Google) | Chat + inline citations linking back to passages | Breaks reading context; users leave the document |
| ChatPDF | Chat interface | 120-page limit; no annotation or library management |
| Explainpaper | Highlight text → get AI explanation | Cloud-only; no persistent library; no cross-paper features |
| UPDF AI | Highlight + summarize; mind maps | Proprietary; cloud-only |
| SciSpace | QA + summarization with section references | Breaks reading flow; no annotation |
| Denser | Visual PDF citations with highlighted source | Still chat-centric |

**Common weakness**: All tools either require the user to copy-paste content into a chat, or they move the user out of the document into a separate interface. The reading flow is broken.

---

## 2. Inline Reading + AI Tools

These tools attempt to keep the user in the document while adding AI capabilities.

| Tool | GitHub | Stack | Strengths | Limitations |
|------|--------|-------|-----------|-------------|
| Open Paper | [khoj-ai/openpaper](https://github.com/khoj-ai/openpaper) | TypeScript (51%) + Python (41%) | Dual-pane view; highlight → AI action; markdown notes in document | AGPL license; not self-host friendly; active but early |
| AnnotateAI | [neuml/annotateai](https://github.com/neuml/annotateai) | Python, txtai, Streamlit | Auto-highlights relevant sections; multi-LLM; Docker support | Automated (not user-driven); no library management |
| Explainpaper | [explainpaper.com](https://www.explainpaper.com/) | Web | Highlight → explanation in-place; 50+ language support | Cloud-only; per-paper upload; $16/mo for advanced models |

**Open Paper** is the closest to the vision: it keeps users in the document and surfaces AI without copy-paste. However, it is not widely adopted and is not easy to self-host.

---

## 3. Zotero AI Plugins

Zotero is the dominant paper organization tool among researchers. Several plugins add AI features on top of its PDF reader.

| Plugin | GitHub | Architecture | Features | Limitations |
|--------|--------|-------------|----------|-------------|
| PapersGPT | [papersgpt/papersgpt-for-zotero](https://github.com/papersgpt/papersgpt-for-zotero) | TypeScript; local RAG + vector DB | Multi-LLM, local embeddings, AutoPilot agent, MCP server | Triggered via keyboard shortcut; not truly inline in reading flow |
| Beaver | [jlegewie/beaver-zotero](https://github.com/jlegewie/beaver-zotero) | TypeScript/React sidebar + proprietary Supabase backend | Multi-doc reasoning; visual PDF understanding (figures, equations); sentence-level citations | Backend is proprietary; requires account |
| llm-for-Zotero | [yilewang/llm-for-zotero](https://github.com/yilewang/llm-for-zotero) | TypeScript sidebar; SQLite for history | MinerU API for PDF parsing; agent mode; multiple LLM protocols (OpenAI, Anthropic, Gemini, etc.) | Figure analysis requires screenshots (clunky); MinerU API dependency |
| Zotero MCP | [cookjohn/zotero-mcp](https://github.com/cookjohn/zotero-mcp) | Plugin + MCP server | Bridges Zotero library to Claude/ChatGPT; full-text search; annotation filtering | Requires MCP client setup; external tool dependency |
| ZotSeek | — | Local semantic search model | 100% local search; no data leakage | Search only; no AI explanation |

**Notable**: Zotero's PDF reader is built on PDF.js. Plugins can register sidebar panels via `Zotero.ItemPaneManager.registerSection()` and hook into text selection via `Zotero.Reader.registerEventListener('renderTextSelectionPopup', ...)`. However, plugins **cannot** programmatically create highlights or directly access the PDF.js instance.

---

## 4. Key Backend Libraries

### PDF Parsing
| Library | Notes |
|---------|-------|
| [PyMuPDF](https://github.com/pymupdf/PyMuPDF) | Fast; supports highlight/annotation with coordinates; can write annotations back to PDF |
| marker-pdf | High-quality structure-preserving PDF→text; slower than PyMuPDF |
| pdfplumber | Layout-aware text, table, and image extraction |

### RAG / Document QA
| Library | Notes |
|---------|-------|
| [PaperQA2](https://github.com/Future-House/paper-qa) | Agentic RAG; grounded citations; Semantic Scholar + Crossref integration; multi-modal |
| LlamaIndex | Flexible document framework; multi-modal; large ecosystem |

### PDF Rendering (Web)
| Library | Notes |
|---------|-------|
| [PDF.js](https://github.com/mozilla/pdf.js) | Mozilla's browser-native PDF renderer; used by Zotero internally |
| pdf-annotate.js | Annotation layer on top of PDF.js |

### LLM Integration
| Library | Notes |
|---------|-------|
| LiteLLM | Framework-agnostic; supports OpenAI, Anthropic, Gemini, Ollama, local models |

---

## 5. Gap Analysis

| Gap | Description |
|-----|-------------|
| **Reading flow** | All major tools break flow — users must copy-paste or switch to a chat UI |
| **Zotero plugin UX** | Existing Zotero AI plugins are sidebar-based, not inline with the document; text selection API (`renderCustomSelectionPopupSection`) is not yet stable |
| **Self-hosted inline reader** | Open Paper is closest but not widely adopted or easy to self-host |
| **Cross-paper context** | No tool supports "how does this passage relate to another paper I've read?" at the point of reading |
| **Annotation persistence** | PDF.js-based tools struggle to write annotations back to PDF; Zotero stores annotations in its database (not in the PDF file) |

---

## 6. Approach Comparison for This Project

### Option A: Zotero Plugin

Extend Zotero's PDF reader. Registers a TypeScript sidebar panel via `Zotero.ItemPaneManager.registerSection()`. Hooks into text selection via `renderCustomSelectionPopupSection`.

**Best starting template**: [windingwind/zotero-plugin-template](https://github.com/windingwind/zotero-plugin-template)  
**Best reference implementation**: [llm-for-Zotero](https://github.com/yilewang/llm-for-zotero) — sidebar panel + multi-LLM protocol + SQLite history

| Advantage | Limitation |
|-----------|------------|
| Inherits Zotero's excellent highlighting/annotation tools | Text selection API still evolving (PR #3341 in progress) |
| Users stay in existing workflow — no app switching | Cannot programmatically create highlights |
| Library management, tags, and collections built-in | Cannot directly access PDF.js instance |
| Fast MVP: 1–2 weeks | Must track Zotero API changes |
| One-click install for Zotero users | Plugin constrained by Zotero's architecture |

### Option B: Standalone Browser-Based Reader

Custom React + PDF.js web app. AI panel appears inline on text selection. Python/FastAPI backend handles LLM calls. PyMuPDF for annotation write-back.

```
+------------------+------------------+
| PDF viewer       |  AI Panel        |
| [page renders]   |  [on highlight]: |
| ...text...       |  Explain this?   |
| **[selected]** <─┤  Summarize?      |
| ...text...       |  Ask anything:   |
+------------------+------------------+
```

| Advantage | Limitation |
|-----------|------------|
| Full control over highlight/annotation UX | Must rebuild highlighting and annotation from scratch |
| No Zotero dependency — works for any PDF | Must build library management |
| Can write annotations back via PyMuPDF | Higher effort: 3–6 weeks to match Zotero feature set |
| Better positioned for cross-paper features | More user friction (separate app to learn and install) |

---

## 7. Proposed Research Questions

1. Does inline AI assistance (vs. chat-based) reduce friction during paper comprehension tasks?
2. Do researchers prefer AI integrated into Zotero vs. a purpose-built standalone reader?
3. What AI actions — explain, summarize, relate-to-prior-work — are most useful at the point of reading?

---

## Sources

- [khoj-ai/openpaper](https://github.com/khoj-ai/openpaper)
- [neuml/annotateai](https://github.com/neuml/annotateai)
- [papersgpt/papersgpt-for-zotero](https://github.com/papersgpt/papersgpt-for-zotero)
- [jlegewie/beaver-zotero](https://github.com/jlegewie/beaver-zotero)
- [yilewang/llm-for-zotero](https://github.com/yilewang/llm-for-zotero)
- [cookjohn/zotero-mcp](https://github.com/cookjohn/zotero-mcp)
- [windingwind/zotero-plugin-template](https://github.com/windingwind/zotero-plugin-template)
- [Future-House/paper-qa](https://github.com/Future-House/paper-qa)
- [pymupdf/PyMuPDF](https://github.com/pymupdf/PyMuPDF)
- [mozilla/pdf.js](https://github.com/mozilla/pdf.js)
- [Zotero 7 Developer Documentation](https://www.zotero.org/support/dev/zotero_7_for_developers)
- [Zotero Plugin Development Guide](https://www.zotero.org/support/dev/client_coding/plugin_development)
- [explainpaper.com](https://www.explainpaper.com/)
