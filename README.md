# gpui_platform_windows, as HimekoGit builds it

The [`gpui_platform_windows`](https://crates.io/crates/gpui_platform_windows) crate (GPUI's
Windows platform, published by [Zed](https://github.com/zed-industries/zed) with `gpui`), with the
changes [HimekoGit](https://github.com/yukanoe/himeko-git) needs. The earlier fork of
`gpui-pre-windows` (the `gpui-pre` snapshot) is the merge's second parent, kept for older
HimekoGit commits that pin it.
The import commit is the crate exactly as published; each later commit is one change, and each
changed place carries a `HimekoGit:` comment.

> [!NOTE]
> This repository is temporary. It exists for
> [zed-industries/gpui#191](https://github.com/zed-industries/gpui/issues/191) (a minimized
> window keeps redrawing on every vsync; first filed as zed-industries/zed#66221). Upstream fixed
> it in [zed-industries/gpui#358](https://github.com/zed-industries/gpui/pull/358), not yet in a
> release on crates.io; once one has it, HimekoGit builds with the published crate again and
> this repository goes.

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

## Moving to a newer release

Once a published release has gpui#358, drop the patch in HimekoGit instead. Before that: start a
branch from the commit that imports the published crate, replace the files with the newer one,
commit that, and make the changes above again.

## License

Apache-2.0, as the original: see `LICENSE-APACHE`.
