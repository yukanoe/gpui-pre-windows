# gpui_platform_windows, as HimekoGit builds it

The [`gpui_platform_windows`](https://crates.io/crates/gpui_platform_windows) crate (GPUI's
Windows platform, published by [Zed](https://github.com/zed-industries/zed) with `gpui`), with the
changes [HimekoGit](https://github.com/yukanoe/himeko-git) needs. The earlier fork of
`gpui-pre-windows` (the `gpui-pre` snapshot) is the merge's second parent, kept for older
HimekoGit commits that pin it.
The import commit is the crate exactly as published; each later commit is one change, and each
changed place carries a `HimekoGit:` comment.

Upstream has closed the issue this fork began for, but the fork stays on purpose: see
[Why the fork stays after gpui#358](#why-the-fork-stays-after-gpui358).

HimekoGit uses it through `[patch.crates-io]`, pinned to a commit:

```toml
[patch.crates-io]
gpui_platform_windows = { git = "https://github.com/yukanoe/gpui-pre-windows", rev = "…" }
```

## Changes

### The vsync thread idles while no window can be shown

Upstream: [zed-industries/gpui#191](https://github.com/zed-industries/gpui/issues/191), fixed by
[zed-industries/gpui#358](https://github.com/zed-industries/gpui/pull/358) (the first point below;
the idle sleep is this fork's only).

Upstream's vsync thread invalidates every window at each frame of the display, even a minimized
one, so the UI thread wakes 60 or more times a second and the app never idles at 0% CPU. In
`src/platform.rs`, `begin_vsync_thread`:

- a window that cannot be shown (minimized, hidden or cloaked) is not invalidated;
- while no window can be shown, the thread sleeps `IDLE_TICK` (100 ms) between looks instead of
  waiting for each frame.

## Why the fork stays after gpui#358

[zed-industries/gpui#191](https://github.com/zed-industries/gpui/issues/191) (first filed as
zed-industries/zed#66221) is closed by
[zed-industries/gpui#358](https://github.com/zed-industries/gpui/pull/358), which makes only the
first change above: a window that cannot be shown is no longer invalidated, so the UI thread stops
waking. The vsync thread itself still waits for every frame of the display (60 to 240 times a
second) with nothing to do; the idle sleep, proposed in the issue, was not taken.

Measured in the issue (240 Hz display, app minimized and idle): with both changes the vsync thread
fell from about 27 to 0.7 million cycles a second. In CPU that is under 1% of a core, but each wake
keeps the processor out of its deep sleep states, which matters more for battery than the cycles
do. HimekoGit sits minimized most of the day, so it keeps the idle sleep.

The fork can go once upstream stops the vsync thread too, for example with demand-driven frames on
Windows (zed-industries/zed#63182 tried that and was closed for another refactor).

## Moving to a newer release

Start a branch from the commit that imports the published crate, replace the files with the newer
one, commit that, and make the changes above again (once upstream has gpui#358, only the idle
sleep is left to make). Merge it into `main` keeping the older history as a parent, so that every
commit HimekoGit has pinned stays reachable.

## License

Apache-2.0, as the original: see `LICENSE-APACHE`.
