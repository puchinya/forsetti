# Forsetti — initial architecture v0.2
Status: planning baseline; individual implementation contracts must pin exact APIs and versions.

## Boundaries
Rust Cargo workspace; initial crates app (composition), ui (elwindui only), core (domain/application ports), storage (SQLite), git (local git), github (gh), agent (provider-neutral events/capabilities), agent-codex (App Server), terminal (PTY). Add editor/workflow/ACP/remote crates only with their Issues; avoid empty speculative crates. Dependency direction: UI → application/core; adapters implement core ports; app wires them; core never depends on elwindui or provider SDK. Background I/O and subprocesses emit typed events to UI thread; no blocking UI calls.
 
## Authority and identity
GitHub is authoritative for Issue/PR, git for working trees and commits, provider for session/run state, Forsetti SQLite for durable local mappings and user preferences. Project identity = canonical GitHub host/repo identity plus local checkout ID; Issue identity = host/repository ID/number, not title. Workspace IDs, session IDs and document IDs stable and distinct. Branch names generated safely, existing branch reuse explicit; validate canonical paths and repo association before destructive commands. One active writer agent per worktree; different Issues parallel; reviewer read-only, pinned commit or isolated checkout. UI closing/float/reparent is not a lifecycle command.
 
## GitHub/Git
GitHubService uses gh structured JSON or gh api initially; local GitService uses git with argument arrays (no shell interpolation). Query and mutate separately; distinguish auth/network/rate limit/conflict; refresh after mutation; never mark a failed command successful. Credentials owned by gh/provider. GitHub operations are explicit user/authorized workflow actions. Cache read data with stale marker, not authoritative offline mutations. PR uses Closes #N only when delivering that Issue; no auto-merge.
 
## Docking
Use elwindui-docking explicitly (not facade re-export), one DockingControl, DockSplitPanel/DockGroup/DockItem, model bound TwoWay. Stable DockItemId for tools and documents; authored dynamic registration is the source of items, model is layout authority. Persist DockLayoutSnapshot V2 plus open document descriptors, restore descriptors/registrations before layout; invalid snapshot → safe authored default with diagnostic; no duplicate page ownership, no custom floating windows or tab system. Menu/toolbar/status outside DockingControl. App-level ViewModel owns execution services separately from view lifetime. References: elwindui docs/specs/docking_spec.md, crates/elwindui-docking/src/lib.rs, examples/docking-demo, #220/#226/#279/#280. Validate real AppKit and WinUI3 behavior, including dynamic document churn.
 
## Agents
Codex adapter negotiates supported protocol/version and capabilities; provider-specific payload remains inside adapter; typed events include session/run IDs, sequence and correlation, approval ID, status and diagnostics. Persist events before presenting durable state; deduplicate on replay where IDs permit. Unknown/disconnected is not success. Explicit interrupt versus close-view distinction. No automatic replay of mutating commands after reconnect. Credentials never stored in SQLite. Provider login and subscription eligibility must be verified against supported version and official terms.
 
## Persistence and lifecycle
SQLite schema version/migrations, transactional local mappings/events; bounded UI queues and visible log buffers, durable history retention configurable. Startup: migrate, load mappings, revalidate worktrees, register documents, restore layout, reconcile provider state. Exit with active processes: explicitly choose supported detach or stop/wait; no silent kill or claim of persistent background execution. Failures surface actionable diagnostics. Test migration, crash recovery, cancellation, duplicate events, stale approvals and resource cleanup.
 
## Workflow (v0.2)
Free and structured modes; configurable stage roles; explicit transition guards; independent review in fresh context with immutable artifact/commit reference; user approval binds identity and revision. Delivery must validate current revision. P-ASES adapter delegates phase/approval state to P-ASES and uses supported integration only. No fabricated approval. Do not implement P-ASES internals.
 
## Verification
Unit tests on ports/domain and adapters with fixtures; integration tests using disposable Git repositories and simulated agent/GitHub transport; live E2E on both native platforms separately. Pin elwindui to tested revision and verify upstream license and compatibility before packaging. Record blockers; no unverified platform claims.
