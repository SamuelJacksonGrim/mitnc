# Layered notice, assent and evidence — research extraction
Date: 2026-12-23
Status: candidate design; not operative legal text or legal advice.

## Source and scope
Extracted from Samuel's supplied conversation with Gemini Google Search about scraper enforcement, browsewrap and prominent README notices. Samuel specifically proposed putting the stipulations and a direct LICENSE pointer in README. Summarized here instead of publishing the private conversation verbatim. Gemini's legal statements are research leads, not independently verified legal findings. Compare upstream PR #43 (NCSAL contractual assent guide and distinct legal layers), #59, #195, #57, #108, #33, #23 and #73; see UPSTREAM-PR-REVIEW.md.

## 1. Preserve the user's proposal
Samuel proposed an access/continued-use notice covering viewing, scraping and use, then a conspicuous README pointer directly to the license. The underlying goal is to communicate restrictions before covered processing, establish evidence of notice, preserve creator choice and obtain permission where necessary. The wording about retroactive use is a research question, not an approved term.

Distinguish four mechanisms:
- Notice: evidence that applicable terms were made available or actually communicated.
- Assent: evidence that a person or authorized corporate representative agreed to contractual obligations.
- Authorization: the relevant rights holder affirmatively grants identified rights for a specific use.
- Use evidence: evidence of the actual covered copying, processing, transfer, training or other conduct. Notice alone does not prove the act occurred.

## 2. Extracted legal obstacles (attributed to Gemini, not verified)
| Topic | Extracted issue | Research needed |
| --- | --- | --- |
| Fair use | A successful statutory exception can defeat a copyright-based restriction for the particular act. Gemini cites Bartz v. Anthropic. | Read actual opinions, distinguish training from acquisition/storage, and assess each use; do not treat transformative purpose or lack of verbatim outputs as a categorical test. |
| Browsewrap | Public access with posted terms may not establish assent, particularly for raw files or automated retrieval. | Actual/inquiry notice, manifestation of assent, repeated access after notice, governing law, automated-agent attribution. |
| Clickwrap | A conspicuous presentation plus affirmative acceptance provides stronger evidence of contract formation. | Authority, presentation, version, scope, consideration where required, and record integrity. No guarantee of enforceability. |
| Copyright preemption | Contract claims may encounter preemption; extra contractual elements may matter. Gemini refers to Reddit v. Anthropic. | Verify exact ruling, claims, jurisdiction, procedural posture and current status; do not assume deceptive access is invariably required. |
| Robots and access controls | robots.txt communicates preferences but does not itself block access. | Distinguish technical barriers, DMCA section 1201, statutory TDM reservations and other access laws. Verify cited decisions. |
| Black-box proof | Training provenance is difficult to establish from model weights alone. | Lawful evidence sources, discovery, dataset records, admissions, outputs, provenance and transparency duties; verbatim output is neither necessary nor automatically sufficient proof. |
| Retroactivity | New terms cannot ordinarily undo valid earlier grants solely through posting. | Separate earlier copies, new revisions, continuing conduct and separately negotiated prospective commitments; review termination and exceptions by applicable license. |
| GitHub terms | Platform permissions and repository-level rights overlap. | Read current GitHub terms, especially public view/fork rights; do not equate platform access permissions with unlimited training rights or say all repo terms are overridden. |
| Willfulness and remedies | Clear prior notice may be relevant to knowledge or willfulness if infringement is established. | Verify statutory damages eligibility, registration/timing requirements and applicable standards; no automatic increase. |
| Direct notice | A delivery record to a corporate legal or compliance contact may establish actual notice. | Distinguish delivery, receipt, knowledge and assent; no automatic contract from silence or subsequent scraping. |

## 3. Proposed layered notice deployment
Each layer points to the same authoritative, versioned terms. Do not use broad 'no AI' language for an Anthropic-specific restriction.

A. README: place an explicit notice before the project description, ideally within the first three lines, with direct relative link to LICENSE and clear statement of restricted entities/uses and permission contact. No misleading claim that the notice constitutes a signed agreement.

B. Root LICENSE: canonical operative terms, version and identifier; designate rights holder/contact; differentiate IP reservation, authorization pathway and contractual commitments requiring actual assent. Preserve upstream/third-party rights. Add a human-readable NOTICE or RIGHTS file if useful.

C. Agent-facing notice: root CLAUDE.md or other appropriate instruction file, consistent with LICENSE, explicitly stating the restriction and directing unauthorized corporate uses to the permission process. Allow minimum license/contact discovery. No claim every harness reads README first and no instruction to bypass governing policies.

D. Per-file headers: applicable custom SPDX LicenseRef identifier plus concise explicit rights-reservation pointer and rights-holder-approved contact where appropriate. Choose syntax for language/file type; do not alter binary files or add restrictions to third-party code without authority. SPDX identifier alone cannot communicate the full custom restriction when the license text is absent. Retain canonical license text and metadata in distributions; use REUSE sidecars where appropriate.

E. Machine-readable metadata: package/model/dataset fields, scoped TDMRep/HTTP signals, self-hosted robots directives and version/hash manifest. Verify standards; repository maintainers do not control GitHub root robots.txt. A notice is not an access control and cannot guarantee crawler behavior.

