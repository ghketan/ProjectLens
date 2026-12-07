# ProjectLens

![ProjectLens — understand the engineering behind a project](assets/banner.svg)

A reusable AI prompt for turning accessible software projects into structured, evidence-based technical documentation.

ProjectLens is a prompt, not a hosted service or automated scanner. It asks an AI assistant to investigate implementation rather than merely summarize a README, and to explain important components in proportion to their role.

## Quick start

1. Paste or attach [PROMPT.md](PROMPT.md) in an AI assistant (no editing of the file is required).
2. Share a Git repository URL, attach a project ZIP/folder, or point to an accessible workspace path — either right away or when prompted.
3. Choose investigation depth, reader knowledge, purpose, output format, focus, execution permission or a prior ledger/report to resume from, or simply say "use defaults."
4. Review the assistant's evidence, coverage ledger and acceptance gate results before relying on the report.

For coding agents, open the project workspace first. For chat assistants, upload files or use a supported repository connection if URL access is insufficient. Never upload secrets or proprietary code without permission.

## Depth, audience and purpose

| Investigation depth | Best for |
|---|---|
| Quick | Orientation and initial review; intentionally sampled |
| Standard (default) | Full meaningful knowledge reference across accessible first-party files |
| Deep | Extended engineering reference with deeper symbol tracing and appendix |

Other controls are independent of depth:

- **Reader knowledge:** `Beginner` (default), `Intermediate` or `Expert`
- **Purpose:** `Understanding` (default), `Onboarding`, `Academic` or `Audit`
- **Output:** `Markdown` (default), `Chat`, `PDF`, `HTML` or `DOCX`
- **Execution permission:** `Static only` (default) or explicitly authorized isolated testing
- **Resume from:** optional previous evidence ledger or report for the same snapshot

Legacy `Mode` and `Audience` inputs remain accepted (`Onboarding` mode maps to `Standard` depth and `Onboarding` purpose).

## What it covers

Languages and versions, direct dependencies, architecture, source organization, features, frontend, backend, APIs, storage, AI/ML, datasets, workflows, configuration, deployment, external resources and significant quality findings. Sections adapt to the project; irrelevant domains are omitted.

## Examples and evaluation

See [illustrative full-stack](examples/full-stack.md), [AI/ML](examples/ai-ml.md) and [data science](examples/data-science.md) excerpts. These are fictional formatting examples, not results from actual model runs.

Use the [benchmark protocol](benchmarks/PROTOCOL.md) to evaluate outputs. No cross-model benchmark results are claimed for this release.

## Compatibility and limitations

Designed for general chat assistants and repository-aware coding agents, including ChatGPT, Claude, Gemini and Antigravity. Compatibility has not been independently tested. Results depend on file access, context limits and model compliance. Static analysis cannot establish runtime correctness. The prompt cannot guarantee exhaustive inspection or prevent hallucinations.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CHANGELOG.md](CHANGELOG.md). Licensed under [MIT](LICENSE).
