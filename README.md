# gridaze / third-party-sources

Corresponding source for the third-party tools bundled with Gridaze
(https://gridaze.com). Unmodified upstream release tarballs, hosted for GPL compliance.

Release: **v1** — https://github.com/gridaze/third-party-sources/releases/tag/v1

| file                     | sha256                                                           |
|--------------------------|------------------------------------------------------------------|
| ffmpeg-9.0.2.tar.xz      | 8c3850283eb25fa026482078a04051e0be17347b09ef81a0849bec15a96e002e |
| mkvtoolnix-104.0.tar.xz  | 8f07b39d6cea1aad029f253e0e6e6a54c0e0f3ba91bfc3b2157915630d48a62b |

Verify with `sha256sum -c SHA256SUMS`.

## What the binaries are

- **ffmpeg 9.0.2 / ffprobe 9.0.2** — gyan.dev "release essentials" static Windows x64 build,
  archive `ffmpeg-9.0.2-essentials_build.zip`,
  sha256 `60f467265b1e312373dbcd92200c2618a74850f98d3d078e94296bb3fa2047ba`,
  https://www.gyan.dev/ffmpeg/builds/packages/ffmpeg-9.0.2-essentials_build.zip
  (build string `9.0.2-essentials_build-www.gyan.dev`, ffmpeg commit `946fcce07b`,
  build scripts https://github.com/GyanD/codexffmpeg). Licence: GPL-3.0.
  Source: https://ffmpeg.org/releases/ffmpeg-9.0.2.tar.xz — same file as the asset below.
- **mkvmerge 104.0** — MKVToolNix official portable Windows 64-bit archive,
  `mkvtoolnix-64-bit-104.0.7z`,
  sha256 `4d14b615819d2e106893d68114e45f7bbe8092dcb4c7c3599a0c0a52313321a9`,
  https://mkvtoolnix.download/windows/releases/104.0/mkvtoolnix-64-bit-104.0.7z
  Licence: GPL-2.0-or-later. Source: https://mkvtoolnix.download/sources/mkvtoolnix-104.0.tar.xz —
  same file as the asset below.

The binary archives themselves are not stored here (they are in the installer payload); only
their hashes and upstream URLs are recorded in `VERSIONS.txt`.

## Written offer

For three years from 2026-12-27 we will supply the corresponding source on a physical medium for
no more than our cost of doing so: hello@gridaze.com.

## Dependency sources (`sources-deps/`)

The gyan.dev ffmpeg 9.0.2 essentials build statically links ~50 libraries. The build's
`README.txt` lists each; the corresponding source for every copyleft one (GPL / LGPL / MPL /
ambiguous dual-licence) is hosted as a `dep-*` asset in the same release **v1**, listed in
`VERSIONS.txt` under `sources-deps/` and hashed in `SHA256SUMS`. Permissive libraries
(BSD/MIT/ISC/zlib/FTL/Apache/public domain) carry no source duty and are listed in
`VERSIONS.txt` as "not required".

## Qt (MKVToolNix 104.0)

`mkvmerge.exe` in the MKVToolNix 104.0 Windows build statically links Qt 6.12.0 (LGPL-3.0).
The qtbase module source for the linked parts is hosted in release v1 as
`dep-qtbase-6.12.0.tar.xz` (sha256 `a951bd163c7b80fc6b8c88d7668fb56abf91c152373e13c10666763238131307`,
51,220,268 B; upstream https://download.qt.io/archive/qt/6.12/6.12.0/). Any other Qt module
source is available on request at hello@gridaze.com within the same three-year window.
