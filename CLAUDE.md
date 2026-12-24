# Agent notes — ras2fim-viewer-wasm

Read `README.md` first. This file records the things that are easy to get wrong
and expensive to notice later.

## Environments: there are two, on purpose

| What | Interpreter | Why |
|---|---|---|
| `pipeline/*` | `conda activate lwi-gdal` (Python 3.11, GDAL 3.13 bindings) | The area-matched overview builder writes overview levels directly. Only the `osgeo` API exposes that; rasterio has no equivalent. |
| `serve/dev_tiles.py` | the plain workstation interpreter (rasterio + Pillow) | It only reads COGs and encodes PNGs, and `lwi-gdal` has neither rasterio nor Pillow. |

Do not "simplify" this into one environment by rewriting `cog_postprocess.py` on
rasterio. The overview algorithm is the reason the module exists.

The GDAL on `PATH` at `C:\Program Files\GDAL` is **2.1.0 (2016)** and predates
the COG driver entirely. Never invoke it. `pip install gdal` has no wheel for
the workstation's Python.

## Things that were already wrong once

- **`ComputeRasterMinMax(True)` reads the overview pyramid.** These overviews
  carry the mean of each coarse cell's wet contributors, so the approximate path
  reported the pilot library's peak as 17.5 ft instead of 31.8 ft. The colour
  ramp is built from that number, so it silently clipped the deepest water on
  every profile. Always pass `approx_ok=False` on a depth grid.
- **Gating UI initialization on `map.on("load")`.** MapLibre fires `load` only
  after a first render, and `requestAnimationFrame` is throttled to zero in a
  background tab — so the entire panel sat dead with a permanent "Catalog
  loading" label and no way to tell why. Controls and the manifest fetch now run
  immediately; only style-touching work goes through `whenMapReady`. Anything
  calling `map.getStyle()` must check `map.isStyleLoaded()` first, because it
  throws before the style exists.
- **`stage_interval_ft` is not a property of a reach.** Profiles are uniformly
  spaced in depth at the model's *controlling* cross section only. The manifest
  records `profile_spacing` as prose at the model level and a per-reach observed
  `stage_step_ft` {min, median, max}.

## Contracts that must not drift

- **The profile index is the join key.** `Depth (flow<N>_ft)`, `profile_num` in
  the rating curves, and `profile_num` in the geocurves are the same zero-based
  RASMapper `ProfileIndex`. Nothing may reorder or renumber it.
- **Layer names in `fim1d/pmtiles.py` match `VECTORS[].id` in `app.js`.**
  Renaming one without the other produces an empty layer and no error anywhere.
  `fim1d/validate.py` catches it.
- **`finish_cog()` is the only way a COG gets written.** It stamps the codec,
  the LERC tolerance, and the overview method into the artifact, validates the
  layout with a real validator, and replaces the destination atomically. Never
  reopen a finished COG with `GA_Update` to add metadata — GDAL either refuses
  or produces a file that is no longer a COG.
- **Keep `cog_postprocess.py` in step with `clb_lwi_webmap`.** It is vendored.
  The deliberate divergences are exactly two: `DEFAULT_ENVELOPE` is CONUS-wide
  rather than Louisiana, and `METADATA_PREFIX` is `FIM`. Anything else should be
  ported back and forth rather than allowed to fork.

## 1D depth delivery contracts

- **The manifest decides how depth arrives, not `config.js`.** A profile with
  `depth_pmtiles` draws from a baked archive; one without falls back to
  `rasterTileBase`. Putting this in per-deployment config instead would make a
  release behave differently depending on who opened it.
- **One ramp, in `pipeline/common/ramp.py`.** `serve/dev_tiles.py` applies it
  per request and `fim1d/depth_pmtiles.py` bakes it into pixels. If they drift,
  a preview and a publication of the same data show different depths.
- **Rescale against the library maximum, never the profile's own.** A
  per-profile stretch renders every profile with the same darkest blue, which
  hides the one thing a stage slider exists to show.
- **A depth of exactly 0.0 ft is not inundation.** RASMapper writes plenty at
  the extent edge; painting them draws a hard collar around every flood.
