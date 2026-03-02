# Engineering Delivery Framework for the AI Era

A leader's interpretation guide for measuring and managing software delivery health in the age of AI-assisted and agentic development.

## What this is

A comprehensive metrics and pattern-recognition framework that helps engineering leaders see where delivery is actually healthy, where it is accumulating risk, and what to do about it — specifically in the context of AI-assisted and agentic development, where conventional benchmarks and intuitions no longer apply.

AI tooling compresses coding time but shifts bottlenecks into review, release, and production. Most teams are not measuring this shift. This framework provides the structure to detect and respond to it.

## What's inside

The framework is a single document ([ai-era-delivery-framework.md](ai-era-delivery-framework.md)) organized into six parts:

| Part | Contents |
|---|---|
| **Part 1: The Mental Model** | The five-stage delivery pipeline (Requirements → Creation → Handoff → Release → Production), Theory of Constraints applied to software delivery, and how AI shifts the constraint from Creation into Handoff. |
| **Part 2: The Metric Stack** | Definitions, benchmarks, and interpretation guidance for every metric across all pipeline stages — including AI-mode splits (assisted vs. agentic vs. unassisted) and the Feature Comprehension Score. |
| **Part 3: Getting Started** | Adoption tiers (Tier 1–4) for incremental rollout, from basic DORA metrics to full AI-era observability. |
| **Part 4: Pattern Recognition** | Five named multi-metric patterns — The AI Flood, The Velocity Illusion, The Planning Disconnect, The Rubber Stamp Risk, and The Healthy Team Fingerprint — each with diagnostic metric signatures. |
| **Part 5: The Response Playbook** | Structured responses for each pattern: what to investigate, what to change, and how to track whether the intervention is working. |
| **Part 6: AI Era Adjustments** | Quality gate configurations for AI-heavy teams, including gate ownership, skip-rate governance, and AI-assisted review guidelines. |

## Key ideas

- **Software delivery is a pipeline with constraints.** Optimizing upstream of the bottleneck makes the bottleneck worse. AI tools accelerate Creation; the constraint moves to Handoff.
- **Individual metrics mislead; patterns diagnose.** A single metric in isolation almost always tells an incomplete story. The framework uses named multi-metric patterns to identify systemic issues.
- **AI-assisted and agentic work require separate tracking.** Agentic PRs have 5.3x longer Pickup Time and ~33% acceptance rates vs. ~84% for manual PRs. Blending them produces misleading aggregates.
- **Trend matters more than absolute numbers.** Benchmarks (sourced from the LinearB 2026 Software Engineering Benchmarks Report) are calibration references, not targets.

## Benchmarks

All benchmark thresholds (Elite, Good, Fair, Needs Focus) are derived from the [LinearB 2026 Software Engineering Benchmarks Report](https://linearb.io) (8.1M+ PRs, 4,813 teams, 42 countries) using P75 aggregation unless otherwise noted. Your telemetry platform does not need to be LinearB — what matters is that you can observe the equivalent metrics.

## Getting started

1. Read **Part 1** (mental model) and **Part 3** (adoption tiers) — this gives you the conceptual framework and a practical adoption plan in about 30 minutes.
2. To diagnose a specific problem: **Part 4** (find your pattern) → **Part 5** (find the response).
3. To set up metrics for the first time: **Part 3** (pick your tier) → **Part 2** (metric definitions for that tier).

## Contributing

Issues and pull requests are welcome. If you have experience applying this framework in practice — especially in contexts not covered (regulated industries, monorepos, platform teams) — contributions to the pattern library and playbook are particularly valuable.

## License

This project is licensed under the [MIT License](LICENSE).
