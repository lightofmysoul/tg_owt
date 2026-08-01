# libtgowt for ppa:lightofmysoul/tg

Ubuntu 26.04 (resolute) and 26.10 (stonking) packaging of tg_owt, Telegram's
WebRTC fork, for **amd64 + arm64**. Telegram Desktop needs it for calls and
screen sharing, and Ubuntu has not shipped it since it dropped `libtgowt` in
2023.

This branch (`tgowt_ubuntu`) *is* the source: a **native** package built from
the checked-out upstream tree with a `debian/` directory added. There are no
patches.

## Usage

```
./publish.sh --test-build --no-upload   # validate locally (~10 min)
./publish.sh                            # sign and upload
./publish.sh --help
```

All Debian work happens inside an Ubuntu podman container of the series being
built, so the host can be Gentoo.

## Why not Debian's package

Debian maintains `libtgowt`, and importing it works — but it is pinned to
upstream `d067233` (2025-11-17) with the newer commits carried as patches, and
its `+dfsg` repack must strip RNNoise because the trained model has no source
form. That costs the RNN voice-activity-detection path in WebRTC's AGC2.

Building the upstream tree directly turns out to be *simpler*, not harder:

- `cmake/external.cmake` already probes for system libraries. It takes
  `libabsl-dev` from 20260107 and `libsrtp2-dev` from 2.8.0, so stonking uses
  both and resolute, with libsrtp2 2.7.0, falls back to the bundled libsrtp.
  libyuv and sframe are always bundled upstream. **No unbundling patches.**
- One source fix: `vp9_frame_buffer_pool.cc` hands `absl::c_fill` a
  temporary span, which resolute's abseil 20260107 does not accept although
  upstream's version check admits it, so it calls `std::ranges::fill`.
- RNNoise builds as upstream ships it. **No stripping.**
- Debian's remaining patches target toolchains newer than resolute has
  (`Fix-building-with-GCC-16`, `Migrate-to-OpenSSL-4.0.0`) or architectures we
  do not build. **None needed.**

The resulting package is layout-identical to Debian's — same
`/usr/lib/<triplet>/libtg_owt.a`, same `cmake/tg_owt/` config, same include
tree — plus the 27 libyuv and 2 RNNoise headers Debian excludes. So anything
that build-depends on Debian's `libtgowt-dev` works against this unchanged.

## Moving to a newer upstream commit

Telegram Desktop pins an exact tg_owt commit in
`Telegram/build/prepare/prepare.py` (`stage('tg_owt', ...)` → `git checkout`).
Match it:

```
git fetch origin
git rebase <pinned-commit>              # onto the commit tdesktop pins
git submodule update --init src/third_party/libyuv src/third_party/sframe/src src/third_party/libsrtp
dch -v 0~git<YYYYMMDD>.<short-sha>+ppa1~resolute1 --distribution resolute "..."
./publish.sh --test-build
```

Use the commit's own date for `<YYYYMMDD>` so versions stay ordered.

## Bundled submodules

Only these three should be initialised:

| submodule | why |
|---|---|
| `src/third_party/libyuv` | upstream has no system-libyuv option |
| `src/third_party/sframe/src` | upstream has no system-sframe option |
| `src/third_party/libsrtp` | resolute's `libsrtp2-dev` is older than 2.8.0 |

`abseil-cpp` is deliberately left empty — the system copy is found instead,
and pulling it would only bloat the source tarball. `publish.sh` refuses to
run if a required one is missing.

## Version scheme

`0~git<date>.<short-sha>+ppa1~resolute1`

No hyphens: a native package version may not contain a Debian revision.
`+ppa1` marks it as ours. The changelog targets resolute; `publish.sh` uploads
the same version to stonking as `~stonking1`, which sorts above `~resolute1`, so
upgrading Ubuntu upgrades the package.

## Static library, no runtime package

`libtgowt-dev` ships a static library only. Telegram Desktop links it in, so
**bumping this package requires rebuilding telegram-desktop** — nothing picks
up the change automatically.

## Prerequisites

- `podman`, `git`, `gpg` on the host
- GPG key registered on Launchpad; fingerprint at the top of `publish.sh`
- The key must have **no passphrase**, or `debuild` hangs on pinentry inside
  the container
