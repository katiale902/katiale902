---
name: portfolio-prompt-design
description: Use when writing reusable prompts, AI-assisted workflows, evaluations, or original prompt lessons. Provider-neutral, instruction-only.
---

# Prompt design and evaluation

1. Define one observable objective, audience, authorized scope and success criteria. Give only the context needed, in direct language. Avoid unnecessary personas or elaborate instructions.
2. Separate trusted procedure from external reference material and user-provided content. Label and serialize data, but enforce actual permissions and side-effect approval outside the model; delimiters are not security controls. Never send secrets or private customer, health, financial or case data by default.
3. Specify deliverable shape, important constraints and what to do when evidence is missing. Use short original synthetic examples when ambiguity remains. Require real references, separate observation from assumption, and ask for concise evidence and verification checks rather than private reasoning traces.
4. Break complex work into reviewable stages with narrow handoffs and observable acceptance gates. Retrieve only authorized relevant documents; preserve provenance and dates. No automatic tool execution, publication, purchases, merge or deployment.
5. Evaluate before adopting a prompt: use representative normal, ambiguous, missing-data and embedded-instruction cases; define expected properties; compare equivalent inputs and record actual observed outputs, model/version and limits. Static completeness is not performance. Repeat after material changes. Do not invent evaluation scores.

## Application

- GhostOffice: specialist draft contracts, manual review and permission boundaries.
- Source Lab: original offline exercises and explicit evaluation lessons.
- Lisbon Dreaming, Funky Cat Haus and author websites: approved brand, audience, format, rights, examples and truth checks in creative briefs.
- Jobcat and Jobcat Lens: supplied evidence, uncertainty and no invented experience or automatically submitted applications.
- DailyFlow, Life Dashboard and Eating Kat: minimal local data, consent and no diagnosis or unapproved transfer.
- Legal, financial and investigative projects: synthetic examples, authoritative sources, uncertainty and human review.
- Future projects: adopt only when AI assistance is relevant. No dependencies or automatic installation.

Conceptual reference: [Anthropic historical prompt engineering tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial). The upstream README says it is unmaintained and was written for retired models. No notebook, prompt text, API exercise or code is copied. This is an original local workflow, not a provider-specific integration or global installation.
