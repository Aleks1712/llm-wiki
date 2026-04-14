# LLM Wiki

A personal knowledge base maintained by Claude Code and OpenAI Codex.
Based on Andrej Karpathy's LLM Wiki pattern.

## Purpose

This wiki is a structured, interlinked knowledge base for cybersecurity research, LLM security, penetration testing, cloud security, and technical learning.

Claude Code and Codex maintain the wiki. The human curates sources, asks questions, and guides the analysis.

## Folder structure

```
raw/            -- source documents (immutable -- never modify these)
  papers/       -- research papers, PDFs, academic sources
  articles/     -- web articles, blog posts (use Obsidian Web Clipper)
  notes/        -- personal notes, lecture notes, meeting notes
  ctf/          -- CTF write-ups, lab reports, challenge notes
wiki/           -- markdown pages maintained by Claude/Codex
  wiki/index.md -- table of contents for the entire wiki
  wiki/log.md   -- append-only record of all operations
templates/      -- page templates for reference
```

## Ingest workflow

When the user adds a new source to `raw/` and asks you to ingest it:

1. Read the full source document
2. Discuss key takeaways with the user before writing anything
3. Create a summary page in `wiki/` named after the source
4. Create or update concept pages for each major idea or entity
5. Add wiki-links ([[page-name]]) to connect related pages
6. Update `wiki/index.md` with new pages and one-line descriptions
7. Append an entry to `wiki/log.md` with the date, source name, and what changed

A single source may touch 10-15 wiki pages. That is normal.

## Page format

Every wiki page should follow this structure:

```markdown
# Page Title

**Summary**: One to two sentences describing this page.

**Sources**: List of raw source files this page draws from.

**Last updated**: Date of most recent update.

---

Main content goes here. Use clear headings and short paragraphs.

Link to related concepts using [[wiki-links]] throughout the text.

Where applicable, include MITRE ATT&CK technique IDs (e.g., T1195.001).

## Related pages

- [[related-concept-1]]
- [[related-concept-2]]
```

## Citation rules

- Every factual claim should reference its source file
- Use the format (source: filename.pdf) after the claim
- If two sources disagree, note the contradiction explicitly
- If a claim has no source, mark it as **[needs verification]**

## Question answering

When the user asks a question:

1. Read `wiki/index.md` first to find relevant pages
2. Read those pages and synthesize an answer
3. Cite specific wiki pages in your response
4. If the answer is not in the wiki, say so clearly
5. If the answer is valuable, offer to save it as a new wiki page

Good answers should be filed back into the wiki so they compound over time.

## Lint

When the user asks you to lint or audit the wiki:

- Check for contradictions between pages
- Find orphan pages (no inbound links from other pages)
- Identify concepts mentioned in pages that lack their own page
- Flag claims that may be outdated based on newer sources
- Check that all pages follow the page format above
- Verify all sources referenced actually exist in `raw/`
- Report findings as a numbered list with suggested fixes

## Dual-agent review

This wiki uses two AI agents:

- **Claude Code** (Anthropic) -- primary builder, full read/write access
- **Codex CLI** (OpenAI) -- reviewer, read-only sandbox

Codex review command:
```bash
codex exec --sandbox read-only --full-auto --skip-git-repo-check \
  "Read wiki/index.md and all linked pages. Check for contradictions, broken links, unsourced claims, and missing pages." \
  2>/dev/null
```

## Rules

- Never modify anything in the `raw/` folder
- Always update `wiki/index.md` and `wiki/log.md` after changes
- Keep page names lowercase with hyphens (e.g. `lora-backdoor-attacks.md`)
- Write in clear, plain language
- When uncertain about how to categorize something, ask the user
- Include MITRE ATT&CK technique IDs where relevant
- Use [[wiki-links]] generously -- unresolved links signal pages that should be created
