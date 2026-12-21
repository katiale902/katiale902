# New repository onboarding (v2)

For every new or revived project, start from the [shared delivery procedure](.agents/skills/portfolio-delivery/SKILL.md) plus the [adoption map](PORTFOLIO-TOOLKIT.md). Copy a reviewed local version, not a remote installer. This is a manual onboarding template, not an automatic hook.

1. Read existing instructions and preserve them. Add an AGENTS.md pointer to the local skill under `.agents/skills/portfolio-delivery/SKILL.md`; add CLAUDE.md pointing to AGENTS.md if absent. Record the project scope, data/industry-specific constraints and verification commands in the local skill. Keep existing design, security and brand rules.
2. For public or commercial projects only, create a draft `.agents/product-marketing.md` with intended audience, honest value, verified current features, primary action, approved channels, measurement and open decisions. No invented claims, tracking setup, real personal data or live marketing without approval.
3. Use existing roadmap/status and tests. Define acceptance evidence, role boundaries, dependencies and reversible delivery. Record a glossary only for established terms, an ADR for meaningful decisions, and a short review/handoff. Reconcile existing PRs before opening another for the same work.
4. Check all pointers; open a documentation PR for owner review. Do not merge, deploy, install plugins, add Actions, activate integrations or create schedules automatically. A document created in Git is not a global installation or actual verified product behavior.

When a reference changes, review its license, permissions, privacy, installation side effects, exact version, and compatibility before choosing whether to adapt it. No automatic synchronization. Keep instructions lean, and omit inapplicable sections.

For AI-assisted features or reusable instructions, also copy the reviewed [portfolio-prompt-design skill](.agents/skills/portfolio-prompt-design/SKILL.md), add its AGENTS.md pointer and define task-specific evaluation fixtures and real permission boundaries. Skip for projects without AI-related work.

For finance or numerical reporting features, copy the reviewed [portfolio-finance-review skill](.agents/skills/portfolio-finance-review/SKILL.md) and require synthetic reconciliation tests and a human review gate.

For public websites and appropriate documentation, copy the reviewed [portfolio-search-discovery skill](.agents/skills/portfolio-search-discovery/SKILL.md) and identify canonical URLs, launch gates and measurement plan. Do not index private applications.
