# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a **technical content workspace** for Shoeb Ali. It produces LinkedIn newsletters, best practice guides, and presentation decks on AI/LLM topics. There is no code, build system, or test suite.

## Content Pipeline

```
idea.md  →  Newsletter.md (draft)  →  Newsletter-revised.md (final)  →  derivative content
```

- `idea.md` — raw keyword/concept seeds that anchor each piece. Expand or update this when starting a new topic. Note: the word "quantization" is misspelled as "quantizatio" in the current file — preserve this or fix it intentionally, do not silently alter source seeds.
- `Newsletter.md` — the working draft; content most recently generated or in progress.
- `Newsletter-revised.md` — the edited, publication-ready version. Treat this as the canonical reference for style, depth, and structure when producing derivative content.
- `Prompt_BestPractice_Guide.md` — a 10-slide presentation deck on Structured Prompting and Chain-of-Thought. The authoritative reference for the PCCO framework and prompt type taxonomy used across this workspace.
- `GEMINI.md` — project overview written by a prior AI session; read-only legacy orientation file. Do not update it.

## Authorship & Voice

All content is authored by **Shoeb Ali**. Write in first person where appropriate. The established voice is:
- Direct and technical — no filler phrases, no generic AI disclaimers
- Story-driven — open with a concrete failure case or real scenario, then build the framework from it
- Audience: senior engineers, ML practitioners, technical leads — assume fluency with transformers, tokenization, and inference concepts
- No emojis unless explicitly requested

## Output Formats

When producing presentation content, use the **10-slide format** established in `Prompt_BestPractice_Guide.md`:
- HEADLINE, BODY, SPEAKER NOTES (in Shoeb's voice), VISUAL CUE per slide
- Speaker notes are written for live delivery, not just slide annotation
- Speaker notes do not tell the model to "be accurate" or "be thorough" — those are noise; every sentence must either activate a behavior or suppress one

When producing newsletter content, match the structure of `Newsletter-revised.md`:
- H2 section headers, no H3 nesting
- Code blocks for all prompt examples
- Single academic citation at the end if research is referenced

## Content Topic Domain

Two newsletters currently define the scope of this workspace:

**Prompting techniques** (`Newsletter-revised.md`, `Prompt_BestPractice_Guide.md`): Structured Prompting (PCCO framework), Chain-of-Thought, Self-Consistency CoT, Tree-of-Thought, prompt injection, token overhead, model size thresholds for CoT.

**Enterprise LLM architecture** (`Newsletter.md`): RAG pipelines, vector databases, ANN/HNSW retrieval, Agentic AI (plan-execute-reflect loop), fine-tuning vs. prompting trade-offs, quantization for inference optimization.

Core concept seeds (from `idea.md`): tokens, embeddings, context window, fine-tuning, prompting techniques, transformers, attention mechanism, parameters, inference, RAG, vector databases, latency, quantization, loss function, overfitting, temperature, RLHF, hallucination.

When expanding on these topics, ground explanations in the **mechanical** behavior (what the model is doing computationally), not surface-level descriptions.

## Prompt Type Taxonomy

The PCCO framework and prompt classification established in `Prompt_BestPractice_Guide.md` are the reference standard for all prompt examples produced in this workspace:

```
[PERSONA]       → WHO the model is operating as
[CONTEXT]       → WHAT information it works from
[CONSTRAINTS]   → WHAT it must NOT do
[OUTPUT FORMAT] → HOW the result must be structured
[COT]           → Step-by-step reasoning (add only for multi-step tasks)
```

**Decision rule** (from Slide 8):
- Simple extraction → Structured, no CoT
- Multi-step reasoning → Structured + CoT
- Fact-intensive output → Structured + CoT + source constraint
- Classification/labeling → Format (JSON schema) + Constraints
- Summarization → Context + Constraints + Format

**Cost/accuracy spectrum:**
```
Zero-Shot → Structured → Few-Shot+Structured → CoT → Self-Consistency → ToT
[Lowest token cost]  ─────────────────────────────►  [Highest accuracy]
```

CoT gains are emergent — reliable only in models above ~100B parameters (Wei et al., 2022). On sub-7B models, CoT produces the syntax of reasoning without the accuracy benefit.

## Pre-Deployment Prompt Audit

When producing or reviewing a production-grade prompt for this workspace, apply the 10-point checklist from Slide 10 of `Prompt_BestPractice_Guide.md`:

```
STRUCTURE
□ 1. Persona is specific to domain and sub-domain (not generic)
□ 2. Context is grounded in provided data, not assumed knowledge
□ 3. Constraints explicitly name at least two exclusions
□ 4. Output format matches downstream parsing requirements

REASONING
□ 5. Multi-step tasks have explicit CoT steps (not implied)
□ 6. Each CoT step produces a verifiable intermediate output
□ 7. CoT steps surface uncertainty rather than resolve it silently

SECURITY
□ 8. User-supplied content is fenced with delimiters
□ 9. System constraints appear before user content in prompt sequence

EVALUATION
□ 10. Prompt has been tested against ≥3 representative inputs with
       known expected outputs before deployment
```

## File Naming Convention

Follow the pattern already in use:
- `Newsletter.md` / `Newsletter-revised.md` for newsletter drafts
- `[Topic]_BestPractice_Guide.md` for guide/slideshow deliverables
