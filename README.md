<p align="center"><img src="images/hero.svg" alt="brocket" width="720"></p>

# brocket: samples

<p align="center"><b>The brocket samples lane: 4 of 30 Harbor task bundles.</b></p>

<p align="center"><a href="#task-overview"><img src="https://img.shields.io/badge/bundles-4_of_30-845EF7" alt="bundles: 4 of 30"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/sealed-0-845EF7" alt="sealed: 0"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/measured-0_of_4-845EF7" alt="measured: 0 of 4"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/grandfathered--advisory-4-845EF7" alt="grandfathered-advisory: 4"></a></p>

<p align="center"><sub><a href="#research-paper">Research paper</a> | <a href="#research-problem-statement">Research problem statement</a> | <a href="#research-experimentation-design">Research experimentation design</a> | <a href="#task-overview">Task overview</a> | <a href="#harbor-format-walkthrough">Harbor format walkthrough</a> | <a href="#contact">Contact</a></sub></p>

## Research paper

_Not yet written._

## Research problem statement

_Not yet written._

## Research experimentation design

_Not yet written._

## Task overview

The public sample of this corpus: at most 30 Harbor task bundles, anchors first, then in seal order.

Each bundle is one Harbor task in a directory named by its content-derived uuid5, so the name doubles as an integrity check. This page is rendered from the resident bundles on every reconcile; a value a bundle does not carry reads `absent`, and the page never fills one in.

| Property | Value |
| --- | --- |
| Bundles | 4 of 30 |
| Sealed | 0 of 4 |
| Registrations | unregistered (4) |
| Audit verdicts | none (4) |
| Harbor schema | 1.4 (4) |

Pass rates are measured by the trials recorded in each bundle, not by a signed pilot, and no tier is claimed.

| Bundle | Model | Trials | Successes | pass@1 | pass@5 |
| --- | --- | --- | --- | --- | --- |
| 8fc1b9be-68ab-5f53-b369-3fb4bc621933 | not yet measured | - | - | - | - |
| ab699c94-d025-5fd3-82a7-09d56645af1b | not yet measured | - | - | - | - |
| b576fd7b-9174-5276-bd2e-a5e207030d97 | not yet measured | - | - | - | - |
| d49e93a6-c4d2-5013-ab29-99fbe0cc3089 | not yet measured | - | - | - | - |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#131a33","primaryTextColor":"#e8ecff","primaryBorderColor":"#845EF7","lineColor":"#22d3ee","fontFamily":"monospace"}}}%%
xychart-beta
    x-axis ["compiler", "differential-testing", "fuzzing", "rust", "rustc", "typescript", "bounds-check-elimination", "dataflow-analysis", "mir", "optimizer"]
    y-axis 0 --> 3
    bar [3, 3, 2, 2, 2, 2, 1, 1, 1, 1]
```

The verdict is the audit outcome recorded at the sealed digest, and `none` means no verdict has landed for that digest yet. Only an authoring run removes a bundle from this lane, so removal waits for the next one.

| uuid | Verdict | Sealed digest | Stream |
| --- | --- | --- | --- |
| 8fc1b9be-68ab-5f53-b369-3fb4bc621933 | none | absent | none |
| ab699c94-d025-5fd3-82a7-09d56645af1b | none | absent | none |
| b576fd7b-9174-5276-bd2e-a5e207030d97 | none | absent | none |
| d49e93a6-c4d2-5013-ab29-99fbe0cc3089 | none | absent | none |

| Keyword | Bundles |
| --- | --- |
| compiler | 3 |
| differential-testing | 3 |
| fuzzing | 2 |
| rust | 2 |
| rustc | 2 |
| typescript | 2 |
| bounds-check-elimination | 1 |
| dataflow-analysis | 1 |
| mir | 1 |
| optimizer | 1 |
| semantics-preserving-transform | 1 |
| systems-and-se | 1 |
| trait-solver | 1 |
| type-checker | 1 |
| type-checking | 1 |
| typescript-go | 1 |

| Bundle | Task | Keywords | Registration | Sealed at |
| --- | --- | --- | --- | --- |
| [`8fc1b9be-68ab-5f53-b369-3fb4bc621933`](8fc1b9be-68ab-5f53-b369-3fb4bc621933/) | `ethara/8fc1b9be-68ab-5f53-b369-3fb4bc621933` | bounds-check-elimination, compiler, dataflow-analysis, mir, optimizer, rust, rustc, semantics-preserving-transform, systems-and-se | unregistered | unsealed |
| [`ab699c94-d025-5fd3-82a7-09d56645af1b`](ab699c94-d025-5fd3-82a7-09d56645af1b/) | `ethara/ab699c94-d025-5fd3-82a7-09d56645af1b` | compiler, differential-testing, fuzzing, rust, rustc, trait-solver | unregistered | unsealed |
| [`b576fd7b-9174-5276-bd2e-a5e207030d97`](b576fd7b-9174-5276-bd2e-a5e207030d97/) | `ethara/b576fd7b-9174-5276-bd2e-a5e207030d97` | compiler, differential-testing, type-checking, typescript | unregistered | unsealed |
| [`d49e93a6-c4d2-5013-ab29-99fbe0cc3089`](d49e93a6-c4d2-5013-ab29-99fbe0cc3089/) | `ethara/d49e93a6-c4d2-5013-ab29-99fbe0cc3089` | differential-testing, fuzzing, type-checker, typescript, typescript-go | unregistered | unsealed |

## Harbor format walkthrough

| Entry | Role |
| --- | --- |
| `task.toml` | runner manifest |
| `instruction.md` | objective the agent reads |
| `environment/` | agent sandbox image |
| `tests/` | verifier, hidden from the agent |
| `solution/` | private oracle |
| `README.md` | - |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#131a33","primaryTextColor":"#e8ecff","primaryBorderColor":"#845EF7","lineColor":"#22d3ee","fontFamily":"monospace"}}}%%
flowchart LR
    bundle["&lt;uuid&gt;/"]
    bundle --> n0["task.toml<br/>runner manifest"]
    bundle --> n1["instruction.md<br/>objective the agent reads"]
    bundle --> n2["environment/<br/>agent sandbox image"]
    bundle --> n3["tests/<br/>verifier, hidden from the agent"]
    bundle --> n4["solution/<br/>private oracle"]
    bundle --> n5["README.md"]
```

1. `task.toml` declares the schema, the metadata, the agent, and the environment.
2. `instruction.md` is what the agent reads.
3. `environment/` builds the sandbox the agent works in.
4. `tests/` grades the result.
5. `solution/` is the private oracle.
6. Run one bundle with Harbor against its directory: `harbor run -p <bundle> -a <agent> -e docker`.

Each bundle directory is a complete Harbor task: `task.toml` is the runner manifest, `instruction.md` the objective, `environment/` the sandbox image, and `tests/` the verifier. Point a Harbor runner at one bundle directory to reproduce it; `solution/` stays private.

## Contact

[research@ethara.ai](mailto:research@ethara.ai)

Copyright (c) 2026 Green Rider Technology LLP (Ethara AI). All rights reserved.
