# Reviewed Terrio candidate artifacts

The runtime locks name tag `viewer-runtime-2e4bfa3`: CLB Terrio 0.15.0,
`2e4bfa30f760b11e8a0f8d0cf6d13a4b442c429c` (CLB fork `main` after fork PR #89,
the sync with upstream `main` `24ced228`). **Its assets are uploaded to an
unpublished draft release of that tag** with exactly the sizes and digests
listed; the maintainer publishes it. Offline acquisition with `--archive` /
`--wheel` applies the same checks. Asset IDs are not recorded in the lock (no
code reads them). The previous runtimes' releases, `viewer-runtime-7f1996f`
(published 2026-11-22) and the unpublished `viewer-runtime-e1550ce` and
`viewer-runtime-9c644f4` drafts, are kept unchanged for rollback; this pin
supersedes the `e1550ce` draft, and the `c14a92e` (0.10.0) assets were built
but never uploaded.
The checked-in `pipeline/common/terrio-release.lock.json` records actual archive
and wheel digests separately from the complete inner web/Python locks. Draft
preparation is not a public application deployment or a production release.

From a fresh checkout with authenticated GitHub CLI (same-repository draft-capable access):

```sh
python scripts/terrio_release_assets.py acquire --sha256 2c7777e3852cab91ad02917106788d75a3456da36bba68ab06f1e85f30b7712c --destination .terrio-validation/runtime
python -m pipeline.fim2d.site <nc-directory> --out <site-directory>
python -m pipeline.fim2d.validate <site-directory> --deep
```

The acquirer downloads the exact named asset from
`CLB-Engineering-Corporation/ras2fim-viewer-wasm`, verifies the externally pinned
archive SHA256, validates its complete inventory and both inner locks, stages
safe extraction, then imports the web package into the verified cache. Default
site builds copy only verified assets, record provenance and fail on unavailable
or altered bytes. No decoder downgrade occurs. `--archive PATH` supports offline
acquisition with the same digest. Existing destinations are refused and preserved.
`TERRIO_ASSET_CACHE` selects a fresh cache when validating independence from local
state. The dedicated CI asset job uses an ephemeral contents-write token for GitHub draft
visibility, as do `native` (per-platform wheels) and the Safari acceptance
session job (inputs); all other jobs remain read-only. No persistent OAuth token is copied
into secrets. Fork PR tokens retain GitHub's read-only cap and cannot silently
bypass the default gate. CI uses the committed digest , never a digest
fetched beside the download; pinned default-site validation is required by all-green.

The bundle `terrio-viewer-runtime-2e4bfa3.zip` is 313530771 bytes, 78 entries,
SHA256 `2c7777e3852cab91ad02917106788d75a3456da36bba68ab06f1e85f30b7712c`. It
contains `web/` (the ten locked files, including the two wasm-bindgen snippets),
`python/terrio/` (61 Python files, `_terrio.pyi`, `py.typed` and the Windows
extension), three license/notice files and a complete manifest.
Entry/file/total/manifest limits are 1024 / 320 MiB / 384 MiB / 1 MiB,
justified by the 293866496-byte extension (280.3 MiB; 278.5 MiB at `e1550ce`,
181.9 MiB at `c14a92e`, when the caps were 192 / 256 MiB) plus 16490294-byte WASM. Traversal, case aliases, drive/ADS paths, symlinks,
special files, encryption and unsupported codecs are rejected. Parent paths
remain caller-controlled; do not permit concurrent untrusted parent mutation.
A later importer failure leaves verified directories for inspection.

The native publication wheels are separate assets, one per reviewed platform
(Windows AMD64 and Linux x86_64 since 0.9.0); names, sizes and digests are in
`pipeline/common/terrio-release.lock.json` (`wheels`) and the table in
[terrio-assets.md](terrio-assets.md):

| Asset | Bytes | SHA256 | Asset ID |
|---|---:|---|---:|
| `terrio-0.15.0+clb2e4bfa3.1-cp310-abi3-win_amd64.whl` | 295944674 | `88a2cbab2a6a23e8636bc2f15fa546a1c02f24bfade372e1abf3e2c69bea0e40` | draft, not recorded |
| `terrio-0.15.0+clb2e4bfa3.1-cp310-abi3-manylinux_2_17_x86_64.manylinux2014_x86_64.whl` | 660401974 | `243ba3368aea36cdd4680bf2983abfdd1ad3cc6e958980fda99b4745631885c1` | draft, not recorded |

`python scripts/terrio_release_assets.py wheel --destination <new-dir>
[--platform KEY]` downloads the exact committed filename with authenticated
`gh`, checks size and SHA256 before naming it, and refuses an existing
destination; `--wheel PATH` does the same offline. Both wheels were compiled
from `2e4bfa3` in the Cargo dev profile and repackaged by
`build_terrio_wheel.py from-maturin` (Windows on a CLB workstation, Linux x86_64
on the CLB Slurm cluster in the workflow's pinned manylinux2014 image; see
terrio-assets.md), checked (digest, RECORD, Python files byte-identical between
the two wheels, licenses, architecture, no vendored libraries) and uploaded as
new draft assets. Each wheel's embedded `terrio-source.json` equals the committed
lock's `platform_view()` for its platform. The guard verifies the actual loaded native origin and inventory per
platform; another platform's or an unreviewed ABI-qualified extension is refused.

The draft also carries three acceptance inputs used by the Safari acceptance
workflow (`acceptance-filter_depth_wb-2427467.nc`, `acceptance-fixture-*.nc`),
pinned in `tests/safari_acceptance/inputs.json`. They are test data, not runtime,
and byte-identical to the copies on `viewer-runtime-9c644f4`,
`viewer-runtime-7f1996f` and `viewer-runtime-e1550ce`; they are re-attached
unchanged to the `2e4bfa3` draft (`fetch_inputs.py` names it). Safari
acceptance has not been run against the 0.9.0, 0.10.0 or either 0.15.0
runtime.

Reproduction tools package existing reviewed inputs without recompiling:
`scripts/terrio_release_assets.py bundle --web <reviewed-web> --python <reviewed-python-package>
--output <new-zip> --compression stored` and
`scripts/build_terrio_wheel.py wrap <reviewed-python-package> <license-root> <new-output-dir>`
and `scripts/build_terrio_wheel.py from-maturin ...` for maturin builds (the
0.9.0, 0.10.0 and 0.15.0 wheels; it refuses Python bytes that differ from the lock).
Stored ZIP entries have fixed timestamps/order/permissions. The wheel RECORD
covers every payload. Deflated bundle mode additionally depends on zlib version.
This is artifact verification/repacking, not a hermetic compiler-build claim.
Synthetic tests cover digest/inner-inventory failures, safe extraction, cap and
path refusals, deterministic outputs and wheel RECORD/license preservation.

A source-locked byte-identical rebuild is required before replacing any artifact
lock. Keep previous locks/assets for rollback. Do not overwrite candidate assets
in place; a changed artifact needs a new reviewed tag/digest. Final adoption QAQC
records exact draft asset IDs/locations, fresh acquisition and browser evidence.


Packaging revision `.1` (`REVISION` in `build_terrio_wheel.py`, shared by every
platform's wheel) writes License-File paths relative to the `.dist-info/licenses/`
directory as required by the
[wheel specification](https://packaging.python.org/en/latest/specifications/binary-distribution-format/).
A regression resolves every declared license path. For `9c644f4` it corrected an
earlier revision-0 Windows wheel, which remains in that draft's audit trail as
superseded; the 0.9.0, 0.10.0 and both 0.15.0 wheels were only ever packaged at revision `.1`.
