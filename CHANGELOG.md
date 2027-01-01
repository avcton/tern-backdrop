# Changelog

All notable changes to Backdrop are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [1.5.3] - 2027-01-01

### Fixed

- With two Tern windows open, **Change…** opens the path field in the window you clicked it in; it could open in the other one.

## [1.5.2] - 2027-01-01

### Fixed

- With side tabs in the Studio, Rail and Float layouts, the top of the sidebar no longer shows a dark band; that strip got the tab bar tint twice.

## [1.5.1] - 2027-01-01

### Fixed

- With Material on **Solid**, panels are opaque in the Studio, Rail, Float and Dock layouts too; the backdrop showed straight through them.
- Quick clicks on the settings page no longer go missing now and then. Backdrop's two halves saved to the same file, and when both saved at once, one change was lost.

## [1.5.0] - 2027-01-01

### Changed

- Needs Tern 1.0.8 or later, and says so when you install it on an older one.
- The Window page picks up changes made in Tern's own settings sooner: Tern 1.0.8 tells Backdrop when a setting changes, so it no longer checks every two seconds.
- An idle window reads Backdrop's settings file less often, which leaves less to stall on when the disk is busy.

### Fixed

- On Tern 1.0.8, an SVG (or any image, without ffmpeg) whose copy couldn't be saved still said "Backdrop set" and showed nothing. It now says why it failed and keeps the background you had.

## [1.4.0] - 2026-12-24

### Added

- Importing a video shows how far the conversion got: "Importing clip.mp4… 42%" on the settings page and in the **Set as Tern background** pane, a percentage that follows it in **Switch Background**, and progress on the tab and in Tern's inbox.
- Backdrop's own icon in the palette.
- Settings › Keyboard describes both commands, under Backdrop.
- While Tern's own terminal background (Tern 1.0.3, Settings › Appearance › Background) is on, the Background page says so, since shells and agent chats show it over Backdrop, and **Turn off** removes it.

### Changed

- Needs Tern 1.0.1 or later.
- **Panel opacity** sets Tern's Pane opacity, so the window's own Opacity (how much of the desktop shows through) stays as you set it in Tern's settings. Changing one setting on the Window page no longer puts back the earlier values of the others.
- **Switch Background** draws its cards in Tern 1.0's theme colors, so they keep their look under Increase Contrast.
- Without ffmpeg, the note that images over 4096 px won't show is a warning toast instead of a success one.

### Fixed

- **Set as Tern background** no longer switches back to the previous background a moment later when Tern or the plugin had restarted since it was chosen.
- A plugin reload during a video import no longer leaves ffmpeg converting for nothing; the import starts over.
- On a narrow **Switch Background** card, the percentage stays inside the card.
- In a narrow settings pane, the Backdrop mark sits centred above the page icons instead of pushed aside by Close, which moves to the page's top right.

## [1.3.1] - 2026-12-04

### Changed

- **Top bar tint** is now **Tab bar tint**, and the widget bar's hint no longer says it sits at the window's foot: the Dock layout puts the tab bar at the bottom and the widget bar at the top.

### Fixed

- **Backdrop: Switch Background** opens again on Tern 0.9.43; it closed the moment it opened.
- In the Dock layout, the tab bar and widget bar tints fade toward the panes instead of away from them.
- On the settings page, Source's Gradient, Media and Off fit beside its label again in a half-width pane instead of wrapping onto a line of their own.

## [1.3.0] - 2026-11-18

### Changed

- **Switch Background** stays open after you pick a file: a glass ring with a rolling accent comet runs round that card's border and the step and percentage show under its name. Once the new background is showing and the window has settled, the ring lights up, holds for a moment, and the picker fades out. Esc hides it and the switch carries on. If the switch fails, the reason shows under the cards so you can pick another.
- On the picker, each picture shows what the file is with an icon in its bottom-right corner (a play mark for videos, a picture for images), the current file's card included; the **Video** pill is gone, and **Current** is the only mark on top. The marks are frosted white in light mode instead of always dark.

### Fixed

- A switch from the picker no longer waits for you to move the mouse or type before the new background shows, when the window was sitting idle.

## [1.2.0] - 2026-11-17

### Changed

- `ctrl+alt+b` now opens **Backdrop: Switch Background**; **Backdrop: Settings** moves to `ctrl+alt+shift+b`.
- The switcher's action is now `plugin.backdrop.switcher` (was `plugin.backdrop.switch`); rename it in any `keybinds` you added.
- **Backdrop: Switch Background** always shows in the palette. With nothing in Recent yet, it (and `ctrl+alt+b`) shows a toast pointing to Backdrop: Settings instead of doing nothing.

### Fixed

- The settings page no longer scrolls on into an empty second screen, and its left nav rail runs the full height of the pane again, also while the Recent menu is open.

## [1.1.1] - 2026-11-16

### Fixed

- A window whose Backdrop callback ran past Tern's 500 ms wall-time cap (often the computer sleeping mid-call) stopped picking up new settings until a plugin reload; it now resumes on its own.
- On the Background page, Source's Gradient / Media / Off buttons sit beside the label again instead of dropping to a line of their own, flush left (Tern 0.9.23 reserves room for the hidden Reset button).

## [1.1.0] - 2026-11-13

### Added

- **Backdrop: Switch Background** in the palette: a small floating grid of your Recent files with thumbnails (made with ffmpeg). Arrow keys and Enter (or a click) switch the background; Esc or clicking elsewhere closes it.

### Changed

- The settings command is now **Backdrop: Settings**, next to **Backdrop: Switch Background** in the palette.

## [1.0.1] - 2026-11-12

### Changed

- Needs Tern 0.9.17 or later. "Status bar tint" is now "Widget bar tint", after the bar Tern renamed.

### Fixed

- The widget bar tint shows again; it styled Tern's old status line, gone since 0.9.17.
- A plugin reload during an import no longer has the retry write over files from the previous ffmpeg run, which Tern 0.9.16 keeps running.

## [1.0.0] - 2026-11-07

First public release.

### Added

- Three sources behind the whole window: an animated gradient, a still image, or a video or GIF (up to 30 seconds).
- Videos play from sprite sheets with a cover crop at any window shape, loop-seam smoothing for clips that don't loop cleanly, and an edge border on every frame so nothing bleeds in at the window edges.
- Settings page (`ctrl+alt+b`) with a Background page (source, file, Recent, fit, dim, gradient strength and loop length) and a Window page (material, panel opacity, desktop blur, top and status bar tints).
- "Set as Tern background" in Open with for image and video files.
- Recent list of the last six files, and automatic re-import when the saved copy goes missing.
- macOS, Linux and Windows support: ffmpeg is found on `PATH` or in each system's usual install folders, and paths in each system's style are accepted.
- Honours the system's reduce motion setting by holding a video on its first frame.
