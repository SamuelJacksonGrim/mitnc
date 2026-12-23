# MITNC license development — start here

Status: working research, 2026-12-23. Not an adopted license or legal advice.
The upstream MITNC-1.0 LICENSE and README on main remain unchanged.
Baseline: LICENSE blob 52c7eee9b8e8f71d992f3824ba33809580a2261d, copyright 2026 The Shop. Preserve attribution and upstream terms for upstream material.

## Project mandate
Samuel Jackson Grim proposed a permission-based successor inspired by AGPL-3.0, more pointed toward Anthropic, Claude and other Anthropic agents scraping or analyzing repositories, applications, tools, research and other licensed works. Restricted use should require formal contact with the creator or current authorized rights holder, identifiable by username, surname, legal name, email or another identifier supplied with the work. Contact alone is not consent; affirmative authorization is proposed as the grant mechanism.

## Working files
- DESIGN.md: decisions, open questions, and legal research checklist.
- DRAFT-0.1.md: candidate provisions, not a complete or operative license.
- AGENT-NOTICE.md: proposed companion notice, not an instruction to override any agent's governing policies.
- TEST-CASES.md: scenarios for checking scope and permission behavior.

## Workflow
Read upstream LICENSE before changing scope. Record rationale and source for each revision; keep explicit user decisions separate from proposed defaults. Do not replace LICENSE, change the upstream project, or submit a pull request until the maintainer chooses to do so. Use the development branch for proposed changes. No personal contact details should be added without the rights holder's permission.

## Upstream review (2026-12-23)
- UPSTREAM-PR-REVIEW.md: 38 returned upstream PRs screened, with selected patches and discussions inspected; provenance and adoption/defer/reject recommendations.
- CONSENT-AND-ENFORCEMENT-RESEARCH.md: prioritized requirements and extra acceptance scenarios; includes work-scoped consent versus corporate-only policy choice for Samuel.
These are research records, not approved changes to the draft license.

## Layered notice and assent (2026-12-23)
- NOTICE-AND-ASSENT-RESEARCH.md: extraction from Samuel's Gemini discussion; prominent README, per-file notice, actual notice, scoped affirmative authorization, versioned evidence, 13 scenarios, and legal verification queue. Source claims remain unverified; no operative terms changed.

## Maintainer architecture clarification (2026-12-23)
One comprehensive operative license is the goal. README, covered-file headers, agent notices and other deployment mechanisms are implementations of provisions in that license, not a collection of separate legal instruments. License length is not a constraint. See updated DESIGN.md and NOTICE-AND-ASSENT-RESEARCH.md.
