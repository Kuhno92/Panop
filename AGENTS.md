# Panop — AI Agent Guide

Panop is a native IPTV player for Apple platforms (iOS 18+, iPadOS 18+, tvOS 18+, macOS 15+),
written in Swift 6 and SwiftUI. Playback runs through five interchangeable engines the user
picks in Settings: AVPlayer, VLCKit, LumeEngine, AetherEngine and KSPlayer (GPL-3.0, which
makes Panop GPL-3.0; see Licensing below).

`CLAUDE.md` is a symlink to this file. One guide, every agent.

---

## Current status

The repo is being built up in stages. **Only check off what actually exists**; do not assume a
command works because it is documented below.

- [x] Repo skeleton, docs, lint tooling, ADRs
- [x] `Packages/PanopKit`: PanopCore, PanopPlaylist, PanopPlayback, PanopXtream, PanopEPG, PanopCatalog, PanopDiscover, PanopSimkl (388 tests passing)
- [x] `Panop.xcodeproj` and the app target (builds and launches on **macOS and iOS**)
- [x] `SwiftDataCatalogStore` and the `PanopTests` target (460 tests, passing on macOS; the iOS and tvOS app-test runs last checked at 328)
- [x] Playback coordinator (portable, `PanopPlayback`) and the AVPlayer adapter. Channels play from the Live TV list. AVPlayer cannot read raw MPEG-TS, so those streams fall through to VLC; Xtream live streams play in AVPlayer directly because the panel offers HLS
- [x] VLCKit adapter (4.0.0-a24, the only SwiftPM line; an alpha). Plays raw MPEG-TS over HTTP, so M3U live streams now work, verified on real transport-stream bytes through the coordinator
- [x] LumeEngine adapter (submodule `vendor/LumeEngine`, pinned to v0.2.2, dynamic and embedded). Plays raw MPEG-TS and HLS; verified on macOS, iOS and tvOS. PiP and the AirPlay picker are wired for AVPlayer (iOS, macOS) but neither is seen working on a device 
- [x] Playlist import wired to the catalog container: add by Xtream login, M3U link or M3U file, Keychain credentials, background sync. The screens launch and are covered by service-level tests, but have not been driven by hand or by UI tests yet
- [x] VPN, two ways (Settings, Privacy; ADR 0013). **Require a VPN** holds all provider traffic while no VPN is active on the device. A **built-in WireGuard tunnel** (`Packages/PanopTunnel`, Go; wireguard-go over its userspace netstack with loopback SOCKS5 and HTTP proxies) sends Panop's own traffic through the person's own config, on iOS, tvOS and macOS, with no Network Extension. Verified on simulators (self-test on macOS, iOS, tvOS) and with fakes; verified against a real Proton free server from macOS (handshake in 3.6 s, exit address changes, ~150 Mbit/s; `PANOP_WG_CONF=.secrets/<file>.conf go test -run TestRealProvider -v` in `Packages/PanopTunnel/go`), **not yet on a real Apple TV or iPhone** (memory, suspension). LumeEngine and KSPlayer take the tunnel's proxy; AVPlayer, VLC and Aether were measured to ignore any proxy, so they play an address on this device that the tunnel's **relay** (`Packages/PanopTunnel/go/relay.go`) fetches through the VPN, rewriting HLS playlists. AirPlay does not work through the relay. The encryption is non-exempt, but `ITSAppUsesNonExemptEncryption` is deliberately not set: App Store Connect refuses `YES` without an encryption document's key, so each build's compliance questions are answered on the website (`docs/export-compliance.md`)
- [x] Discovery rails on Home, Movies and Series, computed on the device from the library and the viewing history (`PanopDiscover`, `Panop/Services/Discovery`; ADR 0008). Simkl is wired in (`PanopSimkl`: public trending list, device-flow sign-in, finished titles sent, the person's lists read) but **dormant until `SimklConfig.clientID` is set**, and none of it has run against Simkl's live API with an account

`docs/ROADMAP.md` is the full feature list, ordered into milestones and traced back to the
original requirements. **Check it before starting work**, and tick items there as they land.
It exists so that features raised once in conversation are not lost between sessions.

### Platform components and disk

iOS 26.5 and tvOS 26.5 are installed and verified: `Scripts/test-app.sh macos|ios|tvos` all run.
If a destination ever fails with "platform is not installed", that is an environment gap, never a
project fault. Check `xcodebuild -showdestinations`, then install it once:

```bash
xcodebuild -downloadPlatform tvOS     # ~8 GB, and it needs room to expand
```

Simulator runtimes are large. Before downloading a platform, check free space and drop runtimes
older than the deployment target, since a runtime below iOS 18 cannot run Panop at all:

```bash
xcrun simctl runtime list                 # sizes and identifiers
xcrun simctl runtime delete <identifier>  # proper removal; never rm -rf these
```

`~/Library/Developer/Xcode/iOS DeviceSupport` is also safe to delete and regenerates the next
time a physical device is connected.

---

## Setup

```bash
Scripts/setup.sh        # once after cloning. Installs git hooks, warms the vendored tools.
```

All developer tooling (SwiftLint, SwiftFormat, lefthook) is vendored through the root
`Package.swift` as SwiftPM plugins. **You need only Xcode's toolchain.** Do not add Homebrew,
Mint, or global installs to any script or CI job: the whole point is that every machine and
runner gets byte-identical tool versions, pinned in `Package.resolved`.

Note this machine's Homebrew is an Intel build at `/usr/local` and several of its binaries
fail with "bad CPU type" (`gh` and `timeout` among them). Do not reach for them.

---

## Commands

```bash
# Fast loop. Pure-logic tests, no simulator, seconds not minutes. Prefer this.
swift test --package-path Packages/PanopKit

# One target only
swift test --package-path Packages/PanopKit --filter PanopPlaylistTests

# Lint / format (setup.sh symlinks these into .build/tools/bin)
.build/tools/bin/swiftlint lint --strict --quiet
.build/tools/bin/swiftformat .

# Verify the core still builds off-Apple. Run before any PanopKit PR.
Scripts/check-portability.sh

# App build, all three platforms
Scripts/build-all-platforms.sh

# The Go tunnel framework (Packages/PanopTunnel/build, not committed). App scripts call ensure-tunnel.sh themselves.
# Open Panop.xcodeproj in Xcode only after it has run once, or the package cannot resolve.
Scripts/ensure-tunnel.sh                  # build it if missing or stale (fetches Go into .build/tools; minutes the first time)
Scripts/test-tunnel.sh [macos|ios|tvos]   # end-to-end self-test of the tunnel on the Mac or a simulator

# Parallel work: a worktree wired for hooks, submodules and a private DerivedData
Scripts/worktree.sh add feat/epg-parser
Scripts/worktree.sh remove feat/epg-parser

# App tests (SwiftData, so they cannot live in the portable package). ~10 s on macOS
Scripts/test-app.sh [macos|ios|tvos]

# The loop between edits: only the tests the change can affect (uncommitted files, or
# --since REV). Package change -> package tests; any app change -> macOS app tests (~30 s);
# a screen change -> that screen's UI suites on iOS. The full matrix is for the end of the work.
Scripts/test-changed.sh [--since REV] [--dry-run]

# Catalog import benchmarks: Release build, macOS, prints a results table
Scripts/test-app.sh --benchmark

# UI tests (PanopUITests: 25 on iOS, 12 on tvOS): drive the real screens, and the Apple TV remote, on a simulator.
# Minutes, not seconds. Not on macOS, which needs an accessibility grant given by hand.
Scripts/test-ui.sh [ios|tvos]
```

The UI tests launch the app with `-panop-uitest` (Debug builds only, `Panop/UITestSupport.swift`):
in-memory storage, a seeded 30-channel playlist, and an engine that "plays" at once, so they need
no network or stream. Three things learned the hard way:

- **Run on the booted simulator, not a clone.** `xcodebuild` clones the device for parallel
  testing, and a clone that fails to start leaves the run waiting forever ("Simulator device
  failed to launch ...xctrunner"). `test-ui.sh` boots the device and passes
  `-parallel-testing-enabled NO`. Do not run two at once.
- **Tests find rows by label, and only the first rows exist.** The list is alphabetical and lazy,
  so a row that is off screen is not in the accessibility tree.
- **When a UI test fails, look at the screen.** `PanopUITestCase` puts the accessibility tree in
  the failure message; screenshots can be exported from the result bundle with
  `xcrun xcresulttool export attachments`. Three real bugs were found this way (a row that did not
  respond to a tap in its empty middle, a tap that could not bring hidden controls back, and a
  focused button covering its neighbour on Apple TV).

```bash
# Signing: the app target carries iCloud entitlements (Config/Panop.entitlements). Ad hoc builds cannot, so
# test-app.sh (macOS) sets CODE_SIGN_ENTITLEMENTS= and build-all-platforms.sh sets CODE_SIGNING_ALLOWED=NO.
# A signed build needs the App ID and iCloud container registered once, in Xcode, with the team's account.

# Strings: every text the user sees is a literal given to Text, Label, Button and the like, or goes
# through String(localized:). A String variable given to Text is NOT localised. New strings are
# added to Panop/Localizable.xcstrings with a German value; Scripts/check-localisation.sh --strict
# lists what is missing (the command-line build does not write the catalog, only Xcode does).

# Reclaim disk from build caches and leftover simulator clones. Dry run by default; keeps the hook tooling
# (test-app.sh and test-ui.sh already remove their clones on exit; after an xcodebuild test of
# your own run Scripts/clean-test-clones.sh)
Scripts/clean-caches.sh [--apply]

# Xcode's File > Packages > Reset Package Caches deletes the binary packages (LumeEngine's FFmpeg, VLCKit) and does not
# download them again: "There is no XCFramework found at .../SourcePackages/artifacts/...". With Xcode quit, this has
# them downloaded again properly (copying the files back is not enough: Xcode only accepts what it downloaded).
Scripts/restore-package-artifacts.sh
```

`build-all-platforms.sh` builds for a tvOS simulator when a runtime is present, and falls back
to a compile-only check against a generic destination when none is.

### Always share the package clone directory

Any `xcodebuild` invocation that sets `-derivedDataPath` **must** also set
`-clonedSourcePackagesDirPath ~/Library/Developer/Panop-SharedSPM`:

```bash
xcodebuild build -project Panop.xcodeproj -scheme Panop \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro' \
  -clonedSourcePackagesDirPath ~/Library/Developer/Panop-SharedSPM
```

**Why:** VLCKit's xcframework alone is ~865 MB and KSPlayer drags in FFmpegKit's. Without a
shared clone dir, every DerivedData directory re-downloads and re-expands the whole graph,
several GB each. A handful of parallel builds will fill your disk. It is also faster and avoids
a checkout race that breaks multi-platform archiving.

---

## Performance is the product

Panop has to feel instant. Every implementation decision is weighed against that first, ahead of
convenience and ahead of elegance. The UI must stay snappy on the weakest supported device (an
Apple TV HD), and nothing the user does should wait on something they cannot see.

Treat these as defaults when writing or reviewing code:

- **The main thread is for drawing.** No parsing, decoding, disk or network I/O, or catalog work
  on it. Anything that can take more than a frame goes to a background task, and the UI shows
  something immediately while it runs.
- **Never make the user wait for a full result.** Stream and batch (see Large catalogs), show the
  first rows as they arrive, and render from local data before touching the network.
- **Bound every query.** A fetch has a limit, a predicate that narrows it in SQL, and an index
  behind both. An unbounded fetch, or a sort that defeats the limit, is a bug even when the
  screen looks right, because it only shows up at 80,000 rows.
- **Channel zapping is the metric that matters.** Time from selecting a channel to the first
  frame is what users judge an IPTV app on. Do not add work to that path; see `docs/ROADMAP.md`
  M3 for the levers.
- **Keep views cheap.** No sorting, filtering or formatting inside `body`. Lists are lazy, images
  are downsampled and cached, and state that changes often is scoped so it does not re-render a
  whole screen.
- **Memory is a performance budget.** On tvOS an over-budget app is killed, with no swap and no
  warning. Flat memory during import matters as much as speed.
- **Measure, do not guess.** Before an optimisation and after it, and never in a Debug build,
  where `-Onone` makes the numbers fiction. If a change touches a hot path (parsing, import,
  browse queries, playback start), say what was measured in the PR.
- **A regression is a bug.** If a change makes a screen, an import or a channel change slower,
  fix it or justify it explicitly. "It still works" is not the bar.

When speed and simplicity pull apart, choose speed, then leave a comment saying why, because the
fast version is usually the surprising one.

---

## Architecture

```
Packages/PanopKit/     PORTABLE core. Foundation only. No Apple-only frameworks.
├── PanopCore          Value types shared by everything
├── PanopPlaylist      Streaming M3U/M3U8 parser
├── PanopXtream        Xtream Codes client, behind HTTPTransport
├── PanopEPG           XMLTV pull parser
├── PanopCatalog       Import/reconcile orchestration, behind CatalogStore
├── PanopDiscover      Rail builder: trending, because-you-watched, genres, classics (pure)
├── PanopSimkl         Simkl client: trending files, device sign-in, history, lists
└── PanopPlayback      PlaybackEngine protocol + PlaybackEngineKind

Panop/                 Apple app target. SwiftUI + SwiftData.
├── Models/            @Model types, the two ModelContainers, SwiftDataCatalogStore
├── Services/          Sync orchestration, image pipeline
└── Views/Player/      The engine adapters live here, not in PanopKit
```

`docs/ARCHITECTURE.md` is authoritative for design questions, and `docs/adr/` records why each
significant decision was made. **Check those before proposing a structural change.**

---

## Invariants

These are requirements, not style preferences. Each one was chosen for a reason, and breaking
it produces a failure that is expensive or slow to diagnose.

### PanopKit must not import Apple-only frameworks

No `UIKit`, `AppKit`, `SwiftUI`, `SwiftData`, `AVFoundation`, `AVKit`, `CoreMedia`, or
`VideoToolbox` anywhere under `Packages/PanopKit/Sources`.

**Why:** the core is meant to drive Android, Windows, and Linux UIs later (Swift 6.3 shipped an
official Android SDK; see `docs/adr/0007-portable-core.md`). Portability rots silently within
weeks unless enforced. Two mechanisms catch violations: a SwiftLint `custom_rule`, and a Linux
CI job that runs `swift test` in a container.

Use `#if canImport(FoundationNetworking)` for `URLSession` and `#if canImport(FoundationXML)`
for `XMLParser`. Both live in separate modules off-Apple, and omitting the guard breaks the
Linux build while compiling fine on macOS.

### LumeEngine is a submodule, NEVER a URL dependency

It must be referenced as a local path package at `vendor/LumeEngine`.

**Why:** LumeEngine isolates its FFmpeg 9 with `-enable-library-evolution`, declared through
`.unsafeFlags`. SwiftPM forbids unsafe flags in version-resolved dependencies, so its manifest
gates the flag on `#filePath` not containing `/checkouts/`. Consumed by URL the flag silently
drops, its `CFFmpeg` module leaks into the app's compile, and it collides with the FFmpeg
KSPlayer and AetherEngine bring in, producing `enum AVPixelFormat` redefinition errors.

**This is the mistake an agent is most likely to make.** "Simplify the submodule to a version
dependency" looks like tidying and is a build break. Do not do it. See `docs/engines.md`.

### Provider traffic goes through `ProviderNetwork`

Playlists, guides, artwork, Simkl and stream-page requests use `ProviderNetwork.shared`
(`Panop/Services/Network`): `.transport`, `.data(for:)`, `.makeSession(_:)`. A SwiftLint rule bans
`URLSession`, `URLSession.shared` and `URLSessionTransport(` elsewhere in `Panop/`.

**Why:** a VPN rule (required, or tunnel only; see the VPN plan) is applied in that one place and fails
closed. A request made any other way would leak around it.

### Provider traffic that must not leave the tunnel

Anything that carries Panop's own traffic has to use the tunnel's proxy when it is on, or be skipped: a player that
cannot use a proxy must not run (`PlaybackEngineKind.supportsProxy`), and a new engine is unsupported until a test like
`EngineProxyTests` shows it asks the proxy and never the origin. **Measure, do not assume:** VLC and Aether looked
configurable and were not. URLSession skips a proxy for private-network addresses (192.168/16 and so on).

**Why:** a leak around a VPN is worse than no VPN, because the person believes they are covered.

### Every test ModelConfiguration sets `cloudKitDatabase: .none`

**Why:** the catalog container is local-only and uses uniqueness constraints on its small tables,
which CloudKit forbids. With the default `.automatic`, tests crash on any host that carries
iCloud entitlements. `PanopContainers.makeCatalog` already sets `.none`; build test containers
through it.

### Never bind `@Query` against the cloud container

Panop runs two `ModelContainer`s. The catalog container is local-only and is what every
`@Query` targets. The cloud container mirrors user state to CloudKit and is read through
explicit fetches.

**Why:** a single mirrored container re-evaluates every active `@Query` during CloudKit import
churn. On tvOS that is enough to freeze the UI. See `docs/adr/0003-two-model-containers.md`.

### Do not add retry or reconnect logic to an engine adapter

Reconnect policy, backoff, and engine fallback belong in the shared player coordinator, one
level above the adapters.

**Why:** each engine reports failure differently, and duplicating policy across them guarantees
they drift. An adapter that retries on its own also hides the failure from the coordinator,
which then cannot fall back. LumeEngine in particular is explicit that it never retries on its
own schedule.

---

## Platform gotchas

### tvOS
- `Color.accentColor` resolves to white on tvOS. Never use it for fills or tints.
- Focus targets must span the full width of a row, or vertical focus navigation skips them.
- `.onMoveCommand` runs inside the focus engine's animated context. Defer layout mutations
  with `Task { }`.

### Swift 6 concurrency
`SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` is set project-wide. Value types and DTOs used from
`nonisolated` contexts need an explicit `nonisolated` on **the type and every extension**.
Missing one produces an error far from the cause.

### VLCKit (libVLC)
Three rules, each learned from a crash. Details in `docs/engines.md`.
- **Never render video into a view that is not in a window.** libVLC aborts the whole process. `VLCEngine` holds `play()` until its surface is on screen; do not bypass that.
- **Never release a `VLCMediaPlayer` on the main thread.** It deadlocks. Go through `VLCPlayerHolder`.
- **libVLC delegate classes must be `nonisolated`**, or Swift traps on the main-queue assertion when libVLC calls from its own thread.

### Large catalogs
Real IPTV playlists run to 80,000 entries and XMLTV guides exceed 100 MB. Parsers stream and
emit batches; never materialize a whole playlist as one array. Persist in batches inside one
transaction with autosave disabled.

---

## Conventions

- **Commits:** Conventional Commits (`feat(player): ...`, `fix(epg): ...`, `docs: ...`).
  Branches mirror the type: `fix/epg-timezone-drift`.
- **Tests:** swift-testing (`import Testing`) for new tests. XCTest only where a framework
  requires it, such as UI tests and `measure`.

  Expect the pre-commit formatter to rewrite `@Test("some name") func someName()` into
  ``@Test func `some name`()`` using Swift 6.2 raw identifiers. That is SwiftFormat doing its
  job, not a mistake to revert. The displayed test name is unchanged.
- **Fixtures are never committed.** Generate them; large playlists and media files stay out of
  git. Generated fixtures belong in gitignored `Generated/` directories.
- **Comments explain why, not what.** If the reason is not surprising, omit the comment.

---

## Licensing

Panop is **GPL-3.0** (ADR 0010; releases before KSPlayer was linked remain MIT). Two rules:

1. `reference/` holds third-party clones for occasional design reference and is gitignored.
   **`reference/Lume` is AGPL-3.0. Never copy code from it**, not a function, not a script.
   Reading it to understand an approach is fine; reproducing its expression is not.
2. Any new third-party dependency must have its license recorded in `THIRD-PARTY-NOTICES.md`
   in the same commit that adds it. VLCKit is LGPL and must stay dynamically linked.

### KSPlayer is reached only through `Packages/KSPlayerBridge`

KSPlayer is **GPL-3.0**, which is why Panop is GPL-3.0 (ADR 0010, decided by the project owner). Its FFmpeg (FFmpegKit,
FFmpeg 6) exports C modules named `Libavcodec`, `Libavutil` and so on that collide with AetherEngine's and
LumeEngine's FFmpeg in any compile that sees both. So:

- **Never `import KSPlayer` or FFmpegKit in the app target.** Go through `KSPlayerBridge`, whose API has no KSPlayer
  or FFmpeg type. It is a local path package with `-enable-library-evolution` and internal imports; do not make it a
  URL dependency (SwiftPM drops unsafe flags there), and do not make its imports public.
- macOS needs two workarounds (ADR 0010): `Scripts/deepen-frameworks.sh` (a build phase) rebuilds FFmpegKit's shallow
  frameworks in the versioned layout, and macOS builds pass `SWIFT_ENABLE_EXPLICIT_MODULES=NO` (the scripts do; for the
  Xcode window run `Scripts/xcode-env.sh` once and reopen Xcode, or it fails on `Libavformat-<hash>.pcm not found`).
- Dependencies stay GPL-compatible: MIT and LGPL are fine, AGPL (`reference/Lume`) is not a source of code.
