# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.1.6] - 2026-12-31

### Changed

- rv 0.7.2 (was 0.6.0), whose [security updates](https://github.com/spinel-coop/rv/blob/main/CHANGELOG.md) cover its TLS and zip libraries. The next build of each app downloads it once.

### Documentation

- Ruby 4.1 works, on `scalingo-24` and `scalingo-26`. `pg` and `ffi` have no precompiled gems for it yet, so they are compiled during the build: the first one takes longer, then the gem cache keeps them. The stacks already ship what `pg` needs.

## [0.1.5] - 2026-11-17

### Fixed

- Programs installed from the `Aptfile` could fail to start when a library they need sits in a subfolder of the apt library folders, which `LD_LIBRARY_PATH` didn't name: ffmpeg, for one, stopped on `libpulsecommon-17.0.so: cannot open shared object file`, its library being in `x86_64-linux-gnu/pulseaudio`. The subfolders holding shared libraries are now found at build time and added to `LD_LIBRARY_PATH`, at build time and at runtime, after the main library folders.

## [0.1.4] - 2026-11-06

### Fixed

- jemalloc wasn't preloaded on the `scalingo-26` stack: its image already ships `libjemalloc2`, so apt installs nothing into the slug, where 0.1.3 only looked. The runtime environment now also finds the stack's library (`/usr/lib/x86_64-linux-gnu/libjemalloc.so.2`), and preloads it whenever the `Aptfile` lists `libjemalloc2`.

## [0.1.3] - 2026-11-06

### Added

- Preload jemalloc when the `Aptfile` installs it (`libjemalloc2`, in Trek's `Aptfile`). rv's Rubies aren't built with jemalloc, so until now the library was installed but never used: apps ran on glibc's allocator, whose memory grows with fragmentation. The runtime environment now sets `LD_PRELOAD` to it, and `MALLOC_CONF` to `dirty_decay_ms:1000,muzzy_decay_ms:1000` unless the app sets its own. `TREK_BUILDPACK_JEMALLOC=0` opts out.

## [0.1.2] - 2026-09-29

### Fixed

- Force the Bundler install past the default gem: `bundler` ships with Ruby, so `bin/bundle` already exists and RubyGems refused to overwrite it — `"bundle" from bundler conflicts with vendor/ruby/*/bin/bundle` — which failed the build outright.

### Documentation

- Give the pinned archive URL in the README, and say why `#ref` does not work: Scalingo reads it as a branch, so a tag returns 404. Also note that a `.buildpacks` file takes precedence over `BUILDPACK_URL`.

## [0.1.1] - 2026-09-29

### Fixed

- Install the Bundler version named by `BUNDLED WITH` in `Gemfile.lock`. RubyGems activates that version at boot, so an app whose lockfile asks for a Bundler newer than the one shipped with Ruby built fine and then died on start with `Could not find 'bundler' (~> 2.7)`.

## [0.1.0] - 2026-08-24

### Added

- Initial buildpack: APT packages from `Aptfile` (with fingerprint-based cache reuse), Ruby via rv (pinned by `.ruby-version`), Bundler with a Ruby-version-keyed gem cache, build-time-only Node.js (pinned by `.node-version`) with Corepack-provided Yarn, single `yarn install` before `assets:precompile`, and slug slimming.
