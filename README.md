# Zealium Browser

A Chromium build for Zealium, tuned so the browser, the machine and the exit IP tell one story. The engine that drives it lives in [SrRenks/zealium](https://github.com/SrRenks/zealium).

Status: skeleton. No binary is published yet. The first milestone is a Linux x86_64 spike that measures whether engine-level fingerprint changes move the doctor score enough to justify a maintained build.

## What lands here

- `patches/` the patch stack applied to a pinned Chromium tag
- `build/` GN arguments and packaging scripts per platform
- `.github/workflows/` rebase, build, sign and release jobs
- `manifest/` the release manifest read by `zealium install --browser zealium`

Releases are GitHub Release assets with SHA-256 digests and a signed manifest. Binaries are never committed.

## Not affiliated

Zealium Browser is based on Chromium and is not affiliated with Google or the Chromium project. Chromium source keeps its BSD 3-Clause license and third-party notices. Scripts and documentation in this repository are MIT.

## Scope

The build does not claim to be Google Chrome. It reports Chromium brands on the wire because that is what it is, and Zealium refuses a Chrome identity on this binary.