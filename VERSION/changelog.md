# Changelog

This log tracks **scientific architecture**, **repository production**, and **publication milestones** separately. It does not imply that manuscript versions, research DOI records, and physical book editions share a single version number.

## 2026-11-10 — Kindle availability confirmed

### Publication
- Amazon KDP confirmed availability of the Kindle edition on 2026-11-10 (UTC).
- Kindle conversion workflow, edition-specific identifier and source-to-edition parity remain to be verified.

## 2026-11-09 — First hardcover availability confirmed

### Publication
- Amazon KDP confirmed availability of the First Hardcover Edition on 2026-11-09 (UTC); ISBN **979-8-234-29378-7**.
- Physical proof acceptance and source-to-submitted-PDF parity remain unverified. Retail release does not certify independent peer review or empirical validation.

## 2026-11-07 — First hardcover submitted for KDP review

### Publication
- Submitted *The Latent Cognition Trilogy*, First Hardcover Edition (2026), to Amazon KDP.
- Assigned hardcover ISBN **979-8-234-29378-7**; submission list price **USD 35.99**.
- Downloaded the KDP PDF proof and ordered a physical hardcover proof.
- Status at submission: **review pending**; not yet a verified live retail publication.

### Production corrections
- Resized oversized prologue figures for the 6 × 9-inch interior.
- Removed an internal Hypothesis 1 source-verification manifest from the print build.
- Corrected footnote and conversion artifacts, and isolated the comparative literature table.
- KDP Print Previewer cleared blocking layout errors; review notices concerning non-printable PDF markup remained informational.

### Identification
- Recorded the earlier ResearchGate DOI **10.13140/RG.2.2.32449.11363** and the current research DOI **10.13140/RG.2.2.29958.74561** in the hardcover.
- Preserved the separate SSRN DOI **10.2139/ssrn.6821299** for the related foundational DLI-LLM paper.

### Outstanding release control
- Synchronize the final Overleaf build to GitHub and establish source-to-submitted-PDF parity before tagging a final hardcover source release.
- Inspect the physical proof; record KDP acceptance and the actual retail publication date when confirmed.
- Resolve the scope of the repository MIT license relative to the book's all-rights-reserved notice.

## 2026-07 — Research record and RC1 baseline

- **2026-07-08:** Earlier ResearchGate record noted with DOI **10.13140/RG.2.2.32449.11363**.
- **2026-07-09:** SSRN upload recorded in the prior change history; preserve as historical activity, without conflating it with the Trilogy's current ResearchGate DOI.
- **July 2026:** RC1 represented the first complete architectural formulation and an earlier baseline, **not** the final hardcover publication state.

## 2026-06-04 — Architectural orchestrator baseline

- Standardized front-matter sequence and consolidated bibliography.
- Refactored the Pandoc compatibility layer and hyperref initialization.
- Recorded `main.tex` v1.0 as structurally frozen, allowing subsequent reviewed corrective edits.

## 2026-05-30–2026-06-03 — Editorial and LaTeX review

- Reviewed the X4 appendix, book organization, and editorial prospectus.
- Performed initial LaTeX quality review and introduced the `\frontchapter` macro.
- Established the initial release-candidate publication strategy.
