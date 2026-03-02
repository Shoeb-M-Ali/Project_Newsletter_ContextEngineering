# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a newsletter content project focused on **Context Engineering for AI applications**. It is a writing/content repository — there is no build system, test runner, or linting toolchain.

## Repository Structure and File Roles

The workflow is a linear content pipeline:

1. `Context-Engineering-Data.md` — Raw source material. Contains structured notes extracted from a video/talk: summary, ideas, insights, quotes, habits, facts, references, and takeaways. This is the input research layer.

2. `Newsletter-Draft-Context-Engineering.md` — Working draft (~1,980 words). A LinkedIn-style long-form newsletter article built from the source data above. Includes prose sections, XML/JSON code examples illustrating context engineering patterns, and a concrete action list for readers. Status: DRAFT — ready for review before publish.

3. `Newsletter-context-engineering-final.md` — Final version placeholder (currently minimal content).

## Content Domain

The newsletter covers the distinction between **prompt engineering** (static, single-turn instructions) and **context engineering** (dynamic runtime systems that control what enters an LLM's context window). Key concepts featured:

- The six components of production AI agents: model, tools, knowledge/memory, audio/speech, guardrails, orchestration
- Four context engineering strategies: context writing (compression), context selection (RAG reranking), context isolation (multi-agent boundaries), context compression (structured working memory)
- Token budget management, RAG pipeline design, and multi-agent context scoping

## Working with This Content

- The draft article (`Newsletter-Draft-Context-Engineering.md`) references `Context-Engineering-Data.md` as its source. When editing or extending the draft, cross-check claims and quotes against the source data file.
- Code examples in the draft are pseudocode/illustrative Python and JSON — they are not executable and should remain clearly illustrative in tone.
- The target publication platform is LinkedIn. The article uses LinkedIn formatting conventions: `---` horizontal rules as section dividers, bold lead sentences, and hashtags at the end.
- The draft ends with a word count and status note in a blockquote — update these when making significant edits.
