# ProjectLens

![ProjectLens — understand the engineering behind a project](assets/banner.svg)

A reusable AI prompt for turning accessible software projects into structured, evidence-based technical documentation.

ProjectLens is a prompt, not a hosted service or automated scanner. It asks an AI assistant to investigate implementation rather than merely summarize a README, and to explain important components in proportion to their role.

## Quick start

1. Open [PROMPT.md](PROMPT.md) and copy its contents.
2. Replace the Project input with a repository URL, uploaded ZIP or accessible workspace path.
3. Choose an analysis mode and optionally specify your audience or focus.
4. Submit the prompt to an AI assistant with access to the project. Review its evidence and coverage ledger before relying on the report.

For coding agents, open the project workspace first. For chat assistants, upload files or use a supported repository connection if URL access is insufficient. Never upload secrets or proprietary code without permission.

## Analysis modes

| Mode | Best for |
|---|---|
| Quick | Orientation and initial review; intentionally partial |
| Standard (default) | Comprehensive project understanding |
| Deep | Detailed implementation and technical reference |
| Onboarding | Learning where and how to make changes |

## What it covers

Languages and versions, direct dependencies, architecture, source organization, features, frontend, backend, APIs, storage, AI/ML, datasets, workflows, configuration, deployment, external resources and significant quality findings. Sections adapt to the project; irrelevant domains are omitted.

## Examples and evaluation

See [illustrative full-stack](examples/full-stack.md), [AI/ML](examples/ai-ml.md) and [data science](examples/data-science.md) excerpts. These are fictional formatting examples, not results from actual model runs.

Use the [benchmark protocol](benchmarks/PROTOCOL.md) to evaluate outputs. No cross-model benchmark results are claimed for this release.

## Compatibility and limitations

Designed for general chat assistants and repository-aware coding agents, including ChatGPT, Claude, Gemini and Antigravity. Compatibility has not been independently tested. Results depend on file access, context limits and model compliance. Static analysis cannot establish runtime correctness. The prompt cannot guarantee exhaustive inspection or prevent hallucinations.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CHANGELOG.md](CHANGELOG.md). Licensed under [MIT](LICENSE).
