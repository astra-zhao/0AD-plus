# 0 A.D. Introductory Information

[![FreeBSD Build Status](https://jenkins.wildfiregames.com/job/0ad-freebsd/job/main/badge/icon?subject=FreeBSD&style=plastic)](https://jenkins.wildfiregames.com/job/0ad-freebsd/job/main/)
[![Linux Build Status](https://jenkins.wildfiregames.com/job/0ad-linux/job/main/badge/icon?subject=Linux&style=plastic)](https://jenkins.wildfiregames.com/job/0ad-linux/job/main/)
[![macOS Build Status](https://jenkins.wildfiregames.com/job/0ad-macos/job/main/badge/icon?subject=macOS&style=plastic)](https://jenkins.wildfiregames.com/job/0ad-macos/job/main/)
[![Windows Build Status](https://jenkins.wildfiregames.com/job/0ad-windows/job/main/badge/icon?subject=Windows&style=plastic)](https://jenkins.wildfiregames.com/job/0ad-windows/job/main/)

[![Game References Checks Status](https://gitea.wildfiregames.com/0ad/0ad/actions/workflows/checkrefs.yml/badge.svg?branch=main)](https://gitea.wildfiregames.com/0ad/0ad/actions?workflow=checkrefs.yml)
[![Pre-commit Checks Status](https://gitea.wildfiregames.com/0ad/0ad/actions/workflows/pre-commit.yml/badge.svg?branch=main)](https://gitea.wildfiregames.com/0ad/0ad/actions?workflow=pre-commit.yml)

[![Bi-Weekly Bundles Status](https://jenkins.wildfiregames.com/job/0ad-bundles/badge/icon?subject=Bi-Weekly%20Bundles&style=plastic)](https://jenkins.wildfiregames.com/job/0ad-bundles)
[![Technical Docs Status](https://jenkins.wildfiregames.com/job/0ad-technical-docs/badge/icon?subject=Technical%20Docs&style=plastic)](https://docs.wildfiregames.com/)
[![Nightly Build Status](https://jenkins.wildfiregames.com/job/0ad-nightly/badge/icon?subject=Nightly%20Build&style=plastic)](https://gitea.wildfiregames.com/0ad/0ad/wiki/NightlyBuild)

0 A.D. (pronounced "zero ey-dee") is a free, open-source, cross-platform
real-time strategy game of ancient warfare.

This is currently an incomplete, under-development version of the game.
We're always interested in getting more people involved, to help bring the game
towards completion and to share the interesting experience of developing a
project of this scope.

There are several ways to contact us and find more information:

- Web site: https://play0ad.com/
- Forums: https://www.wildfiregames.com/forum/
- Gitea (development info, bug tracker): https://gitea.wildfiregames.com/
- IRC: #0ad on irc.quakenet.org

## Running precompiled binaries on Windows

A precompiled, ready-to-play development version of the game is available from
a checkout of the `nightly-build` SVN repository. If you are using the git
repository, you have to follow [the steps below](#compiling-the-game-from-source-code).

In a checkout of the `nightly-build` SVN repository, open the "binaries\system" folder.

- To launch the game: Run pyrogenesis.exe
- To launch the map editor: Run Atlas.bat or "pyrogenesis.exe -editor"

## Compiling the game from source code

The instructions for compiling the game on Windows, Linux and OS X are at
[BuildInstructions](https://gitea.wildfiregames.com/0ad/0ad/wiki/BuildInstructions).

## Reporting problems

Bugs should be reported on Gitea. For information on reporting problems
and finding logs, see [ReportingErrors](https://gitea.wildfiregames.com/0ad/0ad/wiki/ReportingErrors).

## Contributing Code

If you want to help out programming for the game, have a look at
[GettingStartedProgrammers](https://gitea.wildfiregames.com/0ad/0ad/wiki/GettingStartedProgrammers)
or contact us on #0ad-dev on irc.quakenet.org

## Contributing Artwork

If you want to make artwork for the game, have a look at
[For Artists](https://gitea.wildfiregames.com/0ad/0ad/wiki#for-artists)
or visit [the forums](https://www.wildfiregames.com/forum).

## Translating

You can help translating the game at https://www.transifex.com/projects/p/0ad
for more information, see [Localization](https://gitea.wildfiregames.com/0ad/0ad/wiki/Localization)

---

## 0AD-plus: Building on macOS (Apple Silicon, Xcode 26+)

This fork adds patches needed to build 0 A.D. 0.28.0 on **Mac mini M4** with
**Xcode 26** / Command Line Tools 21. The full forensic build log (every error
hit and how it was fixed) lives in [`BUILD_LOG.md`](./BUILD_LOG.md).

### Prerequisites

```sh
# Build toolchain
brew install cmake pkg-config autoconf automake libtool nasm wget rust cbindgen

# Full Xcode (required by MoltenVK's xcodebuild; CLT alone is not enough)
# - Install Xcode from the App Store
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -license accept
sudo xcodebuild -runFirstLaunch
```

You also need the **game data tarball** (`0ad-0.28.0-unix-data.tar.xz`) from
the official downloads — `public.zip` and the `mod` mod are NOT in this
repository (they live in a separate ~1.4 GB tarball and are CC-BY-SA art that
is distributed independently). Extract it on top of the checkout so that
`binaries/data/mods/public/public.zip` exists before launching the game.

### Build (one shot)

If your network to GitHub / archives.boost.io / etc. is unstable, export an
HTTPS proxy first so every `curl` invocation inside the build scripts picks it
up automatically:

```sh
export http_proxy=http://127.0.0.1:7897
export https_proxy=http://127.0.0.1:7897
export all_proxy=http://127.0.0.1:7897
```

Then:

```sh
# 1. Third-party dependencies + bundled libs (SpiderMonkey, MoltenVK, Premake,
#    FCollada, NVTT, cxxtest). Takes 30–60 min the first time.
cd libraries
./build-macos-libs.sh -j$(sysctl -n hw.ncpu)

# 2. Premake → makefiles
cd ../build/workspaces
./update-workspaces.sh -j$(sysctl -n hw.ncpu)

# 3. Engine
cd gcc
make -j$(sysctl -n hw.ncpu) config=release

# 4. Run
cd ../../../binaries/system
./pyrogenesis
```

### What this fork patches

- **`libraries/source/spidermonkey/patches/FixLinkerProbeXcode26.diff`** —
  SpiderMonkey 128's linker auto-detection (`select_linker_tmpl` in
  `build/moz.configure/toolchain.configure`) fails on Xcode 26 because
  `clang -Wl,-v` (no input file) exits non-zero even when it does emit
  `@(#)PROGRAM:ld` on stderr. The patch relaxes the fallback condition to
  accept ld64 based on stderr content alone, ignoring the exit code.
- **`libraries/build-macos-libs.sh`** (wxWidgets section) — strips the
  deprecated `-framework AGL` from generated `wx-config` output. Apple's
  `AGL.framework` was removed long ago and the Xcode 26 SDK no longer ships
  it, which would otherwise break linking `libAtlasUI.dylib`.

### What's NOT in the repo (and why)

- `binaries/data/mods/public/public.zip` (3.5 GB, CC-BY-SA art data)
- `binaries/data/mods/mod/mod.zip` (101 MB, bootstrap mod)
- `binaries/system/*` (engine + library build outputs)
- `libraries/macos/` (third-party deps built by `build-macos-libs.sh`)
- `libraries/source/spidermonkey/mozjs-*.tar.xz` (144 MB SpiderMonkey source
  tarball; the build script fetches it on demand) and its build outputs

These are all reproducible from the build scripts or from the upstream
distribution tarballs. See `.gitignore` for the full list.

