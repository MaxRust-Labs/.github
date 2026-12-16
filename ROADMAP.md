[English](ROADMAP.md) · [Русский](ROADMAP.ru.md) · [All roadmaps](https://github.com/MaxRust-Labs/.github/blob/main/ROADMAP.md) · [Milestone 0.2.0](https://github.com/MaxRust-Labs/.github/milestone/1)

# MaxRust Labs · 0.2.0

Seven independent plans, 54 issues and a shared 0.2.0 target.

MaxRust and MaxWeb are independent Rust libraries. MaxCLI and MaxGram use Mobile directly. MaxServer will bring the two protocols together behind one HTTP API for six language SDKs.

## Project plans

| Project | Deliverable | Planned versions | Issues |
|---|---|---|---|
| [max-rust](https://github.com/MaxRust-Labs/max-rust/blob/main/ROADMAP.md) | Mobile Rust SDK | 0.1.2 – 0.1.9 → 0.2.0 | [9](https://github.com/MaxRust-Labs/max-rust/milestone/1) |
| [max-cli](https://github.com/MaxRust-Labs/max-cli/blob/main/ROADMAP.md) | Ratatui terminal client | 0.1.0 – 0.1.6 → 0.2.0 | [8](https://github.com/MaxRust-Labs/max-cli/milestone/1) |
| [max-android](https://github.com/MaxRust-Labs/max-android/blob/main/ROADMAP.md) | MaxGram and UniFFI bridge | 0.1.1 – 0.1.7 → 0.2.0 | [8](https://github.com/MaxRust-Labs/max-android/milestone/1) |
| [max-web](https://github.com/MaxRust-Labs/max-web/blob/main/ROADMAP.md) | Independent Web MAX library | 0.1.0 – 0.1.6 → 0.2.0 | [8](https://github.com/MaxRust-Labs/max-web/milestone/1) |
| [max-server](https://github.com/MaxRust-Labs/max-server/blob/main/ROADMAP.md) | Mobile and Web adapters, REST API | 0.1.0 – 0.1.8 → 0.2.0 | [10](https://github.com/MaxRust-Labs/max-server/milestone/1) |
| [max-sdks](https://github.com/MaxRust-Labs/max-sdks/blob/main/ROADMAP.md) | Tooling for six HTTP clients | 0.1.0 – 0.1.4 → 0.2.0 | [6](https://github.com/MaxRust-Labs/max-sdks/milestone/1) |
| [.github](https://github.com/MaxRust-Labs/.github/blob/main/ROADMAP.md) | Coordination and MAX Watch | 0.1.0 – 0.1.3 → 0.2.0 | [5](https://github.com/MaxRust-Labs/.github/milestone/1) |

Each row links to its GitHub issue. Versions are targets, not published tags.

| Version | Work | Acceptance criteria |
|---|---|---|
| [0.1.0](https://github.com/MaxRust-Labs/.github/issues/1) | Refresh the profile, add MaxCLI and index all seven plans | Both languages link cards, roadmaps, issues and milestones |
| [0.1.1](https://github.com/MaxRust-Labs/.github/issues/2) | Track components, upstream clients, API and storage versions in a registry | Markdown matches the registry. Record date, scenarios and result for each check |
| [0.1.2](https://github.com/MaxRust-Labs/.github/issues/3) | Check public Mobile and Web revisions daily, run offline tests and allow manual dispatch | New revisions create one issue each. Distinguish unavailable sources. Only use accounts in manual checks |
| [0.1.3](https://github.com/MaxRust-Labs/.github/issues/4) | Summarize versions, compatibility issues and milestone progress | Compare the overview with GitHub for all seven projects, including untagged repositories |
| [0.2.0](https://github.com/MaxRust-Labs/.github/issues/5) | Verify readiness for the 0.3 cycle | All six product milestones are closed, no blocking P0 or P1 regressions remain and RU and EN links work |

## When MAX changes

Plan daily checks of public Mobile and Web versions and offline tests via [MAX Watch](https://github.com/MaxRust-Labs/.github/issues/3). Server changes can be silent. Verify live behavior manually before releases and after incident reports. Keep account data out of CI.

Add a regression test for each confirmed break. A critical fix takes the next free patch number on the affected project. Shift planned numbers in both roadmaps and issues, and port the fix to main. Never reuse tags.

P0 blocks access or risks data loss. Pause affected work and ship a fix. P1 breaks a core flow and blocks the next release. Schedule P2 for secondary regressions and P3 for optional additions.
