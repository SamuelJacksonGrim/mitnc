# Consent and enforcement — requirements backlog

Status: candidate requirements derived from Samuel's plan and upstream review; not operative terms. See UPSTREAM-PR-REVIEW.md for source links. Priorities are proposed.

## P0: permission architecture
- C01: identify covered work, version, license identifier, rights holder and designated contact; allow pseudonyms and organizational identifiers. Verify authority rather than demand legal names.
- C02: distinguish legal entities, their agents, automated systems, direct/indirect purposes and particular uses. The agent does not independently bear corporate legal obligations.
- C03: prior affirmative scoped permission, in a durable record; request includes identity, work/version, acts/purpose, model/provider/recipient, retention, subprocessors, outputs/redistribution, expiration and proposed safeguards. No response means no grant under the license.
- C04: separately identify minimum license/contact discovery and statutory exceptions; do not require agreement merely to read a notice.
- C05: separate IP permissions from actual contractual assent and negotiated terms; record version, actor, evidence and date of assent where contractual duties are relied upon.
- C06: decision pending: independent customer uses Claude on covered material. Option A permits strictly incidental processing with no separate corporate exploitation. Option B requires rights-holder consent even for user-directed processing, but does not penalize unrelated or past tool use. Candidate preference: B subject to Samuel's review.
- C07: protect good-faith users against hidden routing outside knowledge/control; stop further restricted processing upon discovery and mitigate within reasonable control.
- C08: maintain one authoritative license and matching human/agent notices, metadata, and version identifiers.

## P1: restricted corporate paths and remedies
- E01: sponsored evaluation returning only scores, earmarked funding/compute, joint projects, agents/subcontractors and brokers; distinguish restricted-purpose nexus from general funding and public availability.
- E02: provenance records for artifacts incorporating protected material; separate copyright derivatives and contract-defined deliverables. No automatic legal claim over every embedding, weight, fact, metric or independent creation.
- E03: potential negotiated contractual commitments: access/retention records, limited purpose, onward transfer, notification of unauthorized use, reasonable mitigation/deletion, independently verifiable compliance, remedies. Define feasible scope and confidentiality; do not mandate blanket access to internal systems by public notice alone.
- E04: changes of control, downstream preservation, termination for material breach and proportionate cure; existing rights and compliant downstream recipients protected as applicable.
- E05: optional transparent exclusion register and holder-controlled restoration. No automatic fixed sunset assumed. No changes to commercial grant or AGPL-inspired network obligations without approval.

## P2: implementation and adoption
- T01: versioned machine-readable rights notice, SPDX/REUSE/HF metadata and scoped TDM signals; verify standards and platform restrictions.
- T02: local or first-party logging only as opt-in; no tracking pixels, forced network requests, unapproved hooks, collection of private content or exposure of personal paths. Attestations are limited evidence, not proof of training or legal infringement.
- T03: safe installer: pin version/hash, validate template, UTF-8, exact substitution, no overwrite by default, dry run, safe handling of symlinks and shell characters, upstream rights warning, cross-platform tests.
- T04: voluntary adoption registry with shipped license/version and methodology; distinguish stars from adoption.
- T05: plain language FAQ, independent user scenarios, compatibility limits, translations only after stable legal text.

## Additional acceptance scenarios
| Case | Candidate result |
|---|---|
| Agent encounters only rights metadata | May identify notice/contact; no broader permission implied. |
| Agent user claims to be creator without authority | Verify the scope/authority before relying on purported permission. |
| Rights holder affirmatively grants Claude a one-time review | Permitted only within the grant where holder has authority. |
| Independent user's provider secretly routes requests to Claude | No automatic disqualification for acts outside knowledge/reasonable control; address subsequent discovery. |
| Independent user uses Claude on unrelated material | Not restricted by work-scoped design. |
| Customer has zero-retention Claude plan | Not a substitute for affirmative permission if strict work scope is selected. |
| Partner uses licensed code for earmarked corporate evaluation, returns only metrics | Examine protected acts, corporate-purpose nexus and actual contractual obligations; no automatic copyright in scores. |
| Third-party broker includes covered expression in dataset | Evaluate applicable IP rights, knowledge and contract; trace origin and transfer. |
| Independent publication of uncopyrightable findings | Do not claim copyright over facts. |
| Local attestation file says Claude ran | Corroboration only; not proof of file access or training. |
| External endpoint sees a crawler-range IP | Evidence of endpoint request only; not proof of model identity, cloning or ingestion. |
| Notice says stop but license expressly permits task | Notice must be corrected to reflect operative terms. |
| Installer detects existing LICENSE or multiple copyright holders | Default no overwrite; warn and require appropriate authority. |
| A later fork changes a license label without matching terms | Preserve version identity; do not misrepresent canonical text. |

No final license changes yet. Legal review and explicit user decisions remain necessary.