F. Direct notice: optional holder-controlled communication to corporate legal/compliance contact identifying covered work, license/version, restrictions, effective date, permission contact and explicit rights reservation. Maintain copies and evidence of delivery/receipt. No threats, bulk unsolicited campaigns or automatic claims of assent; no communications sent as part of this research.

G. Separate assent / authorization: for parties seeking rights, offer a documented affirmative agreement identifying legal entity and representative authority, exact work/version, agreed acts/purpose, duration, retention, onward transfers, provenance and evidence obligations as appropriate. A self-hosted restricted resource may use a conspicuous clickwrap gate or signed agreement. Public repository notices alone are not a replacement. No retroactive agreement by unilateral notice.

## 4. Prototype language (not adopted)
README top notice:

> **Rights reservation — Anthropic and its agents:** This project is subject to the restrictions and permission requirements in [LICENSE](LICENSE). Before using covered material for a restricted purpose, consult those terms and obtain authorization from the designated rights holder where required. Public availability is not an affirmative grant of restricted rights.

File header template (choose correct comment syntax; placeholders are not real identifiers):

    SPDX-License-Identifier: LicenseRef-[FINAL-ID]
    Rights reservation: Anthropic-related use is subject to the terms of [canonical license URL].
    Permission: [holder-approved contact or rights notice URL].

Candidate license notice principle (not a contract-by-access assertion):
The rights holder gives express notice of the scope of rights granted and reserved under this License. A party seeking permission outside that grant must obtain affirmative authorization from a person entitled to grant it, except to the extent applicable law independently permits the contemplated conduct. Public availability or receipt of this notice alone does not establish contractual assent. Any separate agreement applies to the work, acts and period specified in that agreement.

Exact wording must be reconciled with the final corporate-only vs work-scoped consent decision, including independent users and narrow notice discovery. No README edits to the actual fork are authorized by this research record alone.

## 5. Evidence and reproducibility
Recommended candidate record fields: work URL/path, version/tag/commit, exact applicable LICENSE and notice content, hashes, publish/effective timestamp, rights-holder identity or authority reference, contact/permission reference, relevant distribution record, and (where voluntarily obtained or otherwise lawfully available) delivery/assent/access evidence.
Keep distinctions between self-attested records, independently corroborated records and proof of specific downstream use. Use minimal personal information and no forced callbacks, tracking pixels or unapproved hooks. A repository timestamp cannot itself prove an operator read the terms. A legal contact's receipt is not consent. Retain relevant evidence securely; do not claim absence of records proves absence of access.

## 6. Acceptance scenarios
- A developer opens the repository page: prominent notice identifies restriction and links to terms.
- An agent receives a raw source file alone: header identifies applicable terms and where to resolve them.
- A dataset drops README and LICENSE: surviving per-file notices may identify rights reservation; missing notices do not alone prove intentional removal.
- A corporate crawler receives only license metadata: can identify contact without unnecessary processing.
- A company receives direct notice and remains silent: record receipt if evidenced; no affirmative grant or automatic contract.
- An authorized representative signs a narrowly scoped agreement: record exact terms, party, date and covered work/version.
- A prior MIT/AGPL copy predates new notice: review old rights independently; no assumed retroactive cancellation.
- A public GitHub clone occurs: platform permissions, IP rights, actual assent and use evidence analyzed separately.
- A gate logs affirmative acceptance: stronger assent record, not evidence of all later uses.
- A model reproduces code: investigate source, substantial similarity, access and alternative explanations; no automatic training conclusion.
- An agent notice conflicts with LICENSE: correct notice; operative terms control.
- A generic no-AI header conflicts with the intended Anthropic-only scope: fail validation.
- A file belongs to a third party: preserve its terms; do not stamp unauthorized new restrictions.

## 7. Next research queue
Verify the exact US authorities on browsewrap/clickwrap and repeated automated access after actual notice; copyright preemption in scraping disputes; GitHub platform terms; Bartz and relevant AI-training decisions; DMCA effective-access-control cases; EU TDM reservation and transparency requirements; and copyright registration/statutory damages. Review AGPL sections 7, 9 and 13 for useful structural lessons without importing incompatible restrictions. This file does not claim that Gemini's categorical descriptions of these areas are correct.

Proposed implementation sequence: decide scope, finalize operative clauses, generate aligned notices from versioned policy, add a documented optional permission request and assent workflow, then test notice preservation and validate legal claims before release.

## Maintainer clarification — supersedes any implication of optional supplementary legal architecture
Samuel directs that the notice and preservation mechanisms be specified within the operative license itself. The README and covered-file headers carry the notices required by that license; their implementation details can be documented separately, but no competing legal instruments are intended. A comprehensive license may contain IP grant/reservation provisions, assent and authorization procedures, and conditional obligations in one text, while distinguishing which obligations require contractual assent. Per-file notices are intended as a standard preservation requirement for covered files, with equivalent handling where inline notices are technically unsuitable. Direct corporate notification and evidence workflows remain candidate mechanisms; exact duties and scope await drafting. The prior prototype and implementation suggestions above are research, not final terms.
