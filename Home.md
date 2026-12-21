# CppCrosshair Wiki

This wiki documents the cross-platform CppCrosshair application for Linux and Windows. It covers the terminal UI, graphical editor, overlay controls, platform backends, configuration and development internals.

## Getting started

- [Installation and building](installation) — Linux dependencies, Windows/MSVC setup, compiling, installing and creating a portable Windows build.
- [User guide](user-guide) — interactive terminal UI, graphical editor, overlay controls, backend selection and keyboard shortcuts.

## User documentation

- [Configuration](configuration) — settings file, image path, offsets, backend preference, language and log locations.
- [Overlay backends](overlay-backends) — native Wayland, X11/XWayland and Win32 rendering, requirements and selection.
- [Troubleshooting](troubleshooting) — TUI startup, component status, logs, platform-specific startup issues and Qt deployment.

## Project internals

- [Architecture](architecture) — application processes, IPC, TUI design, platform-specific paths and overlay implementations.
- [Release packaging tools](dev-tools) — maintainer workflow and Linux release package generation.

For a short project overview and quick start, see the repository [README](https://github.com/SubOfTheDarkness/cppcrosshair-qt/blob/main/README.md).
