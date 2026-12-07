# Changelog

## 1.2.1 — Interactive configuration (release candidate)
- Added Section 0 (`Interactive initialization`) so users can upload or paste `PROMPT.md` without editing placeholders; the assistant collects missing settings in a single compact turn or starts immediately when core inputs/defaults are supplied.
- Added activation safeguards distinguishing prompt activation from prompt review/editing, preventing mistaking `PROMPT.md` for a project archive, and forbidding fake UI controls when native selectors are unavailable.
- Updated closing handoff instructions to apply interactive initialization before beginning investigation.
- Cross-model validation remains pending.

## 1.2.0 — Structured Knowledge Edition (release candidate)
- Added a five-stage execution pipeline (`Access and inventory`, `Evidence collection and knowledge map`, `Coverage decision and recovery`, `Explanation and canonical content`, `Editorial construction and rendering`) and explicit priority precedence.
- Added `Resume from` input support and structured continuation metadata for multi-pass investigation on the same snapshot.
- Replaced the general explanation checklist with mandatory structured content units (`Technology profile`, `Concept teaching block`, `Feature walkthrough`, `Model/algorithm profile`, `Structured inventory rules`).
- Refined the three-layer report architecture into 9 numbered sections with explicit visual/diagram contracts and PDF/DOCX rendering fidelity checks.
- Expanded acceptance gates to five (`Evidence`, `Investigation`, `Understanding`, `Structure and content preservation`, `Rendering/delivery`) with `Pass / Partial / Fail / Not applicable` outcomes.
- Cross-model validation remains pending.

## 1.1.0 — Independent controls, explanation contract and acceptance gates
- Separated investigation depth (`Quick`, `Standard`, `Deep`), reader knowledge (`Beginner`, `Intermediate`, `Expert`), purpose (`Understanding`, `Onboarding`, `Academic`, `Audit`), output format (`Markdown`, `Chat`, `PDF`, `HTML`, `DOCX`) and execution permission, while preserving legacy `Mode` and `Audience` compatibility.
- Added an explicit explanation contract (`What`, `Where`, `Why`, `How`, `Example`, `Limitations and evidence`) scaled by component importance.
- Reorganized the report structure into an adaptive three-layer reading experience (project overview, engineering internals and technical reference).
- Formalized evidence status labels, file-ledger coverage rules, multi-format presentation guidance and mandatory acceptance gates (`Investigation completeness`, `Understanding`, `Editorial quality`).
- Cross-model validation remains pending.

## 1.0.0 — Initial release candidate
- Adaptive master prompt with four modes.
- Evidence, version provenance and coverage requirements.
- Illustrative examples, contribution guidance and benchmark protocol.
- Cross-model validation remains pending.
