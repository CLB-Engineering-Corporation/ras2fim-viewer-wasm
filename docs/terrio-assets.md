# Pinned Terrio assets and reference controls

The default site uses `terrio-slices`, selected through the catalog. It requires
the complete ten-asset package in `pipeline/common/terrio-assets.lock.json`:
Terrio 0.15.0, source `2e4bfa30f760b11e8a0f8d0cf6d13a4b442c429c` (CLB fork
`main`: fork PR #89, the sync with upstream `main` `24ced228`, on top of
`e1550ce`), WASM SHA256
`adac5411965339a0d7b0f9700009e5ef7b3bdb38c7c8b7b7c77cac3d9a9b1c5f`
(16,490,294 bytes). Both declarations, package metadata, three license/notice
files and the two wasm-bindgen snippets are locked. Snippets must be included and
inventoried when generated: this build has
`snippets/terrio-js-e975812e0bbfe513/inline0.js` and `inline1.js`, imported by `terrio.js`, and
`fim2d.validate` fails a site whose Terrio package lacks any module `terrio.js`
imports.

Acquire the candidate from the authenticated CLB draft as described in
[terrio-release-artifacts.md](terrio-release-artifacts.md). **The `2e4bfa3`
assets are on an unpublished draft release** under the names the release lock
records; authenticated same-repository access can download them, and offline
acquisition from the reviewed files (`--archive`, `--wheel`) applies the same
digest and inventory checks. The archive digest is
committed separately in `pipeline/common/terrio-release.lock.json`. A fresh CI
runner downloads/verifies it, imports the cache and builds/validates a default
site; default asset validation is required by all-green. Draft visibility uses
an ephemeral contents-write token in that dedicated job only; no persistent OAuth
credential is copied into repository secrets. Exactly the jobs that download draft
assets hold that token -- `assets` and `native` in tests.yml and the session job in
safari-acceptance.yml; every other job is read-only, and fork PRs get GitHub's
read-only cap.

```sh
python scripts/terrio_release_assets.py acquire --sha256 2c7777e3852cab91ad02917106788d75a3456da36bba68ab06f1e85f30b7712c --destination .terrio-validation/runtime
python -m pipeline.fim2d.site <nc-directory> --out <site-directory>
python -m pipeline.fim2d.validate <site-directory> --deep
```

For an already acquired offline web package, import it using
`python -m pipeline.common.terrio_assets --package <web-package>`.
`TERRIO_ASSET_CACHE` overrides the cache root (default `~/.cache/ras2fim-terrio`);
the immutable source commit names the package directory. Imports verify before
staging/renaming and refuse to overwrite a corrupt existing cache. Quarantine
corrupt caches explicitly before retrying. Every default build verifies again.
Missing or altered assets stop the build before output replacement. No binary is
committed, no network retry changes the selected decoder, and no fallback is silent.

`--reader-backend h5wasm` builds an explicit reference site and omits Terrio assets.
In a Terrio site, `?decoder=h5wasm` selects the shipped reference runtime.
`--terrio-package PATH` permits local development overrides, inventories all
bytes/licenses and marks the provenance/catalog `local-override`; it does not
claim reviewed lock identity. Unknown backend names fail. `?verify=1` compares
prepared layers with the dense renderer. Whole-file input still downloads before
bounded flow decoding; this is not scientific HTTP range access.

## Native publication artifacts

`pipeline.fim1d.depth_pmtiles` and `pipeline.fim1d.cogs` default to Terrio and
need the reviewed native runtime for the interpreter's platform. One wheel per
platform, both version `0.15.0+clb2e4bfa3.1`, both from Terrio source
`2e4bfa30f760b11e8a0f8d0cf6d13a4b442c429c`, neither on PyPI. Since 0.9.0 the
reviewed platforms are **Windows AMD64 and Linux x86_64 only** (maintainer
decision, 2026-11-21); Linux arm64 and macOS, which had wheels for the previous
runtime, have none and fail closed like any unreviewed platform:

| Lock key | Wheel | SHA256 |
|---|---|---|
| `win_amd64` | `terrio-0.15.0+clb2e4bfa3.1-cp310-abi3-win_amd64.whl` | `88a2cbab2a6a23e8636bc2f15fa546a1c02f24bfade372e1abf3e2c69bea0e40` |
| `linux_x86_64` | `terrio-0.15.0+clb2e4bfa3.1-cp310-abi3-manylinux_2_17_x86_64.manylinux2014_x86_64.whl` | `243ba3368aea36cdd4680bf2983abfdd1ad3cc6e958980fda99b4745631885c1` |