- **`fim1d/site.py` refuses to publish a release that still needs TiTiler.**
  Static hosting cannot run one, and the failure is silent: the page loads, the
  panel fills in, and the depth grid never appears. Pass
  `--allow-tile-service` only when the target really does run one.
- **A published release carries no COGs.** Without a tile service they are
  4.3 MB no browser can read, so the manifest stops naming them. A manifest that
  points at files a release does not carry is a broken contract.
- **`GDAL is imported lazily in `fim1d/validate.py`.** Validating a published
  release is exactly what you want to do on the host that will serve it, and
  that host is unlikely to have the bindings. Only the deep COG checks need it.

## NetCDF viewer contracts

- **`VIEWER_FILES` must list every file the page loads.** Nothing references
  `netcdf-worker.js` but `app.js`, so omitting it builds cleanly and 404s at
  runtime. `fim2d/validate.py` scans the shipped JS for `new Worker`
  and `importScripts` literals precisely to catch this.
- **`paintSparse` must agree with `paintDense` byte for byte.** The dense
  renderer is retained only as that oracle. `tests/netcdf-reader.test.mjs` runs
  it in Node on synthetic layers covering fill, zero, negative, positive, empty
  and receding flow; `?verify=1` runs it in a real browser on real data. The
  first is the guard on every change, the second is the acceptance step before
  a deploy.
- **The dense arrays never leave the worker.** Posting `stack.wsel` is an 83 MB
  structured clone that shows up as unexplained main-thread jank, not an error.
- **"Wet" is two populations.** `positive` is what gets painted; `valid` is what
  the signed statistics describe. Do not merge them.
- **`setTimeout(fn, 0)` is not a task yield** in a worker owned by a background
  tab -- it is clamped to ~1 s. Use the `MessageChannel` yield.

## Tests

```sh
node --test tests/*.test.mjs                # browser reader, no dependencies
python -m unittest discover -s tests -t .   # pipeline, needs numpy + netCDF4
```

Under a second each, and neither needs a browser, a tile server or GDAL. Run
both before committing anything under `src/viewer-2d/` or `pipeline/`.

Two things they encode that are easy to undo by accident:

- **`netcdf.js` must stay loadable outside a browser.** The tests load it
  through `node:vm` with `self` bound the way a worker binds it. If that stops
  working, the sparse-vs-dense oracle goes back to being a manual `?verify=1`
  step and the 16x paint optimisation loses its only cheap guard.
- **`tests/fixtures/geodesy_cases.json` is a two-language contract.** Change a
  rule in `pipeline/common/geodesy.py` and the JavaScript copy fails, and the
  other way round. Regenerate with `python -m tests.regenerate_geodesy_fixture`
  only when the rule itself is meant to change.

CI (`.github/workflows/tests.yml`) runs these two commands (plus the
acceptance-harness Node tests). The 1D pipeline's real-output gate is not in
CI: it needs real ras2fim output, so it stays the manual `--deep` run below.
The `native` job does run the default Terrio publication path with GDAL on
synthetic fixtures on Linux x86_64 and Windows, the two platforms with a
reviewed wheel since Terrio 0.9.0. See `tests/README.md`.

## Native Terrio wheels, one per platform

- **`terrio-python.lock.json` is schema 2: one Python inventory, one native
  extension per platform.** Since 0.9.0 the platforms are Windows AMD64 and
  Linux x86_64 only; Linux arm64 and macOS are not built. The Python files are
  CRLF on every platform -- both artifacts were built from a
  `core.autocrlf=true` checkout. A Linux build from an LF checkout produces
  different Python bytes and is refused by `build_terrio_wheel.py
  from-maturin`. Do not "normalize" them.
- **The native builds are Cargo dev-profile on purpose**: like for like with
  the previous runtime's reviewed artifacts. Switching to `--release` (or
  Terrio's own `wheel` profile) is a new artifact identity for every platform,
  with fresh parity evidence.
- **The COG writer passes no `COG_OVERVIEW_POLICY`.** Terrio 0.9.0's default
  refused the ceil-sized supplied overview arrays `terrio_cog.py` hands it, so
  the 0.9.0 pin passed `SOURCE`. Since 0.10.0 (`c14a92e`) the default writes
  them as they are, byte for byte what `SOURCE` wrote on all 72 real-pilot
  COGs; 0.15.0 (`e1550ce`, and `2e4bfa3` after it) writes every synthetic
  publication COG byte-identically to 0.10.0. Re-prove that before moving to a
  Terrio that changes the policy.
- **`OVERVIEW_RESAMPLING` on the PMTiles writer is a CLB fork option.**
  `depth_pmtiles.py` passes `RESAMPLING=BILINEAR` with
  `OVERVIEW_RESAMPLING=AVERAGE`; the fork (`TileWriteOptions::set`) accepts
  it and it changes the overview zooms. Upstream Terrio has no such option and
  rejects unknown tile options, so a pin that drops the fork's tile writer
  needs a replacement proven against the 72-profile real pilot.
- **Resampling follows GDAL 3.13 since `2e4bfa3`.** Upstream #2150 made
  GDAL 3.13's resampling the default (`TERRIO_GDAL_COMPAT=3.12` keeps the
  old kernels). The viewer does not set the variable. On the synthetic
  gradient the default-dispatch tiles now equal GDAL 3.13.3's exactly; the
  72-profile real pilot is byte-identical either way.
- **Never re-upload a wheel under an existing name.** A rebuild that does not
  reproduce the locked digest needs a new identity.
- **Safari acceptance is `tests/safari_acceptance/`**, run by
  `.github/workflows/safari-acceptance.yml` on GitHub macOS VMs. Its limits are
  committed before a run; never edit `thresholds.json` after seeing results.
  It has not been run against Terrio 0.9.0, 0.10.0 or 0.15.0 (`e1550ce`,
  `2e4bfa3`) (skipped, then
  deferred to release with all macOS work; the workflow is `workflow_dispatch`
  only until a run is scheduled).

## Before calling a build done

```powershell
conda activate lwi-gdal
python -m pipeline.fim1d.validate src/viewer-1d --deep
```

For the 2D viewer -- no GDAL, plain interpreter:

```powershell
python -m pipeline.fim2d.site <dir-of-nc> --out site/
python -m pipeline.fim2d.validate site/ --deep
```

1102 checks pass on the pilot unit with one warning: reach `5789842`'s stage is
not monotonic with profile index. That is real — it steps backwards by 0.04 ft —
and it is a property of the ras2fim run, which writes its own
`warning_stage_diff_gt_1ft_<huc8>.csv`. Do not silence it.

Then preview it. A pipeline that passes validation can still render nothing, and
the depth grid is the whole product:

```powershell
python serve/range_server.py 8100 src/viewer-1d
python serve/dev_tiles.py --port 8102 --root src/viewer-1d
```

### An automated browser tab does not render the map

An agent-driven Chrome tab reports `document.hidden === true`. Chrome then never
fires `requestAnimationFrame`, so MapLibre's render loop never runs and it never
requests a tile for the viewport. The panel, the manifest fetch, the profile
readouts and the rating curves all update normally, which is exactly what makes
this convincing as a product bug: the numbers move and the map does not.

It cost an afternoon once. The tell is that `/cog/tiles/...` returns 200 to
`curl` while the browser makes no tile request at all. A single real drag on the
canvas forces a render and the tiles arrive immediately.

The same constraint applies to the 2D viewer's worker: one created after page
load is never scheduled in a hidden tab, so stream switching cannot be exercised
there. Both are testing constraints, not defects.

## Scope

This repository publishes what ras2fim produced. It does not filter, smooth,
reinterpret, or re-derive hydraulics. Wide inundation in flat terrain is a real
characteristic of 1D RASMapper mapping, not a defect to correct here — if it
needs addressing, it is addressed in the model or in `ras2fim`, upstream.

Git: this tree is under `H:\CLB-Repos`, so use `clbgit` for working-tree
operations, and native `git` only for GitHub sync. See the shared workspace
`CLAUDE.md`.
