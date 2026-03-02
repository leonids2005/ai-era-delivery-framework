# Engineering Delivery Framework for the AI Era
*A leader's interpretation guide*

---

### Status and known gaps

This framework is complete and usable but not yet polished. Known gaps include: no testing/QA metrics (test coverage, pass rates), no worked example showing pattern diagnosis in action, no systematic treatment of Goodhart's Law risks across the metric stack, and limited guidance on multi-team Feature Comprehension Score or monorepo considerations. These will be addressed in future iterations. What is here — the pipeline model, metric definitions, pattern library, and response playbook — is ready to apply.

---

### How to navigate this document

This is a long document (~2,000 lines). You do not need to read it sequentially. Use the table below to find what you need.

| I need to... | Read |
|---|---|
| Understand the mental model (pipeline, constraints, AI impact) | Part 1 |
| Look up a specific metric (definition, benchmarks, what it doesn't tell you) | Part 2 |
| Know where to start adopting this framework | Part 3 |
| Diagnose what is happening on my team using metric patterns | Part 4 |
| Decide what to do about a pattern I have identified | Part 5 |
| Configure quality gates for AI-heavy teams | Part 6 |

**Recommended reading paths:**

- **First 30 minutes:** Part 1 (mental model) + Part 3 (getting started). This gives you the conceptual framework and a practical adoption plan.
- **Diagnosing a specific problem:** Part 4 (find your pattern) → Part 5 (find the response). Each pattern has a metric signature — match what you are seeing to a named pattern, then follow the playbook.
- **Setting up metrics for the first time:** Part 3 (adoption tiers) → Part 2 (metric definitions for the tier you are implementing).
- **Full read:** Sequential, but skip Part 6 on first pass unless you are actively configuring AI quality gates.

---

> **How to use this document:** Benchmarks reference the LinearB 2026 Software Engineering Benchmarks Report as an industry baseline calibration source. Your telemetry platform does not need to be LinearB — what matters is that you can observe the equivalent metrics. Adapt thresholds to your context; trend and pattern matter more than absolute numbers.

---

## Part 1: The Mental Model

### Why this framework exists

AI tooling adoption is accelerating faster than most organisations can measure its real impact. According to the 2026 LinearB benchmarks, 45% of engineering organisations are not measuring AI productivity at all — yet 75% claim it is working. Teams are adopting AI coding tools, seeing Coding Time drop, and calling it a win. But PR Pickup Time is increasing, Change Failure Rate is up, and nobody is connecting the dots because they are looking at individual metrics in isolation rather than at the system as a whole.

This framework exists to help teams to view the whole picture. It gives engineering leaders a structured way to see where delivery is actually healthy, where it is accumulating risk, and what to do about it — specifically in the context of AI-assisted and agentic development, where conventional benchmarks and intuitions no longer apply.

---

Many metrics frameworks focus on what happens after a developer starts coding — commits, PR cycle times, deployment frequency. This one starts earlier. The underlying principle is well established in lean software delivery: shift quality checks left, as close to the source of a problem as possible. In practice, this means the requirements stage is the most undertracked source of downstream rework. Poor problem definition, missing acceptance criteria, and scope ambiguity do not show up as metrics failures until two or three stages later. By then, the cost is already paid.

Software delivery is a pipeline with five stages. Work enters as a requirement and exits as a production change.

```
REQUIREMENTS → CREATION → HANDOFF → RELEASE → PRODUCTION
```

At each stage, work either flows forward or it accumulates. When work piles up at a stage — because capacity is insufficient, quality is too low, or handoffs are unclear — that stage becomes your **constraint**: the single point in the pipeline where throughput is most limited. The constraint is the only thing worth fixing at any given moment. Speeding up work upstream of the constraint just grows the pile. Speeding up work downstream of it changes nothing. This is Theory of Constraints applied to software delivery: optimise the bottleneck first, then find the next one.

The pipeline structure gives us a way to locate constraints quickly using metrics rather than instinct. A **healthy system** is one where no single stage accumulates work disproportionately, quality signals are stable across stages, and the team can predict its own output with reasonable accuracy. Part 4 of this framework defines what healthy looks like across all metrics simultaneously — the pattern called *The Healthy Team Fingerprint*.

---

### Quality gates

Each stage has a **quality gate**: a lightweight, explicitly defined checkpoint that answers the question "is this ready to move forward?" A gate is not a bureaucratic approval process. It is a shared, documented standard for what "done" means at that stage — specific enough that anyone on the team can apply it consistently.

Operationally, a quality gate at the Requirements stage might check: has this been sized? Does it have clear acceptance criteria? Is there a named owner? A gate at the Handoff stage might check: does this PR have a description? Is it within the agreed size limit? Has automated analysis run?

Gates are not mandatory stops — skipping a gate is sometimes the right call. But gate governance matters.

**Gate decision ownership:**
- *Engineers* may skip a gate for a single PR if they document the reason in the PR description (e.g., emergency hotfix, time-sensitive dependency unblock).
- *Team leads* may temporarily suspend a gate for a defined period (sprint duration maximum) with documented rationale and a commitment to retrospect on outcomes.
- *Engineering managers* own gate configuration — which gates exist, what they check, and whether they are AI-assisted, human-only, or hybrid.
- No gate may be permanently disabled without VP/Head of Engineering sign-off.

Gate skips are not failures — they are decisions. What matters is that they are visible. **Gate-skip rate is itself a metric.** Track how often each gate is bypassed, who bypassed it, and what happened downstream. Correlate skip rate with rework, failed deployments, and incidents over time. The data will tell you which gates matter most in your specific context, and which are generating bureaucracy without value.

---

### What AI changes about this pipeline

Before widespread AI-assisted development, the primary constraint varied by team and context. For many teams, review and testing were significant bottlenecks — manual testing pipelines, slow feedback loops, and review queues all created real accumulation points. Creation was often also a major constraint, particularly for teams without strong decomposition discipline, where large tasks sat in progress for days before reaching review.

AI assistance has shifted this picture by compressing Creation significantly — coding time at elite teams now measures in minutes for typical tasks. This compression is real, but it does not eliminate the constraint; it moves it.

One important nuance: elite teams in the pre-AI era already had low coding time — not because of AI, but because they already worked in small, well-defined batches. What AI does is make average teams look elite on the Coding Time metric without the underlying structural discipline. That distinction matters when interpreting benchmarks.

The pipeline structure has not changed. The load distribution across it has. Creation is faster. Handoff capacity — the number of engineers who can review code thoughtfully — is unchanged. The result is predictable: larger changes arrive at review faster than reviewers can process them.

**Handoff** is the stage between an author completing their work and that work being accepted by reviewers. It covers the time until a reviewer picks it up (Pickup Time), the review cycle itself, and any back-and-forth iterations before merge approval. It is the stage where AI adoption has had the most disruptive and least-discussed impact.

The 2026 LinearB benchmarks confirm this directly: AI-assisted PRs are 2.6x larger than unassisted ones at P75, and Agentic AI PR Pickup Time is 5.3x longer. Most teams adopting AI tooling have shifted their constraint from Creation into Handoff without noticing, because they are watching Coding Time improve and calling it progress.

This has a direct implication for leadership decisions. Optimising Creation further — better prompts, faster models, more agentic workflows — while the constraint sits in Handoff does not accelerate delivery. It makes the problem worse.

**The human review touchpoint is not fixed at code review.** This framework describes the pipeline with Handoff as the primary human review stage, and in most current workflows that is where it sits — a developer writes code (with or without AI assistance), submits a PR, and a human reviewer evaluates it. But emerging workflows move this touchpoint. In spec-driven development, for example, the critical human review happens earlier: a detailed specification is authored (increasingly by AI), reviewed and approved by humans, and only then handed to an AI agent for implementation. The human approval point shifts from after code creation to after spec creation. The pipeline stages are the same; where the critical human judgement sits does not. This matters because cognitive debt — the gap between what was approved and what the approvers actually understand — manifests at whichever stage the human approval sits. A rubber-stamped specification carries the same downstream cost as rubber-stamped code: every decision built on top of it inherits the comprehension gap. The framework's diagnostic patterns, quality gates, and comprehension metrics apply wherever the human touchpoint sits, not only at code review.

---

### The AI era iteration model

**On planning and estimation in the AI era:**

Shorter iterations work only if scope is decomposed properly before the iteration begins. The approach I use and recommend is not new, but it is worth stating explicitly because it remains underused: start with T-shirt sizing (S, M, L, XL) at the feature or epic level to establish relative scale and rough sequencing. Then decompose each item into tasks small enough to complete within a day or two — the kind of scope that produces a focused, reviewable PR. Story points are optional at the task level; what matters is that each task is independently completable and testable. If the team or organisation requires story points for planning or reporting purposes, tasks can be translated into points at that stage.

**This decomposition work is design work** — the technical planning that happens before coding begins. The full workflow is: requirements → design (including decomposition into small tasks) → coding. Design sits within the Creation stage but precedes the Coding Time measurement, which starts at first commit.

*Design work can be made more visible by creating explicit design tasks with deliverable artefacts (architecture decisions, decomposition plans, design documents) that can be reviewed before implementation begins. Some teams create design PRs or ADRs as the first step for significant features, establishing traceability between design decisions and implementation. This is particularly valuable for complex features where design clarity directly impacts implementation success.*

This is consistent with what the LinearB 2026 data shows about planning health: only 14.7% of teams fall within the ideal Capacity Accuracy range, and 73.1% systematically under-commit. Good estimation discipline is a prerequisite for AI-era delivery, not a legacy practice to retire.

There is a subtler risk here worth naming directly. When developers can generate code significantly faster than before, planning starts to feel like overhead — something that slows down the "real work." Teams deprioritise it. The AI tools fill the gap, generating more than was asked for, and the sprint looks busy right up until review queues start building and releases get held. The constraint did not disappear; it just moved somewhere less visible. This is why the planning discipline argument is stronger in the AI era than it was before, not weaker.

---

### Two types of AI involvement — and why they need separate treatment

As of 2026, unassisted development is the edge case for most software product teams. Teams operating in regulated industries, safety-critical domains, or with significant legacy codebases may have higher unassisted PR rates by necessity or policy — context matters when applying benchmarks.

**Note:** Regulated industries may use self-hosted models rather than cloud-based AI tools, which affects adoption patterns but not the fundamental metric signatures. The choice between cloud-based and self-hosted AI affects compliance and deployment models, but the underlying delivery patterns (larger AI PRs, longer Pickup Times on agentic work, review quality challenges) remain consistent regardless of hosting approach.

The framework distinguishes two AI modes with meaningfully different metric signatures:

- **AI-Assisted:** Human intent and ownership. The developer directs the work, uses AI to generate or refine code, and authors the pull request. The human is accountable. Operationally: higher PR frequency, larger PRs than unassisted, faster Coding Time, similar Review Time patterns to manual work.
- **Agentic AI:** AI interprets a task, generates code, and creates a pull request autonomously. The human role shifts to review and acceptance. Ownership is structurally unclear until explicitly assigned. Operationally: Pickup Time 5.3x longer than unassisted, acceptance rates around 32.7% vs 84.4% for manual, PRs larger than unassisted (293 vs 157 lines at P75) but typically smaller than AI-assisted PRs, with limited contextual documentation and no human advocate driving them through review.

These two modes require different management responses. Treating them as a single category produces misleading aggregates. The framework tracks them separately throughout.

**On "unassisted" terminology:** This framework frequently compares AI-assisted and agentic metrics against "unassisted" baselines. As AI adoption grows, unassisted PRs become the minority—in some teams, the extreme minority. Why continue referencing them? Because the comparison remains diagnostic. When AI PR Review Time is 2 hours and unassisted PR Review Time is 6 hours, that gap tells you something about review rigour. When CFR diverges between AI and unassisted work, that divergence signals a quality control problem. The baseline doesn't need to be common to be useful—it just needs to exist. As unassisted work becomes rarer, the comparison becomes more valuable, not less.

---

### What this framework measures — and what it does not

This framework measures the health of the delivery system: where work accumulates, where quality degrades, and what patterns of metrics signal systemic problems before they become incidents.

**On individual metrics:** this framework does not use individual developer metrics as primary accountability measures. In AI-assisted environments, individual metrics are easy to game and often misleading — a high PR count may reflect disciplined engineering or it may reflect indiscriminate AI generation with rubber-stamp reviews. More importantly, optimising individuals creates the wrong incentives at the system level: a developer who slows down to write a thorough review is making the system faster even though their personal numbers look worse.

That said, individual metrics are not worthless. They are useful as diagnostic signals — for identifying outliers, spotting onboarding problems, or understanding unusual team patterns. The distinction is between using them to understand the system versus using them to evaluate people. Used diagnostically, with appropriate context, they add value. Used as performance scores without context, they cause harm.

What we offer as the primary view is pattern-based system health. Part 4 of this framework defines named multi-metric patterns that tell a coherent story — things like *The AI Flood* (creation accelerates, review drowns) or *The Velocity Illusion* (merge frequency climbs, but so does Change Failure Rate). These patterns give leaders a language for what they are seeing and a starting point for deciding what to do about it.

---

## Part 2: The Metric Stack

### How to read this section

Each metric entry covers: a plain-language definition, the LinearB 2026 benchmark tiers for calibration, what the metric is actually telling you when it moves, and what it cannot tell you on its own. That last part is not a disclaimer — it is why the section exists. Metrics observed in isolation will almost always mislead you. The real diagnostic work happens when you read them together, which is what Part 4 is for.

Benchmarks come from the LinearB 2026 Software Engineering Benchmarks Report (8.1M+ PRs, 4,813 teams, 42 countries) using the P75 aggregation unless otherwise noted. P75 is less sensitive to outliers than the mean and gives a more reliable picture of what consistent team behaviour looks like. Performance tiers throughout: **Elite** (top 10%), **Good** (top 30%), **Fair** (top 60%), **Needs Focus** (bottom 40%).

Where AI-mode splits are available, they are called out explicitly. Treat all thresholds as calibration references, not targets. Your trend matters more than your absolute number.

---

### Metric cross-references

Each metric entry includes a **Read with** line — a compact notation showing which other metrics to check when this one moves unexpectedly. The format is:

`📊 [Metric A] ↓ + [Metric B] ↑ → [Pattern name] risk`

A single metric in isolation is rarely enough to diagnose anything. The combinations are where the signal lives.

---

### Stage 1: Requirements

*(Metrics for this stage are leading indicators — they appear in project management tooling rather than Git analytics. They are covered in the Planning and Capacity Accuracy entries under Stage 5.)*

---

### Stage 2: Creation

**Creation encompasses design and coding.** The Creation stage begins when a team starts designing a solution—decomposition, architecture decisions, technical spike work—and ends when code is submitted for review. Coding Time (below) measures only the code-writing portion. Design work precedes coding but is not separately tracked in most tools, which is why Coding Time can be misleadingly fast in AI-era workflows: design and decomposition still require human thought, but tooling only measures the typing.

---

#### Coding Time

**Definition.** The elapsed time from a developer's first commit on a branch to the moment the pull request is published — how long work-in-progress sits in creation before entering the review pipeline.

**Benchmark (P75, all org sizes)**

| Tier | Threshold |
|---|---|
| Elite | < 54 minutes |
| Good | 54 min – 4 hours |
| Fair | 5 – 23 hours |
| Needs Focus | > 23 hours |

*Enterprise orgs (1,000+ employees) show a higher Elite threshold (< 2 hours), reflecting coordination overhead and longer-lived branches in larger codebases.*

**What it tells you.** Coding Time is a proxy for task decomposition discipline. Low Coding Time means work is arriving at review in small, focused increments — either because the team already works in small batches, or because AI tooling is compressing the generation phase. When it climbs, work is accumulating: tasks are too large, requirements are unclear, or developers are context-switching and letting branches go stale.

It is also the first place you see AI adoption's effect on the pipeline. Elite teams in the pre-AI era achieved low Coding Time through decomposition discipline — small, well-defined tasks move fast regardless of tooling. AI assistance now compresses Coding Time for many teams regardless of decomposition discipline, which is why interpreting this metric without looking at PR Size is a mistake.

**What it doesn't tell you alone.** Coding Time says nothing about the quality or size of what was produced. A 30-minute Coding Time could mean a well-scoped task delivered cleanly, or it could mean an AI agent generated 600 lines of code with no human verification of scope. You cannot tell from this metric alone.

It also does not capture what happened before the first commit. If requirements were ambiguous or acceptance criteria were missing, that time is invisible here — it shows up later as Rework Rate.

*Measurement options: Coding Time can be measured from first commit (most common), branch creation time (captures initial setup work), or when a ticket moves to "In Progress" status (captures full implementation time including research and design). Each approach has trade-offs—earlier timestamps provide more complete visibility but require stricter workflow discipline. Any consistent measurement is better than none.*

**Read with:** 
`📊 Coding Time ↓ + PR Size ↑ + Pickup Time ↑` → **AI Flood** risk. Coding Time going down while PR Size goes up is the most common signature of AI adoption shifting the constraint into Handoff.

---

#### PR Size

**Definition.** The number of lines of code modified in a pull request — additions, deletions, and modifications combined.

**Benchmark (P75, all org sizes)**

| Tier | Threshold |
|---|---|
| Elite | < 100 lines |
| Good | 100 – 155 lines |
| Fair | 156 – 228 lines |
| Needs Focus | > 228 lines |

**AI-mode splits (P75)**

| PR type | P75 size |
|---|---|
| Agentic AI PRs | 293 lines |
| AI-Assisted PRs | 408 lines |
| Unassisted PRs | 157 lines |

*AI-Assisted PRs are 2.6x larger than unassisted at P75. This is the most consistent structural finding in the 2026 report on AI's downstream impact.*

**What it tells you.** PR Size is one of the best-evidenced predictors of review quality and Cycle Time in software delivery research. Smaller PRs are easier to reason about, faster to review, safer to merge, and produce less rework when something is wrong. A team with consistently small PRs has a good decomposition discipline — the two tend to come together.

PR Size also tells you something about risk concentration. A 400-line PR touching five services carries far more blast radius than four 100-line PRs touching one service each, even if the total change volume is the same. The larger PR increases reviewer cognitive load, raises the probability of missed issues, makes rollback more complex and increases the risk of Cognitive Debt (see Feature Comprehension Score metric below for full treatment).

**What it doesn't tell you alone.** PR Size does not distinguish between a large PR that is large for good reasons (a coherent, well-scoped refactor) and one that is large because scope discipline broke down. It also does not capture complexity — 200 lines of configuration change is a different review burden than 200 lines of distributed transaction logic.

A large PR that clears review in 15 minutes is a warning sign, not a win. Use PR Maturity alongside PR Size — high PR Maturity with large PR Size suggests scope was at least stable through review; low Maturity with large PR Size is the worst combination.

**AI-era note: the PR size gate question.**

A hard gate which prevents oversized PRs from entering review — is the mechanistically correct response to AI-inflated PR sizes. If reviewers cannot reliably read a 400-line PR, enforcing smaller scope before it reaches them is the only lever that actually works at scale.

In practice, hard gates are culturally difficult to introduce. Teams resist them, particularly when AI tools are generating the large PRs — it can feel like penalising productivity. I tried this; it was not well received. The evidence base for what actually changes team behaviour in this area is thin.

Three options worth considering, in ascending order of enforceability and cultural friction:

1. **AI pre-review flagging.** Before a PR enters the human review queue, an automated AI pass checks scope, flags oversized changes, and requires the author to acknowledge before review starts. This is the lowest-friction option and sidesteps the cultural argument because it is AI flagging AI. It is also where tooling is heading — some platforms already support this. It acts as a soft gate without requiring a policy.
2. **Soft gate.** PRs above a defined size threshold are automatically flagged in the PR tooling with a standard comment, and authors must confirm they have considered splitting the change. Reviewers see the flag. Enforcement is social, not technical.
3. **Hard gate.** A tooling-enforced block. Mechanistically sound; culturally costly. Requires strong team alignment before introduction, a clear rationale, and a reasonable threshold that does not block legitimate large changes (e.g., configuration migrations, generated code updates).

If you are considering any of these, start with option 1. Get data on how often the flag fires and whether authors split their PRs in response. That data is a stronger argument for escalating to option 2 or 3 than any benchmark comparison.

**Read with:** 
`📊 PR Size ↑ + Review Time ↑ + Acceptance Rate ↓` → review capacity constraint. 
`📊 PR Size ↑ + Review Time flat or ↓` → **Rubber Stamp Risk**.

---

#### PR Maturity

**Definition.** PR Maturity measures how much a pull request changes after it is first published for review — the ratio of the final merged diff to the initial diff. A PR that is published and merged without significant modification has high maturity; a PR that expands, shrinks, or changes substantially during review has low maturity.

**What it tells you.** PR Maturity is a signal of scope stability. High maturity means the author defined the change clearly before review began — scope was well-understood, and the review process refined details rather than reshaping the change. Low maturity means scope was still being figured out during review: requirements were unclear, the author submitted before the work was ready, or the reviewer requested significant rework.

PR Maturity is most useful as a companion to PR Size. A large PR with high maturity was at least scoped correctly from the start — the problem is size, not scope drift. A large PR with low maturity is the worst combination: oversized *and* still changing during review, which means review effort is being spent on a moving target.

**What it doesn't tell you alone.** PR Maturity does not distinguish between healthy refinement (small adjustments based on good review feedback) and problematic scope drift (large changes reflecting unclear requirements). Treat it as a contextual signal alongside PR Size and Review Time, not as an independent quality metric.

*Note: PR Maturity is available in LinearB but is not universally supported across analytics platforms. If your tooling does not track it natively, a reasonable proxy is the number of review revision cycles (force-pushes during review) or the diff between first-published and final-merged states.*

**Read with:** 
`📊 PR Size ↑ + PR Maturity ↓` → large PRs with significant scope drift during review; poor upfront scoping. 
`📊 PR Size ↑ + PR Maturity high` → large but stable PRs; size is the issue, not scope clarity.

---

### Stage 3: Handoff

---

#### Pickup Time

**Definition.** The time between a pull request being published and the first human reviewer comment — pure queue time. The PR is ready; no one has engaged with it yet.

*Note on measurement precision: "first comment" should mean a human review comment, not a bot notification or automated check result. Some analytics platforms do not distinguish — verify what your tooling is actually measuring.*

**Human Review Rate — a companion metric worth tracking separately.**

Not all PRs are reviewed by a human before merge. Dependency bumps, automated fixes, and some agentic PRs may be configured to auto-merge or pass through with only automated checks. These PRs should not be averaged into the main Pickup Time number — they will drag it down in ways that obscure what is actually happening with human-reviewed work. See the full Human Review Rate metric entry below for detailed guidance.

**Benchmark (P75, all org sizes)**

| Tier | Threshold |
|---|---|
| Elite | < 1 hour |
| Good | 1 – 4 hours |
| Fair | 5 – 16 hours |
| Needs Focus | > 16 hours |

**AI-mode splits (P75, minutes)**

| PR type | Pickup Time P75 |
|---|---|
| Agentic AI PRs | 1,055 minutes (~17.6 hours) |
| AI-Assisted PRs | 496 minutes (~8.3 hours) |
| Unassisted PRs | 201 minutes (~3.4 hours) |

**What it tells you.** Pickup Time is the most direct measurement of review capacity relative to incoming demand. When it rises, the queue is building faster than reviewers can handle it. Unlike Coding Time — which reflects individual pace — Pickup Time reflects the team's collective ability to absorb incoming work.

It is also a leading indicator of Cycle Time degradation. Work sitting in queue is not moving forward. If Pickup Time is high, Cycle Time will follow — you do not need to wait for Cycle Time to confirm you have a problem.

The 2026 data shows a specific behavioural pattern for AI PRs: reviewers are hesitant to open them. This is not irrational — it reflects genuine uncertainty about scope, intent, and who owns the change. When no human is advocating for a PR to be reviewed and merged, it drifts.

**What it doesn't tell you alone.** Pickup Time says nothing about what happens once a reviewer starts. A PR with long Pickup Time but short Review Time is often a signal that reviewers are scanning rather than reading once they do engage — the *Rubber Stamp Risk* pattern. Conversely, short Pickup Time with very long Review Time can mean PRs are picked up immediately but are poorly scoped and require extensive iteration.


Pickup Time also does not distinguish between PRs that waited because reviewers were unavailable (a capacity problem) and PRs that waited because reviewers were available but avoiding them (a trust or complexity problem). The distinction matters for what you do about it.

**Read with:** 
`📊 Pickup Time ↑ + Coding Time ↓ + PR Size ↑` → **AI Flood**. 
`📊 Pickup Time ↑ + Review Time ↓` → **Rubber Stamp Risk** (long wait, fast scan once opened).

---

#### Human Review Rate

**Definition.** The percentage of merged pull requests that received at least one substantive human review comment before merge. This metric distinguishes between PRs that undergo genuine human evaluation and those that merge via automated processes, bot approvals, or are rubber-stamped without meaningful engagement.

*Measurement precision note: "Substantive human review comment" means a comment from a human reviewer that engages with the code change — questions, suggestions, approvals with explanation, or requested changes. Automated bot comments, CI notifications, and single-word approvals ("LGTM" with no context) should not count.*

**Benchmark**

*No industry-wide benchmarks are currently published for Human Review Rate. The thresholds below are framework recommendations based on quality gate expectations and AI-adoption research. Track this as an internal trend metric and segment by PR type.*

| Context | Recommended Threshold |
|---|---|
| Unassisted PRs | > 90% |
| AI-Assisted PRs | > 85% |
| Agentic AI PRs | > 70% |
| Overall team average | > 80% |

*Rationale: Some automated PRs (dependency bumps, auto-formatting) legitimately bypass human review. The thresholds above reflect that reality while ensuring most substantive code changes receive human oversight.*

**What it tells you.** Human Review Rate tells you whether your review process is actually happening or being bypassed. A declining rate — especially on AI-assisted or agentic PRs — is a leading indicator of rubber-stamp behaviour: PRs are clearing the pipeline without genuine evaluation, which will eventually surface as elevated CFR.

Human Review Rate segmented by PR type reveals whether reviewers are applying different standards to AI-generated code. If agentic PRs merge at significantly lower review rates than unassisted PRs, reviewers are either trusting automation too much or avoiding PRs they find difficult to evaluate. Both patterns are problematic.

**What it doesn't tell you alone.** Human Review Rate says nothing about review quality. A PR can receive multiple human comments and still be rubber-stamped if those comments are superficial. High Human Review Rate is necessary for quality but not sufficient — it must be combined with Review Time, CFR, and qualitative review standards.

It also does not distinguish between legitimate auto-merge scenarios (trivial PRs, trusted automated fixes) and problematic bypass patterns (complex changes merging without oversight). Context matters. A team with 75% Human Review Rate that auto-merges only dependency bumps is healthier than a team with 75% Human Review Rate that auto-merges agentic feature PRs.

**AI-era note.** Human Review Rate is one of the most critical AI-era metrics because it reveals whether the quality gate is holding as PR volume increases. When agentic AI workflows generate PRs autonomously, the temptation to reduce review friction is high — and often the path of least resistance is to let automation merge what automation created.

The 2026 survey data shows this pattern already manifesting: engineering leaders report rubber-stamping of AI-generated code in production environments. Human Review Rate makes this visible before it becomes a CFR problem. If your agentic PR volume is rising and Human Review Rate is declining in parallel, you have a structural quality risk.

**Read with:** 
`📊 Human Review Rate ↓ + Review Time ↓ on AI PRs + CFR ↑` → **Rubber Stamp Risk** pattern confirmed. 
`📊 Human Review Rate ↓ + Pickup Time ↑ on agentic PRs` → reviewers avoiding AI PRs; quality gate at risk of being skipped entirely.

---

#### Review Time

**Definition.** The total time from when a reviewer first engages with a PR to when the PR is merged — the full review cycle including discussion, revision, and final approval through to merge.

LinearB decomposes this into **Approve Time** (first comment to first approval) and **Merge Time** (first approval to merge). These sub-metrics help pinpoint whether delay sits in the review dialogue itself or in the post-approval merge process.

**Note:** Review Time conceptually encompasses Approve Time + Merge Time, but the benchmark thresholds below are calculated independently (each is the P75 of its own distribution). The P75 values do not add up — a PR at the 75th percentile for Review Time may not be at the 75th percentile for Approve Time or Merge Time individually. Use the sub-metrics to diagnose *where* delay accumulates, not to validate arithmetic consistency.

**Benchmark (P75, all org sizes)**

| Tier | Review Time | Approve Time | Merge Time |
|---|---|---|---|
| Elite | < 3 hours | < 10 hours | < 1 hour |
| Good | 3 – 14 hours | 10 – 22 hours | 1 – 3 hours |
| Fair | 15 – 24 hours | 23 – 42 hours | 4 – 16 hours |
| Needs Focus | > 24 hours | > 42 hours | > 16 hours |

**AI-mode splits — Review Time (P75, minutes)**

| PR type | Review Time P75 |
|---|---|
| Agentic AI PRs | 382 minutes |
| AI-Assisted PRs | 194 minutes |
| Unassisted PRs | 252 minutes |

**What it tells you.** Review Time measures the throughput of the review stage once work is in progress. When it is high, something is accumulating inside review itself — either PRs need multiple revision cycles (a quality or scope problem), reviewers lack context (a documentation or trust problem), or the post-approval merge step is being held up by process.

Approve Time and Merge Time tell different stories. Long Approve Time typically reflects substantive review friction — unclear code, missing context, scope disagreements. Long Merge Time with short Approve Time usually reflects process friction downstream of review: deployment pipelines, compliance sign-offs, or a cultural norm of batching merges.

**What it doesn't tell you alone.** Review Time cannot distinguish between thorough review and superficial review. Fast Review Time is a good signal only if the reviewer understood and evaluated the change. This distinction is exactly what the 2026 survey data surfaces: engineering leaders report rubber-stamping of AI code is already happening in production environments, yet the Review Time numbers look fine or even better than before.

Review Time also does not capture the quality of the review interaction. Two PRs with identical Review Time can produce wildly different outcomes.

**AI-era note.** The AI-mode split here is counterintuitive. AI-Assisted PRs are reviewed faster (194 minutes) than unassisted PRs (252 minutes) despite being 2.6x larger. This is not evidence of efficient review — it is the mechanism behind the *Rubber Stamp Risk* pattern. When you see fast Review Time on AI PRs, do not celebrate it. Check CFR and PR Maturity next. If those are clean, the fast reviews are probably fine. If CFR is elevated alongside fast AI PR reviews, you have a structural quality problem building.

**Read with:** 
`📊 Review Time ↓ on AI PRs + CFR ↑` → **Rubber Stamp Risk**. 
`📊 Review Time ↑ + Pickup Time ↑` → review stage is the constraint — look at PR Size and team review capacity.

---

#### Acceptance Rate

**Definition.** The percentage of pull requests that are merged within 30 days of being created (or moved out of draft).

**Benchmark (all orgs)**

| Tier | All PRs | Manual PRs | Agentic AI PRs |
|---|---|---|---|
| Elite | > 95% | > 95% | > 71% |
| Good | 91 – 95% | 92 – 95% | 61 – 71% |
| Fair | 85 – 90% | 87 – 91% | 42 – 60% |
| Needs Focus | < 85% | < 87% | < 42% |

*Overall: AI PR acceptance rate observed in the 2026 dataset is 32.7% vs 84.4% for manual PRs. Most teams find it hard to exceed 60% for AI PRs.*

**What it tells you.** Acceptance Rate tells you what fraction of work that entered the review pipeline actually became production code within a month. A low rate means work is being created, reviewed to some degree, and then abandoned — which is waste in the most direct sense. It also tells you something about trust: reviewers who lack confidence in a PR will let it drift rather than reject it explicitly.

For agentic AI PRs, the low acceptance rate is driven by a combination of factors: unclear ownership (no human championing the PR to completion), larger and harder-to-evaluate scope, and reviewer hesitation about intent and correctness.

**What it doesn't tell you alone.** Acceptance Rate does not tell you whether abandoned PRs represent waste or good judgement. Teams that generate exploratory spikes or prototypes that are intentionally discarded should expect lower rates — this is fine. The question is whether non-merges are deliberate and documented, or whether PRs are quietly rotting in the queue.

It also does not tell you why a PR was not merged. Abandoned due to changing requirements, blocked by a dependency, rejected for quality reasons, and superseded by a better implementation all look identical in this metric.

*Improvement option: Teams can add abandonment reason metadata (labels or PR comments) to distinguish legitimate abandonment (requirements changed, superseded by better approach) from problematic patterns (blocked by review friction, quality rejection). This enables more nuanced analysis of Acceptance Rate trends.*

**Read with:** 
`📊 Acceptance Rate ↓ + Pickup Time ↑` → ownership gap on AI PRs. 
`📊 Acceptance Rate ↓ + Review Time ↑` → review friction blocking completion.

---

#### Merge Frequency

**Definition.** The total number of pull requests or merge requests merged by a team over a period of time — how much work is completing the handoff stage and moving into the release pipeline.


**Benchmark (P75, all org sizes)**

| Tier | Threshold |
|---|---|
| Elite | > 2.0 per dev/week |
| Good | 1.2 – 2.0 |
| Fair | 0.66 – 1.2 |
| Needs Focus | < 0.66 |

*Start-ups show a higher Elite threshold (> 2.2). Enterprise orgs show a lower Elite threshold (> 1.4), reflecting structural coordination overhead.*

**What it tells you.** Merge Frequency measures delivery throughput. Teams with high Merge Frequency tend to have small, well-scoped PRs moving through the pipeline quickly. Teams with low Merge Frequency often have large, long-lived branches that accumulate risk and slow everything else down.

Merge Frequency is also one of the first metrics where AI adoption becomes visible. As AI tooling compresses Coding Time, PR generation rate increases — meaning Merge Frequency should, in principle, rise in teams with mature AI adoption. When Merge Frequency is not rising despite high AI adoption, something is blocking throughput downstream, most likely at the Handoff stage.

**What it doesn't tell you alone.** Merge Frequency says nothing about what is being merged or how well it was reviewed. A team merging at 3.0 per dev/week while rubber-stamping AI PRs is shipping faster and less safely than a team at 1.2 that maintains genuine review standards.

Merge Frequency is also easy to inflate by decomposing work into trivially small PRs that clear review with no friction. Genuine high throughput reflects meaningful, independently deliverable work completed at pace. Artificial high throughput reflects decomposition without discipline.

**Read with:** 
`📊 Merge Frequency ↑ + CFR ↑ + Rework Rate ↑` → **Velocity Illusion**. `📊 Merge Frequency ↑ + Review Time ↓ on AI PRs` → verify Human Review Rate isn't declining; faster throughput without adequate human review indicates quality risk.

---

### Stage 4: Release

---

#### Cycle Time

**Definition.** The time it takes for a single engineering task to go through the different phases of the delivery process from first commit to production deployment — the sum of Coding Time + Pickup Time + Review Time + Deploy Time. 

**Benchmark (P75, all org sizes)**

| Tier | Threshold |
|---|---|
| Elite | < 25 hours |
| Good | 25 – 72 hours |
| Fair | 73 – 161 hours |
| Needs Focus | > 161 hours |

*Enterprise orgs show slightly higher thresholds (Elite < 27 hours). Scale-ups show the highest Elite threshold (< 45 hours).*

**What it tells you.** Cycle Time is the master delivery metric — the single number that summarises how quickly work flows through the entire pipeline. It is the most useful number for business conversations: "we reduced the average time from code to production from four days to eighteen hours" connects engineering metrics to business outcomes in a way that resonates outside engineering.

*Note: Cycle Time measures individual tasks (units of work), not complete features. A one-line fix and a multi-week feature both have Cycle Time values, but comparing them directly can be misleading without understanding scope and complexity context.*

It is also a useful trend metric. Cycle Time worsening week over week means something in the pipeline is accumulating work. That is the signal to investigate; the decomposition into sub-metrics tells you where.

**What it doesn't tell you alone.** Cycle Time is an aggregate that hides everything. A team can have excellent Cycle Time while accumulating technical debt that surfaces as incidents next quarter. It provides no information about quality, sustainability, or what is causing delay.

Most importantly, Cycle Time tells you that a problem exists — not where it lives. A rising Cycle Time is a signal to look at Coding Time, Pickup Time, Review Time, and Deploy Time separately to locate the actual constraint. Applying pressure to merge faster, without understanding which sub-metric is driving the problem, is one of the most common and most damaging mistakes in engineering metrics practice.

**AI-era note.** AI adoption creates a specific and predictable Cycle Time distortion: Coding Time improves while Pickup Time worsens, and the net effect depends on which change is larger. In teams with high agentic PR volumes, Pickup Time degradation often exceeds Coding Time improvement, and Cycle Time gets worse despite the team believing AI should be accelerating things. This is the mechanism behind the *AI Flood* pattern.

**Read with:** 
`📊 Cycle Time ↑ + Coding Time ↓` → look at Pickup Time and PR Size. Coding Time is not the problem.

---

#### Deploy Frequency and Deploy Time

**Definition.** **Deploy Frequency** measures how often code is released to production. **Deploy Time** measures the elapsed time from a branch being merged to the code being live in production.

**DORA terminology note.** Several metrics in this framework map to DORA (DevOps Research and Assessment) core metrics and should be presented as such in leadership contexts:

| This framework | DORA equivalent | Notes |
|---|---|---|
| Deploy Frequency | Deployment Frequency | Direct equivalent |
| Deploy Time | Lead Time for Changes | Both measure merge-to-production |
| Cycle Time | No direct equivalent | First commit to production — broader than DORA's Lead Time |
| Change Failure Rate | Change Failure Rate | Direct equivalent |

**DORA Lead Time clarification:** DORA's "Lead Time for Changes" measures from code committed to the main branch to that code running in production — the CI/CD pipeline efficiency, not the full development cycle. The clock starts at merge, not at the first feature commit. DORA intentionally separates development time from delivery lead time. Elite performers get this down to less than a day — once code is merged, it's in production within hours.

This framework's **Cycle Time** is broader: first commit to production (Coding Time + Pickup Time + Review Time + Deploy Time). This framework's **Deploy Time** is the closest equivalent to DORA's Lead Time for Changes.

Engineers and leaders with a DORA background will use "Lead Time for Changes" where this framework says "Deploy Time." Where you are presenting to a DORA-literate audience, use DORA terminology — the credibility transfer is meaningful.

**Benchmark (P75, all org sizes)**

| Tier | Deploy Frequency (per service/week) | Deploy Time |
|---|---|---|
| Elite | > 1.2 | < 16 hours |
| Good | 0.5 – 1.2 | 16 – 106 hours |
| Fair | 0.2 – 0.5 | 107 – 277 hours |
| Needs Focus | < 0.2 | > 277 hours |

**What it tells you.** Together these metrics characterise the release stage. Deploy Frequency tells you how often the team is shipping — how frequently value reaches users. Deploy Time tells you how long the release pipeline takes once code is merged.


High Deploy Frequency with low Deploy Time is the signature of a mature continuous delivery pipeline: automated, reliable, fast. This configuration minimises the time between a PR being merged and feedback from production — particularly valuable for catching integration issues that neither review nor automated testing reliably surface.

**What they don't tell you alone.** Deploy Frequency does not tell you whether frequent deployments are stable. A team deploying daily at 20% Change Failure Rate is shipping dysfunction at high velocity. Always read Deploy Frequency alongside CFR.

Deploy Time says nothing about what causes the delay. A 48-hour Deploy Time could reflect a slow test suite (an engineering problem), a mandatory sign-off stage (a governance constraint), or a batch release window (an organisational decision). These have different solutions and different conversations.

**AI-era note.** AI tooling currently has limited direct impact on Deploy Frequency or Deploy Time — these metrics live downstream of review and are more influenced by pipeline maturity and release governance. However, if AI adoption increases PR volume and reduces average merged code quality, release pipeline capacity can become a secondary constraint. Organisations that batch releases may find that AI-era PR volumes create release queue buildups that were not present before.

**Read with:** 
`📊 Deploy Frequency ↑ + CFR ↑` → **Velocity Illusion** — shipping more often and breaking more often.

---

### Stage 5: Production and Predictability

---

#### Change Failure Rate

**Definition.** The percentage of deployments that cause a failure in production — incidents, rollbacks, hotfixes, or other unplanned remediation triggered by a specific code change. This is a DORA core metric and the primary production quality signal in this framework.

**Definition note on MTTR:** LinearB removed MTTR from their 2026 published benchmarks because definitional inconsistency across organisations makes cross-company comparison unreliable. This framework follows the same approach: track MTTR internally as a trend metric, but do not benchmark it against industry figures. The internal trend is what matters.

**Benchmark (P75, all org sizes)**

| Tier | Threshold |
|---|---|
| Elite | < 1% |
| Good | 1 – 4% |
| Fair | 5 – 17% |
| Needs Focus | > 17% |

*Enterprise orgs show a wider Fair band (3–26%), reflecting the higher blast radius and longer-tail incident patterns typical in complex multi-service environments.*

**What it tells you.** CFR is the most consequential quality signal in the framework. It tells you directly how often your release process is producing production failures — and by extension, how much of your team's capacity is being consumed by reactive remediation rather than planned delivery. A team running at 10% CFR is spending a significant portion of sprint capacity on firefighting that has no roadmap value.

CFR is also a lagging indicator of review quality. When CFR rises, the most common root cause is not that the code was obviously bad — it is that something was missed at the Handoff stage that testing and review did not catch. CFR spikes often follow periods of high PR velocity with compressed review cycles, which is exactly the environment AI adoption tends to create.

**What it doesn't tell you alone.** CFR does not tell you which changes are failing or why. A single complex deployment failing repeatedly will produce a high CFR even if the team's standard releases are perfectly reliable. Decomposing CFR by change type (AI-assisted vs unassisted, feature vs infrastructure vs dependency updates) provides a much more actionable picture.

CFR also does not distinguish between failures caused by poor code quality and failures caused by environment issues, configuration drift, or dependency problems unrelated to the triggering change. Without root cause classification, CFR can be noisy.

Critically, CFR is only meaningful if your production monitoring can reliably attribute failures to specific changes. If incident detection is poor, or if the team does not link incidents to deployments consistently, CFR will undercount in systematically misleading ways.

**Agentic AI for incident attribution — where this is going.**

The attribution problem above is the most tractable near-term application of agentic AI in the production stage. The basic flow: when an incident is raised, an AI agent receives the incident description alongside the diffs of the last N PRs merged before the incident, and performs causal attribution — identifying which change most plausibly caused the observed symptoms and explaining why.

A more sophisticated variant: the agent first identifies the failing component from logs or traces, narrows the PR candidate list to changes touching that component, then produces a ranked hypothesis with supporting evidence from the diff. This substantially reduces the time between incident detection and root cause identification — particularly valuable in high-deployment-frequency environments where the candidate PR list grows quickly.

This is buildable with current models. The barrier is not the AI capability; it is the data plumbing — clean, structured incident data linked to deployment events, available in a format the agent can query. Teams that already have strong incident management practices and deployment tagging are closest to this. Teams without those foundations will need to solve the data problem first.

**AI-era note.** CFR is the metric most at risk from the *Rubber Stamp Risk* pattern. When Review Time on AI PRs is short and reviewers are scanning rather than reading, what gets through is less verified. The 2026 survey data from engineering leaders is explicit: rubber-stamping of AI-generated code is already being observed in production environments. CFR is how it eventually shows up in the numbers.

The practical implication: when you see Coding Time declining and Merge Frequency increasing (both positive signals in isolation), check CFR weekly rather than monthly. The gap between shipping faster and shipping reliably is where AI-era risk accumulates.

**Read with:** 
`📊 CFR ↑ + Review Time ↓ on AI PRs` → **Rubber Stamp Risk**. 
`📊 CFR ↑ + Merge Frequency ↑` → **Velocity Illusion**. 
`📊 CFR ↑ + Rework Rate flat` → check AI PR volume; Rework Rate may be undercounting quality problems.

---

#### Rework Rate and Refactor Rate

**Definition.** **Rework Rate** measures changes made to code that is less than 21 days old — recent code being rewritten before it has had a chance to stabilise. It is a leading indicator of quality issues.

*Note: The 21-day threshold is derived from LinearB benchmarks but can be adjusted based on your team's release cadence and code stability patterns.*

**Refactor Rate** measures changes to code older than 21 days. Refactoring is not inherently negative — it is the normal process of improving existing code. But unusually high Refactor Rate can indicate technical debt accumulating to a tipping point, or a team spending disproportionate capacity maintaining rather than advancing the codebase.

**Benchmark (P75, all org sizes)**

| Tier | Rework Rate | Refactor Rate |
|---|---|---|
| Elite | < 3% | < 11% |
| Good | 3 – 5% | 11 – 16% |
| Fair | 6 – 8% | 17 – 22% |
| Needs Focus | > 8% | > 22% |

**AI-mode splits (P75, ratio)**

*Note: The LinearB 2026 report presents AI-mode splits as ratios (e.g., 0.18) rather than the percentages used in the tier benchmarks above (e.g., 8%). These are different scales from different report sections and cannot be compared directly. The ratios below are useful for comparing across AI modes (e.g., unassisted rework at 0.18 vs agentic at 0.01), not for placing a team in a benchmark tier.*

| PR type | Refactor P75 | Rework P75 |
|---|---|---|
| Agentic AI PRs | 0.17 | 0.01 |
| AI-Assisted PRs | 0.22 | 0.05 |
| Unassisted PRs | 0.37 | 0.18 |

*Human-authored PRs are 1.5–2x more likely to involve changes to existing code. AI tools are strongly biased toward generating new code rather than modifying or correcting what already exists. The ease of creating new code with AI may be driving developers to default to new code paths rather than refactoring or correcting existing ones.*

**What it tells you.** Rework Rate is the closest proxy this framework has for requirements quality. When code needs to be rewritten within three weeks, the most common cause is not that the developer wrote bad code — it is that the requirement was unclear, acceptance criteria changed, or the problem was not well-understood before work began. This connects Rework Rate back to the Requirements stage of the pipeline, even though it shows up at Creation and Handoff.

Refactor Rate in isolation is contextual: a team in an active modernisation programme will have elevated Refactor Rate by design. What you are watching for is trend — rising Refactor Rate without a corresponding explicit initiative is a signal that technical debt is starting to demand attention.

**What they don't tell you alone.** Code reworked on day 22 looks like refactoring; code reworked on day 20 looks like churn. Treat both metrics as directional trend signals rather than precise measurements of distinct behaviours.

High Rework Rate also does not distinguish between rework caused by quality failures (the code was wrong) and rework caused by legitimate learning (the team understood the problem better after seeing the first implementation). The former is a process problem; the latter may be healthy iteration.

**AI-era note.** The Rework Rate split across AI modes contains one of the most important and underappreciated findings in the 2026 data. AI-generated code has almost no Rework activity (Agentic: 0.01, AI-Assisted: 0.05 at P75) compared to human-authored code (0.18). This is not because AI code is higher quality — it is because AI tools are strongly biased toward generating new code rather than revisiting and correcting existing code. When an AI-generated piece of code turns out to be wrong, the likely response is to generate more new code around or over it, not to rework what exists.

*Caveat: Writing new code instead of reworking isn't inherently problematic if the codebase has strong test coverage. Tests catch regressions when new code paths are added. The concern is environments where test coverage is weak and the AI bias toward new code accumulates untested paths over time.*

The implication: Rework Rate will systematically undercount quality problems in AI-heavy teams. If you are using Rework Rate as your primary quality leading indicator and your team has significant AI adoption, supplement it with CFR and PR rejection tracking. The signal is migrating downstream.

**Read with:** 
`📊 Rework Rate ↓ + CFR ↑ + high AI PR volume` → quality signal has migrated downstream; Rework Rate is no longer a reliable early warning.

---

#### Capacity Accuracy and Planning Accuracy

**Definition.** Two metrics that measure planning health from complementary angles.

**Planning Accuracy** is the ratio of planned work actually completed in a sprint or iteration. Did the team deliver what it said it would deliver?

**Capacity Accuracy** is the ratio of all completed work (planned and unplanned) against what was originally planned. Is the team taking on the right amount of work? A team that completes 80% of planned work and has no unplanned interruptions has entirely different dynamics than one that completes 80% of planned work because 40% of its capacity was consumed by incidents and urgent requests.

**Benchmark (P75, all org sizes)**

| Tier | Planning Accuracy | Capacity Accuracy |
|---|---|---|
| Elite | > 82% | 85 – 115% |
| Good | 64 – 82% | 75 – 85% or 115 – 125% |
| Fair | 47 – 63% | 70 – 75% or 125 – 130% |
| Needs Focus | < 47% | < 70% or > 130% |

*Capacity Accuracy note: The "or" ranges indicate under-delivery (< 85%) or over-delivery (> 115%) relative to plan. Elite teams deliver within ±15% of plan. Good teams are slightly off in either direction. Needs Focus teams are significantly under or over.*

*Industry context: Only 14.7% of teams fall within the Elite Capacity Accuracy range. 73.1% systematically under-commit. Planning conservatism is the industry norm, not the exception.*

**What they tell you.** Planning Accuracy tells you whether the team's iteration commitments are reliable. Below 64% consistently, stakeholders cannot trust the team's delivery forecasts — which matters most when commitments are being made to other teams, customers, or business timelines.

Capacity Accuracy is more diagnostic. Below 85% (delivering less than planned): usually overcommitment, unplanned work absorbing capacity, or underestimated complexity. Above 115% (delivering more than planned): usually under-commitment — the team is sandbagging, or the planning process is not surfacing enough work.

The combination tells the full story. High Planning Accuracy with low Capacity Accuracy often means the team completes what it planned, but unplanned work runs at high volume — an invisible interruption tax. The *Planning Disconnect* pattern in Part 4 captures the scenarios where these two metrics diverge in ways that reveal structural planning problems.

**What they don't tell you alone.** These metrics are only meaningful if the underlying project management data is reliable — issues correctly linked, sprint scope tracked, velocity data clean. In organisations where PM tooling is loosely used, both metrics will be systematically distorted.

Planning Accuracy also does not tell you whether what was delivered was the right thing to deliver. A team with 90% Planning Accuracy perfectly executing the wrong priorities has a strategy problem, not a planning problem.

**AI-era note.** AI acceleration creates planning pressure — when code generation is fast, planning can feel like overhead (see Part 1 for full treatment). This metric reveals the downstream consequence: teams that deprioritise planning discipline end up with low Capacity Accuracy not because execution failed, but because the plan itself was structurally incomplete.

On the Capacity Accuracy side: agentic AI workflows that generate PRs autonomously introduce a new category of unplanned work — AI-initiated PRs that require human review capacity but were not accounted for in the sprint plan. If a team commits to ten developer-tasks worth of review capacity and its agentic pipeline generates fifteen additional PRs during the sprint, Capacity Accuracy will be distorted in ways that standard planning tools do not yet model well.

**Read with:** 
`📊 Planning Accuracy ↓ + Capacity Accuracy even lower (gap widening)` → unplanned work is absorbing capacity; look at incident rate and agentic PR volume. 
`📊 Capacity Accuracy > 130% consistently` → under-commitment; the team is sandbagging or the planning process is not surfacing enough work.

---

#### In Progress Issues with Estimation

*Also referred to as: Estimation Rate*

**Definition.** The percentage of in-progress work items that have effort estimates attached. Are teams maintaining estimation discipline, or is work moving into development without capacity planning?

**Benchmark (P75, all org sizes)**

| Tier | Threshold |
|---|---|
| Elite | ≥ 47% |
| Good | 26 – 46% |
| Fair | 15 – 25% |
| Needs Focus | < 15% |

*Industry reality: Across all surveyed teams (LinearB 2026), 47% Elite threshold means that even high-performing teams estimate less than half of in-progress work. This metric captures a widespread problem—work entering development without estimation is work that cannot be planned for.*

**What it tells you.** You cannot assess Planning Accuracy without estimation data. If your team shows low Planning Accuracy but also low estimation rates, the root cause is not execution failure—it's planning discipline failure. The team is not missing commitments; the team is not making meaningful commitments in the first place.

Low estimation rates typically signal one of two patterns: either the team has stopped estimating because estimation felt like overhead, or the team is operating in "reactive mode" where urgent work bypasses the planning process entirely. Both patterns make sprint planning essentially theatrical—numbers are discussed, but those numbers have no connection to what actually gets worked on.

**What it doesn't tell you alone.** Estimation Rate says nothing about whether the estimates themselves are accurate. A team could estimate 100% of work and still miss commitments if those estimates are systematically wrong. This metric tells you whether planning inputs exist, not whether those inputs are good.

It also doesn't tell you whether unestimated work is legitimate. High-urgency incidents or security patches may correctly bypass estimation. The question is whether unestimated work is the exception (healthy) or the norm (broken process).

**AI-era note.** AI acceleration creates estimation pressure — when code can be generated faster than it can be scoped, estimation starts to feel like overhead (see Part 1). The downstream consequence: unestimated work bypasses planning entirely, review capacity gets consumed by unplanned PRs, and Planning Accuracy degrades not because estimates were wrong but because most work never received an estimate at all.

The case for estimation discipline is stronger in AI-accelerated workflows, not weaker, precisely because the constraint has moved. Before AI, under-decomposed tasks showed up quickly in Coding Time. Now they show up later — in Pickup Time, Rework Rate, and CFR — after the code already exists. The lag between the planning failure and the visible symptom has increased, which makes planning discipline more critical.

**Read with:** 
`📊 Estimation Rate ↓ + Planning Accuracy ↓` → the team is not missing commitments; it's not making them. 
`📊 Estimation Rate ↓ + Capacity Accuracy < 85%` → unplanned/unestimated work is consuming capacity.

### Cross-Stage Metric: Feature Comprehension Score

*This metric does not belong to a single pipeline stage. It spans Requirements, Creation, and Handoff — measuring something none of the stage metrics above can: whether the team actually understands what was built.*

---

#### Feature Comprehension Score

**Definition.** A team-level measure of how well the people involved in building a feature understand what was built — covering requirements (why this exists and what it should do), design (how it was structured and why), and code (what it does in non-obvious cases, what breaks if it changes). At the close of each feature, module, or significant task, a short assessment is generated from the actual development artefacts — the requirement document, design notes, and code — and answered independently by team members who worked on or reviewed it. The resulting score is the percentage of correct responses across the team.

The assessment is generated by an AI model from the feature's own artefacts, not written manually. This makes generation lightweight and consistent in process, even if question quality varies across features.

**Why this metric exists.** Existing metrics measure what was shipped and how fast. None of them measure whether the team that shipped it understands it.

Peter Naur argued in 1985 that a program is not its source code — it is a *theory* distributed across the minds of the developers who built it: a shared model of what the program does, how intentions were implemented, and how the program can safely change. When that theory erodes, the program becomes unmaintainable even if the code itself is clean. Margaret-Anne Storey (University of Victoria) extended this framing in February 2026, distinguishing *technical debt* (which lives in the code) from *cognitive debt* (which lives in developers' minds) — and explicitly identifying measurement of cognitive debt as an open research question for the field.

In an AI-assisted development environment, cognitive debt accumulates faster and less visibly than before. Code is generated faster than it is read, reviewed faster than it is understood, and merged by reviewers who may be scanning for obvious problems rather than building a mental model of the change. A team can pass every review, hit every CFR target, and still have a codebase that nobody on the team could confidently explain, debug, or modify without re-reading it from scratch.

Cognitive debt is a gap in feature understanding — in the distributed theory of what was built, why, and how it can safely change. Code review is one place where that gap becomes visible, but it is not the origin. The debt accumulates whenever understanding fails to keep pace with change — and it manifests at the approval stage, when people without sufficient knowledge are asked to review a PR. This is true regardless of what the PR contains — code, a specification, an architecture decision, or a design document. As AI takes on more of the design and planning work — generating specifications, proposing architectures, drafting decision documents — cognitive debt can accumulate before a single line of code is written. In spec-driven development workflows, where a reviewed specification is the primary human approval point before AI-driven implementation, a rubber-stamped spec carries the same downstream cost as rubber-stamped code: every decision built on top of it inherits the comprehension gap. The comprehension model generalises across the full delivery lifecycle, not just the stages where code is written.

Feature Comprehension Score is a practical response to Storey's open question. It is the only metric in this framework that measures knowledge, not activity.

**Benchmark.** No industry benchmark exists for this metric. It is not currently tracked in any published engineering benchmarks dataset, including LinearB 2026. Gilb's Law applies here: *"Anything you need to quantify can be measured in some way that is superior to not measuring it at all."* The absence of an external benchmark is not a reason to skip measurement — it is a reason to establish your own baseline and treat trend as the primary signal. Calibrate internally:

- Establish a baseline on the first 3–5 features you run this on. That baseline is your reference point, not an industry number.
- Set a minimum sufficiency threshold — a score below which the team explicitly revisits the feature before it goes to maintenance or is handed to another team. A reasonable starting point is 70%, but adjust based on your baseline data.
- Track trend, not absolute score. A team consistently scoring 80–85% with no decline over time has a different risk profile than a team whose scores are declining as AI PR volume increases.

**What the score covers — the three artefact layers.**

Naur's theory has three dimensions: what the program does, how developer intentions were implemented, and how the program can be changed. The quiz maps directly to these:

- *Requirements layer:* Does the team understand why this feature exists, what problem it solves, and what the acceptance criteria were? This is Naur's first dimension — what the program is supposed to do. Questions at this layer catch the most common AI-era failure mode: developers who implemented what was specified without understanding what was intended, particularly when requirements were AI-generated or expanded by AI from a sparse prompt.
- *Design layer:* Does the team understand the structural decisions made — the module boundaries, the data model, the integration points — and the rationale behind them? This is Naur's second dimension — how intentions were implemented. It is the most fragile layer in AI-assisted development because design documentation is often generated retrospectively rather than reasoned through in advance. When an AI proposes a design and a developer accepts it, the design exists in the code; the reasoning behind it may exist nowhere.
- *Code layer:* Does the team understand what the code actually does in non-obvious cases — edge conditions, error handling, dependency assumptions? This is Naur's third dimension — how the program can be changed. It is most directly affected by agentic development: code that no human wrote line-by-line is code that no human may fully understand.

Each assessment should include questions from all three layers. An all-code quiz measures familiarity with implementation; it does not measure the more fragile knowledge at the requirements and design layers.

**What it tells you.** A low Feature Comprehension Score on a specific feature is a signal that the team should invest in knowledge transfer before the feature enters long-term maintenance. It does not tell you the feature is broken — it tells you the feature is fragile in a specific way: the humans responsible for it don't fully own it mentally. That fragility typically surfaces later as harder-to-diagnose incidents, slower debugging cycles, and reluctance to modify the feature when requirements change.

A declining trend across features over time — comprehension scores dropping as AI adoption rises — is the leading indicator this metric is designed to catch. It means the team is shipping code faster than it is developing understanding of what it shipped.

**What it doesn't tell you alone.** Feature Comprehension Score does not measure code quality, correctness, or test coverage. A team can score 90% on comprehension and still have shipped a poorly designed feature — they understand it, but it was the wrong thing to build. Comprehension is necessary but not sufficient for maintainability.

Scores are not comparable across features. A feature with ambiguous requirements will generate harder comprehension questions than a well-scoped utility function. Use scores as per-feature sufficiency signals, not as a cross-feature ranking.

The metric is also dependent on assessment quality. AI-generated questions from thin artefacts will be thin questions. If the requirements document is three bullet points and there are no design notes, the assessment will test code familiarity only. This is useful diagnostic information in itself: features with incomplete artefacts will produce incomplete assessments, which surfaces artefact quality as a first-order concern.

**On gaming and framing.** This metric should be framed diagnostically, not evaluatively. Individual scores should not be tracked or reported — only the team aggregate. The question is not "did you pay attention" but "does this team collectively have enough shared theory to own this feature going forward." Framed this way, a low score is useful information, not an indictment. It means: we should address this before it becomes a maintenance problem.

Storey notes that the act of rebuilding shared understanding is itself valuable — not just the measurement of it. The assessment is not only a metric; discussing where scores are low is a mechanism for reconstructing the distributed theory that cognitive debt erodes.

**AI-era note.** This metric was designed specifically for AI-era development. In a team where most code is human-authored, Feature Comprehension Score is a useful hygiene check. In a team with high agentic PR volume, it is closer to essential. The specific risk: an agentic pipeline can generate, review lightly, and merge a significant feature increment with no single human having built a mental model of the full change. The code exists; the understanding does not. CFR will eventually catch comprehension gaps when they cause production failures, but by then the damage is done and the cost to remediate is high. Feature Comprehension Score is the only mechanism in this framework that catches it proactively, before it reaches production.

**Read with:** 
`📊 Feature Comprehension Score ↓ trend + Agentic PR Volume ↑` → Cognitive debt accumulating. `📊 Feature Comprehension Score low + CFR ↑` → comprehension gap already showing up in production. 
`📊 Feature Comprehension Score low + Review Time ↓ on AI PRs` → **Rubber Stamp Risk** confirmed — neither reviewers nor quiz takers understood the change.

---

#### PR Comprehension Check

*Note: PRCC operates specifically at the Handoff stage (pre-merge review gate), unlike Feature Comprehension Score which genuinely spans multiple stages. It is included in this section due to its relationship with FCS, but it is a single-point quality gate, not a cross-stage metric.*

**Definition.** A preventative quality gate applied at the pull request level before merge. PR authors and required reviewers independently answer 3-5 comprehension questions generated from the PR's artefacts (diff, description, linked requirements, tests). Both the author and the reviewer group must achieve minimum comprehension scores (typically ≥70%) for the PR to be eligible for merge. This is a blocking check, not a diagnostic retrospective.

**How it differs from Feature Comprehension Score.** Feature Comprehension Score is retrospective and diagnostic — it measures whether the team understood what was built after a feature is complete. PR Comprehension Check is preventative and scoped — it blocks individual pull requests from merging if comprehension is insufficient. Both use the same underlying mechanism (AI-generated questions from artefacts, scored against a fixed rubric), but they serve different purposes and operate at different points in the delivery pipeline.

FCS operates at feature completion, typically during sprint retrospectives. PRCC operates during code review, before merge approval. A team can use both: PRCC as a merge gate to prevent low-comprehension changes from entering the codebase, and FCS as a broader health check to validate that distributed understanding survived across the full feature scope.

**Why this metric exists.** Existing quality gates check whether the code works (tests pass, builds succeed). None check whether the people merging the code understand it. In AI-assisted development environments, the risk of "semi-automatic approval" is structural: code reviews happen faster, reviewers may scan for obvious issues rather than building mental models, and AI-generated code can be syntactically correct but conceptually opaque. PR Comprehension Check makes understanding a first-class merge criterion, equivalent in weight to passing tests.

**Benchmark.** No industry benchmark exists. This is a new quality gate not yet tracked in published benchmarks. Set internal thresholds based on team context:

- **Author threshold (recommended):** ≥70%. The person who created the PR should demonstrate understanding of what they built, why design choices were made, and what would break if key assumptions changed.
- **Reviewer threshold (recommended):** ≥70% aggregate across all required reviewers. Prevents rubber-stamp approvals where no single reviewer fully engaged with the change.
- **Pass criteria:** Both author AND reviewer aggregate must meet threshold. A PR where the author scored 90% but all reviewers scored 40% signals the author understands but failed to communicate effectively — the comprehension gap is a handoff failure.

Adjust thresholds based on PR scope. Trivial PRs (typo fixes, one-line config changes, documentation updates) should be automatically exempted to avoid creating unnecessary bottleneck. Substantive PRs (new features, refactorings, architectural changes) are the target use case. The gate is fully configurable — teams can choose not to use this metric at all, apply it only to specific types of PRs, or adjust thresholds per repository.

**What it tells you.** A PR that fails comprehension check is a signal of incomplete knowledge transfer before the code enters the shared codebase. The failure mode varies:

- Author fails, reviewers pass → Author generated or accepted code they don't fully understand (common in agentic workflows)
- Author passes, reviewers fail → Communication gap — the PR description or artefacts were insufficient for reviewers to build understanding
- Both fail → High-risk merge candidate — code exists but theory does not

A rising comprehension check failure rate across PRs over time signals systemic issues: inadequate artefact quality, insufficient review engagement, or generation volume exceeding the team's capacity to understand what is being built.

**What it doesn't tell you alone.** PR Comprehension Check does not measure code correctness, test coverage, or whether the change solves the right problem. A team can score 100% on comprehension and still merge a bug or the wrong implementation. Comprehension is necessary but not sufficient for code quality.

The metric is dependent on question quality. Questions are generated from PR artefacts — if the PR description is empty, linked requirements are missing, and no design context exists, the questions will default to code-only understanding. This is useful diagnostic information: PRs with thin artefacts produce thin assessments, which surfaces artefact discipline as a first-order issue.

**On enforcement and friction.** This is a blocking quality gate. It adds time to the review process — typically 10-20 minutes per participant to answer questions. That friction is the design: it forces engagement. The trade-off is deliberate: slower merges in exchange for verified understanding.

Enforcement should be configurable:
- Automatically exempt trivial PRs below a minimum line count or complexity threshold (e.g., < 20 lines, documentation-only changes, config tweaks)
- Exempt hotfixes or time-critical changes with documented gate skip rationale
- Track gate-skip rate as a metric (see Quality Gates section in Part 1)

Framing matters. This should not be positioned as a performance test but as a comprehension verification step — equivalent to running tests before merge. The question is not "did you pay enough attention" but "does the code come with the distributed theory required to maintain it."

**On risk tolerance and insurance.** The friction PRCC adds is deliberate and significant. The question is not "does this slow us down" (it does) but "can we afford the scenario where working code exists but nobody understands it well enough to debug or modify it when it breaks."

This is a risk mitigation decision, not an efficiency optimisation. Teams operating in high-consequence domains (fintech, healthcare, infrastructure, safety-critical systems) have lower tolerance for comprehension gaps. The cost of a production incident where nobody can diagnose the root cause — because the code was AI-generated, lightly reviewed, and merged without building distributed theory — can far exceed the friction cost of verification.

Teams in lower-consequence domains (internal tools, marketing sites, non-critical features) may rationally choose to skip PRCC and handle comprehension gaps reactively. The trade-off is context-dependent.

**Adoption guidance:**
- **High-risk code** (payments, authentication, core platform, regulatory): Default PRCC on, exemptions require justification
- **Medium-risk code** (customer-facing features, integrations): Selective PRCC on complex/architectural PRs only
- **Low-risk code** (internal tools, prototypes): FCS at sprint retro sufficient, PRCC optional

Track correlation between PRCC failures and downstream incidents (CFR, MTTR, severity) to validate ROI in your context.

**AI-era note.** PR Comprehension Check is specifically designed for AI-era delivery challenges. It addresses the most common failure mode in high-AI-adoption teams: code generated quickly, reviewed lightly, and merged by people who can verify syntax but not intent. Where Feature Comprehension Score catches cognitive debt after it has accumulated, PR Comprehension Check prevents it from entering the codebase in the first place.

The insurance question: In an environment where code generation outpaces human comprehension capacity, what is the acceptable risk that critical systems are maintained by teams who didn't build a mental model of how they work? PRCC forces that question to be answered per-PR, not discovered during an incident.

The specific risks it mitigates:
- **Rubber-stamp reviews on AI PRs:** Reviewers approve based on "looks reasonable" rather than "I understand this change"
- **Agentic handoff gaps:** AI generates a PR; no human builds a mental model of the full change before merge
- **Scope creep in AI-assisted PRs:** AI expands scope beyond the original intent; author merges without verifying understanding of the additions

**Read with:** 
`📊 PR Comprehension Check failure rate ↑ + Pickup Time ↑` → Reviewers overwhelmed, approving without engagement. 
`📊 PR Comprehension Check failure rate ↑ + Agentic PR Volume ↑` → Agentic generation outpacing human comprehension capacity. 
`📊 PR Comprehension Check skips ↑ + CFR ↑` → Gate bypasses correlating with production issues — the gate was useful when enforced.

---

#### Gate-skip Rate

**Definition.** The frequency with which defined quality gates (Requirements, Creation, Handoff, Release, Production) are bypassed, measured as the percentage of work items or PRs that skip each gate over a given period. This is a meta-metric that tracks gate governance rather than delivery performance directly.

Gate skips should be tracked per gate (which gate was skipped), per context (who skipped it, what type of work), and with rationale (why was the skip justified). The metric itself is the skip rate; the diagnostic value comes from correlating skips with downstream outcomes.

**Benchmark**

No industry benchmarks exist for Gate-skip Rate. This is an internal diagnostic metric. What matters is not the absolute rate but:
1. The trend (is skip rate increasing or stable?)
2. The correlation (do skipped gates correlate with elevated rework, CFR, or incidents?)
3. The distribution (are certain gates skipped far more often than others?)

*Framework guidance: Track skip rate per gate. A gate skipped more than 30% of the time for non-emergency work is either poorly designed or addressing a problem that does not exist in your context.*

**What it tells you.** Gate-skip Rate reveals which quality gates are providing value and which are generating friction without benefit. Gates that are rarely skipped and correlate with lower downstream defects are valuable. Gates that are frequently skipped with no visible impact on quality are candidates for removal or redesign.

It also surfaces gate erosion patterns: if skip rate for a specific gate rises gradually over weeks or months, the gate is losing organisational buy-in. This often happens when a gate adds friction without preventing problems that the team actually experiences — the gate becomes theatre, and teams start bypassing it.

**What it doesn't tell you alone.** Gate-skip Rate is diagnostic, not prescriptive. A high skip rate does not automatically mean "enforce the gate more strictly." It might mean the gate is poorly calibrated, redundant with other checks, or addressing risks that do not exist in your team's actual workflow.

Similarly, a low skip rate does not prove a gate is valuable — it might just mean the gate is easy to pass or that the team has learned to perform the ritual without genuine engagement. Correlation with downstream outcomes (rework, CFR, incidents, Feature Comprehension Score) is what validates gate usefulness.

**How to track it.** For each quality gate defined in Part 6:
- Log every instance where the gate is skipped (exempt, bypassed, or deferred)
- Record: which gate, which work item/PR, who authorised the skip, documented rationale
- Segment by skip type: emergency (time-critical hotfix), experimental (deliberate prototype/spike), convenience (skipped because gate was perceived as unnecessary)
- Correlate skip instances with downstream metrics: did the skipped work item later generate rework, fail in production, or score poorly on FCS?

**AI-era note.** AI adoption creates specific gate pressure. When coding becomes faster but review capacity remains fixed, teams face a trade-off: maintain review standards and slow throughput, or reduce review rigour and preserve velocity. Gate-skip tracking makes this trade-off visible before it becomes a CFR problem.

Agentic PR workflows in particular create temptation to skip human review gates ("the AI generated it, the tests pass, why wait for a human?"). Track Human Review Rate and gate skips together: if agentic PR volume rises while Human Review Rate declines and review gate skip rate increases, the team is de facto removing the human quality checkpoint. That decision may be rational in some contexts, but it should be explicit and monitored.

**Read with:** 
`📊 Gate-skip Rate ↑ on Handoff gate + CFR ↑` → Review gate bypasses correlating with production quality degradation. 
`📊 Gate-skip Rate ↑ on Requirements gate + Rework Rate ↑` → Work starting without clear requirements, generating rework downstream. 
`📊 Gate-skip Rate stable but CFR rising` → Gates are being followed but are not catching the right problems.

---

## Part 3: Getting Started

### AI Productivity: Hype vs Reality

Industry narratives suggest AI can collapse development timelines from "weeks to hours" or complete complex tasks in "minutes." Reports cite dramatic examples: projects estimated at 4–8 months completed in two weeks, or seven-hour autonomous implementations of features that would have taken human teams days.

While AI does accelerate certain aspects of software development, the reality is more nuanced than the headlines suggest.

Research from Anthropic's own Societal Impacts team (2026 Agentic Coding Trends Report) reveals that while developers use AI in roughly 60% of their work, they report being able to "fully delegate" only 0–20% of tasks. The transformation is fundamentally collaborative—using AI effectively requires thoughtful setup, active supervision, validation, and human judgment, especially for high-stakes work.

Engineers describe developing intuitions for AI delegation over time. They tend to delegate tasks that are "easily verifiable" or are low-stakes (quick scripts, boilerplate generation). The more conceptually difficult or design-dependent a task, the more likely engineers keep it for themselves or work through it collaboratively with AI rather than handing it off entirely.

**What AI actually accelerates:**

- Code generation and boilerplate
- Syntax lookups and API reference
- Test scaffolding and documentation drafting
- Refactoring and mechanical transformations

**What AI doesn't replace:**

- Architecture and design decisions
- Understanding business context and consequences
- Evaluating technical trade-offs
- Building "theory" (in Peter Naur's sense) about how the system works

This distinction matters for metrics adoption. If your team expects "tasks in minutes" productivity gains, you'll misinterpret velocity increases as success when they may signal the **Velocity Illusion** pattern (Part 4)—faster throughput without corresponding understanding. The metrics in this framework help you distinguish genuine productivity from false signals.

As the Anthropic report itself notes: "AI is a constant collaborator, but using it effectively requires active supervision and validation." The patterns emerging suggest software development is evolving toward a model where human expertise focuses on defining problems worth solving while AI handles tactical implementation—but the human role remains central, not optional.

### Adoption Tiers

The full metric stack can be overwhelming. Start small, prove value, expand iteratively.

#### Tier 1: Foundation (Weeks 1–2)

**If you have LinearB or similar platform:** Enable core DORA metrics

- Deploy Frequency
- Lead Time (Cycle Time)
- Change Failure Rate
- Mean Time to Recovery (track as internal trend only; do not benchmark—see CFR definition note)

**If you're tracking manually:** Start with CFR only

- Track production incidents and attribute to changes
- Calculate weekly CFR
- This single metric surfaces quality issues immediately

**Why start here:** DORA metrics are widely understood, benchmark-able, and directly connect to business outcomes. Change Failure Rate in particular is simple to track manually and provides immediate signal about whether quality is holding.

#### Tier 2: AI-Era Essentials (Weeks 3–6)

Add:

- PR Size (track, don't gate yet)
- Pickup Time
- Review Time
- Segment all metrics by AI-assisted vs unassisted

**Why this tier:** Surfaces whether AI adoption is shifting constraints into Handoff. You should expect to see Coding Time decrease but review/handoff time potentially increase. This tier validates whether AI is genuinely helping or just moving the bottleneck.

#### Tier 3: Planning & Predictability (Months 2–3)

Add:

- Planning Accuracy
- Capacity Accuracy
- Rework Rate

**Why this tier:** Improves sprint predictability and catches quality issues early. AI accelerates typing but doesn't eliminate the need for planning discipline—in fact, planning becomes more critical when code generation outpaces human comprehension capacity.

#### Tier 4: Comprehension (Month 4+)

Add:

- Feature Comprehension Score (quarterly)
- PR Comprehension Check (experimental)

**Why this tier:** Addresses long-term cognitive debt risk. Given that developers can fully delegate only 0–20% of tasks, comprehension remains critical even as AI handles more implementation. This tier directly measures the risk that code is being merged faster than teams can build mental models.

### Stopping Points

- **If you don't have LinearB or similar tooling:** Stop at Tier 2. Manual tracking beyond this point becomes low ROI relative to the effort required.
- **If metrics aren't driving changes:** Stop adding metrics. Focus on acting on what you already measure. More data without changed behaviour is waste.
- **If the team feels metric-burdened:** You've gone too far. Reduce back to Tier 1–2 only. Metrics are diagnostics, not goals.

### Customisation Guidance

All thresholds in this framework (21-day Rework window, PR Size gates, percentile benchmarks) are starting points, not universal laws. Adjust based on:

- **Your release cadence:** Teams deploying hourly have different quality gate tolerances than teams releasing quarterly
- **Team size and structure:** Two-person teams and twenty-person teams have fundamentally different coordination overhead
- **Domain constraints:** Regulated industries (financial services, healthcare, aerospace) require different review standards than internal tools or prototypes

The patterns matter more than the absolute numbers. A team with 80% Planning Accuracy that is improving has healthier dynamics than a team with 85% Planning Accuracy that is declining. Use the benchmarks to understand where you are relative to industry norms, but optimise for your own trajectory, not someone else's thresholds.

---

## Part 4: Pattern Recognition

### How to read this section

The patterns in this section are each a named story about what is happening to your delivery system when specific combinations of metrics move in specific directions. Each pattern has a signature (which metrics, moving which way), a mechanism (why this happens), what it feels like from inside the team, and the first things to check or do.

The patterns are not exhaustive. They are the five that appear most commonly in AI-era engineering teams and that individual metrics consistently fail to catch on their own.

No single metric makes a pattern. Verify the full signature before acting. A pattern you diagnose with one data point is a hypothesis; a pattern confirmed across three or four metrics is a finding.

**Guidance scope:** The pattern guidance below focuses on the most common scenarios. Edge cases exist but are not comprehensively covered here — use the metric combinations as diagnostic signals, not rigid rules.

---

### Pattern 1: The AI Flood

**Signature:**
```
📊 Coding Time ↓ + PR Size ↑ + Pickup Time ↑ → review is the constraint
```

Optional confirming signals: Acceptance Rate ↓, Cycle Time flat or ↑ despite Coding Time improving, Merge Frequency below expectation given AI adoption level.

**The mechanism.** AI tooling compresses coding time. The same developer who previously produced one pull request per day now produces two or three. Each AI-assisted PR is larger than the unassisted equivalent — 2.6x larger at P75 in the 2026 data. Review capacity has not changed. The result: more work, at larger scope, arriving at the same number of reviewers. The queue builds. Reviewers start to fall behind. Pickup Time climbs. Work that used to take three days end-to-end now takes four or five, despite coding itself being faster.

The team often does not notice this pattern at first because the Coding Time improvement is visible and feels like progress. The Pickup Time degradation is less visible — it is happening to other people's PRs, not your own current task. By the time Cycle Time makes the problem obvious, the queue has been building for weeks.

**What it feels like from inside the team.** Developers feel productive. They are generating code quickly, submitting PRs, and moving on to the next task. Reviewers feel overwhelmed. They have more to review than they have time for, the PRs are larger than they are used to, and the cognitive overhead of evaluating AI-generated changes is higher than for familiar human-written code. Velocity metrics may appear fine if the team measures "PR created" rather than "work deployed" — but if Definition of Done requires merge or deployment, velocity will visibly decline as PRs queue.

**First things to check:**
- Is PR Size increasing over the past 4–8 weeks, specifically on AI-assisted PRs?
- Is Pickup Time increasing for the same period, even if it was fine before AI adoption increased?
- Is Cycle Time stable, improving, or worsening? If PR Size is up and Pickup Time is up but Cycle Time is stable, the team is compensating somewhere — find out where and whether it is sustainable.
- What is the Human Review Rate? Is it holding steady, or are more PRs clearing without substantive human engagement?

**What to do first.** The constraint is at Handoff, not Creation. Do not optimise Creation further. Two levers address this most directly:

1. Reduce PR size. This is the root cause intervention. See the PR Size entry discussion on gate options — AI pre-review flagging is the lowest-friction starting point.
2. Assign ownership to agentic PRs. Each agentic PR that enters the queue should have a named human owner responsible for getting it reviewed and merged. Without an owner, it drifts. With an owner, it gets moved.

Adding more reviewers addresses the symptom (queue depth) but not the cause (volume and size of incoming work). It is a valid short-term measure while the structural fix is put in place.

---

### Pattern 2: The Velocity Illusion

**Signature:**
```
📊 Merge Frequency ↑ + CFR ↑ + Rework Rate flat or ↓ → shipping fast, breaking things
```

Optional confirming signals: Review Time ↓ on AI PRs (rubber stamping), Rework Rate lower than expected given CFR (quality signal has migrated downstream), Deploy Frequency ↑.

**The mechanism.** The team is merging more code more often. By most conventional metrics, this looks like productivity improvement. But production is getting less stable, not more. The code is being merged with less thorough review — either because PR volume has outrun review capacity, because reviewers have lowered their standard for AI-generated changes, or both. Quality problems that used to surface in review are now surfacing in production.

The specific dynamic that makes this pattern dangerous: Rework Rate does not rise the way you would expect. In a traditional velocity illusion (pre-AI), high merge frequency with high CFR would typically show elevated Rework Rate too — problems caught in production get fixed, those fixes show up as rework on recent code. In AI-assisted teams, the fix pattern is different: new code gets generated to work around the problem rather than rework the existing code. Rework Rate stays low. CFR stays high. The quality problem hides.

**What it feels like from inside the team.** Sprint velocity looks great. The team is completing features and shipping them. Incidents feel like bad luck, external dependencies, or edge cases the team could not have anticipated. Nobody connects the throughput improvement to the quality degradation because the two feel like separate things happening at different times.

**First things to check:**
- Is CFR rising over the same period that Merge Frequency increased? Plot both on the same timeline.
- What is Review Time on AI PRs specifically? If it is lower than Review Time on unassisted PRs, reviewers are applying a lighter standard.
- Has Rework Rate changed? If CFR is up and Rework Rate is flat or down, the quality signal has migrated downstream — production incidents are the new leading indicator.
- Are incidents being linked to specific deployments? If CFR attribution is weak, the actual rate may be higher than measured.

**What to do first.** The quality gate at Handoff needs strengthening — not the process, the standard.

*What this means:* Strengthening the standard means defining what constitutes an adequate review (e.g., context verification, testing evidence, blast radius assessment). Strengthening the process means adding approval steps or gates, which slows things down without improving quality. The goal is to clarify expectations, not add bureaucracy.

Merge Frequency is a symptom of something working (AI tooling compressing creation); CFR is a symptom of something not working (review depth declining). Do not slow down Merge Frequency; improve what gets through review.

Specifically: define an explicit review standard for AI-assisted PRs. What does a complete review of an AI-generated change include? Context verification, testing evidence, blast radius assessment. Make it documented and visible. This is a team norm conversation, not a tooling conversation.

Separately: decompose CFR by change type. If AI-assisted PRs are driving the CFR increase and unassisted PRs are stable, you have a targeted problem with a targeted fix. If CFR is rising across all change types, the issue is broader.

---

### Pattern 3: The Planning Disconnect

**Signature:**
```
📊 Capacity Accuracy ↓ or ↑ significantly beyond Planning Accuracy → planning model is broken
```

Two variants:
- **Under-capacity variant:** Capacity Accuracy > 130% (team consistently delivers more than planned). Usually: chronic under-commitment, AI tools compressing execution but planning assumptions not updated, or agentic PRs adding invisible scope that completes fast.
- **Interrupt-tax variant:** Planning Accuracy below Elite threshold (< 82%) while Capacity Accuracy is even lower (< 70%), with significant gap between them. The team struggles to complete planned items because unplanned work—incidents, agentic PR reviews not accounted for in the plan, or escalations from other teams—absorbs capacity that should have gone to planned work. Total delivered output is low, and planned work completion is even lower because capacity was diverted.


**The mechanism.** Planning Accuracy can look healthy — the team is completing what it plans — while the planning model itself is structurally wrong. The most common manifestation in AI-era teams: the team under-commits to planned scope because it has learned (implicitly) that AI will allow them to do more than planned. The sprint consistently finishes early or with untracked bonus work. Stakeholders are happy. But the team is not actually learning to estimate — they are exploiting the buffer.

The interrupt-tax variant is different and more serious. The team plans realistically, but unplanned work — production incidents driven by high CFR, agentic PR reviews not counted in the sprint plan, urgent requests from other teams — absorbs the capacity that was supposed to go to planned work. Planning Accuracy looks OK because the team does complete most of what it planned; Capacity Accuracy is low because the completion rate relative to total work done is poor.

**What it feels like from inside the team.** The under-capacity variant feels fine, sometimes even good. The team is delivering, there is no drama, and sprints close cleanly. The problem is invisible until someone asks "why are we not shipping more ambitious things?" The interrupt-tax variant feels exhausting. Developers are constantly being pulled off planned work for urgent things. Roadmap items slip repeatedly. Retrospectives produce action items that are not actioned.

**First things to check:**
- Plot Planning Accuracy and Capacity Accuracy together over 8–12 weeks. Is the gap between them widening?
- What fraction of sprint capacity is going to unplanned work? Track this explicitly, by category (incidents, urgent requests, agentic PR reviews, dependency unblocking).
- What is the issue estimation rate (In Progress Issues with Estimation)? Below 26% (Good threshold), the planning data is too incomplete to draw conclusions.
- Is agentic PR review time being planned for? If the team runs agentic workflows but does not account for the human review time those PRs require, this is structural unplanned work.

**What to do first.** The diagnostic question is: is this an under-commitment problem or an interrupt-tax problem? The interventions are different.

Under-commitment: update velocity assumptions. If AI tooling is consistently allowing the team to do 20–30% more than planned, adjust the sprint capacity model. Use actual delivery rate from the last 6–8 sprints, not historical estimates.

Interrupt-tax: make unplanned work visible before optimising planned work. Introduce a sprint interrupt budget — an explicit allocation of capacity for unplanned work (typically 15–20%). Anything beyond that budget is a conversation with stakeholders, not a developer problem to absorb quietly.

---

### Pattern 4: The Rubber Stamp Risk

**Signature:**
```
📊 Review Time ↓ (especially on AI PRs) + Pickup Time ↑ + CFR ↑ → reviewers scanning, not reading
```

Optional confirming signals: AI PR Review Time lower than Unassisted PR Review Time, Human Review Rate declining, PR Maturity declining (scope continuing to expand after PR is published), Acceptance Rate on AI PRs in the Fair range (42–60%) suggesting many PRs are abandoned after cursory review rather than completed.

**The mechanism.** Reviewers are hesitant to open AI-generated PRs — they sit in the queue longer than unassisted PRs (the 5.3x Pickup Time multiplier in the 2026 data). But once a reviewer does open an AI PR, they apply a different, lighter standard: scanning for obvious red flags rather than evaluating correctness and intent. Review Time is fast. The PR gets approved. The code goes to production. Some fraction of it fails.

This pattern has a specific human dynamic driving it. When a PR has a clear human author, that author's presence creates accountability — for the author and for the reviewer. The reviewer knows who wrote it, can ask them questions, and knows the author will push back if the review is superficial. With an agentic PR, that accountability structure is absent. There is no author to ask. There is often no clear owner advocating for merge quality. Reviewers compensate by scanning quickly and approving, reasoning (often correctly but sometimes not) that automated tests will catch anything serious.

**What it feels like from inside the team.** This pattern is particularly hard to see from the inside because the metrics that should reveal it — Coding Time, Merge Frequency — are positive. Review Time being fast on AI PRs can feel like the team is getting better at reviewing AI code. It is only when you correlate it with CFR that the picture changes.

Engineering leaders in the 2026 survey reported this pattern directly: code slipping into production without proper review, reviewers applying a lighter standard to AI-generated changes, and a general feeling that "we trust the AI to have checked itself" — which it has not.

**First things to check:**
- Split Review Time by PR type (AI-assisted vs unassisted). Is AI PR Review Time consistently lower than unassisted PR Review Time, despite AI PRs being larger?
- What is the Human Review Rate? Has it declined as agentic PR volume increased?
- Is CFR rising in parallel with the Review Time divergence? Plot all three together.
- Check PR Maturity on AI PRs. Low Maturity (scope expanding after publication) combined with fast Review Time is a strong signal — the PR was not reviewed at the right scope.

**What to do first.** This is primarily a team norm problem, not a tooling problem. Two things help most:

1. Establish an explicit review standard for AI-generated PRs. What does reviewing an AI PR require, specifically? At minimum: verifying that the PR solves the stated problem (not just something adjacent to it), checking that the scope matches what was asked for, and confirming that automated tests cover the key paths. Write this down. Make it the team standard.

2. Assign human ownership to agentic PRs at creation time, not at review time. The reviewer should know who to ask questions. Reviewers without a contact point for the PR will scan and approve; reviewers who know there is a human accountable for the change will engage more deeply.

Longer term, AI-assisted code review tooling — automated pre-review analysis that flags scope issues, potential regressions, and missing test coverage before human reviewers see the PR — reduces the burden on human reviewers and raises the floor on what gets through. This does not replace human review; it makes human review more effective by filtering the obvious problems first.

---

### Pattern 5: The Healthy Team Fingerprint

**Signature:** All metrics in Good or Elite range simultaneously, with no persistent divergence between AI PR and unassisted PR behaviour.


This pattern is worth naming explicitly because "healthy" can be hard to recognise. The absence of problems looks like nothing happening — no fires, no escalations, no dramatic metric movements. The tendency is to focus on what is wrong and not notice what is working. The Healthy Team Fingerprint gives you a concrete definition of what you are looking for.

**The metric picture of a healthy team.**

Across the delivery pipeline:

- Coding Time is in the Good range (under 4 hours) or better. PRs are being scoped and submitted without long accumulation in the creation stage.
- PR Size is below 155 lines at P75. Individual PRs are reviewable in a single focused session.
- Pickup Time is under 4 hours. Review demand and capacity are roughly balanced.
- Review Time is under 14 hours. PRs are not getting stuck in long revision cycles.
- Cycle Time is under 72 hours. Work is moving through the pipeline without accumulating at any single stage.
- CFR is below 4%. Production is stable; the release process is not generating significant reactive work.
- Merge Frequency is above 1.2 per dev/week. Work is completing and flowing, not sitting in long-lived branches.
- Planning Accuracy is above 64%. The team's commitments are roughly reliable.
- Capacity Accuracy is in the 85–115% range. The team is taking on an appropriate amount of work relative to what it actually delivers.

AI-specific indicators in a healthy team:

- AI PR Review Time is not dramatically lower than Unassisted PR Review Time. Reviewers are applying a consistent standard.

- Acceptance Rate on AI PRs is above 61% (Good tier). AI-generated code is completing the review process, not rotting in the queue.
- Human Review Rate is stable or rising as agentic PR volume grows.
- CFR is not diverging from pre-AI-adoption baselines in the absence of deliberate scope changes.

**What it feels like from inside the team.** Sprints close cleanly. Review queues do not build up over the course of a week. Incidents happen but are infrequent and tractable. Developers know what they are working on and why. Retrospectives produce incremental improvements rather than crisis responses. The team can predict its own output with reasonable confidence, and that prediction is roughly correct.

**What to do when the team has this fingerprint.** Three things:

1. Document it. Write down what practices, norms, and tooling choices contributed to the current state. This is the institutional knowledge most likely to be lost when team composition changes.
2. Raise the target. Once a team is consistently in the Good tier across most metrics, the question shifts from "how do we fix this" to "what does the next improvement look like?" At this point, the Elite thresholds become genuinely relevant targets rather than aspirational benchmarks.
3. Protect it. Healthy teams are often selected for additional scope, headcount growth, or responsibility expansion precisely because they are reliable. Be deliberate about which changes you absorb and which ones you push back on — team health is fragile and can degrade quickly when structural changes are made faster than the team can adapt.

Stable teams are one of the best things you can do as a leader. Most organisations churn teams constantly—restructuring, moving people to fill gaps, treating teams like resource pools. The result: few teams ever get stable enough to become genuinely high-performing. They rebuild trust, relearn workflows, and re-establish norms every six months instead of shipping. A stable team running at 80% efficiency beats a shuffled team running at 100% on paper, every time.

---

## Part 5: The Response Playbook

### How to read this section

Part 4 identified the patterns — combinations of metrics that tell a coherent story about system health. This section addresses what to do about them.

Each pattern entry follows the same structure:

1. **Constraint Identification** — Where the bottleneck sits in the pipeline, using Theory of Constraints framing. The constraint is the only thing worth optimising at any given moment; everything else is secondary.
2. **Root Cause** — Why this is happening, not just what is happening.
3. **Intervention Categories** — Your levers: the available options, their trade-offs, and when each one applies. Interventions are presented as options with pros and cons, not prescriptions. The right choice depends on your context.
4. **Combined Interventions** — How to use interventions together. Single-lever changes rarely solve complex system problems.
5. **Monitoring** — Which metrics tell you whether the intervention worked, and how long to wait before escalating.
6. **What Not to Do** — The anti-patterns: common responses that feel productive but make things worse.

This is a decision framework, not a recipe. The right intervention depends on your organisation's specific constraints, culture, and risk tolerance. The playbook gives you the trade-offs; you make the call.

---

### Pattern 1: The AI Flood

**Signature:**
```
📊 Coding Time ↓ + PR Size ↑ + Pickup Time ↑ → review is the constraint
```

---

#### Constraint Identification

**Pipeline stage:** Handoff (review capacity)

**The mechanism:** Creation has accelerated while Handoff capacity remained constant. More work at larger scope is arriving at the same number of reviewers. This is a classic Theory of Constraints scenario: optimising Creation further (better AI tools, faster models) while the constraint sits at Handoff will worsen the problem, not solve it.

**Confirming the constraint:** Before intervening, verify Handoff is genuinely the bottleneck:
- Is Pickup Time rising while Coding Time falls?
- Is PR Size increasing, particularly on AI-assisted PRs?
- Is Cycle Time flat or rising despite Creation improvements?

If all three are true, the constraint is at Handoff. If only one or two are true, look for other patterns.

---

#### Root Cause

Review demand exceeds review capacity. But there are usually two contributing factors operating together:

1. **Volume increase:** AI tooling enables developers to generate more PRs per unit time
2. **Scope increase:** Each AI-assisted PR is larger (2.6x at P75 in the 2026 data), increasing the cognitive load per review

Addressing one without the other produces only partial improvement.

---

#### Intervention Categories

There are three levers to pull. Each has different trade-offs.

##### Option 1: Reduce incoming work scope (PR Size gate)

**What it is:** Introduce a gate that flags or blocks PRs above a defined size threshold before they enter the review queue.

**How it addresses the constraint:** Smaller PRs are faster to review. If you can reduce average PR Size from 400 lines to 200 lines, you effectively double review throughput without adding reviewers.

**Trade-offs:**
- **Pros:** Addresses root cause (scope), scales naturally, improves review quality as a side effect
- **Cons:** Requires cultural buy-in, may be perceived as slowing down Creation, hard gate implementations are high-friction
- **Implementation variants:** AI pre-review flagging (low friction), soft gate with social enforcement (medium friction), hard tooling-enforced block (high friction, high effectiveness)

**On team communication:** The PR size gate is the intervention most likely to generate resistance. Developers often perceive it as penalising their productivity — "you're telling me to work slower." The framing matters: this is not about slowing down Creation; it is about unblocking Handoff. The constraint is review capacity, not coding speed. Smaller PRs get reviewed faster, merged faster, and reach production faster. The gate is removing the bottleneck, not adding one. Present the data: show the team the Pickup Time trend alongside the PR Size trend. The story is usually obvious once it is visible.

**Threshold guidance:** The "right" threshold depends on your current distribution. Look at your P75 PR Size. A reasonable starting gate is 1.5x your current Elite threshold (so if Elite is <100 lines, gate at 150). Too aggressive and you create workarounds; too loose and it does nothing.

**What changes if this works:** PR Size ↓, Pickup Time ↓, Review Time ↓, Cycle Time ↓. The effect should be visible within 2–3 weeks.

---

##### Option 2: Add review capacity

**What it is:** Increase the number of people who can review PRs — either by redistributing existing capacity, upskilling junior developers to review, or hiring.

**How it addresses the constraint:** More reviewers = more throughput at the constraint stage.

**Trade-offs:**
- **Pros:** Straightforward, addresses capacity directly, can be done quickly (in the short term, by redistribution)
- **Cons:** Does not address root cause (scope), expensive if hiring, may not scale (review quality degrades if reviewers are overwhelmed), creates downstream bottleneck if review throughput exceeds release capacity
- **Timing:** Redistribution takes days, hiring takes months

**Capacity calculation:** Estimate review hours required per week (number of PRs × average review time per PR). Compare to available review hours (number of reviewers × hours allocated to review per week). The gap tells you how many additional reviewer-hours you need.

Example: Team generates 40 PRs/week at 45 minutes average review time = 30 reviewer-hours/week required. Five reviewers each spending 4 hours/week on review = 20 reviewer-hours available. The 10-hour gap means you need either 2.5 additional full reviewers, or each existing reviewer needs to add 2 hours/week to review time. Neither may be feasible, which is why Option 1 (reduce PR size to reduce review time per PR) is often more tractable.

**AI-era note:** Before adding human reviewers, consider AI-assisted review tools first. Adding human reviewers is expensive (hiring takes months), slow to scale, and does not address root cause (PR scope and review standards). AI-assisted options that should be evaluated before scaling human capacity:

- **Automated PR routing:** Exempt low-risk changes (documentation, translations, minor config) from human review entirely. Route them to automatic approval if automated tests pass. This can free 20–30% of review capacity in typical teams.
- **AI pre-review analysis:** Use AI agents to catch trivial issues (missing tests, scope misalignment, obvious correctness problems) before human reviewers engage. This reduces the time humans spend per PR, effectively increasing review throughput without adding reviewers.
- **Complexity scoring and prioritisation:** Route high-complexity PRs to senior reviewers and low-complexity PRs to junior reviewers or faster review tracks. This optimises existing reviewer capacity rather than adding more.
- **PR Comprehension Check (experimental):** For teams experiencing comprehension gaps (see Part 2, PR Comprehension Check section), use PRCC as a quality gate to ensure reviewers engage thoroughly, reducing rework and downstream CFR.

These options are faster to implement than hiring (days to weeks, not months), address root causes (PR size, review standards), and scale more effectively than human capacity. Scaling human reviewers should be a last resort after AI-assisted options have been evaluated and found insufficient.

**What changes if this works:** Pickup Time ↓, Cycle Time ↓. PR Size and Coding Time do not change. If Pickup Time improves but Cycle Time does not, the constraint has moved downstream (check Deploy Time next). Expect measurable improvement within 1–2 weeks if reviewers are genuinely being added to active review rotation.

---

##### Option 3: Assign explicit ownership to AI PRs

**What it is:** Require that each agentic PR has a named human owner responsible for getting it reviewed and merged.

**How it addresses the constraint:** Agentic PRs sit in queue 5.3x longer than unassisted PRs (2026 data) because no human is advocating for them. Explicit ownership converts them into owned work that moves through the queue like any other PR.

**Trade-offs:**
- **Pros:** Low-cost, addresses ownership gap specifically, improves Acceptance Rate as a side effect
- **Cons:** Does not reduce review load, requires process change, ownership assignment itself becomes a coordination problem if agentic PR volume is high
- **Implementation:** The owner is assigned when the agentic PR is created, not when it enters review. The owner is accountable for ensuring it gets reviewed, answering reviewer questions, and deciding whether to merge or abandon.

**Who assigns ownership:** The assignment mechanism depends on how agentic PRs are triggered. If a developer configures an agentic task, that developer is the default owner. If the agentic pipeline runs on a schedule or is triggered by external events, ownership can be assigned round-robin across the team, or by a team lead based on domain expertise. The key is that assignment happens automatically at PR creation, not left as manual coordination work.

**What changes if this works:** Pickup Time ↓ on agentic PRs specifically (should approach unassisted PR Pickup Time), Acceptance Rate ↑ on agentic PRs. Total review load does not change — PRs still need the same amount of review time, they just don't drift as long before someone looks at them. Expect visible change within 2–3 weeks.

---

##### Option 4: AI-assisted review routing

**What it is:** Use AI tooling to automatically triage PRs by complexity and risk, routing simple changes to automated approval or lightweight review tracks, and reserving human review capacity for complex, high-risk changes.

**How it addresses the constraint:** Human review capacity is finite. By routing low-risk PRs (documentation updates, translation files, minor configuration changes, dependency updates) to automatic or AI-agent approval, you free human reviewers to focus on changes that genuinely require human judgement. This effectively increases review throughput without adding human capacity.

**What gets routed where:**

- **Automatic approval track:** Documentation-only changes, comment updates, lock file regenerations, non-production config changes — anything that automated tests can verify with high confidence. These bypass human review entirely if tests pass.
- **AI-agent review track (experimental):** Repetitive, well-defined change types that an AI agent can verify against domain-specific rules (e.g., database migrations, API schema updates). The AI agent approves if criteria are met; otherwise routes to human review.
- **Human review track (prioritised by complexity):** All other PRs, assigned based on complexity score. High-complexity PRs (score 8–10) routed to senior reviewers or domain experts; moderate-complexity PRs (score 4–7) to standard review rotation; low-complexity PRs (score 1–3) to junior reviewers or expedited review.

**Trade-offs:**
- **Pros:** Addresses capacity constraint without hiring, reduces Pickup Time on complex PRs (by clearing low-risk PRs from the queue), scales naturally, generates data on what types of changes consume review time
- **Cons:** Requires PR complexity scoring (see Part 6, AI-Assisted Quality Gates section), risk of miscategorisation if scoring is poorly tuned, cultural resistance ("we should review everything")
- **Implementation:** Requires integration with code review platform and CI/CD. Complexity scoring runs during pre-review analysis; routing logic uses the score to assign approval tracks and reviewers. Start conservatively (automatic approval for documentation only) and expand categories as confidence builds.

**Relationship to PR Comprehension Check:** For teams using PRCC (see Part 2, PR Comprehension Check section), routing logic should ensure that PRs on the human review track also undergo comprehension verification before merge. This prevents AI-assisted routing from inadvertently enabling rubber-stamp behaviour on complex PRs. PRCC applies to human-reviewed PRs only; automatically approved PRs skip comprehension checks by design (they are low-risk by definition).

**What changes if this works:** Pickup Time ↓ overall (low-risk PRs clear immediately, high-priority PRs move to front of queue), Review Time distribution changes (more time spent on complex PRs, less on trivial ones), Merge Frequency may ↑ slightly (faster throughput on routine changes). CFR should remain stable or improve (automatic approval applies only to low-risk categories; complex PRs get more thorough review). Expect visible change within 2–3 weeks.

**Timeframe:** 2–4 weeks to implement routing logic and tune complexity scoring thresholds. Immediate impact on Pickup Time once deployed.

---

#### Combined Interventions

The four options above are not mutually exclusive. The most effective response usually combines multiple approaches:

**AI-era recommended pattern:** Option 1 (reduce PR size) + Option 4 (AI-assisted review routing) + Option 3 (assign ownership)
This addresses the scope problem (Option 1), optimises review capacity allocation (Option 4), and resolves ownership gaps (Option 3). Teams implementing all three typically see Pickup Time reducing by 50–70% within 4–6 weeks, with the added benefit that review quality improves (human reviewers focus on complex PRs) rather than degrading (which happens when reviewers are simply pressured to work faster).

**Traditional pattern (still valid):** Option 1 (reduce PR size) + Option 3 (assign ownership)
If AI-assisted review tooling is not available or not mature enough in your context, this combination still delivers significant improvement—typically Pickup Time reducing by 40–60% within a month.

**When to add Option 2 (human reviewers):** Only if Pickup Time remains elevated after Options 1, 3, and 4 are in place and you have confirmed the constraint is genuinely a reviewer capacity problem (not a scope, ownership, or routing problem). Adding human reviewers is the most expensive and slowest option. Evaluate AI-assisted solutions first.
---

#### Monitoring: How You Know If It Worked

Track these metrics weekly for 4–6 weeks after intervention:

- **Primary success signal:** Pickup Time returning to <4 hours (Good threshold) or better
- **Secondary signals:** PR Size ↓ (if you implemented a size gate), Acceptance Rate ↑ on agentic PRs (if you implemented ownership), Cycle Time ↓ (should follow Pickup Time improvement with 1–2 week lag)
- **Quality check:** CFR stable or improving (confirms you did not trade speed for quality)

**If Pickup Time improves but Cycle Time does not:** The constraint has moved. Check which stage is now accumulating work — likely Deploy Time or a different Handoff bottleneck (e.g., approval process after review).

**If nothing improves after 4 weeks:** Either the intervention was not implemented effectively, or you misdiagnosed the constraint. Re-check the Pattern 1 signature. Are all three signals (Coding Time ↓, PR Size ↑, Pickup Time ↑) still present?

---

#### What Not to Do

**Do not optimise Creation while the constraint is at Handoff.** Better AI prompts, faster models, and more aggressive agentic workflows will increase the inflow to an already-saturated stage. The queue will get worse, not better.

**Do not pressure reviewers to "review faster" without addressing scope or capacity.** This produces the conditions for Pattern 4 (Rubber Stamp Risk) — reviewers scanning instead of reading. CFR will rise later.

**Do not batch PRs to "improve reviewer efficiency."** Batching increases effective PR Size (multiple changes reviewed together) and delays feedback. It makes the problem worse.

---

### Pattern 2: The Velocity Illusion

**Signature:**
```
📊 Merge Frequency ↑ + CFR ↑ + Rework Rate flat or ↓ → shipping fast, breaking things
```

---

#### Constraint Identification

**Pipeline stage:** Handoff (review quality, not capacity)

**The mechanism:** The team is merging more code more often, but production stability is degrading. This is not a capacity constraint — work is getting through review. It is a quality constraint: the review standard has eroded. Code is clearing review that should not be clearing review.

The distinction from Pattern 1 (The AI Flood) is critical. The AI Flood is a throughput problem — work piles up because review cannot keep pace. The Velocity Illusion is a standards problem — work clears review quickly, but it is not being evaluated thoroughly.

**Confirming the pattern:** Look for these confirming signals:
- Is Review Time on AI PRs lower than on unassisted PRs, despite AI PRs being larger?
- Is Rework Rate flat or declining while CFR rises? (In traditional velocity illusions, Rework Rate usually rises alongside CFR. In AI-era teams, fixes are often new code rather than rework, so Rework Rate can stay low even as quality degrades.)
- Is Human Review Rate declining as agentic PR volume grows?

If CFR is rising and review appears to be getting faster/lighter on AI PRs, this is the pattern you are seeing.

---

#### Root Cause

Two contributing factors, often operating together:

1. **Reviewer hesitation:** Reviewers are uncertain how to evaluate AI-generated code. The scale of AI PRs (2.6x larger on average) creates cognitive overload. Reviewers scan for obvious problems rather than evaluating correctness and intent.
2. **Perceived trust in AI tooling:** There is an implicit assumption that "the AI checked itself" or "automated tests will catch anything serious." This is often not true — LLMs generate plausible-looking code that may have subtle correctness issues, and test coverage on AI-generated code is frequently incomplete.

The result: reviewers apply a lighter standard to AI PRs than to human-authored PRs. The code merges faster. Some fraction of it fails in production.

---

#### Intervention Categories

##### Option 1: Define an explicit AI PR review standard

**What it is:** Document what a complete review of an AI-generated PR requires. Make it a team norm, visible and agreed upon.

**How it addresses the root cause:** Reviewers currently have no shared standard for AI PRs. Some scan quickly, some read thoroughly, most are somewhere in between and inconsistent. An explicit standard creates accountability and clarity: this is what "reviewed" means for AI-generated code.

**What the standard should cover (at minimum):**
- Does the PR solve the stated problem (not something adjacent to it)?
- Does the scope match what was asked for, or did the AI generate extra functionality?
- Are there tests covering the key paths? (Not "are there tests" but "do the tests actually validate the intended behaviour?")
- Are there obvious correctness issues (off-by-one errors, incorrect null handling, logic inversions)?

**Trade-offs:**
- **Pros:** Low-cost, addresses cultural problem directly, scalable across the team
- **Cons:** Requires team buy-in, difficult to enforce without making review feel bureaucratic, relies on social pressure rather than tooling
- **Implementation:** Write it down, discuss it in a team meeting or retrospective, add it to the team's working agreements or review checklist. Revisit it quarterly as the team learns what actually matters.

**What changes if this works:** Review Time may increase slightly on AI PRs (this is expected and healthy), CFR should stabilise or decline within 4–6 weeks. If Review Time increases but CFR does not improve, the standard is not being applied consistently — look for whether specific reviewers or specific PR types are being handled differently.

---

##### Option 2: AI-assisted review quality checks

**What it is:** Use AI tooling to improve review quality through automated analysis, comprehension verification, and review coverage tracking. This encompasses multiple AI-assisted practices that work together to raise review standards without adding human reviewers.

**How it addresses the root cause:** Reduces cognitive load on human reviewers (by catching trivial issues pre-review), verifies review thoroughness (by checking coverage), and ensures comprehension (by requiring understanding, not just approval). This makes review scalable while maintaining or improving quality.

**What this includes:**

1. **Pre-review analysis:** Automated analysis runs before human review, flagging scope issues, potential regressions, missing test coverage, and obvious correctness problems. Human reviewers receive a report highlighting areas requiring attention. (See Part 6, AI-Assisted Quality Gates, for implementation details.)

2. **PR Complexity Scoring:** Generate a complexity metric (1-10 scale) for each PR based on code changes, blast radius, test coverage, and historical defect data. Use complexity scores to prioritise review allocation—high-complexity PRs get senior reviewers; low-complexity PRs get expedited review. (See Part 6, AI-Assisted Quality Gates, PR Complexity Scoring section.)

3. **Review coverage analysis:** After human review completes, AI checks whether review comments addressed high-risk sections flagged in pre-review. PRs with low coverage (human reviewers ignored flagged issues) are blocked or flagged for re-review.

4. **PR Comprehension Check (experimental):** Require both PR author and reviewers to pass a short comprehension assessment (typically 2-3 questions generated from the PR's artefacts) before merge is allowed. This ensures reviewers engaged with the change, not just scanned it. (See Part 2, PR Comprehension Check section for full details.)

**Trade-offs:**
- **Pros:** Scalable, raises the floor on quality without requiring behavioural change from reviewers, generates data on what types of issues are most common, verifies review thoroughness
- **Cons:** Requires tooling investment, may produce false positives that reduce trust if not tuned well, PRCC adds friction (10-20 minutes per PR), does not replace human judgement (complements it)
- **Tooling landscape (as of 2026):** Several platforms offer pre-review analysis and complexity scoring natively or via integration. PRCC is newer and may require custom implementation. If your organisation already uses a code review platform, check whether it has AI-assisted review features before building custom tooling.

**Implementation priority:** Start with pre-review analysis (lowest friction, immediate value). Add complexity scoring once pre-review is working (enables better routing). Reserve PRCC for teams with confirmed comprehension gaps (declining Feature Comprehension Score trends, high CFR on AI PRs with fast Review Time).

**What changes if this works:** CFR should decline as obvious issues are caught before merge. Review Time may stay flat or increase slightly on AI PRs (expected—reviewers are applying a more thorough standard). Human Review Rate should remain stable or improve (the tool catches things, but humans still make the final call). If using PRCC, expect PRCC pass rate >85% in steady state; lower pass rates signal comprehension problems.

**Timeframe:** 2-4 weeks to implement pre-review analysis, 4-6 weeks to see CFR improvement.

---

##### Option 3: Decompose CFR by change type

**What it is:** Segment your CFR tracking by PR type (AI-assisted vs unassisted vs agentic, feature vs infrastructure vs dependency updates). Understand which category is driving the CFR increase.

**How it addresses the root cause:** This is a diagnostic step, not an intervention. If AI-assisted PRs are driving CFR and unassisted PRs are stable, you have a targeted problem with a targeted fix (apply Options 1 or 2 specifically to AI PR review). If CFR is rising across all change types, the issue is broader — possibly test coverage, deploy process, or environment instability.

**Trade-offs:**
- **Pros:** Clarifies where to focus effort, prevents applying broad interventions to narrow problems
- **Cons:** Requires that incident tracking links failures to specific PRs reliably (many organisations do not have this in place)
- **Implementation:** This is primarily a data classification exercise. Tag PRs at merge time with their type, and tag incidents with the PRs that triggered them. If your incident tooling does not support this, agentic AI can help with causal attribution (see the CFR entry in Part 2 for details on this approach).

**What changes if this works:** You gain clarity on where the quality problem sits. This does not directly improve CFR, but it tells you which of Options 1, 2, or other interventions to apply and to which PRs.

---

#### Combined Interventions

**Recommended starting point:** Option 3 (decompose CFR) + Option 1 (explicit review standard).

First, understand which PR types are failing. Then apply the review standard where it matters most. If CFR is driven by agentic PRs only, focus the standard there rather than applying it uniformly.

**When to add Option 2:** If Options 1 and 3 are in place and CFR remains elevated, automated pre-review tooling becomes the next lever. It scales in ways that social norms alone do not.

---

#### Monitoring: How You Know If It Worked

Track these metrics weekly for 6–8 weeks after intervention (this pattern takes longer to resolve than Pattern 1 because it involves changing behaviour, not just process):

- **Primary success signal:** CFR returning to <4% (Good threshold) or your pre-degradation baseline
- **Secondary signals:** Review Time on AI PRs may increase slightly (expected), Human Review Rate stable or improving, Rework Rate may rise slightly if reviewers are now catching issues that previously reached production
- **Quality check:** Merge Frequency stable or declining slightly (acceptable trade-off if CFR improves significantly)

**If CFR improves but Merge Frequency drops sharply:** The intervention may have overcorrected — review has become a bottleneck. Check Pickup Time. If it is rising, you have shifted from Pattern 2 into Pattern 1 (Velocity Illusion → AI Flood). Apply Pattern 1 interventions next.

**If nothing improves after 6–8 weeks:** The review standard is either not being applied consistently, or the root cause is not at the Handoff stage. Check:
- Are tests catching issues before production, or are test gaps allowing bad code through?
- Is the deploy pipeline introducing failures unrelated to code quality (environment config, deployment process issues)?
- Are incidents being attributed correctly to the PRs that caused them?

---

#### What Not to Do

**Do not slow down Merge Frequency artificially to "improve quality."** Slowing down merges without addressing the review standard does not improve CFR — it just delays bad code reaching production. The problem is what gets through review, not how fast it gets through.

**Do not rely solely on automated testing to catch quality issues.** Tests are necessary but not sufficient. AI-generated code may pass all tests and still have correctness issues (wrong behaviour, incomplete edge case handling, incorrect assumptions). Human review is the layer that catches this.

**Do not frame this as "AI PRs are bad."** The problem is not AI tooling; it is the review standard being applied to AI PRs. Framing it as an AI problem generates defensiveness. Frame it as a review clarity problem: "we need a clearer standard for what we check."

---

### Pattern 3: The Planning Disconnect

**Signature:**
```
📊 Capacity Accuracy ↓ or ↑ significantly beyond Planning Accuracy → planning model is broken
```

Two variants:
- **Under-capacity variant:** Capacity Accuracy > 130% (team consistently delivers more than planned)
- **Interrupt-tax variant:** Planning Accuracy below Elite (< 82%) while Capacity Accuracy is even lower (< 70%), with significant gap between them—unplanned work is absorbing capacity

---

#### Constraint Identification

**Pipeline stage:** Requirements (planning, not execution)

**The mechanism:** Planning Accuracy can look healthy — the team is completing what it plans — while the planning model itself is structurally wrong. This is not a delivery problem; it is a planning problem. The team's execution is fine; the forecast is not.

**Confirming the pattern:** Look for these signals:
- Is Capacity Accuracy diverging significantly from Planning Accuracy (CA > 130% for under-capacity variant, or CA substantially lower than PA for interrupt-tax variant)?
- Is the issue consistent across sprints, or intermittent? Consistent divergence = structural planning problem. Intermittent = one-off events (which may still need addressing, but differently).

**Which variant you have matters:** The under-capacity variant (delivering more than planned) and the interrupt-tax variant (delivering less than planned due to unplanned work) have different root causes and different interventions.

---

#### Root Cause

**Under-capacity variant:**
The team is chronically under-committing. This can happen for several reasons:
- Planning assumptions have not updated to reflect AI-compressed execution time
- The team has learned (implicitly) that AI will allow them to do more than planned, and is gaming the planning process
- Estimation discipline has degraded — the team no longer plans rigorously because they know they will finish early

**Interrupt-tax variant:**
The team plans realistically, but unplanned work absorbs capacity that was supposed to go to planned work. Common sources:
- Production incidents (driven by elevated CFR)
- Agentic PR reviews not accounted for in the sprint plan
- Urgent requests from other teams or stakeholders
- Dependency unblocking that was not anticipated

---

#### Intervention Categories

The interventions differ by variant. Applying the wrong one to the wrong variant makes things worse.

##### For Under-Capacity Variant: Update velocity assumptions

**What it is:** Recalibrate the team's sprint capacity model based on actual delivery rate over the last 6–8 sprints, not historical estimates or pre-AI baseline.

**How it addresses the root cause:** If AI tooling is consistently allowing the team to deliver 20–30% more than planned, the planning model is out of date. Adjusting the model brings forecasts back into alignment with reality.

**Trade-offs:**
- **Pros:** Straightforward, data-driven, aligns planning with actual throughput
- **Cons:** May reveal that the team was previously sandbagging (uncomfortable conversation), requires stakeholders to accept higher commitment levels going forward
- **Implementation:** Calculate actual velocity from recent sprints (total story points or task count delivered, not just planned items completed). Use that as the new baseline for sprint planning. Re-calibrate quarterly as AI tooling adoption evolves.

**What changes if this works:** Capacity Accuracy returns to 85–115% range, Planning Accuracy may improve (team is committing to realistic scope), stakeholder confidence improves (forecasts become more reliable).

**Timeframe:** Should see improvement within 2–3 sprints after recalibration.

---

##### For Interrupt-Tax Variant: Introduce sprint interrupt budget

**What it is:** Explicitly allocate 15–20% of sprint capacity for unplanned work. Track unplanned work by category (incidents, agentic PR reviews, urgent requests, dependency unblocking). When unplanned work exceeds the budget, escalate to stakeholders for prioritisation.

**How it addresses the root cause:** Makes the invisible visible. Developers currently absorb unplanned work quietly, heroically, and unsustainably. The interrupt budget makes unplanned work a first-class planning concern, not a developer problem to absorb.

**Trade-offs:**
- **Pros:** Creates shared reality between team and stakeholders, forces prioritisation conversations when interrupt load is high, prevents chronic under-delivery from being blamed on "the team is slow"
- **Cons:** Requires cultural shift (stakeholders must accept that not all urgent requests will be handled immediately), tracking overhead (unplanned work must be logged), may surface uncomfortable truths about how much capacity is really going to unplanned work
- **Implementation:** In sprint planning, reserve 15–20% of capacity explicitly for "interrupts and unplanned work." Track all unplanned work during the sprint by category. In sprint review or retrospective, show the data: "We planned for 20% unplanned, actual was 35%. Here is where it came from."

**What happens when budget is exceeded:** This is the critical question. The budget is not a cap; it is a trigger for a conversation. When unplanned work exceeds the budget, the team escalates to stakeholders with options:
1. Accept reduced delivery on planned work (adjust milestone)
2. Reduce sources of unplanned work (e.g., if CFR is driving incidents, prioritise CFR reduction)
3. Add capacity temporarily (if feasible and if the problem is transient)

**What changes if this works:** Capacity Accuracy returns to 85–115% range, unplanned work becomes visible and managed rather than hidden and absorbed, stakeholder conversations shift from "why are you slow" to "what should we prioritise given current interrupt load."

**Timeframe:** Cultural change takes longer. Expect 4–6 sprints before the interrupt budget becomes a normalised part of planning.

---

##### For Both Variants: Improve estimation discipline

**What it is:** Increase the percentage of issues that are estimated before they enter a sprint. The metric to track is **In Progress Issues with Estimation** — the LinearB 2026 Good threshold is > 26%.

**How it addresses the root cause:** Planning Accuracy and Capacity Accuracy are only meaningful if the underlying data is reliable. If most work entering the sprint is not estimated, the planning model has no foundation to work from.

**Trade-offs:**
- **Pros:** Foundational fix, improves forecast reliability across the board
- **Cons:** Requires discipline, can feel like overhead if the team does not see the value, does not directly address under-commitment or interrupt-tax problems (those require the variant-specific interventions above)
- **Implementation:** Make estimation a gate for sprint entry: no issue enters the sprint backlog without a size estimate. Use T-shirt sizing at minimum; story points if your organisation requires them. Track estimation coverage as a team health metric.

**What changes if this works:** Planning data becomes more reliable, Planning Accuracy and Capacity Accuracy trends become interpretable (currently, if estimation coverage is below 26%, both metrics may be noise).

**Timeframe:** Should see improvement in 2–3 sprints.

---

#### Combined Interventions

**For Under-Capacity Variant:** Update velocity assumptions (primary) + improve estimation discipline (supporting).

**For Interrupt-Tax Variant:** Introduce interrupt budget (primary) + improve estimation discipline (supporting). If interrupt budget reveals that CFR is driving incidents, apply Pattern 2 (Velocity Illusion) interventions to reduce incident load.

---

#### Monitoring: How You Know If It Worked

Track these metrics per sprint for 6–8 sprints after intervention:

- **Primary success signal:** Capacity Accuracy returning to 85–115% range
- **Secondary signals:** Planning Accuracy stable or improving, sprint carryover ↓ (fewer incomplete items), stakeholder confidence in forecasts ↑ (qualitative signal)
- **For interrupt-tax variant specifically:** Track unplanned work volume by category. Success means either unplanned work ↓ (sources were addressed) or unplanned work becomes stable and predictable (it is now part of the planning model).

**If Capacity Accuracy improves but Planning Accuracy drops:** The team is committing to more realistic scope (good) but execution is inconsistent (worth investigating — check for new blockers or dependencies).

**If nothing improves after 6–8 sprints:** Either estimation data is too unreliable to draw conclusions (check In Progress Issues with Estimation), or there is a deeper problem — possibly unclear requirements, frequent priority shifts, or dependencies outside the team's control.

---

#### What Not to Do

**Do not assume Planning Accuracy alone tells the full story.** A team with 80% Planning Accuracy may look healthy, but if Capacity Accuracy is 60% (interrupt-tax variant) or 150% (under-capacity variant), the planning model is still broken.

**Do not treat "delivering more than planned" as automatically good.** Chronic over-delivery (Capacity Accuracy > 130%) usually means chronic under-commitment. Stakeholders are getting less than they could, and the team is not learning to estimate accurately.

**Do not solve the interrupt-tax problem by telling developers to "just say no" to unplanned work.** This shifts the burden to individuals rather than addressing the systemic issue. Introduce the interrupt budget and make it a stakeholder conversation, not a developer problem.

---

### Pattern 4: The Rubber Stamp Risk

**Signature:**
```
📊 Review Time ↓ (especially on AI PRs) + Pickup Time ↑ + CFR ↑ → reviewers scanning, not reading
```

---

#### Constraint Identification

**Pipeline stage:** Handoff (review quality, compounded by ownership gap)

**The mechanism:** Reviewers are hesitant to open AI-generated PRs (Pickup Time ↑), but once they do engage, they apply a light, superficial standard: scanning for obvious red flags rather than evaluating correctness and intent (Review Time ↓). The code gets approved. It goes to production. Some fraction of it fails (CFR ↑).

This pattern combines elements of Pattern 1 (The AI Flood — long Pickup Time) and Pattern 2 (The Velocity Illusion — degraded review quality). The distinguishing feature is the sequence: long wait, then fast scan, then failure.

**Confirming the pattern:** Look for these signals:
- Is Review Time on AI PRs lower than on unassisted PRs, despite AI PRs being larger?
- Is Pickup Time on agentic PRs significantly elevated (5x+ multiplier in 2026 data)?
- Is CFR rising in parallel with these trends?
- Is Human Review Rate declining as agentic PR volume increases?

If all four are present, this is the pattern you are seeing.

---

#### Root Cause

Two factors operating together:

1. **Accountability gap:** Agentic PRs often have no clear human author. Reviewers do not know who to ask questions, who is advocating for the change, or who will be accountable if it breaks. This creates hesitation — reviewers avoid opening these PRs because they are harder to evaluate.

2. **Review standard erosion:** Once a reviewer does open an agentic PR, they apply a lighter standard than they would to a human-authored PR. The implicit reasoning: "the AI checked itself," "automated tests will catch anything serious," or "this is too large to review thoroughly and I don't have context." None of these assumptions are reliably true.

The result: PRs drift in queue (long Pickup Time), then get scanned and approved quickly (short Review Time), then some fail in production (CFR ↑).

---

#### Intervention Categories

##### Option 1: Assign human ownership to agentic PRs at creation time

**What it is:** Every agentic PR must have a named human owner assigned when the PR is created, not when it enters review. The owner is accountable for the PR: answering reviewer questions, advocating for merge, and deciding whether to abandon.

**How it addresses the root cause:** Removes the accountability gap. Reviewers now have a contact point. PRs move from "nobody's problem" to "someone's responsibility."

**Trade-offs:**
- **Pros:** Low-cost, addresses ownership gap directly, reduces Pickup Time (reviewers no longer hesitate), improves Acceptance Rate (owned PRs are less likely to drift and rot)
- **Cons:** Requires process change, ownership assignment itself needs a mechanism (who assigns? how?), does not directly address review quality (reviewers may still scan rather than read, but at least they have someone to ask if they spot issues)
- **Implementation:** See Pattern 1, Option 3 for details on ownership assignment mechanisms.

**What changes if this works:** Pickup Time ↓ on agentic PRs (should approach unassisted PR levels), Acceptance Rate ↑, Cycle Time ↓. Review Time may not change initially — that requires Option 2.

**Timeframe:** 2–3 weeks for Pickup Time and Acceptance Rate improvements.

---

##### Option 2: Define explicit AI PR review standard

**What it is:** Document what a thorough review of an AI-generated PR requires. Make it a team norm.

**How it addresses the root cause:** Reviewers currently lack a shared definition of "reviewed" for AI PRs. An explicit standard creates accountability and clarity.

**Trade-offs and implementation details:** See Pattern 2, Option 1 for full analysis. The key difference in this pattern: the Rubber Stamp Risk is harder to detect early (CFR is a lagging indicator), so the review standard should be introduced proactively, not reactively.

**What changes if this works:** Review Time on AI PRs may increase slightly (this is healthy), CFR should stabilise or decline within 4–6 weeks.

**Timeframe:** 4–6 weeks for CFR improvement (review quality changes take time to show up in production metrics).

---

##### Option 3: Introduce pre-merge CFR trending gate

**What it is:** Before merging any PR (or before allowing agentic workflows to auto-generate new PRs), check whether CFR has been above a defined threshold (e.g., >5%) for two consecutive weeks. If yes, pause new agentic PR generation until CFR returns to acceptable range.

**How it addresses the root cause:** This is a circuit breaker, not a fix. It prevents the system from accumulating more risk while CFR is elevated. It does not address why CFR is high, but it stops the problem from compounding.

**Trade-offs:**
- **Pros:** Protects production from runaway quality degradation, forces attention to CFR before it becomes a crisis, simple to implement (most CI/CD platforms can check this condition)
- **Cons:** Does not fix the underlying review quality problem (requires Options 1 and 2 for that), may generate frustration if agentic workflows are a significant part of team throughput, can be gamed (temporarily improve CFR, resume agentic flow, CFR degrades again)
- **Implementation:** Add a gate in the CI/CD pipeline that checks trailing CFR. If CFR > threshold for N consecutive weeks, block new agentic PR creation and require manual approval for merges on existing agentic PRs. This is a temporary measure while Options 1 and 2 are implemented.

**What changes if this works:** CFR stops climbing (the circuit breaker prevents further degradation), but it does not decline until the review standard improves.

**Timeframe:** Immediate (stops further degradation), but not a long-term solution.

---

##### Option 4: PR Comprehension Check gate (experimental)

**What it is:** Introduce PR Comprehension Check (PRCC) as a blocking quality gate. Before any PR can be merged, both the author and all required reviewers must independently answer 2-3 comprehension questions generated from the PR's artefacts (diff, description, linked requirements, tests). Both author and reviewer aggregate scores must meet a minimum threshold (typically ≥70%) for the PR to be eligible for merge.

**How it addresses the root cause:** Rubber Stamp Risk occurs when reviewers approve PRs they did not fully understand. PRCC makes comprehension a first-class merge criterion, equivalent in weight to passing tests. Reviewers cannot approve without demonstrating understanding. This prevents the core failure mode: code that works but nobody comprehends.

**Trade-offs:**
- **Pros:** Directly addresses comprehension gap, prevents rubber-stamp approvals, generates data on where understanding is weakest, forces engagement (cannot scan and approve)
- **Cons:** High friction (10-20 minutes per participant), may slow Merge Frequency initially, requires tooling that generates questions from PR artefacts, can feel punitive if framed poorly
- **Cultural framing:** This is not a performance test—it is comprehension verification, equivalent to running tests before merge. Frame it as "does the code come with the distributed theory required to maintain it?" not "did you pay attention?"

**When to use this option:** PRCC is an experimental practice as of 2026. Use it selectively:
- **High-risk code:** Payments, authentication, core platform, regulatory systems—where comprehension gaps have high incident cost
- **Teams with confirmed comprehension problems:** Declining Feature Comprehension Score trends, high CFR on AI PRs with suspiciously low Review Time
- **Agentic-heavy teams:** Where most code is AI-generated and rubber-stamp risk is structural, not occasional

**What changes if this works:** Review Time on AI PRs may increase (healthy—reviewers must engage to pass comprehension check), CFR should decline within 6-8 weeks (comprehension gaps caught before merge, not after production incidents), PRCC pass rate stabilises >85% (initial pass rate may be lower as team adjusts). If pass rate remains <70%, either questions are too hard, or genuine comprehension problems exist—both are useful signals.

**Relationship to other options:** PRCC complements Options 1 and 2 (ownership and review standards) but does not replace them. Ownership ensures someone is accountable; review standards define what "thorough" means; PRCC verifies standards were applied. Use all three together for teams in crisis (CFR >10%, Review Time declining, Agentic PR volume high).

**Timeframe:** 4-6 weeks to implement and tune question generation, 6-8 weeks to see CFR improvement (comprehension checks are leading indicators; CFR is lagging).

**Implementation details:** See Part 2, PR Comprehension Check section for full mechanism, scoring criteria, and adoption guidance.

---

#### Combined Interventions

**Recommended approach:** Option 1 (assign ownership) + Option 2 (explicit review standard). These address the accountability gap and the review quality gap, respectively. Together they resolve the root causes for most teams.

**When to add Option 4 (PRCC):** If Options 1 and 2 are in place but CFR remains elevated (>6%) and Review Time on AI PRs is suspiciously low, comprehension gaps are the likely cause. PRCC is a high-friction but high-effectiveness intervention for teams where rubber-stamp behaviour is entrenched. Use selectively on high-risk code first, expand if effective.

**When to add Option 3 (circuit breaker):** If CFR is already in crisis range (>10% and climbing) and you need to stop the bleeding while implementing Options 1, 2, and possibly 4. The circuit breaker buys you time.

---

#### Monitoring: How You Know If It Worked

This pattern is the hardest to monitor because its primary symptom (CFR) is a lagging indicator. Changes in review behaviour take 4–6 weeks to show up in production metrics.

Track these weekly:

- **Leading indicators:** Pickup Time ↓ on agentic PRs (ownership is working), Review Time stable or ↑ slightly on AI PRs (reviewers are applying a more thorough standard), Human Review Rate stable or ↑ (PRs are not bypassing human review)
- **Lagging indicator:** CFR returning to <4% (Good threshold) within 6–8 weeks

**If leading indicators improve but CFR does not:** Either the review standard is not being applied consistently, or CFR is being driven by something other than review quality (test gaps, environment issues, deploy process problems). Decompose CFR by change type (see Pattern 2, Option 3) to diagnose.

**If nothing improves after 8 weeks:** Re-check the pattern signature. Is Review Time genuinely lower on AI PRs than unassisted PRs? If not, you may have misdiagnosed the pattern — check whether Pattern 2 (Velocity Illusion) is a better fit.

---

#### What Not to Do

**Do not mandate that all AI PRs must be reviewed by senior developers only.** This creates a new bottleneck (senior reviewers become the constraint) and does not address the root cause (lack of review standard). Junior developers can review AI PRs thoroughly if they know what "thoroughly" means.

**Do not disable agentic workflows entirely out of fear.** The problem is not the AI tooling; it is the review and ownership process around it. Fix the process. Agentic workflows are a valuable productivity lever when properly managed.

**Do not assume fast review is always bad.** Some AI PRs are legitimately simple and low-risk (dependency updates, configuration changes). Fast review on those is fine. The problem is fast review on complex, high-risk AI PRs. Segment by risk and apply different standards accordingly.

---

### Pattern 5: The Healthy Team Fingerprint

**Signature:** All metrics in Good or Elite range simultaneously, with no persistent divergence between AI PR and unassisted PR behaviour.

---

This pattern entry has a different structure from the others. It is not about fixing a problem; it is about maintaining health.

---

#### What a Healthy Team Looks Like

The full metric picture and AI-specific indicators for this pattern are defined in Part 4 (Pattern 5: The Healthy Team Fingerprint). The summary: all core metrics in the Good or Elite range simultaneously, with no persistent divergence between AI PR and unassisted PR behaviour.

The qualitative picture: sprints close cleanly, review queues do not build up over the course of a week, incidents are infrequent and tractable, developers know what they are working on and why, and retrospectives produce incremental improvements rather than crisis responses. The team can predict its own output with reasonable confidence, and that prediction is roughly correct.

This state is not dramatic. It feels like nothing is happening — no fires, no escalations, no urgent interventions. The tendency is to focus on what is wrong elsewhere and not notice what is working here.

---

#### How to Maintain It

Healthy teams are fragile. Three things protect health:

##### 1. Document what is working

Write down the practices, norms, and tooling choices that contributed to the current state. Be specific:
- What does your PR review process look like? (Who reviews, how ownership is assigned, what the review standard is)
- How does sprint planning work? (Estimation approach, how unplanned work is handled, how scope is decomposed)
- What quality gates exist? (Which ones, when they are bypassed, how skips are tracked)
- How is AI tooling used? (Which workflows are agentic, which are assisted, how ownership is assigned to agentic PRs)

This is the institutional knowledge most likely to be lost when team composition changes. Document it while it is current.

##### 2. Raise the target

Once a team is consistently in the Good tier across most metrics, the question shifts from "how do we fix this" to "what does the next improvement look like?"

At this point, Elite thresholds become genuinely relevant targets rather than aspirational benchmarks. Pick 1–2 metrics where moving from Good to Elite would have meaningful business impact (typically Cycle Time, CFR, or Planning Accuracy), and run deliberate experiments to close the gap.

Do not try to reach Elite on all metrics simultaneously. That is a recipe for over-optimisation and burnout. Incremental improvement on high-impact metrics is more valuable than marginal gains everywhere.

##### 3. Protect the system from well-intentioned disruption

Healthy teams are often selected for additional scope, headcount growth, or responsibility expansion precisely because they are reliable. Leadership sees a team that delivers predictably and wants to give them more.

This is rational from a portfolio perspective, but it is high-risk from a system health perspective. Rapid headcount growth, significant scope expansion, or major tooling changes can destabilise a healthy system faster than the team can adapt.

Be deliberate about which changes you absorb and which you push back on. The question is not "can we handle this" (the answer is usually yes, in the short term) but "can we handle this without destabilising the system that makes us reliable" (the answer is often no, without careful sequencing and transition support).

**Specific risks to healthy teams:**

- **Doubling headcount in less than 6 months:** Onboarding load overwhelms existing team members, review quality drops (new team members reviewing each other's code without sufficient context), CFR rises. If headcount growth is necessary, stage it: add 2–3 people, stabilise for 8–12 weeks, then add the next cohort.
- **Adopting new AI workflows without updating gates:** Agentic workflows introduced into a stable system can shift the constraint from Creation to Handoff (Pattern 1: AI Flood) or degrade review quality (Pattern 4: Rubber Stamp Risk). Introduce agentic workflows incrementally, with explicit ownership and review standards in place before scaling.
- **Significant scope expansion without corresponding planning adjustment:** A team running at 85% Capacity Accuracy with a stable planning model can be destabilised by a 50% scope increase. The planning model that worked at the previous scale may not work at the new scale. Re-baseline velocity and capacity assumptions when scope changes significantly.

---

#### Monitoring: Staying Healthy

Even healthy teams need regular metric review. The question is not "what is broken" but "what is starting to drift."

**Recommended cadence:** Monthly review of core metrics (Cycle Time, CFR, Pickup Time, Planning/Capacity Accuracy) with team leads. Weekly review is overkill when the system is stable; quarterly is too infrequent to catch early drift.

**What to watch for (early warning signals):**

- Any single metric moving from Good to Fair tier for two consecutive months (early drift)
- PR Size creeping upward (leading indicator of future Pickup Time problems)
- Capacity Accuracy drifting outside 85–115% range (leading indicator of planning model degradation)
- CFR above 4% for two consecutive months (leading indicator of review quality erosion)

When you see early drift, address it before it becomes a pattern. The interventions are cheaper and faster when applied early.

---

#### What Not to Do

**Do not assume health is permanent.** Teams drift toward dysfunction by default, not toward health. Maintaining health requires ongoing attention, even when nothing appears to be wrong.

**Do not over-optimise.** A team in the Good tier across all metrics is already high-performing. Pushing every metric to Elite creates pressure that often backfires — CFR rises, team morale drops, key people leave. Optimise where it matters; accept "good enough" elsewhere.

**Do not ignore qualitative signals.** Metrics tell you what is happening; they do not tell you how the team feels about it. A team with Elite metrics and low morale is not healthy — it is burning out. Regular retrospectives, 1-on-1s, and qualitative check-ins are not optional even when the numbers look good.

---

## Part 6: AI Era Adjustments

### Why Trend Tracking Beats Fixed Recalibration

The most common question when introducing this framework to teams with significant AI adoption: "Should we recalibrate the benchmarks? Are the Elite/Good/Fair thresholds still valid for AI-heavy teams?"

The short answer: track your own trend against your own baseline, not against recalibrated industry benchmarks.

Here's why. The 2026 LinearB data shows massive variance in AI impact across teams. AI-Assisted PRs range from 157 lines (P75 for unassisted) to 408 lines (P75 for AI-assisted) — a 2.6x multiplier. Agentic AI PR Pickup Time shows a 5.3x multiplier over unassisted PRs. But these are aggregates across 4,813 teams with wildly different AI adoption levels, team maturity, tooling choices, and organisational constraints. A start-up running full agentic workflows on greenfield code will show different patterns than an enterprise team using AI-assisted development on a 15-year-old monolith.

Any fixed "AI-era benchmark" we could publish would be obsolete within months. The tooling landscape is moving too fast. LLM capabilities improve monthly. Team practices evolve as organisations learn what works. Adoption patterns shift as AI moves from experimentation to production use. A recalibrated benchmark table would be a snapshot of 2026 data applied to 2027 teams — systematically wrong in ways that are hard to predict.

The more honest and durable approach: establish your own baseline in the first 4–8 weeks after instrumenting your metrics, then track trend. The LinearB benchmarks remain useful as **calibration references** — they tell you whether you are in the right zone ("our Cycle Time is 50 hours; that puts us in the Good range; we are not in crisis"). But your trend tells you whether you are improving or degrading, and that is what drives decisions.

**In practice, this looks like:**

1. Instrument your metrics. Get 4–8 weeks of clean data.
2. Calculate your baseline: P75 values for each core metric, segmented by AI mode (unassisted, AI-assisted, agentic) where relevant.
3. Compare your baseline to the LinearB tiers. This tells you where you sit relative to industry norms — useful context, not a target.
4. Set your own improvement targets based on where constraints sit in your specific pipeline. If your Pickup Time is 12 hours and the constraint is clearly at Handoff, your target is not "reach Elite tier (<1 hour)"; it is "reduce Pickup Time by 30% in the next 8 weeks by implementing PR size gates and ownership assignment."
5. Track weekly or bi-weekly. The trend line tells you whether interventions are working. A team that moves from 12 hours to 8 hours over two months is improving, even if they are still in the Fair tier.

This approach also makes the framework more credible in leadership and interview contexts. Saying "I don't trust fixed AI benchmarks because the landscape moves too fast — I track internal trends against a known baseline and intervene when drift signals a problem" is a stronger position than presenting a table of numbers someone can challenge with "but what about teams using [different tooling / different model / different workflow]?"

The benchmarks in Part 2 remain exactly as published. Use them for calibration, not as rigid targets. Your trend is your signal.

---

### Quality Gate Configurations for AI-Heavy Teams

This section provides concrete gate configurations a leader can implement in the first weeks of a new role. These are not theoretical recommendations; they are process decisions that address the specific failure modes AI adoption introduces at each pipeline stage.

A reminder on gate governance from Part 1: gates are not mandatory stops. Skipping a gate is sometimes the right call. What matters is that skips are visible, tracked, and correlated with downstream outcomes (rework, CFR, incidents). The configurations below define what each gate checks; your team decides when to enforce strictly and when to allow bypass.

---

#### Requirements Stage Gates

**The failure mode this addresses:** AI tools can expand sparse requirements into detailed task lists, generate acceptance criteria from a one-line prompt, and produce implementation plans from incomplete specifications. This creates an illusion of clarity. The requirements *look* complete because they are well-formatted and detailed. But the underlying domain intent may be missing, edge cases unspecified, and out-of-scope behaviour undefined.

When Creation starts from AI-expanded requirements that were not validated by a human with domain knowledge, the result is code that implements something adjacent to what was needed — not wrong in an obvious way, but misaligned at a level that only becomes apparent in production or when the next feature depends on this one.

**What the gate checks:**

1. **Does this requirement specify what NOT to build?** Requirements that only define positive behaviour ("the system should do X") without constraints ("the system should NOT do Y under these conditions") are incomplete. AI tools are biased toward generation, not constraint. Explicitly documenting out-of-scope behaviour prevents scope creep during Creation.

2. **Is domain intent explicit?** AI-expanded requirements often specify *how* something should be implemented without capturing *why* it needs to exist or what problem it solves. The gate checks: can someone unfamiliar with this feature read the requirement and understand the user or business need it addresses?

3. **Are acceptance criteria testable?** "The feature should be fast" is not testable. "API response time under 200ms at P95 for requests under 1KB payload" is testable. AI-generated acceptance criteria tend toward vague descriptive language rather than quantified, verifiable conditions.

4. **Does the requirement have a named owner?** Even if an AI tool generated or expanded the requirement, a human must own it — someone accountable for clarifying ambiguity, making scope decisions, and validating that what gets built matches intent.

**Enforcement mechanism:** This is a lightweight checklist review, not a heavy approval process. Before any issue enters a sprint or gets picked up for Creation, a human (typically the product owner, team lead, or the developer assigned to implement) confirms the four criteria are met. Issues that do not pass can still be worked on if there is a documented reason (urgent hotfix, experimental spike), but the gate skip is tracked.

**What happens when this gate is skipped consistently:** Rework Rate rises (code built, then rewritten when requirements are clarified). Planning Accuracy degrades (issues take longer than estimated because scope was unclear). Feature Comprehension Score is low (the team built something but does not understand why it exists).

---

#### Creation Stage Gates

**The failure mode this addresses:** AI-assisted and agentic development compress Coding Time but do not inherently enforce decomposition discipline. A developer or agent can generate 600 lines of code implementing three features in one PR because the tooling makes it easy. The PR looks complete, but it is too large to review effectively, too complex to test thoroughly, and too risky to merge without introducing latent defects.

**What the gate checks:**

The Creation stage gate is primarily a **PR Size gate**, and the implementation variants were discussed in detail in Part 2 (PR Size metric entry) and Part 5 (Pattern 1: The AI Flood, Option 1). This section consolidates the recommendations:

**For AI-Assisted PRs:**

1. **Size threshold flagging:** PRs above a defined threshold (recommended starting point: 1.5x your Elite threshold, typically 150–200 lines) are flagged before entering review. Three enforcement options, in ascending order of friction:
   - **AI pre-review flagging (lowest friction):** An AI agent reviews the PR before human reviewers see it, flags scope issues, and requires the author to acknowledge before review starts. This is AI flagging AI — culturally easier to introduce than human-enforced gates.
   - **Soft gate (medium friction):** PRs above the threshold receive an automated comment. Authors must confirm they considered decomposition. Enforcement is social, not technical.
   - **Hard gate (high friction, high effectiveness):** Tooling-enforced block. PRs above the threshold cannot enter review without explicit override and documented rationale.

2. **Scope validation:** Did the AI generate functionality beyond what was asked for? This is common with agentic workflows — the agent interprets a task broadly and adds "helpful" features that were not specified. The gate checks whether the PR scope matches the linked issue or task description.

**For Agentic PRs specifically:**

3. **Ownership assignment:** Every agentic PR must have a named human owner assigned at creation time, not at review time. The mechanism depends on how the agentic workflow is triggered:
   - If a developer configured the agentic task → that developer is the default owner
   - If the pipeline runs on a schedule or external trigger → ownership is assigned round-robin, by domain expertise, or by team lead designation
   - The key: assignment is automated, not manual coordination work

4. **Basic correctness check:** Before an agentic PR enters the human review queue, an automated check runs for obvious issues: syntax errors, lint failures, broken imports, missing tests for new functionality. This is not a substitute for human review; it is a filter that prevents trivially broken PRs from consuming review capacity.

**What happens when this gate is skipped consistently:** PR Size ↑, Pickup Time ↑ (Pattern 1: The AI Flood). Review queues build. Reviewers start scanning rather than reading (Pattern 4: Rubber Stamp Risk). CFR rises weeks later as insufficiently reviewed code reaches production.

---

#### Handoff Stage Gates

**The failure mode this addresses:** AI-generated PRs — particularly agentic ones — arrive at review larger, with less context, and with no human advocate. Reviewers hesitate (long Pickup Time), then scan quickly when they do engage (short Review Time), and the code clears review without thorough evaluation. Quality problems surface in production rather than in review.

**What the gate checks:**

The Handoff stage gate is primarily about **review standards and ownership**, and the specific interventions were covered in Part 5 (Pattern 2: Velocity Illusion; Pattern 4: Rubber Stamp Risk). This section consolidates the recommendations:

1. **Human review required:** PRs above a defined risk threshold (size, complexity, or blast radius) must receive substantive human review before merge. This seems obvious, but in practice many teams allow automated checks to approve low-risk PRs (dependency updates, config changes), and the definition of "low-risk" can drift over time to include PRs that should have human review.

   Track **Human Review Rate** as a companion metric: the percentage of merged PRs that received at least one substantive human review comment. Segment by PR type (agentic, AI-assisted, unassisted). A declining Human Review Rate on AI PRs is a leading indicator of rubber-stamp behaviour.

2. **Explicit review standard for AI PRs:** Document what a thorough review of an AI-generated PR requires. This is a team norm, not a tool. At minimum:
   - Does the PR solve the stated problem (not something adjacent)?
   - Does the scope match what was asked for, or did the AI generate extra functionality?
   - Are there tests covering the key paths? (Not "are there tests" but "do the tests validate the intended behaviour?")
   - Are there obvious correctness issues (off-by-one errors, incorrect null handling, logic inversions, edge cases not handled)?

   This standard is documented, discussed in team meetings or retrospectives, and added to the team's review checklist. It is revisited quarterly as the team learns what actually matters.

3. **Ownership enforcement:** Agentic PRs without a named owner do not enter the review queue. This was covered in Creation stage gates (ownership assignment at PR creation), but enforcement happens here: if an agentic PR reaches Handoff without an owner assigned, it is automatically moved back to the backlog and tagged for ownership assignment. No drift, no queue buildup of orphaned PRs.

**What happens when this gate is skipped consistently:** Pattern 4 (Rubber Stamp Risk) becomes entrenched. Review Time drops on AI PRs while CFR rises. Human Review Rate declines. Reviewers lose confidence in their ability to evaluate AI code, and review becomes a formality rather than a quality checkpoint.

---

#### Release Stage Gates

**The failure mode this addresses:** When CFR rises — due to rubber-stamp reviews, inadequate testing, or scope creep — teams often do not notice until the incident rate becomes undeniable. By then, the production environment is unstable, on-call load is high, and the team is firefighting rather than delivering planned work. A release gate that monitors CFR trend and pauses further risk accumulation gives the team time to address review quality or test coverage before the problem compounds.

**What the gate checks:**

1. **CFR trending check (circuit breaker):** Before allowing new deployments or new agentic PR generation, check whether CFR has been above a defined threshold (recommended: >5%) for two consecutive weeks. If yes, pause new agentic workflows and flag all PRs for manual approval until CFR returns to acceptable range.

   This is not a fix; it is a circuit breaker. It stops the system from accumulating more risk while the team addresses the root cause (typically review quality erosion or test gaps). The threshold and duration are configurable — some teams may use >4% for one week; others may use >7% for three weeks. The key is that the check is automated and that it triggers a defined response, not an ad-hoc reaction.

2. **Deployment size check:** Large deployments (multiple PRs bundled together) carry more risk than small deployments. If Deploy Frequency is low (< 0.5 per service/week) and deployments are batched, track the number of PRs per deployment. When a deployment includes more than a defined threshold (recommended: 5–7 PRs), require additional sign-off or a more thorough pre-deployment checklist.

   This gate is most relevant for teams that batch releases due to governance constraints or long deployment windows. Teams with continuous deployment (Deploy Frequency > 1.0 per service/week) typically merge and deploy per PR, making this gate unnecessary.

**What happens when this gate is skipped consistently:** CFR climbs unchecked. Incidents become normalised. The team spends an increasing fraction of sprint capacity on reactive remediation (firefighting, hotfixes, post-incident reviews) rather than planned delivery. Capacity Accuracy degrades as unplanned work absorbs more capacity than the planning model accounts for (Pattern 3: The Planning Disconnect, interrupt-tax variant).

---

#### Production Stage: Monitoring and Attribution

This is not a gate in the traditional sense (production incidents happen after code is already deployed), but it is an essential configuration for AI-heavy teams: the ability to attribute production failures to specific PRs quickly and reliably.

**The failure mode this addresses:** Without reliable incident attribution, CFR is either not tracked at all (common) or undercounted (more common). Teams know incidents are happening, but they do not know which changes caused them. This makes it impossible to decompose CFR by change type (AI-assisted vs unassisted vs agentic), which in turn makes it impossible to target interventions effectively. A team cannot fix "AI PR review quality" if they do not know whether AI PRs are driving CFR or whether the problem is elsewhere.

**What to configure:**

1. **Incident-to-PR linking:** When an incident is raised, the incident tracking system should link it to the deployment that triggered it, and from there to the specific PR(s) included in that deployment. This requires:
   - Deployments tagged with a list of included PRs (most CI/CD platforms support this natively)
   - Incidents tagged with the deployment that was active when the incident occurred
   - A way to query "which PRs were in deployment X"

   If this data plumbing is not in place, CFR decomposition by change type is not feasible. This is foundational.

2. **Agentic AI for causal attribution:** Once incidents are linked to deployments, the next step is narrowing from "these 5 PRs were in the deployment" to "this specific PR most likely caused the incident." This is a tractable application of agentic AI, and the mechanism was discussed in Part 2 (CFR metric entry, "Agentic AI for incident attribution" subsection).

   In short: when an incident is raised, an AI agent receives the incident description and the diffs of the PRs in the triggering deployment. It performs causal attribution — identifying which change most plausibly caused the observed symptoms and explaining why. A more sophisticated variant: the agent first identifies the failing component from logs or traces, narrows the candidate PR list to changes touching that component, then produces a ranked hypothesis with supporting evidence.

   This is buildable with current models. The barrier is data plumbing (clean incident data linked to deployment events), not AI capability. Teams with strong incident management practices and deployment tagging are closest to this. Teams without those foundations need to solve the data problem first.

**What happens when this is not configured:** CFR is tracked as an aggregate number with no decomposition. Leaders cannot answer "is our CFR problem driven by AI PRs or by something else?" Interventions are broad (apply stricter review standards to all PRs) rather than targeted (apply stricter review standards to agentic PRs specifically). Effectiveness is lower, and cultural friction is higher.

---

### Summary: Gate Configuration Priorities

If you are implementing these gates in a new organisation or on a new team, introduce them in this order:

**Week 1: Requirements gate**
Lightweight checklist. Prevents the most expensive category of waste (building the wrong thing). Low friction, high ROI.

**Week 2–3: Creation gate (PR Size)**
Start with AI pre-review flagging (lowest friction). Measure gate fire rate. Adjust threshold if necessary. This addresses the most common AI-era bottleneck (Handoff capacity) before it becomes entrenched.

**Week 4–5: Handoff gate (ownership + review standard)**
Assign ownership to agentic PRs at creation time (process change, not tooling change). Document and socialise the AI PR review standard. Track Human Review Rate.

**Week 6+: Release gate (CFR circuit breaker)**
Introduce only if CFR is already elevated or trending upward. This is a defensive measure, not a routine gate. If CFR is stable and below 4%, defer this until needed.

**Production monitoring (ongoing):**
Incident-to-PR linking is foundational. If it is not in place, prioritise this over all other gates. Without it, you cannot measure CFR reliably, which means you cannot validate whether any of the other interventions are working.

---

### AI-Assisted Quality Gates

The quality gates described above focus on preventing common AI-era failure modes: inadequate requirements, oversized PRs, rubber-stamp reviews, and runaway CFR. Those gates rely primarily on process changes—human ownership, documented standards, size thresholds—with AI tooling playing a supporting role (automated flagging, pre-review checks).

This section addresses the complement: how AI tooling can actively improve process effectiveness by providing capabilities that were previously unavailable or prohibitively expensive. The AI-era opportunity is not just about managing AI-generated code; it is about using AI to enforce quality gates more effectively, route work more intelligently, and surface quality signals that human reviewers alone cannot catch at scale.

---

#### AI-Assisted Code Review

AI-assisted code review operates at three stages: before human review (pre-review analysis), during review (review assistance), and after review (post-review verification).

**1. Pre-Review Analysis**

Before a PR enters the human review queue, an AI agent performs automated analysis to surface issues a human reviewer would otherwise need to identify manually. This is distinct from static analysis tooling (linters, SAST scanners), which check for known patterns. AI pre-review evaluates context-specific issues: scope alignment, design coherence, and test adequacy.

**What pre-review analysis checks:**

- **Scope alignment:** Does the PR implement what was asked for in the linked requirement, or has the AI (or human) added unspecified functionality? This is particularly valuable for agentic PRs, where scope creep is common.
- **Complexity scoring:** Generate a complexity metric (1–10 scale) based on code changes, cyclomatic complexity, blast radius (how many modules are affected), and dependencies introduced. High-complexity PRs are flagged for prioritised review or assignment to senior reviewers.
- **Test coverage delta:** Does the PR include tests for new functionality? Are edge cases covered? This is not a pass/fail gate—it is a signal to reviewers about where to focus verification effort.
- **Obvious correctness issues:** Flag potential logic errors (off-by-one, null handling, inverted conditions) that are easy to miss in large AI-generated PRs.

**Trade-offs:**
- **Pros:** Reduces cognitive load on human reviewers, catches issues before human time is spent, generates data on common failure modes
- **Cons:** False positives reduce trust if not tuned; requires integration with code review tooling; does not replace human judgement

**Implementation:** Many code review platforms (GitHub, GitLab, Bitbucket) now support AI-assisted review integrations natively or via third-party tools. If building custom tooling, the AI agent should receive the PR diff, linked requirements, and test coverage data, then output a structured report (scope issues, complexity score, test gaps, potential bugs). This report is posted as a PR comment before human reviewers are notified.

**2. Review Assistance (During Human Review)**

AI review assistance provides contextual guidance to human reviewers while they are evaluating a PR. This is not automated approval—it is augmented decision-making.

**What review assistance provides:**

- **Suggested review focus areas:** Based on complexity and blast radius, the AI highlights which sections of the PR warrant closest scrutiny. Example: "The authentication flow changes in `auth.service.ts` have high blast radius—verify token expiry logic carefully."
- **Historical context:** Surface related PRs, previous bugs in modified files, or design decisions documented in ADRs or design docs. This is particularly valuable for reviewers unfamiliar with the affected codebase area.
- **Reviewer matching:** Route PRs to reviewers with relevant domain expertise based on file ownership, past contributions, or documented responsibility areas. This reduces Pickup Time (reviewers are more confident engaging with code in their domain) and improves review quality (domain experts catch issues generalists miss).

**Trade-offs:**
- **Pros:** Improves review thoroughness, accelerates onboarding for new reviewers, distributes review load more effectively
- **Cons:** Requires accurate file ownership data; AI suggestions may be ignored if reviewers lose trust; does not enforce accountability (reviewers can still rubber-stamp)

**Implementation:** This typically requires integration with both the code review platform and the organisation's knowledge base (ADRs, design docs, ownership files like CODEOWNERS). The AI agent should be invoked when a reviewer opens a PR, not before (to avoid processing PRs that may never be reviewed).

**3. Post-Review Verification**

After human review is complete but before merge, AI performs a final verification pass to check whether the review was thorough.

**What post-review verification checks:**

- **Review coverage:** Did human review comments address the high-complexity sections flagged in pre-review? If pre-review identified three high-risk areas and human comments addressed only one, the verification flags this as incomplete review.
- **Comment-to-change ratio:** PRs with substantial changes but minimal review comments may indicate light review. This is a heuristic, not a rule—some PRs are straightforward—but it surfaces potential rubber-stamp cases for team leads to spot-check.
- **Comprehension verification (optional):** For teams using PR Comprehension Check (see Part 2, PR Comprehension Check section), post-review verification confirms that both author and reviewers passed the comprehension threshold before merge is allowed.

**Trade-offs:**
- **Pros:** Catches rubber-stamp reviews before they reach production, generates data on review quality trends, reinforces accountability
- **Cons:** May slow merge process if verification identifies gaps requiring re-review; can feel punitive if framed poorly

**Implementation:** This is typically a pre-merge gate in the CI/CD pipeline. The AI agent receives the PR diff, the pre-review report, and all review comments, then produces a pass/partial/fail assessment. "Fail" blocks merge and requires additional review; "partial" logs a warning but allows merge; "pass" proceeds normally.

---

#### PR Routing Automation

PR routing automates the decision of which PRs require human review and which can proceed with lighter verification. This directly addresses the Handoff constraint by reserving human review capacity for high-risk changes.

**Routing categories:**

**1. Automatic approval for low-risk changes**

Certain PR types carry minimal risk and consume disproportionate review time:
- Documentation-only changes (README updates, comment fixes, ADR additions)
- Configuration changes with no code impact (dependency version bumps in lock files, CI/CD config for non-production environments)
- Automated dependency updates from trusted sources (Dependabot, Renovate), provided automated tests pass

**Mechanism:** PRs matching predefined patterns (file paths, change types, PR labels) proceed directly to merge if automated checks pass (tests, lint, build). No human review required. Gate skip is logged for audit.

**Risk mitigation:** Automatic approval applies only to changes below a defined risk threshold. Any dependency update that modifies production code paths, any config change affecting production environments, or any "docs-only" PR that also touches code should require human review.

**2. AI agent approval for specific change types**

For changes that are repetitive and verifiable but not trivial enough for full automation (e.g., database migration scripts, API schema updates, translation file additions), an AI agent can perform specialised review and approve if the change meets defined criteria.

**Example use case:** Database migrations. The AI agent checks: Does the migration include a rollback script? Does it avoid destructive operations on production tables without backup verification? Are index changes compatible with current query patterns? If all checks pass, the AI approves. If any fail, the PR is routed to a human DBA for review.

**Mechanism:** AI agents are configured per change type with domain-specific verification logic. They run after automated tests pass and before human review. If the agent approves, human review is optional (but can still be requested). If the agent flags issues, human review is required.

**Risk mitigation:** AI agent approval is an experimental practice as of 2026. It should be introduced cautiously, with high initial human review rates to validate agent accuracy, and reserved for well-defined change types with clear verification criteria.

**3. Human review routing based on risk and complexity**

PRs that do not qualify for automatic or AI-agent approval are routed to human reviewers. The routing logic prioritises:
- **Complexity-based assignment:** High-complexity PRs (complexity score > 7/10) routed to senior reviewers or domain experts
- **Blast radius-based assignment:** PRs affecting critical systems (authentication, payments, core APIs) routed to reviewers with relevant domain expertise
- **Agentic PR ownership enforcement:** PRs generated by agentic workflows must have a named human owner assigned at creation time (see Part 5, Pattern 1, Option 3). That owner is automatically added as a required reviewer.

**Mechanism:** Routing rules are configured in the code review platform or CI/CD pipeline. The AI pre-review analysis provides the inputs (complexity score, blast radius, change type); the routing engine assigns reviewers based on those inputs and predefined rules (expertise mappings, reviewer capacity limits, round-robin for balance).

**Expected impact:** Pickup Time decreases (reviewers are assigned explicitly rather than self-selecting), Review Time may increase on complex PRs (appropriate—they need thorough review), CFR decreases (high-risk changes get expert review).

---

#### PR Complexity Scoring

Complexity scoring generates a standardised metric (1–10 scale) for each PR, enabling prioritised review allocation and informed risk assessment.

**Inputs to complexity scoring:**

- **Code changes:** Lines added/removed, files modified, cyclomatic complexity delta
- **SAST results:** Number and severity of static analysis findings
- **Test coverage delta:** Percentage of new code covered by tests
- **Blast radius:** How many modules, services, or subsystems are affected by the change
- **Dependency changes:** New dependencies introduced, transitive dependency count
- **Historical data:** Defect rate in modified files (files with high historical CFR contribution score higher)

**Scoring logic:**

The AI agent processes these inputs and outputs a single complexity score. A score of 1–3 indicates low complexity (routine changes, narrow scope, well-tested). A score of 4–7 indicates moderate complexity (requires careful review, some risk). A score of 8–10 indicates high complexity (architectural changes, broad scope, significant risk—should receive senior review).

**Use cases:**

- **Reviewer assignment:** Route high-complexity PRs to senior reviewers or domain experts
- **Review time allocation:** Set expectations that high-complexity PRs will take longer to review (reducing pressure for fast approval)
- **Quality gate thresholds:** Require stricter review standards (e.g., two approvals instead of one) for PRs above a complexity threshold
- **Trend analysis:** Track whether AI-assisted PRs have higher average complexity than unassisted PRs, and whether complexity correlates with CFR

**Trade-offs:**
- **Pros:** Provides objective risk signal, prioritises reviewer attention, generates data for process improvement
- **Cons:** Requires tuning to avoid false positives, may be gamed if developers split PRs artificially to reduce scores

**Implementation:** Complexity scoring typically runs as part of pre-review analysis (see AI-Assisted Code Review above). The score is posted as a PR label or comment and used by routing logic.

---

#### Review Quality Metrics

AI-assisted review quality metrics assess whether human review was thorough, independent of whether the code was correct. This addresses the Rubber Stamp Risk pattern directly.

**What review quality metrics track:**

**1. Review coverage analysis**

For each PR, the AI agent maps human review comments to code changes. Did reviewers comment on high-complexity sections flagged in pre-review? Did they address potential issues identified by SAST? If a PR has 200 lines of changes but all review comments address only a 10-line section, coverage is low.

**Metric:** Percentage of high-risk sections that received human review attention. Benchmark: >80% coverage on complex PRs.

**2. Comment depth assessment**

Review comments vary in depth. "LGTM" (looks good to me) is not equivalent to "Verified the token expiry logic handles edge case where refresh window overlaps with token invalidation—tested locally with concurrent requests, works correctly." The AI agent classifies comments by depth:
- **Surface-level:** Approval without specific observations ("LGTM", "Approved")
- **Clarifying questions:** Asks for context but does not evaluate correctness ("Why did you choose this approach?")
- **Substantive review:** Identifies specific issues, verifies behaviour, or confirms design decisions ("This handles the null case correctly", "Potential edge case: what happens if X?")

**Metric:** Percentage of PRs with at least one substantive review comment per 100 lines of changes. Benchmark: >50% for AI-assisted PRs, >70% for agentic PRs.

**3. Reviewer engagement time**

Review Time (measured from PR pickup to approval) correlates with thoroughness, but not perfectly. A 500-line AI-generated PR reviewed in 5 minutes is more likely to be rubber-stamped than one reviewed over 45 minutes.

**Metric:** Median review time per 100 lines of code, segmented by PR type (AI-assisted, agentic, unassisted). Flag PRs where review time is significantly below the team median for equivalent PR sizes.

**4. Comprehension verification (optional)**

For teams using PR Comprehension Check (see Part 2, PR Comprehension Check section), track the comprehension pass rate for authors and reviewers. A declining pass rate signals that PRs are being authored or reviewed by people who do not fully understand the changes.

**Metric:** Percentage of PRs where both author and reviewers achieve ≥70% comprehension score. Benchmark: >85% pass rate in steady state.

---

**AI-era implementation guidance:**

The practices above are not theoretical. As of 2026, multiple engineering platforms (LinearB, GitHub Copilot for Pull Requests, GitLab Duo, and others) offer some or all of these capabilities natively or via integrations. The barrier to adoption is typically not AI capability—it is organisational readiness:

- **Data infrastructure:** Complexity scoring and review quality metrics require clean incident-to-PR linking, accurate file ownership data, and historical defect attribution. If that data plumbing is not in place, start there.
- **Cultural framing:** AI-assisted review quality metrics can feel like surveillance if introduced poorly. Frame them as system health signals (are we reviewing thoroughly as a team?) not individual performance scores (is this reviewer doing their job?). Use aggregates and trends, not individual scorecards.
- **Gradual rollout:** Start with pre-review analysis and routing automation (low friction, high value). Add post-review verification and quality metrics once the team is comfortable with AI tooling in the review process.

**When to prioritise AI-assisted quality gates over adding human reviewers:**

If you are facing Pattern 1 (The AI Flood) and considering adding reviewer capacity (see Part 5, Pattern 1, Option 2), evaluate AI-assisted options first:
- Can PR routing automation exempt low-risk changes from human review, freeing capacity for complex PRs?
- Can complexity scoring prioritise which PRs get senior review, improving review efficiency without adding headcount?
- Can pre-review analysis catch trivial issues (missing tests, scope misalignment) before human time is spent?

Adding human reviewers is expensive, slow to implement (hiring takes months), and does not address root cause (PRs are too large, review standards are unclear). AI-assisted quality gates address root cause: they make review more efficient, higher quality, and scalable. Reserve human reviewer scaling as a last resort, not a first response.

---

---

## Appendix

### References and Further Reading

**Primary Data Sources**

- **LinearB 2026 Software Engineering Benchmarks Report** — Industry benchmarks for DORA metrics, AI-era delivery patterns, and planning metrics. All benchmark thresholds (Elite, Good, Fair, Needs Focus) in this framework are derived from this report unless otherwise specified.

- **DORA State of DevOps Report** — Multi-year research programme establishing the correlation between delivery performance (measured by Lead Time, Deploy Frequency, MTTR, and Change Failure Rate) and organisational outcomes. The foundation for modern engineering productivity measurement.
  Available: <https://dora.dev>

**Framework Concepts**

- **Feature Comprehension Score: Measuring Understanding** (Medium, 2024) — The original article introducing Feature Comprehension Score as a metric for theory-building quality in engineering teams. Explains the mechanism, scoring rubric, and why comprehension matters as a leading indicator of system reliability.
  Available: <https://medium.com/gitconnected/we-can-measure-how-fast-we-ship-can-we-measure-how-well-we-understand-what-we-built-a5ad2749c8fa>

- **Peter Naur: "Programming as Theory Building"** (1985) — The foundational paper establishing that software development is fundamentally about building a mental model (theory) of how a system works, not just producing code. Naur's work underpins the Feature Comprehension Score concept and the framework's emphasis on understanding alongside velocity.
  Available in: *Naur, P. (1985). Programming as theory building. Microprocessing and Microprogramming, 15(5), 253-261.*

**AI-Era Context and Trends**

- **2026 Agentic Coding Trends Report** (Anthropic) — Industry report identifying eight trends in AI-assisted software development. Notable for distinguishing between optimistic productivity narratives ("tasks in minutes") and grounded research showing developers use AI in 60% of work but can "fully delegate" only 0–20% of tasks. Referenced in Part 3 ("AI Productivity: Hype vs Reality") as evidence for the collaborative nature of AI-assisted development.
  Note: Report contains both cherry-picked success examples and rigorous internal research; read critically.

**Related Concepts**

- **Theory of Constraints** (Eliyahu Goldratt) — Not directly cited in this framework but conceptually foundational. The pipeline model in Part 1 treats engineering delivery as a constraint-based system: improvements that don't address the current bottleneck produce minimal throughput gains. Understanding constraints is essential for interpreting metric patterns correctly.