```sh
python scripts/terrio_release_assets.py wheel --destination <new-dir>   # this interpreter's platform
python -m pip install --no-deps <new-dir>/terrio-*.whl                 # then numpy, affine
```

The acquirer downloads the exact committed filename and refuses any byte that
does not match `pipeline/common/terrio-release.lock.json`. Install into a
dedicated environment with GDAL >= 3.8 (conda-forge works on every platform;
CI uses GDAL 3.13.3). Linux arm64, macOS, musllinux, Windows ARM64 and other
platforms have no reviewed artifact: use the explicit GDAL controls there.

`pipeline/common/terrio-python.lock.json` (schema 2) holds one Python inventory
and one native extension per platform (`_terrio.pyd` on Windows,
`_terrio.abi3.so` on Linux). The 61 Python files are byte-identical on both
platforms -- they are the `2e4bfa3` blobs as a `core.autocrlf=true` checkout
writes them (CRLF), which is what both artifacts were built from.
`require_terrio()` selects the entry for `sys.platform`/`platform.machine()`,
checks every locked Python file and the actual loaded extension, refuses a
competing ABI-qualified extension or another platform's artifact, and fails
closed on an unreviewed platform. Missing/DLL/ABI import failures name the
explicit `--writer-backend gdal` and `--backend gdal` controls.
`platform_view()` reproduces the exact schema-1 inventory each wheel embeds as
`terrio-source.json`; for `win_amd64` it is byte for byte the object the
Windows wheel and runtime bundle were made from.

### How the wheels were built

Both are Cargo dev-profile builds (`debug = 0`, openjp2 optimized), like for
like with the previous runtime's, not Terrio's upstream release or `wheel`
profile: `maturin 1.15.0 build --profile dev --locked`, rustc 1.99.1, PyO3
abi3-py310, no optional features, from a `core.autocrlf=true` checkout of
`2e4bfa3`. Windows: built on a CLB workstation. Linux x86_64: built on the CLB
Slurm cluster under Apptainer in
`quay.io/pypa/manylinux2014_x86_64@sha256:dc58399aca4cfb0de257f92e2de71b4f8421e60cce8542fcd5e28df0c0760942`
-- the image `.github/workflows/terrio-native-wheels.yml` (PyO3/maturin-action,
`manylinux: auto`) used for the 9c644f4 Linux wheel -- at that job's workspace
path (Slurm job 125435; the e1550ce wheel was job 123081, the c14a92e wheel job 77475, the 7f1996f wheel job 72870). `scripts/build_terrio_wheel.py from-maturin` then
repackaged each result only after checking that its Python files are the locked
bytes, that it has exactly one native extension and nothing vendored, and that
its licenses match the reviewed web-lock bytes. Both wheels have the same
layout, METADATA, licenses and RECORD scheme; METADATA declares
`MIT AND MPL-2.0 AND Apache-2.0`, Terrio's own expression (until `c14a92e` the
packager wrote `MIT AND MPL-2.0`). Unoptimized dev-profile extensions
are large (293.9 MB on Windows, where symbols live in a `.pdb`; 658.3 MB on
Linux, where they stay in the binary; 292.0 MB and 654.7 MB at `e1550ce`).

Both wheels were repackaged on the Windows workstation. `from-maturin` output
depends on the host that runs it in one header field only: Python's `zipfile`
records the creating system (0 on Windows, 3 elsewhere) in every entry.
Repackaging the same maturin builds on Linux gives byte-identical entries but
different wheel digests (measured for the 7f1996f wheels); a CI rerun reports
those, with `matches_reviewed_entry: true` (that compares the native extension).

The workflow builds both platforms again as a reproducibility observation
(`matches_reviewed_entry`). Windows links embed a timestamp and paths, so the
Windows native is not expected to repeat across machines. A different digest is
never a replacement: it needs a new reviewed identity, never these names.

### What CI proves on each platform

