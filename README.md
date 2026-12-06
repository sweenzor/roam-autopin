> [!IMPORTANT]
> ### Autopin has been superseded by [Persistent Sidebar](https://github.com/sweenzor/roam-persistent-sidebar)
>
> **Persistent Sidebar** is available in Roam Depot. It saves every window in the right sidebar (its order, whether it's collapsed or pinned, and whether the sidebar is open) and brings them all back when Roam starts, without pinning anything. The Autopin extension will keep working, but there will be no further development.
>
> To switch, install **Persistent Sidebar** from Roam Depot and uninstall Autopin. Windows Autopin already pinned stay pinned until you unpin them. (Say that five times fast.)

<div align="center">

# Autopin

Everything you open in the right sidebar is pinned for you.

![Roam with three windows in the right sidebar, each with its pin on](https://raw.githubusercontent.com/sweenzor/roam-autopin/275463766d3a92c736c531c417362ef82e2b104e/docs/images/autopin.png)

</div>

Roam keeps a sidebar window after you quit or reload only if you [pin](https://x.com/RoamResearch/status/1804148729617785076)
it. Autopin pins every window the moment it's opened in the right sidebar, so you never have to
click the pin yourself.

Nothing is written to your graph and nothing is sent over the network. There are no settings.

## Getting started

1. Install **Autopin** from Roam Depot.
2. Open something in the right sidebar as usual, for example by shift-clicking a page link or a bullet.

To go back to Roam's normal sidebar, turn the extension off in **Settings → Roam Depot**. Windows that are
already pinned stay pinned until you unpin them.

## Every window is pinned

![One sidebar window up close, with the pin beside it turned on](https://raw.githubusercontent.com/sweenzor/roam-autopin/275463766d3a92c736c531c417362ef82e2b104e/docs/images/pinned-window.png)

The pin is the one Roam already has, beside each window in the sidebar. Autopin turns it on as the window
appears. In the picture at the top of this page, the two pages and the block were opened one after the
other, and nobody clicked a pin.

| Window | Pinned for you |
| --- | --- |
| Pages (**Outline of:**) | Yes |
| Blocks (**Block Outline**) | Yes |
| References (**References to:**) | Yes |
| Graph views (**Graph of**) | Yes |
| Searches (**Search**) | Yes |

To take one window out of the sidebar, close it with its **×** as usual.

<details>
<summary><b>How it works</b></summary>

Autopin watches the page for new sidebar windows. When one appears, it looks the window up with Roam's
sidebar API and calls Roam's own `pinWindow` on it. The result is the same as clicking the pin.

</details>

## The sidebar comes back after a restart

![Roam after a restart, with the same three pinned windows in the right sidebar](https://raw.githubusercontent.com/sweenzor/roam-autopin/275463766d3a92c736c531c417362ef82e2b104e/docs/images/after-restart.png)

Roam itself keeps pinned windows. Since Autopin pins everything, the sidebar you left is there the next
time you open the graph. Roam starts with the sidebar closed: open it and your windows are in it. The
picture is Roam after it was quit and opened again, with the sidebar opened.

## Limitations

- Autopin can't leave a window unpinned. Unpin one and it stays unpinned only until it's opened again.
- It keeps the sidebar by pinning, which is a workaround.
  [Persistent Sidebar](https://github.com/sweenzor/roam-persistent-sidebar) restores the sidebar without
  pinning anything, and also keeps collapsed windows and the order.

## Changes

See the [changelog](https://github.com/sweenzor/roam-autopin/blob/main/CHANGELOG.md).

## Development

```
npm install
npm run build    # webpack bundles src/index.js -> extension.js
```

`extension.js` is committed, and the Tests workflow fails when it differs from a fresh build, so commit it
after every change. `build.sh` is what Roam Depot runs.

To load a build in Roam: **Settings → Roam Depot**, enable developer mode, then under Developer Extensions
load this folder, or by URL (the link icon) the build on `main`:

```
https://raw.githubusercontent.com/sweenzor/roam-autopin/main/
```

Any branch or commit works in place of `main`.

The pictures on this page are taken in Roam's desktop app by `test/real-roam/screenshots.mjs`. The
**Screenshots** workflow (run by hand from the Actions tab) runs it, commits the pictures to `docs/images` and points this page at them. Run
it before each release to Roam Depot.

## Credits

Based on the [Roam Research](https://roamresearch.com/) extension **[Workspaces](https://github.com/mlava/workspaces)**
by [Mark Lavercombe](https://github.com/mlava).

## License

[MIT](https://github.com/sweenzor/roam-autopin/blob/main/LICENSE)
