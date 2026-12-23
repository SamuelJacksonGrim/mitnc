# Design record

## Confirmed direction (Samuel, 2026-12-23)
- Take inspiration from AGPL-3.0, but target Anthropic and its agents specifically.
- Address agents that scrape or analyze covered works directly.
- Cover repositories, applications, tools, research and other designated material.
- Provide a formal channel for contacting the creator or current authorized rights holder, using identifiers supplied with the protected material.

## Proposed, not yet approved
- Draft an independent source-available license; do not modify or claim compatibility with AGPL itself.
- Default deny corporate acquisition/use under the license, with a scoped written permission pathway.
- Separate corporate benefit from legitimate independent customers using Claude on their own behalf. Preserve upstream's independent-user exception provisionally; explicitly settle whether and how service-side transient processing fits.
- Allow minimum processing of license/contact metadata to determine permissions. No bulk content access merely to discover terms.
- Consent should identify parties, version/scope, purposes, retention, onward transfer, expiration, and any conditions; no implied permission from silence.
- Maintain notices on covered copies, with derivative/aggregation boundaries consistent with actual rights. Do not presume trained weights always constitute derivative works.
- Explore a separately optional source-disclosure or network-use obligation; do not assume Samuel wants full copyleft.
- Consider machine-readable rights reservations and evidence of assent for separately negotiated contracts. Do not present a notice as a technical enforcement mechanism.

## Legal research and limits
- US fair use, 17 USC 107: https://www.copyright.gov/title17/92chap1.html — a license cannot by mere assertion extinguish statutory exceptions; distinguish copyright scope from independently enforceable contractual commitments.
- EU Directive 2019/790, Arts. 3 and 4: https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX%3A32019L0790 — Art. 4 permits appropriate rights reservation (machine-readable for public online content); Art. 3 has a separate scientific-research exception. Check national implementation and eligibility.
- AGPL-3.0 sections 7 and 13: https://www.gnu.org/licenses/agpl-3.0.en.html — further restrictions and network source access; avoid adding incompatible terms to third-party AGPL code. Use original wording for our own new provisions.
- Open Source Definition: https://opensource.org/osd — entity-based restrictions are incompatible with OSI open-source criteria.
- Upstream MITNC LICENSE and README: https://github.com/the-shop/mitnc — original baseline; confirm rights to adapt/distribute text and preserve required upstream notices.
- Investigate GitHub platform terms, copyright ownership/assignments, dual licensing, patent and database rights, jurisdiction, contract assent, audit and remedies before adoption.

## Decisions pending
Commercial use by nonrestricted parties; redistribution and network copyleft; authorized independent Claude use; scope of corporate affiliates and service providers; authorization revocation and existing grants; treatment of pre-existing licenses; retention/remediation and evidence obligations; optional reciprocity trigger beyond Anthropic; license name/version. No claim of legal enforceability until counsel review.

## Maintainer clarification — 2026-12-23
Samuel clarifies that the operative provisions belong in a single comprehensive license instrument, not a collection of independent supplemental legal instruments. Length is not a constraint. The license itself should specify the obligations to display conspicuous README notices, retain and propagate rights notices in individual covered files and downstream copies, and communicate the applicable terms and authorization process to covered automated agents. README, file headers, metadata and agent-facing notices implement and point to the authoritative license; they do not create divergent terms. Require per-file headers where technically appropriate; provide an equivalent adjacent or manifest-based notice for formats without a suitable header, and preserve third-party notices. The exact drafting and legal distinction between license conditions, statutory reservations and contractual covenants remain to be reviewed; the latter may require actual assent even if stated within the same instrument. No final choice between adapting an existing license with permission and independently drafting a new one has been made.
