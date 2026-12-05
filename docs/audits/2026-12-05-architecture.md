# Architecture and data-model audit (2026-12-05, code = origin/main 2a6e90f5)

Scope: degraded-read machinery (PR #527), the domain model from `types/` to the pipeline, crate and session boundaries. Read-only. No cargo runs. Line counts are from `git diff --numstat e2faa5a1 cbbe8677`.

## Findings, ranked by value over effort

**1. HIGH. Degraded reads are tracked with exact invalidation over a layer chain, where a taint plus a deadline is enough. VERIFIED (code and model tests read).**
- Where: `dependency_types/ledger.rs` (877 lines: `Edits`, `Load`, `LoadIds`, `Stamp`, `Moment`, `FailedAt`, `Mark`, `Reach`, `UnreadWalks`, `Footprint`, `FootprintBound`, a reverse traversal at :565-611); `pipeline/revision/lazy.rs:104-555` (`Kept`, `Publication`, `Held`, `SharedWalks`, and caches per layer for live warnings, shared unread walks and unfollowed demands); `lazy.rs:983-1241`.
- Size: about 2,600 production lines (lazy.rs 677 to 1,388 production lines, ledger 877, dependency_types +548, plus the hook, types and semantic) and about 5,000 test lines.
- The repo already has the simple version. The checker lane does it in `semantic_hook.rs:102-136`: a map `key -> (Instant, diagnostics)`, a generation bump on edit, pruning. The 2026-11-24 audit's own fix for this bug (shared-state #4) was one rule: "treat a failed read like a cycle cut: returned but neither kept nor persisted".
- Your hypothesis holds, with two corrections:
  - "Permanent memo" must cover three memos, not only component answers: the layer's set of followed demands and claims, the context memos a growth carries (`inherit_memos`, lazy.rs:1235), and the disk index. A tainted walk must leave no node marked followed in any of them, or the original bug returns.
  - React augmentations are global. A tainted augmentation search taints every reader (`reads_augmentations`, which already exists).
- A diamond needs neither a reverse graph nor a scratch memo. Tainted nodes are never marked followed, so a later walk re-walks them in memory. It meets the failed file in the taint map, which costs no disk read before the deadline, and comes back tainted. Taint flows forward.
- What it breaks: none of the four rules in the model tests (`ledger/tests.rs:1859-1876`). It breaks the precision and cost tests: `FOOTPRINT_STEPS`, `carry_checks`, `live_warning_builds`, `only_the_walk_whose_own_file_was_read_since_is_followed_again`. It also gives up early recovery when another walk reads the file; the changeset's documented limit (30 s or the next edit) still holds.
- Estimate: about −1,700 production lines and about −3,500 test lines.
- Migration:
  1. Keep these as the acceptance bar: both models, `session_equals_cold`, `lazy_parity`, and the clock tests at lazy.rs:2865-2929.
  2. Add a session `FailedReads` map, `path -> (failed_at, Diagnostic)`, cleared on edit.
  3. The loader returns `Unread` from that map, and a tainted demand is neither recorded nor indexed.
  4. A tainted answer goes into `provisional: id -> (answer, deadline)`. The next edit lists it in its delta. A growth after a taint carries no memos.
  5. Delete the ledger and the footprints.
- Context: ADR 0026:31 lists `dependency_types.rs` as one that will "go". This lane still gives Storybook its first answer, but the money went to a subsystem planned for deletion.

**2. MEDIUM. Process cost: production structs carry test seams. VERIFIED.**
- Counts: 58 `cfg(test)` sites in lazy.rs's production half, 33 in dependency_types.rs and 20 in the ledger.
- `Lazy` has 13 test-only fields. Some are counters. Others are `FnOnce` hooks: `before_keep`, `before_snapshot`, `before_validate`, `between`, and `mid_evict` on `Kept`.
- Some checks exist only to test a cache against itself (`debug_assert_eq!` at lazy.rs:357, `assert_eq!` at ledger.rs:521).
- Cost: every cache is pinned by a counter, so a simplification fails tests that state no user behaviour.
- Fix: delete each counter together with the cache it measures, as part of finding 1. Measure cost with allocation counts on corpora.

**3. MEDIUM. One component in a lazy session has two degrade owners. VERIFIED.**
- The dependency side: `Kept.provisional` with `RetryClock` and `Edits` (lazy.rs:153, 559). The checker side: `AnswerCache.degraded` with its own `Clock` and generation (semantic_hook.rs:111, 175).
- They share one constant through a re-export (semantic_hook.rs:172), and each has its own rule for the delta.
- Fix: one session map of degraded answers, one clock, cleared on edit.

**4. MEDIUM. `ParsedProp` invariants leak, and `degraded_by` is a stale stringly copy. VERIFIED, reproduced with the release binary.**
- Repro: `/tmp/claude-501/audit/arch/union`, run with `extract -s src --json --no-cache --no-checker`.
  - `Lead | Tail<any>` gives `label` the type `union[string, opaque conditionalType]` with no `degradedBy`, and `declarations` lists only `Lead`.
  - `Tail<any>` on its own gives `degradedBy: ["conditionalType"]`.
  - Watch and the Vite plugin take this structural path.
  - A related problem: in the union the conditional's raw text reads `unknown extends …` where the solo case reads `any extends …`, so the `any` type argument was dropped. SUSPECTED.
- `new()` is sealed (output.rs:217), but the fields are `pub` and get rewritten after construction. `prop_type` is replaced at alias.rs:741, 797 and 812, callee.rs:112 and order.rs:205. `required` is set at alias.rs:132.
- `record_variant_props` (alias.rs:892) clones the first member's prop, so a union whose later member is opaque keeps the first member's `degradedBy`.
- `degraded_by: Vec<String>` is compared as text (semantic.rs:1096).
- Fix: derive `degraded_by` from `prop_type` when serializing, keep the checker's extra kinds in a field of their own, and use an enum of kinds.

**5. MEDIUM. The semantic outcome has four ways to say "not answered". VERIFIED.**
- The four: `unavailable: Option<Unavailable(Backend|Request|Keys)>`, `UnavailableScope`, `SemanticFallback.transient: bool`, and a `reason: String` that the merge groups by text (semantic.rs:144-216).
- A key can sit in both `components` and `fallbacks`, or carry a transient fallback while also listed in `Keys`.
- Status: the prior audit's "one degrade channel" is still open. #527 added a bool and a breaking change instead.
- Fix: per target, `Answer::{Props, NotAnswerable(Reason), Failed}`, plus one backend `Result`.

**6. MEDIUM-LOW. Test-only modes ship in the public API. VERIFIED.**
- `ResolverFacts::{Off, NoFallback}` is a public core enum. The CLI ships `--no-resolver-facts` and `--no-structural-fallback`, which main.rs:147 calls "Test-only".
- `merge_semantic_with` has no non-test caller; three public wrappers do one job.
- Fix: collapse to one `merge_semantic_in`, and gate the S7 modes behind a dev feature or delete them at S7.

**7. LOW-MEDIUM. Process-wide `key_id` interner. VERIFIED, still open from shared-state #8.**
- Where: `types/global.rs:22-31`. It is never freed, so it grows for the life of a Vite or Storybook process.
- Fix: the interner belongs to `ResolutionContext`.

**8. LOW. One `WatchSession` type has two modes, and some public methods are dead. VERIFIED by grep.**
- `new` and `lazy` share the type, with `is_lazy()` and `lazy_stats() -> Option`.
- `component_in`, `docgen_info` and `components_in_background` have no caller in the CLI, the binding or semantic; only core tests and doctests use them.
- Core is published, so this surface makes breaking changesets (#527's).
- Fix: delete them, and mark core's API as internal.

**9. LOW. Decisions made by spelling, and one owner duplicated. VERIFIED code, SUSPECTED impact.**
- `is_shared` (lazy.rs:601) is re-inlined at :656, and an orphan doc line sits at :598.
- `prefix == "React"` (extractor/mod.rs:533) skips qualification for any namespace named `React`, a project's own included. `head == "React"` (dependency_types.rs:368) picks React's UMD global the same way.
- Fix: call `is_shared`, and key both on the declaring `@types/react` file.

**10. LOW. Parallel fields in `ComponentEntry`. VERIFIED.**
- `exported` duplicates `!exports.is_empty()` (output.rs:138-142).
- `methods: Vec<()>` is always empty.
- The doc of `composes` says "could not be resolved", while the checker fills it with React bases (semantic.rs:127).
- Fix: derive `exported` when serializing, and fix the doc.

## Keep these

- The one-way pipeline and the 165-line `tests/architecture.rs` layering test: cheap, and it carries weight.
- One atomic `Revision` publish, with `assemble()` shared by cold and watch.
- `session_equals_cold`, `lazy_parity`, and the two degraded-read models. They use only the public session API and a fresh-session oracle, so they survive a rewrite. They are the right acceptance bar.
- `semantic_hook`'s `AnswerCache`: the pattern to copy.
- `panic_guard` as the one boundary, and the ADR discipline.

## Order of work

1. Finding 4: a small output bug.
2. Findings 1 and 2 as one PR, gated by the models.
3. Finding 3, which falls out of 1.
4. Finding 5.
5. Findings 6 and 8: deletions.
6. Then 7, 9 and 10.

## Not verified

- Every cost claim (no runs).
- Whether the `live_warnings` and `shared_unread` caches had measured wins.
- The checker lane on the union repro: I ran it with `--no-checker` only.