`tests.yml` job `native` runs on ubuntu x86_64 and Windows: acquire the wheel
by committed digest, run the guard,
the whole pipeline suite with GDAL, `tests/terrio-publication.py` (exact
Terrio-vs-GDAL PMTiles RGBA, coverage, zooms and bounds on the dry / one-pixel
/ edge / off-grid / partial-alpha fixtures; exact DEFLATE COGs; each LERC COG
within the unchanged 0.01 + one-ULP bound of its exact supplied arrays;
failure atomicity) and `tests/terrio-synthetic-default.py` (omitted-backend
default dispatch on a synthetic EPSG:2277 grid). `native-identity` then holds
the Linux wheel's Terrio tiles to the Windows wheel's: a difference where the
tilers received identical input fails, and byte-identical Terrio RGBA counts as
identity even where the input differs GDAL-side. Linux x86_64's tiler input has
always differed from Windows' in the last bits of the geotransform (3.4e-18 and
7.1e-15 here; macOS x86_64 used to supply the identical-input comparison). With
the `7f1996f` wheels all 34 synthetic Terrio tiles were byte-identical across the
two platforms, as were GDAL's. With the `c14a92e` wheels the same holds: a
Linux x86_64 run of the `native` steps on the CLB Slurm cluster (job 77477,
GDAL 3.13.3) finds all synthetic Terrio tiles byte-identical to the Windows
wheel's, with the tiler input again differing only in the geotransform. With
the `e1550ce` wheels it holds again (Slurm job 123175, GDAL 3.13.3: both
profiles "Terrio output byte-identical to the reviewed Windows wheel (tiler
input differs: geotransform)"; the whole Linux `pipeline`, `assets` and
`native` step set passes), and with the `2e4bfa3` wheels (Slurm job 125472,
GDAL 3.13.3: both profiles byte-identical to the Windows wheel's Terrio output,
tiler input differing in the geotransform; the same step set passes).

### Moving from `e1550ce` to `2e4bfa3`: decoded parity

Measured on Windows with GDAL 3.13.3, `e1550ce` wheel and WASM against
`2e4bfa3`'s on the same inputs, comparing decoded values (PMTiles tiles
decoded to RGBA; GeoTIFF bands and every overview read through GDAL):

- Real pilot: all 72 profiles, 916 tiles, 0 of 60,030,976 pixels differ, and
  all 72 Terrio archives are byte-identical to `e1550ce`'s. The
  Terrio-vs-GDAL gate (`tests/terrio-real-publication.py all`) passes with
  max channel delta 0.
- Synthetic publication (`tests/terrio-publication.py`): every output,
  COGs, supplied-overview TIFFs and PMTiles, is byte-identical.
- Synthetic default dispatch (`tests/terrio-synthetic-default.py`): COGs and
  supplied overviews byte-identical; the two PMTiles archives differ by one
  8-bit level in 18,847 and 41,959 RGB pixels (alpha, coverage, zooms and
  bounds equal). These are exactly the pixels in which `e1550ce` differed
  from GDAL: upstream #2150 made GDAL 3.13's resampling Terrio's default, and
  the `2e4bfa3` tiles now equal GDAL 3.13.3's exactly (0 differing pixels).
  With `TERRIO_GDAL_COMPAT=3.12` all 43 synthetic outputs are byte-identical
  to `e1550ce`'s. The viewer does not set the variable.
- Browser decoder: `openMultidim` on the six accepted fixtures and the three
  real NetCDF files gives the same array paths, attributes and their order,
  shapes, dimensions, values and per-flow slices as `e1550ce`'s WASM.

`OVERVIEW_RESAMPLING=AVERAGE` is still accepted at `2e4bfa3` and still changes
the overview zooms; an unknown tile option is still refused.

### Moving from `c14a92e` to `e1550ce`: decoded parity

Measured on Windows with GDAL 3.13.3, old wheel against new on the same
inputs, comparing **decoded** values (PMTiles tiles decoded to RGBA; GeoTIFF
bands and every overview read through GDAL), not compressed bytes:

- Synthetic publication and default-dispatch outputs: every COG and supplied-
  overview GeoTIFF is byte-identical. Every Terrio PMTiles archive decodes
  identically (100 tiles; 0 of 6,422,530 pixels differ; coverage, zooms and
  bounds equal) but none is byte-identical: Terrio 0.15 encodes its PNG tiles
  differently, and the archives are smaller.
