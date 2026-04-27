# Why WikiNow: From Idea to Published Package

_How we turned Andrej Karpathy's LLM Wiki gist into a production tool -- every design decision, every security lesson, and why the final product looks the way it does._

---

**By [Ramacharan Reddy Kasireddy](https://github.com/ramacharanreddy-k)**

---

## Table of Contents

1. [The Problem](#the-problem)
2. [The Karpathy Insight](#the-karpathy-insight)
3. [Key Decisions](#key-decisions)
4. [Security Lessons](#security-lessons)
5. [What We Shipped](#what-we-shipped)

---

## The Problem

Most people's experience with LLMs and documents looks like RAG: you upload a collection of files, the LLM retrieves relevant chunks at query time, and generates an answer. This works, but the LLM is **rediscovering knowledge from scratch on every question**. There's no accumulation.

Ask a subtle question that requires synthesizing five documents, and the LLM has to find and piece together the relevant fragments every time. Nothing is built up. NotebookLM, ChatGPT file uploads, and most RAG systems work this way.

We wanted something different. Something where every source you add and every question you ask makes the system **smarter**, not just bigger.

---

## The Karpathy Insight

In April 2026, Andrej Karpathy published a [gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) describing a pattern he called the **LLM Wiki**. The core idea:

> *"Instead of just retrieving from raw documents at query time, the LLM incrementally builds and maintains a persistent wiki -- a structured, interlinked collection of markdown files that sits between you and the raw sources."*

Three layers:
1. **Raw sources** -- immutable, curated by you
2. **The wiki** -- compiled and maintained by the LLM
3. **The schema** -- instructions that co-evolve with the project

Three operations:
1. **Ingest** -- add a source, wiki ripples with updates (10-15 pages touched)
2. **Query** -- ask questions, answers compound back into wiki
3. **Lint** -- health check, find contradictions, suggest gaps to fill

The key insight: **the tedious part of maintaining a knowledge base is the bookkeeping**, not the reading or the thinking. LLMs don't get bored, don't forget to update a cross-reference, and can touch 15 files in one pass. The wiki stays maintained because the cost of maintenance is near zero.

We decided to build a tool that implements this pattern. That tool became WikiNow.

---

## Key Decisions

### This Is Not RAG

The wiki is **pre-compiled knowledge**. The LLM has already read every source, extracted key information, and organized it into interlinked pages with cross-references, contradictions flagged, and an evolving synthesis. When you query, the LLM reads the index to find relevant pages, reads those pages, and synthesizes an answer.

The cross-references are already there. The contradictions have already been flagged. The synthesis already reflects everything you've read. There's no embedding step, no vector database, no retrieval pipeline. Simple keyword search plus the AI reading the index page is all you need.

RAG re-derives knowledge from raw chunks on every query. A wiki compiles knowledge once and keeps it current.

### The Host AI Does the Thinking

WikiNow connects to AI tools like Claude Code, Cursor, and Codex via MCP (Model Context Protocol). These are already powerful LLMs with full context windows. Why would you run a second, weaker LLM locally to do the same job?

WikiNow exposes 21 tools -- `ingest_url()`, `write()`, `search()`, `lint()` -- that the host AI calls natively. The AI does all the thinking; WikiNow does all the plumbing. Zero cost. Best quality. No API keys needed for the compilation step.

This also means:
- No custom UI needed (Obsidian shows the wiki, the AI tool runs the conversation)
- No chat interface to build
- Works with Claude Code, Codex, Cursor, Copilot, VS Code

### Files Are Truth, Database Is Disposable

The wiki is just markdown files on disk. The SQLite database with full-text search is a fast index over those files -- nothing more. Delete it, and it rebuilds automatically on next access. No rebuild command, no migration, no maintenance.

The key principle: **if you can recreate it from the files, it's a cache, not a database.**

The database auto-syncs with the filesystem every time it's opened -- detecting new files, changed files (by comparing timestamps), and deleted files. If someone edits a wiki page in Obsidian, the database picks up the change automatically.

### Content Deduplication

Every piece of ingested content gets a SHA-256 hash before saving. If the same content was already ingested, the system skips it with a clear message. This prevents the common mistake of ingesting the same URL or file twice.

### English Only (For Now)

Whisper supports 99 languages, but WikiNow enforces English only. YouTube subtitles are fetched in English, and audio transcription checks the detected language and rejects non-English content.

Why? A wiki with mixed languages creates chaos -- cross-references don't work, search results mix languages, and the AI struggles to maintain consistency across pages. Multi-language support is planned, but doing it right requires per-project language settings and separate search indexes. We'd rather ship English well than ship multi-language poorly.

---

## Security Lessons

Building a tool that reads and writes files based on AI instructions means security is not optional. We found three vulnerabilities during development and fixed all of them before shipping.

### The Path Traversal Bug

When the AI calls `read("concepts/attention.md")`, WikiNow reads that file from the wiki directory. But what happens when the AI calls `read("../../../etc/passwd")`?

Our first implementation checked if the path started with the wiki directory prefix. But there's a subtle bug: a path like `wiki-evil/hack` also starts with `wiki` -- it's a prefix match, not a directory match.

**The fix:** Resolve the full path to eliminate `../` tricks, then check against the wiki directory with a trailing slash:

```python
wiki_root = str(wiki_dir.resolve()) + "/"
file_path = (wiki_dir / path).resolve()
if not str(file_path).startswith(wiki_root):
    return "Invalid path"
```

The trailing `/` prevents `wiki-evil` from matching `wiki/`.

### The Search Crash

SQLite's full-text search has its own query syntax -- operators like `AND`, `OR`, `NEAR`, and special characters like `*`, `"`, `(`, `)`. If a user searches for `C++` or types an unmatched quote, the search engine crashes with an error.

**The fix:** Wrap every search query in double quotes (which tells the search engine to treat it as a literal phrase) and escape any internal quotes:

```python
safe_query = '"' + query.replace('"', '""') + '"'
```

Plus a safety net that returns empty results for any remaining edge cases instead of crashing.

### The SQL Injection Vector

A helper method that counts database rows accepted table names as parameters and inserted them directly into SQL strings. While only called internally with safe values, it was a textbook injection vector waiting for someone to call it wrong.

**The fix:** Added strict allowlists -- only known table names (`articles`, `raw`, `links`, `tags`) and column names (`tag`, `*`) are accepted. Anything else raises an error immediately.

---

## What We Shipped

**WikiNow v0.1.0** -- 33 files, 8,159 lines of code:

- **20 source files** across 5 packages
- **8 test files** with 170 tests (all passing, all offline)
- **21 MCP tools** for the host AI
- **14 CLI commands** with a polished terminal UI
- **7 ingestion sources** (URL, YouTube, PDF, epub, audio, text, markdown)
- **Self-healing search index** that rebuilds itself from files
- **Obsidian-compatible wiki** with wikilinks, graph view, backlinks
- **Schema co-evolution** -- the AI's instructions evolve through conversation
- **Content deduplication** via SHA-256 hashing
- **Path traversal, search injection, and SQL injection protection**

Published on [PyPI](https://pypi.org/project/wikinow/) -- install with `pip install wikinow`.

> *"The tedious part of maintaining a knowledge base is not the reading or the thinking -- it's the bookkeeping. LLMs don't get bored, don't forget to update a cross-reference, and can touch 15 files in one pass."*
> -- Andrej Karpathy
