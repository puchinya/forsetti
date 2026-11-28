# Development status (2026-11-28)
Planning baseline registered. No Rust implementation, builds, or native runtime verification yet. Public repository with existing MIT license.

| Release | Issue | Scope | State |
|---|---|---|---|
| v0.1 | [#1](https://github.com/puchinya/forsetti/issues/1) | Foundation | Planned |
| v0.1 | [#2](https://github.com/puchinya/forsetti/issues/2) | Docking shell | Planned |
| v0.1 | [#3](https://github.com/puchinya/forsetti/issues/3) | GitHub Issue integration | Planned |
| v0.1 | [#4](https://github.com/puchinya/forsetti/issues/4) | Git worktrees | Planned |
| v0.1 | [#5](https://github.com/puchinya/forsetti/issues/5) | Codex runtime | Planned |
| v0.1 | [#6](https://github.com/puchinya/forsetti/issues/6) | AI conversation | Planned |
| v0.1 | [#7](https://github.com/puchinya/forsetti/issues/7) | PTY terminal | Planned |
| v0.1 | [#8](https://github.com/puchinya/forsetti/issues/8) | Editor and Markdown | Planned |
| v0.1 | [#9](https://github.com/puchinya/forsetti/issues/9) | Git diff | Planned |
| v0.1 | [#10](https://github.com/puchinya/forsetti/issues/10) | PR and CI | Planned |
| v0.1 | [#11](https://github.com/puchinya/forsetti/issues/11) | Persistence | Planned |
| v0.1 | [#12](https://github.com/puchinya/forsetti/issues/12) | Native E2E and performance | Planned |
| v0.2 | [#13](https://github.com/puchinya/forsetti/issues/13) | Workflow and review | Planned |
| v0.2 | [#14](https://github.com/puchinya/forsetti/issues/14) | P-ASES | Planned |
| v0.2 | [#15](https://github.com/puchinya/forsetti/issues/15) | ACP / providers | Planned |
| v0.2 | [#16](https://github.com/puchinya/forsetti/issues/16) | LSP | Planned |
| v0.3 | [#17](https://github.com/puchinya/forsetti/issues/17) | Remote | Planned |

Critical path: #1 → #3 → #4 → #5 → #6; #2 may proceed alongside #3 after #1. #7–#9 can proceed once their stated dependencies are met; #10 follows #9. #11 defines shared persistence interfaces early with prerequisite work; integration follows its listed dependencies. #12 integrates all v0.1 functionality. Issue numbers encode scope, not a mandatory total ordering.

Open decisions: pinned elwindui and Codex protocol versions, platform baseline, benchmark hardware, packaging/signing, other provider auth and P-ASES supported integration. Resolve per Issue; no performance or support claims yet.
