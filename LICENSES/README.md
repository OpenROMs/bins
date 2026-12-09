# Third-Party Licenses

This repository tracks pre-compiled binaries from the following third-party
projects. Each binary is subject to its own open-source license. The license
column matches the `license` field in `manifest.json` verbatim.

| Binary | License | Upstream Source Repo | Notes |
|--------|---------|----------------------|-------|
| chdman | GPL-2.0-or-later OR BSD-3-Clause | [OpenROMs/chdman](https://github.com/OpenROMs/chdman) | Standalone MAME 0.289 extraction (upstream [mamedev/mame](https://github.com/mamedev/mame)) |
| chdman-simd | GPL-2.0-or-later OR BSD-3-Clause | [OpenROMs/chdman-simd](https://github.com/OpenROMs/chdman-simd) | Optional x86_64 SIMD build of the MAME 0.289 extraction with the `ClausValcaTD/chdman-simd` patchset |
| ecm | GPL-2.0-only | [OpenROMs/ecm](https://github.com/OpenROMs/ecm) | Upstream project `kidoz/ecm`, released as `OpenROMs/ecm` |
| unecm | GPL-2.0-only | [OpenROMs/ecm](https://github.com/OpenROMs/ecm) | Same upstream project as `ecm` |
| maxcso | ISC | [unknownbrackets/maxcso](https://github.com/unknownbrackets/maxcso) | Upstream ISC license |
| nintool | GPL-2.0-or-later | [OpenROMs/nintool](https://github.com/OpenROMs/nintool) | Replaces `nodtool`; reads nod's containers via a vendored `libnod` |
| xdelta3 | Apache-2.0 | [jmacd/xdelta](https://github.com/jmacd/xdelta) | Upstream Apache-2.0 license |

The license strings above are taken from `manifest.json`. Where the manifest
holds an SPDX expression (for example `MIT OR Apache-2.0`) both options are
listed. Upstream `LICENSE` files are not vendored in this repository; consult
the linked upstream repositories for the full license text.
