# Changelog

Versions follow Semantic Versioning. This file records user-visible changes.

## 1.1.1 - 2026-12-15

- Keep one taskbar button throughout a session, including while saving a screenshot. Click it to return the toolbar to the top center of the screen under the pointer.
- Check once a second whether another window covers a toolbar control. Raise the toolbar without activating it or changing the selected region.
- Defer a recall or close request until a pending screenshot has finished saving.

Windows 11 checks covered the actual taskbar button, an overlapping topmost window, foreground preservation, the saved image and count, display-change pause, and closing during capture. See the manual checks in CONTRIBUTING.md. The Chinese build also passed a full-screen PowerPoint check for toolbar recovery, slide position, focus, and PNG content. Independent Windows 10 verification is still pending.

## 1.1.0 - 2026-11-11

First public English release, based on the local Windows utility.

- English setup window, region selector, toolbar, messages, and documentation.
- Direct folder input and paste support, including surrounding straight or smart quotes.
- Timestamp-and-sequence PNG filenames without a meeting-name prefix.
- Single-EXE distribution, mixed-DPI support, and fixed-region capture.
- Toolbar hiding, foreground preservation, and protection against double-clicks reaching the presentation.
- Windows build and release workflows with portable ZIPs and SHA-256 checksums.
