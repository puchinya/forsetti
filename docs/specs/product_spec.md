# Forsetti — Product requirements v0.2
Status: initial planning baseline (2026-11-28); implementation not started.

## Purpose
AI-native local-first desktop IDE: GitHub Issue → specification/design → agent implementation → verification → independent review → human decision → PR. Rust and elwindui, macOS/AppKit and Windows/WinUI3. GitHub Issue is the authoritative task record; local application data augments it, never replaces it.

## Requirements
- FR-01 Register multiple local Git repositories; link canonical GitHub host/owner/repository and select active repository/Issue. GitHub login, list/search/read/create/edit Issues, comments, labels, milestones; show errors and stale data explicitly. No duplicated local Issue lifecycle.
- FR-02 Start development from Issue using an explicitly selected base and dedicated Git branch/worktree. Reopen existing mapping idempotently; never overwrite dirty worktrees or delete unmerged changes. Support multiple concurrent Issues.
- FR-03 Codex App Server integration: start/resume sessions, streamed structured events, prompts, interrupt, approval request/response, model/effort capabilities, connection state. Use provider-supported authentication only; no credential extraction or terminal-output parsing for Codex.
- FR-04 Dockable IDE: one DockingControl per main shell; movable tools and documents, floating windows, auto-hide, splitters, layout persistence, reset. Closing a view never terminates agent execution. Stable document identity.
- FR-05 AI conversation with Markdown/code blocks, incremental output, cancellation, searchable history and virtualized rendering. Issue detail, file explorer, basic text editor, Markdown preview and external editor integration.
- FR-06 Git status, staged/unstaged and base/HEAD diff, commit/push, PR creation/inspection, reviews and CI status/logs. Explicitly confirm destructive/publishing operations where applicable; never auto-merge by default. Show PR linkage.
- FR-07 PTY terminal with interactive input, resize and process status; bounded visible log buffers, independent of dock view lifetime.
- FR-08 Persist project/worktree/session associations and layout; restore after restart, reconcile authoritative external state, mark unknown rather than inventing execution status. Explicit handling of interrupted runs.
- FR-09 Workflow mode: configurable Requirements, Design, Implementation, Verification, Independent Review, User Review, Delivery; Free mode available. Independent review uses new context; review/approval binds exact revision and relevant artifacts. Changes invalidate affected evidence. No implicit approval.
- FR-10 P-ASES via explicit external integration boundary; it retains authority over its own state and approvals, no emulation or bypass.
- FR-11 Additional agent providers through capability-aware adapters (ACP, Claude where officially authorized). No claim of universal subscription authentication.
- FR-12 Remote execution through authenticated host boundary; reconnect and distinguish local/remote state. Later release.
- FR-13 Security: worktrees are not sandboxes; use provider sandbox and approval policy. Treat Issue text, file contents and tool output as untrusted. Do not expose secrets in logs; OS credential storage or provider-managed credentials. Explicit confirmation for irreversible operations, no automatic trust of GitHub commenters.
- FR-14 Accessible keyboard navigation, focus, light/dark theme, DPI and platform-native behavior. UI thread never blocks on I/O.
- FR-15 Performance targets (unverified): cold start <=2 s to usable shell, <=150 MiB idle app RSS excluding child processes, 60 FPS scrolling on reference hardware, virtualized 100k log rows. Document hardware, build, measurement method and results before claiming attainment.

## Release scope
v0.1 Core: FR-01–08, FR-13–15 baseline, Codex only, local desktop. Deliver end-to-end Issue to PR. v0.2 Workflow: FR-09–11, LSP optional separately scoped. v0.3 Remote: FR-12.
Non-goals: own foundation model, VS Code extension compatibility, proprietary cloud, custom docking engine, automatic PR merge, unrestricted shell bypass.
Open product decisions: distribution/signing, precise platform baseline and benchmark hardware, supported provider versions. MIT license already present.