- Real pilot: all 72 profiles, 916 tiles, 0 of 60,030,976 pixels differ from
  the `c14a92e` Terrio archives, which are 8.2% larger in total (5,345,584 vs
  4,907,885 bytes); the Terrio-vs-GDAL gate (`tests/terrio-real-publication.py
  all`) passes with max channel delta 0.
- Browser decoder: `openMultidim` on the six accepted fixtures and the three
  real NetCDF files gives the same array paths, attributes and their order,
  shapes, dimensions, values and per-flow slices as `c14a92e`'s WASM.

`depth_pmtiles.py` still passes `OVERVIEW_RESAMPLING=AVERAGE` beside
`RESAMPLING=BILINEAR`. That is a CLB fork option of the tile writer, kept in
`e1550ce` (`TileWriteOptions::set` in `crates/terrio/src/tiles/mod.rs`), and it
changes the output: without it the overview zooms are resampled bilinearly.
Upstream Terrio 0.15 has no such option and rejects unknown tile options, so
a future pin to upstream needs a replacement proven against the real pilot.

The COG writer passes no `COG_OVERVIEW_POLICY` (`pipeline/fim1d/terrio_cog.py`).
The supplied overview arrays have GDAL's ceil sizes. Terrio 0.9.0's default
policy (GDAL 3.13's floored halving) refused them on all 72 real-pilot COGs, so
the 0.9.0 pin passed `SOURCE`. Terrio 0.10.0's default writes supplied arrays
of either size as they are: with and without `SOURCE`, all 72 real-pilot COGs
(288 levels) and every synthetic publication COG are byte-identical, so pixels,
masks and metadata are too. The writer report's `source_commit` is read from
the Python lock rather than written as a literal.

Reported, not gated: on the smooth synthetic gradient, Terrio and GDAL differ
by one 8-bit level in some bilinear/average-resampled RGB pixels (18,847 and
41,959 pixels over two 17-tile profiles, measured with the `7f1996f` wheels on
Windows and Linux x86_64 and unchanged with the `c14a92e` Windows wheel, whose
synthetic tiles and COGs are byte-identical to `7f1996f`'s, and with the
`e1550ce` wheels on both platforms, whose tiles decode identically to
`c14a92e`'s; alpha, coverage, zooms and bounds exact). With the `2e4bfa3`
wheel (Windows) the difference is gone: Terrio's default resampling follows
GDAL 3.13 (upstream #2150), and both profiles' tiles equal GDAL 3.13.3's
exactly. The
previous runtime gave 18,783 and 41,904: Terrio 0.9.0 keeps upstream's
grid-invariant warp sampling in the tile writer (maintainer decision,
2026-11-21), which moves 339 synthetic-profile pixels by one level and changes
those profiles' per-tile digests. `TERRIO_WARP_GRID=GDAL` reproduces the
previous wheel's tiles exactly, and the 72-archive real pilot is identical
either way. The GDAL comparison was already inexact with the previous wheel,
and it is the GDAL reference that moved, not Terrio: on identical colourised input the
previous reviewed wheel's tiles were byte-stable and matched GDAL 3.10.1 exactly (0 / 0
differing pixels), while GDAL 3.13.3's own tiles differ from 3.10.1's in all 17.
Parity against GDAL, including the 72-archive pilot corpus measured with 3.13.3,
is parity with a reference that itself drifts between GDAL releases. The accepted exact gates
remain the synthetic fixtures above and the 72-archive real-pilot corpus. With
the previous runtime on arm64, both backends' archives differed from x86_64
together (20 tiles instead of 17), which is GDAL-side floating point upstream of
the tilers; arm64 is not a reviewed platform since 0.9.0.

## Rebuilding

In the pinned CLB Terrio checkout, use locked Cargo dependencies and
`node js/build.mjs --target web --out-dir pkg-viewer-2e4bfa3 --no-default-features --features netcdf-hdf5`
(single-threaded, `wasm-release` profile). See Terrio `docs/scientific-wasm-build.md`.
Retained tools were rustc 1.99.1 and wasm-pack 0.15.0. The lock verifies output bytes; this is not a hermetic compiler
build claim. Different bytes require a new reviewed artifact identity/digest.
`build_terrio_wheel.py wrap` wraps the existing native artifact, preserving its bytes,
with fixed ZIP timestamps/order/permissions and valid RECORD/license paths.
The draft contains preparation candidates and does not deploy a public app.
