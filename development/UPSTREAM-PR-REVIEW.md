# Upstream pull request review — 2026-12-23

Source: https://github.com/the-shop/mitnc/pulls. GitHub connector search returned 38 PRs (all states, up to 100 results); this is a snapshot of returned results, not a guarantee of exhaustive future coverage. All returned titles/descriptions were screened; selected patches and discussion threads were inspected, not every patch/comment. Links below are provenance, not endorsement. The proposals are not adopted upstream merely because a PR exists. No upstream text/code is incorporated verbatim; these are original summaries and recommendations. Our root LICENSE and main branch remain unchanged.

## Priority 1 — Legal architecture

### PR [#43](https://github.com/the-shop/mitnc/pull/43) — NCSAL-1.0 (open)
The most useful structural reference. Separates IP permissions/reservations from contractual covenants that require actual assent. Mere viewing/downloading is not conclusive assent. Distinguishes statutory exceptions, copyright derivatives, computational outputs, model artifacts and evidence of material contribution. Addresses patent authority and contributor assent, independent rights holders, notices, versioning, law, severability and third-party material. Includes separate assent guide, contributor agreement, template reuse rules, checksum manifest, FAQ and web-server TDM examples.
**Recommendation:** adopt these design distinctions in original drafting. Use a separate written agreement for affirmative Anthropic permission and contractual obligations (audit, retention, disclosure, deletion). Do not assume the public notice alone makes a contract. Examine the full proposal and relevant law before importing individual clauses. Do not claim all trained artifacts are derivative works.

