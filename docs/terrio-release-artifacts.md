# Reviewed Terrio candidate artifacts

The runtime locks name tag `viewer-runtime-c14a92e`: CLB Terrio 0.10.0,
`c14a92edeba65132a2e2fccd52132c666fda9319` (CLB fork `main`). **Its assets are
built and verified but not uploaded**: no draft exists yet, so the names below
resolve on GitHub only once the maintainer creates the draft and uploads these
exact files (sizes and digests as listed). Until then acquire them offline with
`--archive` / `--wheel`. Asset IDs are not recorded in the lock (no code reads
them); note them here when uploaded. The previous runtimes' releases,
`viewer-runtime-7f1996f` (published 2026-11-22) and the `viewer-runtime-9c644f4`
draft, are kept unchanged for rollback.
The checked-in `pipeline/common/terrio-release.lock.json` records actual archive
and wheel digests separately from the complete inner web/Python locks. Draft
preparation is not a public application deployment or a production release.

From a fresh checkout with authenticated GitHub CLI (same-repository draft-capable access):

```sh
python scripts/terrio_release_assets.py acquire --sha256 8132043b5e78113c6dc9b121f6f2dc98d9c1708ee8e2ed0bfae58f67ed8c5962 --destination .terrio-validation/runtime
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

The bundle `terrio-viewer-runtime-c14a92e.zip` is 209127309 bytes, 71 entries,
SHA256 `8132043b5e78113c6dc9b121f6f2dc98d9c1708ee8e2ed0bfae58f67ed8c5962`. It
contains `web/` (the nine locked files, including the wasm-bindgen snippet),
`python/terrio/` (55 Python files, `_terrio.pyi`, `py.typed` and the Windows
extension), three license/notice files and a complete manifest.
Entry/file/total/manifest limits are 1024 / 192 MiB / 256 MiB / 1 MiB,
justified by the 190723072-byte extension (181.9 MiB, close to the per-file
cap; a larger dev-profile extension needs the cap revisited) plus 15571163-byte
WASM. Traversal, case aliases, drive/ADS paths, symlinks,
special files, encryption and unsupported codecs are rejected. Parent paths
remain caller-controlled; do not permit concurrent untrusted parent mutation.
A later importer failure leaves verified directories for inspection.

The native publication wheels are separate assets, one per reviewed platform
(Windows AMD64 and Linux x86_64 since 0.9.0); names, sizes and digests are in
`pipeline/common/terrio-release.lock.json` (`wheels`) and the table in
[terrio-assets.md](terrio-assets.md):

| Asset | Bytes | SHA256 | Asset ID |
|---|---:|---|---:|
| `terrio-0.10.0+clbc14a92e.1-cp310-abi3-win_amd64.whl` | 192512852 | `406aa846ea500e6515eb2473693720157838479a98b1be377a0bea9d3cd261cf` | not uploaded |
| `terrio-0.10.0+clbc14a92e.1-cp310-abi3-manylinux_2_17_x86_64.manylinux2014_x86_64.whl` | 403615440 | `b2ef0b007a82213e32f8a0972270eacb6b249c4413bbfbfea2025d7d83ad53d9` | not uploaded |

`python scripts/terrio_release_assets.py wheel --destination <new-dir>
[--platform KEY]` downloads the exact committed filename with authenticated
`gh`, checks size and SHA256 before naming it, and refuses an existing
destination; `--wheel PATH` does the same offline. Both wheels were compiled
from `c14a92e` in the Cargo dev profile and repackaged by
`build_terrio_wheel.py from-maturin` (Windows on a CLB workstation, Linux x86_64
on the CLB Slurm cluster in the workflow's pinned manylinux2014 image; see
terrio-assets.md), checked (digest, RECORD, Python files byte-identical between
the two wheels, licenses, architecture, no vendored libraries); they are to be
uploaded as new assets. Each wheel's embedded `terrio-source.json` equals the committed
lock's `platform_view()` for its platform. The guard verifies the actual loaded native origin and inventory per
platform; another platform's or an unreviewed ABI-qualified extension is refused.

The draft also carries three acceptance inputs used by the Safari acceptance
workflow (`acceptance-filter_depth_wb-2427467.nc`, `acceptance-fixture-*.nc`),
pinned in `tests/safari_acceptance/inputs.json`. They are test data, not runtime,
and byte-identical to the copies on `viewer-runtime-9c644f4` and
`viewer-runtime-7f1996f`; they are to be re-attached to the new draft
(`fetch_inputs.py` names it). Safari acceptance has not been run against the
0.9.0 or 0.10.0 runtime.

Reproduction tools package existing reviewed inputs without recompiling:
`scripts/terrio_release_assets.py bundle --web <reviewed-web> --python <reviewed-python-package>
--output <new-zip> --compression stored` and
`scripts/build_terrio_wheel.py wrap <reviewed-python-package> <license-root> <new-output-dir>`
and `scripts/build_terrio_wheel.py from-maturin ...` for maturin builds (the
0.9.0 and 0.10.0 wheels; it refuses Python bytes that differ from the lock).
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
superseded; the 0.9.0 and 0.10.0 wheels were only ever packaged at revision `.1`.
