# Cross-Project Decisions

Record decisions here only when they define a contract or dependency between `mini-compiler` and `MiniFramework`.

## ADR-001: Independent Repositories with a Dedicated Management Repository

**Status:** Accepted on 2026-08-05

`mini-compiler` and `MiniFramework` remain independent Git repositories. Cross-project roadmap, architecture decisions, and manual validation records live in `mini-management` instead of either code repository or the workspace root.

**Rationale:** The compiler and framework have separate histories and release cadence, but share contracts such as generated manifest fields, synchronized assets, and router behavior. A third repository provides one authoritative editable location without making either code repository appear to own the other.

**Consequences:** Code commits stay scoped to their owning repository. A cross-project feature may produce up to three commits: compiler, framework, and management status.

## ADR-002: TabBar Contract Before Visual TabBar

**Status:** Accepted on 2026-08-05

The compiler validates `app.json.tabBar`, the Android host independently validates tab routes, and the V8 runtime implements cached `mini.router.switchTab({ url })` before a visual TabBar exists. The first visual implementation is a WebView shell rendered by the V8 runtime.

**Rationale:** Route validation, lifecycle semantics, cache behavior, and transaction atomicity are platform contracts. They can be tested without committing to a renderer-specific navigation UI.

**Consequences:** Native TabBar rendering remains deferred. It must consume the existing manifest snapshot and selected-tab semantics instead of redefining routing behavior.
