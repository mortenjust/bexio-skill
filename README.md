# Bexio Skill for Claude Code

Claude Code skill for [Bexio](https://bexio.com) — Swiss small business accounting software.

## What's included

- **348 help articles** crawled from [help.bexio.com](https://help.bexio.com) (English), searchable via [QMD](https://github.com/mortenjust/qmd) semantic search
- **12 API reference files** covering all Bexio REST API domains (accounting, banking, invoices, contacts, payroll, etc.)

## Install

```bash
claude install-skill https://github.com/mortenjust/bexio-skill
```

## Dependencies

- [QMD](https://github.com/mortenjust/qmd) — local markdown search engine (BM25 + vector embeddings + LLM re-ranking)

The skill will automatically set up a QMD collection on first use. If QMD is not installed, the API reference files still work — you just won't get semantic search over the help articles.

## What it does

When you mention Bexio in a Claude Code conversation, this skill activates and gives Claude:

- **Help article search** — "How do I close a fiscal year in Bexio?" triggers a `qmd query -c bexio` search across all 348 help articles
- **API knowledge** — endpoint signatures, auth patterns, pagination, and common workflows for all Bexio API domains

## Structure

```
SKILL.md          <- Skill instructions (loaded when triggered)
articles/         <- 348 help articles as markdown
references/       <- 12 API reference files by domain
```