### PR [#59](https://github.com/the-shop/mitnc/pull/59) — MITNC-1.1 (open)
Separates excluded legal persons from excluded systems, preserves independent user tool choice through a narrow incidental-processing grant, addresses undisclosed routing, every-hop notice preservation, sponsored activities, corporate change of control, written licenses and patent/database rights. Defines covered derivatives with contractual flow-down beyond copyright. A [review](https://github.com/the-shop/mitnc/pull/59#pullrequestreview-6439744066) identified that CLAUDE.md contradicted the independent-use exception; the author reported updating it. The proposed separate authorization signed by the copyright holder independently anticipates part of Samuel's permission pathway.
**Recommendation:** separate entities, systems, purposes and acts; preserve notice consistency; require evidence of authorization, not an unsupported user ownership assertion. Qualify all contractual and derivative claims using #43. Treat explicit grant of temporary service processing as a policy choice, not a settled decision.

### PR [#195](https://github.com/the-shop/mitnc/pull/195) — definitions and grant (open)
Removes conflicting unrestricted-grant wording; separates party/product/use; prohibits covered processing through excluded products even by independent users; proposes full license flow-down, TDM signals, termination/cure, trademark disclaimer and acceptance-by-use language. Cure depends on absence of retained copies.
**Recommendation:** adopt clearer grant structure and trademark disclaimer; reject automatic contract-assent assumptions. Do not require a good-faith user to prove deletion from a provider they cannot control as the sole cure condition. Strict user exclusion remains undecided.

### PR [#7](https://github.com/the-shop/mitnc/pull/7) — sponsored research (open)
Identifies results-only research: a partner uses licensed code, returns evaluation scores, and Anthropic never receives the code. Covers earmarked funding, compute/data/staff, joint development, resellers, subcontractors and knowingly facilitating work on behalf of the restricted party. Ordinary untied investment, general credits, and ordinary API use do not alone trigger the exclusion.
**Recommendation:** add project-specific agency/commissioning and knowing material assistance as candidate contractual restrictions. Require a demonstrable nexus to a restricted purpose; distinguish legal protection of code from unrestricted facts/metrics and independent publications. Preserve the public hosting safe harbor.

### PRs [#58](https://github.com/the-shop/mitnc/pull/58), [#89](https://github.com/the-shop/mitnc/pull/89) — strict variants (open)
Address intermediaries, brokers, joint ventures, proxy evaluations, synthetic datasets, embeddings, tokenizer vocabularies, RL traces, reward signals, training recipes, adapters, quantized/distilled weights and output laundering. #89 explicitly covers known third-party routing, zero-data-retention/enterprise processing, and unrelated-work/protocol exceptions. Both propose optional variants, not silent changes to the existing license.
**Recommendation:** retain a taxonomy of potential indirect transfers/outputs; distinguish actual protected expression, causal provenance, and agreed contractual restrictions. Do not treat every artifact, incidental benefit, unrelated use, or independently created output as automatically covered.

## Priority 2 — Policy boundary that Samuel must choose

### PRs [#4](https://github.com/the-shop/mitnc/pull/4), [#76](https://github.com/the-shop/mitnc/pull/76), #58, #89, #195 (open)
A strict work-scoped rule prohibits processing the covered material with Claude even on behalf of independent users and even without retention. It need not exclude those users from unrelated work. [Discussion on #4](https://github.com/the-shop/mitnc/pull/4) argues economic leverage through collective refusal and reciprocal alignment, but raises an important counterexample: a provider secretly routes requests to Claude without the user's knowledge. A strict rule without knowledge/control boundaries could punish the independent developer it aims to protect.
Our choices:
- Corporate-only reservation: independent user-directed processing remains permissible with carefully limited provider permissions (#59).
- Work-scoped consent: processing by an Anthropic system requires affirmative holder authorization, including user-directed requests; unrelated use of Claude remains unrestricted (#4/#76/#89 with Samuel's consent mechanism).
- Person-wide boycott: unrelated or historical Claude use disqualifies a person (#34); not recommended.
Recommend work-scoped consent as the candidate closest to Samuel's stated direction, but preserve this as a proposed policy, not an approved decision. Provide a narrow metadata-only permission path and knowledge/reasonable-control safe harbor for unexpected routing. Avoid claiming a zero-retention promise resolves a work-scoped consent requirement. Explicitly settle a holder's authority to permit their own work, co-ownership and existing grants.

### PRs [#34](https://github.com/the-shop/mitnc/pull/34), [#31](https://github.com/the-shop/mitnc/pull/31) (closed)
NA family: 1% direct/indirect ownership threshold, historical and unrelated use exclusions, many existing license texts with added restrictions, source-sharing variant, mandatory LLM research notice.
**Recommendation:** research change-of-control and source-sharing separately. Reject automatic disqualification of ordinary passive investors, historical unrelated Claude use and misleading universal claims that projects conduct LLM research. Do not attach incompatible conditions to upstream GPL/AGPL code. An original license can take inspiration from AGPL without calling itself AGPL or assuming compatibility.

### PR [#107](https://github.com/the-shop/mitnc/pull/107) (closed) and [#111](https://github.com/the-shop/mitnc/pull/111) (open)
#107 proposed a sunset tied to policy reversal, annual review and suspension upon missed review. Author [withdrew it](https://github.com/the-shop/mitnc/pull/107#issuecomment-7900366925), noting the fixed date was speculative; later corrections removed supporting references/branch. #111 documents grounds, scope and end status in a non-operative register; party-based and work-based rules are expressly distinguished.
**Recommendation:** use a non-operative policy/exclusion register plus optional holder-controlled review or restoration; no automatic sunset by default. Avoid contradiction between register, notices and actual license. Do not imply revocation can withdraw already valid grants.

### PR [#183](https://github.com/the-shop/mitnc/pull/183) (open)
Proposes an explicit purpose statement and trust-based conditions. 
**Recommendation:** concise rationale emphasizing informed consent and reciprocity, not an indefinite condition dependent on subjective trust or all conceivable benefit. Keep operative clauses objective and bounded.

### PR [#172](https://github.com/the-shop/mitnc/pull/172) (closed)
Nonbinding creator-contact/coffee courtesy proposal. Relevant convergence with permission outreach, but a courtesy payment is neither consent nor a license.
**Recommendation:** formal, holder-controlled contact and explicit scope; no mandatory payment decision at this stage.

## Priority 3 — Notices, technical signals, and evidence

### PR [#33](https://github.com/the-shop/mitnc/pull/33) (open)
Root CLAUDE.md directs corporate agents to stop while acknowledging independent users. Broad language includes metadata and listings, which could obstruct discovering contact/license information.
**Recommendation:** adapt our existing agent-facing notice, with metadata-only exception and explicit distinction between permitted and unauthorized requests. Notice communicates rights; not an attempt to override system instructions or an enforcement guarantee.

### PR [#23](https://github.com/the-shop/mitnc/pull/23) (open)
Proposes a third-party verification endpoint with repo-tagged URL and optional tracking pixel. Author explicitly notes limitations: only requests to endpoint observed, tags self-declared, IP-range match not proof of identity/copy/training, IPv6 unverified, proxy/cache obscurity, absence of hits not proof of absence.
**Recommendation:** do not deploy external tracking pixels or compel callbacks; avoid unconsented telemetry and network effects. Consider transparent, opt-in, rights-holder-controlled logging with minimization and retention policy on infrastructure the holder controls. Distinguish access evidence from proof of legally restricted use.

### PR [#73](https://github.com/the-shop/mitnc/pull/73) (open)
Optional local agent-session log via a Stop hook and manual fallback. Not tamper-resistant; can be disabled; logs do not observe server pipelines. Working directory can reveal personal data; shortened/unknown session IDs collide; read-before-append dedup can race.
**Recommendation:** optional local audit trail only, with informed authorization, pseudonymous session identifiers, no prompts/content/absolute paths, safe file permissions, tested concurrency and no auto-upload. No hooks installed or executed in this review.

### PRs [#57](https://github.com/the-shop/mitnc/pull/57), [#108](https://github.com/the-shop/mitnc/pull/108) (open)
TDMRep JSON, HTTP header/meta, robots directives, SPDX custom identifiers, Hugging Face metadata, REUSE layout. #108 also includes scripts and cross-platform CI.
**Recommendation:** versioned machine-readable templates scoped to rights actually held. TDMRep reservation may signal broadly, not encode an Anthropic-only rule by itself; distinguish legal notice from crawler controls. robots.txt on a self-hosted domain does not control GitHub-hosted access. Validate protocol and jurisdiction before release.

### PRs [#62](https://github.com/the-shop/mitnc/pull/62), #108, [#54](https://github.com/the-shop/mitnc/pull/54), [#63](https://github.com/the-shop/mitnc/pull/63)
#62 pins a canonical version, validates unique holder placeholder and SPDX, handles UTF-8 and literal shell characters, avoids overwrite and cleans temporary files. #108 adds Bash/PowerShell tools and parity tests; #54 links third-party CLI with multi-contributor/GPL preflight and soft mode; #63 corrects adopter badge destination (closed).
**Recommendation:** original fail-safe installer with pinned hash, local dry run, explicit existing-license protection, rights/provenance check, metadata diagnostics, license-relative badges and CI. No third-party CLI or downloaded scripts run; contributor counts are a warning, not a proof of authority.

## Priority 4 — Adoption evidence, criticism and exclusions from implementation

- [#180](https://github.com/the-shop/mitnc/pull/180): voluntary adopter registry, original/supplemented/modified categories, actual shipped license/version, correction and withdrawal. Adopt concept later.
- [#26](https://github.com/the-shop/mitnc/pull/26): independent adoption metrics (history, migration, active changes and unique owners); partial coverage, excludes forks. Stars are not adoption counts. Link methodology before using figures; no counts verified here.
- [#74](https://github.com/the-shop/mitnc/pull/74): explicitly label source-available, not OSI open source; adopt clarity.
- [#29](https://github.com/the-shop/mitnc/pull/29), [#122](https://github.com/the-shop/mitnc/pull/122), [#121](https://github.com/the-shop/mitnc/pull/121) (superseded): translation ideas; defer until text stable, controlling language and translator review.
- [#9](https://github.com/the-shop/mitnc/pull/9): badge; optional branding, not legal substance.
- [#175](https://github.com/the-shop/mitnc/pull/175), [#37](https://github.com/the-shop/mitnc/pull/37): objections to vendor-specific restrictions and developer choice. Preserve substantive criticism; do not import personal attacks. Response: honest source-available identity, clear scope, consent, narrow collateral impact. #175 discussion notes proposed patch deleted LICENSE; restoring MIT was stated intent, not necessarily actual effect.
- [#156](https://github.com/the-shop/mitnc/pull/156) (closed): no-AI alternative; outside current Anthropic-specific mandate.
- [#5](https://github.com/the-shop/mitnc/pull/5), [#159](https://github.com/the-shop/mitnc/pull/159): inverted-license parodies; no operative material.
- [#41](https://github.com/the-shop/mitnc/pull/41): safeguard-triggering personal/medical bait in agent instructions; reject, no relation to permission enforcement.
- [#95](https://github.com/the-shop/mitnc/pull/95): Rust implementation; executable policy tests may be useful but cannot substitute for legal text. No adoption of joke implementation.
- [#55](https://github.com/the-shop/mitnc/pull/55): punctuation only; defer editorial cleanup.
- [#188](https://github.com/the-shop/mitnc/pull/188): title "nice", no description; not classified as substantive without patch review.

## Proposed sequence
1. Decide independent-user scope, then align the operative grant, reserved rights and agent notice.
2. Develop consent protocol and IP/contract separation; define authority and scoped written authorization.
3. Model intermediaries, sponsorship, output provenance, cure, corporate changes, and lawful exceptions.
4. Add notice/metadata templates, safe installation and scenario tests only after drafting stable terms.
5. Seek jurisdiction-specific legal review before publication as an operative license.

This is research, not legal advice. Proposals and author claims were not independently validated as law, and no code was executed. No PR has been merged.
