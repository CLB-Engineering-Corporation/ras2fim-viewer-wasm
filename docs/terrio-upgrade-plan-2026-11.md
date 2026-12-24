# Terrio upgrade plan — upstream-based CLB fork, then a new viewer runtime

Recorded 2026-11-15. Status: **approved, in progress**: Terrio 0.9.0 (`7f1996f`) landed and published
2026-11-22; Terrio 0.10.0 (`c14a92e`) was built on viewer branch `feat/terrio-fork-c14a92e` but
never uploaded (2026-11-28); Terrio 0.15.0 (`e1550ce`) followed it (viewer PR #9, merged
2026-12-22; its draft `viewer-runtime-e1550ce` never published), and fork `main` `2e4bfa3`
follows that on branch `chore/terrio-sync-2e4bfa30`, assets on the unpublished draft
`viewer-runtime-2e4bfa3` (2026-12-24). Progress is tracked in
the [status table](#status) at the bottom; each phase's evidence lives in the
scratch workspace named under [Working locations](#working-locations) until it
is promoted into a commit.

This supersedes nothing in [terrio-implementation-plan.md](terrio-implementation-plan.md).
That plan adopted Terrio; this one moves the adopted runtime forward.

## Decision

Use **CLB's fork, rebuilt on a frozen upstream-main commit**, and pin the result
here as a new reviewed runtime. Order: reconcile the fork first, upgrade this
repository second.

Upstream supplies the foundation and ongoing fixes. The fork keeps only CLB
capabilities upstream does not provide equivalently. Switching straight to
upstream would risk changing the scientific overview, tile resampling and
NetCDF ownership behaviour this viewer depends on.

## Frozen identities (2026-11-15)

| Source | Identity | Note |
|---|---|---|
| Viewer runtime pin | `9c644f4`, package `0.6.1+clb9c644f4.1` | Browser WASM and native Python |
| CLB fork `main` | `ebf2f2015143fe5a562521ef49e0a4236a393ed5` | 99 commits beyond the viewer pin; still self-labelled 0.6.1 |
| Upstream `main` | `a7473c210e258f8b24cb4efe7c76fc73244601c2` | Nine commits beyond release 0.9.0 |
| Fork vs upstream | 138 ahead, 328 behind | Ancestry counts; some changes are equivalent under different commits |

Upstream 0.9.0 brings threaded raster reads, decoder reuse, remote COG reads and
lower-memory COG copying. The fork brings removal of a redundant full-file
NetCDF copy and decoded GeoTIFF chunk caching.

The frozen upstream commit does not move during this work. A later upstream
commit is a separate, later upgrade.

**Re-frozen 2026-11-20** (maintainer approval) at upstream `main`
`80c9e7ad3a0ce95e351f6e3988e62b680ba07da3`, still 0.9.0, 122 commits past
`a7473c2`. Moving it before qualification started cost one small merge into
the reconciliation branch; moving it later would have repeated phase 4. That
freeze produced the 0.9.0 runtime (`7f1996f`).

**Second upgrade, 2026-11-27.** The fork then synced with upstream again
outside this plan: fork PR #47 merged upstream `main`
`ef45a4c` (after release 0.10.0) into fork `main`, and #48 (pure-Rust
Zstandard restored) and #49 (TauDEM) landed beside it. The viewer moves to fork
`main` `c14a92edeba65132a2e2fccd52132c666fda9319`, Terrio 0.10.0, package
`0.10.0+clbc14a92e.1`, with the same phase 5-8 procedure. This plan did not
re-run phase 4 (Terrio's own Rust/Python suites) for that source.

**Third upgrade, 2026-12-21.** Fork PR #87 merged upstream release 0.15.0 into
fork `main` (#86 and #88 beside it). The viewer moves to fork `main`
`e1550cef750a7d23a428e4fd9ea6c6bc59d14322`, Terrio 0.15.0, package
`0.15.0+clbe1550ce.1`, on branch `chore/terrio-0.15-sync` built on top of the
unpushed `c14a92e` commits, again with the phase 5-8 procedure and without
re-running phase 4 here (the fork's sync PR carried its own conformance runs).
Upstream 0.15 validates writer options and has no PMTiles
`OVERVIEW_RESAMPLING`; the fork keeps it, so `depth_pmtiles.py` is unchanged.

**Fourth upgrade, 2026-12-24.** Fork PR #89 merged upstream `main` `24ced228`
(sieve, polygonize, deflate and median performance work) and a
geometry-validation fix into fork `main`. The viewer moves to
`2e4bfa30f760b11e8a0f8d0cf6d13a4b442c429c`, still Terrio 0.15.0, package
`0.15.0+clb2e4bfa3.1`, on branch `chore/terrio-sync-2e4bfa30` from `main`,
with the phase 5-8 procedure and without re-running phase 4 here. One
behaviour change reaches the viewer: upstream #2150 made GDAL 3.13's
resampling Terrio's default (`TERRIO_GDAL_COMPAT=3.12` keeps 3.12's). It moves
the synthetic default-dispatch tiles onto GDAL 3.13.3's exactly and leaves the
real pilot byte-identical. The viewer does not set the variable.

## What is and is not expected

- **Expected:** lower NetCDF opening memory in the browser; inherited upstream
  fixes; a smaller, better-justified fork.
- **Unproven:** faster slider painting. This viewer already prepares sparse
  layers ahead of time, so the paint path may see little change. It is measured
  in phase 8, not assumed.

## Working locations

- **Terrio reconciliation:** a workstation-local native-Git clone at
  `D:\CLB-Dev\scratch\terrio-upgrade-2026-11\terrio`. The shared checkout at
  `H:\CLB-Repos\terrio-clb` is not used: it is a live shared tree with another
  contributor's uncommitted change and linked worktrees, and the runner does not
  permit `worktree`.
- **Evidence** (baselines, ledger, test logs):
  `D:\CLB-Dev\scratch\terrio-upgrade-2026-11\evidence\`. This is workstation-local scratch, not part
  of the repository; the status table's `evidence\...` paths are relative to it. The numbers that matter
  for review are repeated in the viewer PR and in `docs/terrio-assets.md`.
- **Viewer changes:** this repository, on a feature branch, through `clbgit`.

## Rules that hold throughout

- No force pushes to the fork (Terrio `AGENTS.md`). The candidate is a **new
  branch** built from upstream with CLB feature groups replayed onto it.
- Never re-upload a wheel or runtime under an existing name. New source means a
  new package version, filename and digest.
- Python files in the native wheel stay CRLF on every platform.
- Native builds stay Cargo dev-profile for the like-for-like candidate. A
  release-profile build is a **separate** candidate with its own identity and
  parity evidence, so the compiler's effect is not confused with the source
  upgrade's.
- `tests/safari_acceptance/thresholds.json` is not edited after results are
  seen.
- The viewer does not gain product scope in this change. Optional new Terrio
  features are adopted in follow-ups.
- One integration owner; subagents take bounded implementation and review
  scopes.
- **CI during this work is Linux and Windows only, on Slurm where a job needs
  it.** macOS (the two macOS native wheels, the macOS legs of the `native` job
  and Safari acceptance) runs once, before release, not per iteration
  (maintainer direction, 2026-11-15). Phases 5, 7 and 8 are therefore each split
  into an iteration gate (Linux + Windows) and a release gate (adds macOS).

## Phases

### 1. Freeze sources and establish baselines

Record exact upstream, fork and viewer SHAs, toolchains, build features, GDAL
reference version, artifact digests and fixture hashes. Preserve the existing
runtime and release assets for rollback.

Run the viewer's fast checks and representative decoder and publication tests
before changing anything. Capture first-render, preparation, stream-switch,
memory and native publication measurements on the machine that will run the
candidate comparison.

**Exit:** a reproducible baseline, with existing failures recorded as such.

### 2. Inventory the fork's changes

Classify each independent fork feature as: already upstream, still required,
superseded, unrelated to the viewer but needed by other fork consumers, or
unresolved. Compare patch identity and tests, not only commit history. Start
from the fork's `docs/CONSOLIDATION-2026-11.md`.

Particular attention:

- Scientific overview policy, nodata handling, supplied overview arrays,
  independent tile overview resampling.
- Owned NetCDF input, HDF5 userblocks, typed arrays, dataset and view lifetimes.
- Selective WASM builds and licence inventories.
- Zstandard implementations, native TLS CPU compatibility, feature propagation.
- HEC-RAS/Arrow, GeoParquet and FileGDB integrations.

**Exit:** a disposition ledger mapping every retained behaviour to its
implementation and its regression evidence.

### 3. Build the upstream-based reconciliation branch

*As done:* the fork was reconciled by **merging** upstream into fork `main`
(`4ac8d3d4` for `a7473c2`, `fff7bb70` for `80c9e7a`), landed by fork PR #45
(merged 2026-11-22), and later by the #47 sync with `ef45a4c`, not by replaying
feature groups onto a fresh upstream branch as planned below.

Start from upstream `a7473c2`. Replay coherent CLB feature groups, dropping
duplicates and superseded implementations. Resolve in bounded batches:

1. Cargo dependencies, features, codecs, TLS.
2. Raster storage, caching, threading, HTTP.
3. COG, warp, overview and tile semantics.
4. Multidimensional decoding, bindings, WASM.
5. Remaining fork integrations, documentation, notices.

**Exit:** an auditable candidate: current upstream plus justified CLB
differences.

### 4. Qualify Terrio before touching the viewer

Focused tests after each batch; then formatting, Clippy, locked Rust tests,
relevant Python tests, JS scientific conformance, selective WASM builds, the
feature matrix and licence validation.

Compare against both references — upstream for inherited fixes, old CLB for
retained behaviour. A changed output is investigated, not accepted from either
side by default.

**Exit:** a reviewed candidate with no unexplained correctness regression and
its intentional differences written down.

### 5. Build new immutable artifacts

The minimal single-threaded `netcdf-hdf5` web package, and native wheels for
Windows AMD64, Linux x86_64/arm64 and macOS x86_64/arm64. New versions,
filenames, digests and provenance.

**Exit:** independently verifiable WASM and five-platform native artifacts.

*Narrowed 2026-11-21 (maintainer decisions below):* native wheels for Windows AMD64 and Linux x86_64
only; Linux arm64 and macOS are not built for this runtime. The same applies to the five-platform
checks in phase 7 and the macOS release gate.

### 6. Upgrade the viewer's integration together

Refresh the three Terrio locks, the Python pin, acquisition scripts, the runtime
and native workflows, hard-coded source assertions, Safari candidate pins and
artifact documentation. The old pin appears in 19 files; all move in one change.

Change the adapter only where a verified API change requires it. Preserve
profile ordering, packing, feet/unit conversion, sparse rendering, worker-local
dense data, cancellation and the explicit reference backends.

**Exit:** the default site builds and fresh artifact acquisition works from the
new pins.

### 7. Viewer correctness and publication acceptance

- Node and Python tests, conventions checks.
- Generated fixtures and real pilot data through h5wasm, Terrio full-stack and
  Terrio slices.
- Exact packed values, masks, metadata ordering, sparse output and RGBA;
  the existing declared bounds for lossy COG output.
- Backwater metadata, malformed-input recovery, cancellation, stale-generation
  rejection, handle disposal.
- Five-platform synthetic publication checks and all 72 real pilot profile
  archives.
- Deep 1D and 2D validation; visibly rendered wet → dry → wet transitions in a
  foreground browser.

**Exit:** unchanged hydraulic and display meaning, with complete publication
evidence.

### 8. Measure performance; fix the Safari method before running it

Old versus new runtime under matched conditions: module size and init, first
prepared layer, first completed map render, total preparation, stream switching,
slider median and p95, decoded-array bytes, WASM capacity, process-memory
samples, native publication throughput.

The repository already records that historical Safari memory attribution is not
comparable and that VM timing does not transfer to a workstation. A replacement
method — fresh Safari processes and/or same-VM controls — is declared **before**
the run. Old results and thresholds are preserved.

**Exit:** independently audited results, with gains, regressions and limits
stated plainly.

### 9. Integrate in dependency order; keep rollback

Finish the Terrio reconciliation review, freeze its accepted source, then finish
the viewer review against that identity. Reconcile stale documentation.

## Maintainer decisions, 2026-11-21

- **Warp sampling:** upstream's grid-invariant default stays in the tile writer. The real pilot is identical; the
  synthetic tile digests and the reported figures in `docs/terrio-assets.md` are re-baselined.
- **COG overview policy:** the fork switches its default to upstream's (GDAL-style overviews). `SOURCE` remains
  available by option. Upstream's policy sizes overviews by floored halving and refuses the viewer's ceil-sized
  supplied arrays (894x1820 for 1788x3639) on all 72 real-pilot COGs, so **the viewer passes
  `COG_OVERVIEW_POLICY=SOURCE` explicitly**, as must any consumer that supplies overview arrays or uses
  area-matched overviews. *Superseded for 0.10.0 (2026-11-27):* `c14a92e` writes supplied arrays of ceil sizes
  under its default policy, byte-identically to `SOURCE` on all 72 real-pilot COGs and every synthetic
  publication COG, so the 0.10.0 viewer passes no policy.
- **Zstandard notice:** the fork's `chore/zstd-bsd-notice` is applied (`fc1b6406`).
- **Pages redeploy:** after the viewer PR merges, both GitHub Pages sites (2D viewer, 1D dashboard) are rebuilt
  from `main` on the new pins, deep-validated, and redeployed. The 1D dashboard's content is unchanged.
- **Version:** `0.9.0+clb<sha>.1`, `<sha>` the accepted reconciliation tip.
- **Fork and CI:** the reconciliation branch is not pushed. Linux CI runs locally (Slurm); macOS CI is not run on
  the fork.
- **Native wheels:** Windows AMD64 and Linux x86_64 only. The native lock, its tests and docs change from five
  platforms to two; Linux arm64 and macOS are not built for this runtime.
- **Source of record:** the accepted Terrio tip is pushed to CLB's fork as a new branch before release, with a PR
  to fork `main` (fast-forward, no force push), so the lock's `source_commit` resolves on GitHub.
- **Build profile:** dev profile for this upgrade; an optimized build is a later, separate candidate.
- **Safari acceptance:** skipped for this upgrade and recorded as not measured. `thresholds.json` is untouched.
  For 0.10.0, macOS work (wheels, `native` legs, Safari) is deferred to release (maintainer direction).
- **Landing:** viewer feature branch and PR, with the WASM runtime and the two wheels as a draft GitHub release
  under new names for the maintainer to publish. (Done for 0.9.0: PR #8 and `viewer-runtime-7f1996f`, both
  2026-11-22. For 0.10.0 nothing is pushed or uploaded yet; see the status table.)

## Points that need the maintainer, not an agent

These are outward-facing or irreversible and are not done without a go-ahead:

- Pushing the reconciliation branch to `CLB-Engineering-Corporation/terrio`.
- Moving the fork's `main` to the reconciled history.
- Publishing release assets (WASM runtime, wheels) under new names.
- Running the Safari acceptance workflow on GitHub macOS runners.

## Main uncertainty

How much fork behaviour upstream now duplicates. The phase 2 ledger answers it,
and that answer sets both the real size of phase 3 and how small the fork can
become afterwards.

## Status

| Phase | State | Evidence |
|---|---|---|
| 1. Baselines | done 2026-11-15 | `evidence\phase1\`. All checks pass on the old pin, no pre-existing failures. 1D deep validation is 1102 checks (not 454) with the one expected warning. Not measured: browser-rendered timing, the 72-archive real-pilot gate (inputs absent locally). |
| 2. Fork inventory | done 2026-11-15 | `evidence\phase2\ledger.md`. 59 conflicting files against `a7473c2`; seven behaviour differences flagged for decision. |
| 3. Reconciliation branch | done 2026-11-15 (local only) | `evidence\phase3\resolution.md`. Branch `reconcile/upstream-a7473c2`, tip `45be4c08`: merge `4ac8d3d4` of `a7473c2` into fork `main`, licence regeneration, `validate_cog` tiling fix (O12). Not pushed. Rust suites pass apart from two load-dependent upstream tests that pass alone; Python 344 pass, 17 environmental failures. Open decisions in its section 5. |
| 3b. Re-freeze merge | done 2026-11-21 (local only) | `evidence\phase3\resolution-80c9e7a.md`. Branch `reconcile/upstream-80c9e7a`, tip `d0df8adb`: merge `fff7bb70` of `80c9e7ad`, then licence regeneration. O1–O12 all hold; Arrow 59 kept (fast-hdf 0.5.0 pins `=59.0.0`). Windows: fmt, check, clippy, wasm32 check clean; `cargo test --workspace` 4457 passed, 0 failed; viewer-critical pytest 271 passed, 0 failed. |
| 4. Terrio qualification | done 2026-11-21 | Linux x86_64 on Slurm (`evidence\phase4\linux\summary.md`, job 72583): Rust 4605 pass, pytest 10043 pass, licence byte-identical, audit clean. Two real failures fixed in local commit `2564e1be` (a test assuming upstream's overview policy; a stale `--test` name in `ci.yml`); two Slurm-only memory-limit failures. Real pilot (`evidence\phase4\artifacts-trial\`): 72 of 72 depth PMTiles byte-identical to the old Terrio, 0 of 916 tiles differ from GDAL with default warp settings; new WASM reads all 9 NetCDF files identically. Trial Windows dev wheel (`summary.md` there): COGs within the LERC bound and now decode equal to GDAL's; viewer tests pass apart from 5 that assert the old pin; no measurable speed change, ~17 MB more peak memory. Overview-default switch to upstream's policy, tip `7f1996f9` (`evidence\phase4\overview-switch\`): Windows fmt, clippy, wasm32 check, `cargo test --workspace` pass; Linux job 72765 passes apart from the two Slurm memory-limit tests. |
| 4. (earlier attempt) | superseded | `evidence\phase4\trial\`. The first full Windows `cargo test` was cut off with `link.exe` failures and no linker message, when the session hit its usage limit. Needs a clean rerun. 2026-11-20 check: viewer `main` and fork `main` unchanged; upstream `main` moved 122 commits to `80c9e7ad` (still 0.9.0, no new release). A trial merge into `45be4c08` conflicts in 10 files, about one hunk each. |
| 5. Artifacts (0.9.0) | done 2026-11-21 | `evidence\phase5\`. From `7f1996f9`: web runtime (WASM 15,056,333 bytes, `1619b0d8`; nine locked files incl. one snippet), archive `terrio-viewer-runtime-7f1996f.zip` (189,596,505 bytes, `c0dcfdf5`), wheels `0.9.0+clb7f1996f.1` for `win_amd64` (173,508,688 bytes, `a27f0013`) and `linux_x86_64` (368,942,948 bytes, `9ee1b1a0`; Slurm job 72870, manylinux2014 image by digest). Dev profile; both wheels carry the same 55 CRLF Python files. Windows AMD64 and Linux x86_64 only (maintainer decision). Release `viewer-runtime-7f1996f`, with the three Safari inputs re-attached, **published 2026-11-22**. |
| 6. Viewer integration (0.9.0) | done 2026-11-22 | PR #8 (`terrio/pin-0.9.0-clb7f1996f`), merged 2026-11-22 as `fd9cc33`. Locks, pin, scripts, workflows (native matrices to Windows + Linux x86_64), tests, docs; `COG_OVERVIEW_POLICY=SOURCE`; provenance read from the lock; snippet import check in `fim2d.validate`; `native-identity` accepts byte-identical Terrio output where Linux's geotransform differs in its last bits. |
| 7. Viewer acceptance (0.9.0) | iteration gate passed 2026-11-21 | Windows: Node 68/68 and CI set 85/85; unittest 140/140; 2D real 80 checks, CI fixture 42; native guard, suite, synthetic publication (5/5 exact, LERC within 0.01) and default dispatch (18,847 / 41,959 px vs GDAL); 72/72 real-pilot profiles equal (916 tiles, max diff 0) and byte-identical to the old Terrio; 1D deep 1102 checks, 1 expected warning. Linux x86_64 (Slurm job 72902): pipeline, assets, native and identity equivalents pass. Not done: macOS, Linux arm64, foreground-browser wet/dry/wet rendering. |
| 5-7. Artifacts, integration, acceptance (0.10.0) | done 2026-11-28, not pushed or uploaded | `evidence\viewer-c14a92e\report.md`. Fork `main` `c14a92ed`, package `0.10.0+clbc14a92e.1`. WASM 15,571,163 bytes (`f98d9b85`); archive `terrio-viewer-runtime-c14a92e.zip` 209,127,309 bytes (`8132043b`); wheels `win_amd64` 192,512,852 bytes (`406aa846`, workstation) and `linux_x86_64` 403,615,440 bytes (`b2ef0b00`, Slurm job 77475). Dev profile, same 55 CRLF Python files (5 changed). Branch `feat/terrio-fork-c14a92e`: all pin touchpoints, then `COG_OVERVIEW_POLICY=SOURCE` dropped after the default policy wrote byte-identical COGs on all 72 real-pilot profiles and every synthetic one. Against phase 1: Node 68/68, 85/85, 4/4; unittest 140/140 plain and native; conventions 141; 2D 80 / 77 (h5wasm) / 42; decoder differential equal on 6+3 accepted inputs, 4 rejections, 0 live handles; synthetic publication and real-pilot gate (72/72, 916 tiles, max diff 0) pass, every native output byte-identical to 7f1996f's and all 72 real archives byte-identical to the 9c644f4 corpus; 1D deep 1102 checks, 1 expected warning. Linux x86_64 `native` steps on Slurm (job 77477) pass, Terrio tiles byte-identical to Windows. Linux arm64 deferred (no arm64 node); macOS deferred to release. |
| 5-7. Artifacts, integration, acceptance (0.15.0) | done 2026-12-21; merged (PR #9) 2026-12-22, draft uploaded, never published | Evidence `D:\downstream-port\viewer-e1550ce-evidence\` (workstation-local). Fork `main` `e1550cef`, package `0.15.0+clbe1550ce.1`. WASM 16,411,898 bytes (`14aefbb3`), two snippets; archive `terrio-viewer-runtime-e1550ce.zip` 311,593,653 bytes (`f8cd7a23`); wheels `win_amd64` 294,093,481 bytes (`d061bc97`, workstation) and `linux_x86_64` 656,732,613 bytes (`c532e036`, Slurm job 123081). 61 CRLF Python files (6 added). Node 85/85; unittest 140/140 plain and native; conventions 141; 2D CI fixture 43, real 81 (one more import check: the second snippet); decoder differential equal on 6+3 accepted inputs, 4 rejections; old-vs-new WASM `openMultidim` on the same 9 files: array paths, attributes, shapes, dims, values and per-flow slices equal. Native, decoded against the `c14a92e` wheel: every synthetic publication COG and supplied-overview TIFF byte-identical; every PMTiles archive decoded-pixel identical (100 tiles, 0 of 6,422,530 pixels differ) though not byte-identical (PNG encoding changed); real pilot 72/72 profiles, 916 tiles, 0 of 60,030,976 pixels differ from `c14a92e`'s Terrio archives (0 byte-identical; 8.2% smaller in total), and the Terrio-vs-GDAL gate passes (max diff 0). |
| 5-7. Artifacts, integration, acceptance (0.15.0, `2e4bfa3`) | done 2026-12-24, draft uploaded, not published | Evidence `D:\downstream-port\viewer-2e4bfa3-evidence\` (workstation-local). Fork `main` `2e4bfa30`, package `0.15.0+clb2e4bfa3.1`. WASM 16,490,294 bytes (`adac5411`), the same two snippets, one export added (`interpolateNa`); archive `terrio-viewer-runtime-2e4bfa3.zip` 313,530,771 bytes (`2c7777e3`); wheels `win_amd64` 295,944,674 bytes (`88a2cbab`, workstation) and `linux_x86_64` 660,401,974 bytes (`243ba336`, Slurm job 125435). The same 61 CRLF Python files (11 changed). Node 85/85; unittest 140/140 plain and native; conventions 141; 2D CI fixture 43, real 81; decoder differential on 6+3 accepted inputs, 4 rejections, 0 live handles; old-vs-new WASM `openMultidim` on the same 9 files equal. Native, decoded against the `e1550ce` wheel: real pilot 72/72 archives (916 tiles) byte-identical, gate max diff 0; synthetic publication outputs byte-identical; the two synthetic default-dispatch PMTiles differ in 18,847 and 41,959 pixels by one level (upstream #2150, now equal to GDAL 3.13.3), byte-identical with `TERRIO_GDAL_COMPAT=3.12`. Linux x86_64 (Slurm job 125472): `pipeline`, `assets`, `native` and `native-identity` steps pass; `from-maturin` on Linux gives `matches_reviewed_entry: true` for both raw wheels. |
| 8. Performance and Safari | partly measured | Safari acceptance skipped for 0.9.0 and deferred to release for 0.10.0; candidate pins moved, workflow manual-only, `thresholds.json` unchanged. 0.10.0 vs 9c644f4, deterministic: WASM +1,194,374 bytes raw (+8.3%), brotli 3,901,435 to 4,407,353; worker WASM capacity on the 2.35 MB stream +12.1 MB for `terrio-slices` (98.2 to 110.4 MB) and +112.3 MB for full-stack Terrio; native peak working set +36.8 MB on both synthetic scripts. Timings (native, decoder, real-pilot) were taken while another user's HEC-RAS runs held the workstation at 100% CPU and are not a comparison. Browser render, slider and stream-switch timing not measured. |
| 9. Integration | 0.9.0 done; 0.10.0 superseded by 0.15.0; 0.15.0 `e1550ce` merged (PR #9) but its draft unpublished; `2e4bfa3` waiting on the maintainer | 0.9.0: fork PR #45 merged 2026-11-22, viewer PR #8 merged and its release published the same day; GitHub Pages redeployed from `fd9cc33` ("Deploy Terrio 0.9.0 viewers"). 0.10.0: the branch is local and was never pushed or uploaded. 0.15.0 `e1550ce` (historical): branch `chore/terrio-0.15-sync`, carrying the 0.10.0 commits, merged as PR #9 on 2026-12-22; its assets went to the `viewer-runtime-e1550ce` draft, which was never published and is superseded. `2e4bfa3`: branch `chore/terrio-sync-2e4bfa30`; its assets are on the unpublished `viewer-runtime-2e4bfa3` draft, which supersedes the `e1550ce` draft. The maintainer publishes the draft, merges, then rebuilds, deep-validates and redeploys both Pages sites. |
