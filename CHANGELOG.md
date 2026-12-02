# Changelog

All notable changes to this project are documented here.

## [0.6.9] - 2026-12-02

### Fixed

- Fixed a startup hang that could prevent the Paper Chat pane from appearing on a clean Zotero profile.
- Updated the Windows and macOS bridge installers to Codex App Server 0.173.0 for newer account-available models.
- Reloaded the model catalog when revisiting a pane after five minutes or clicking Refresh, kept the previous list on a temporary failure, and displayed new reasoning effort levels correctly.

## [0.6.8] - 2026-10-20

### Fixed

- Kept sidebar icons and content sections in the same live order when plugins are installed, updated, enabled, disabled, or loaded in a different sequence, without moving Zotero's pane DOM nodes.

## [0.6.7] - 2026-09-29

### Changed

- Added Zotero 10.0.x compatibility on Windows and macOS while retaining Zotero 9.0.x support.
- Updated the bundled Codex App Server baseline so the model picker follows the current Codex desktop model catalog.
- Replaced Paper Chat's simulated HTML selects and text buttons with the same native XUL control types used by Translate for Zotero, while retaining tighter rows and a text-only note refresh button.

### Fixed

- Prevented first-click sidebar navigation from landing in blank padding by removing Paper Chat's global item-pane order patch and leaving pane positioning to Zotero.
- Removed the outer card around Paper Chat and kept control rows on one line in narrow sidebars for a lighter, native item-pane layout.
- Kept Paper Chat's content section visually aligned with its last sidebar icon without moving Zotero's pane DOM nodes, preserving first-click sidebar navigation.

## [0.6.6] - 2026-09-19

### Fixed

- Keep Zotero responsive while Codex streams a response by appending a lightweight plain-text preview and rendering Markdown, math, and page links only once when the response finishes or is stopped.

## [0.6.5] - 2026-08-27

### Added

- Added configurable live, cached, or disabled web search, with live search enabled by default.
- Added an 11–20 px interface font-size control that updates open Paper Chat panels immediately.

### Fixed

- Kept the Paper Chat content section below other item-pane sections, matching its fixed sidebar icon position.

## [0.6.4] - 2026-08-26

### Changed

- Kept the Paper Chat item-pane icon after all orderable sidebar section icons.

## [0.6.3] - 2026-08-26

### Fixed

- Preserved LaTeX norm delimiters and other inline pipes when parsing Markdown table cells.
- Preserved explicit ordered-list numbering when explanatory paragraphs split a list into separate HTML blocks.

## [0.6.2] - 2026-08-25

### Fixed

- Prevented the **Back up note** and **Attach** button borders from being clipped in the macOS Zotero compose toolbar.

## [0.6.1] - 2026-08-25

### Changed

- Paper conversations are archived in Codex after each completed response, keeping them out of the default **Recent** list while preserving resumable context.
- Existing plugin-managed Codex threads are archived once during upgrade after an automatic local conversation-history backup.
- Deleting a Zotero conversation now also deletes its corresponding Codex thread after confirmation; a bridge failure leaves the Zotero conversation untouched.

### Fixed

- New plugin threads now use the non-interactive App Server source instead of being identified as VS Code tasks.

## [0.6.0] - 2026-08-25

### Added

- Native macOS installation for Apple Silicon and Intel Macs using SHA-256-verified official Codex App Server builds.
- User-level `launchd` startup, macOS bridge control scripts, and automatic token discovery in Zotero.
- Cross-platform build, validation, release metadata tooling, and macOS CI coverage.

### Changed

- Shared package validation now runs from Python while retaining Windows PowerShell syntax checks.
- Installation, privacy, support, and contribution documentation now covers Windows and macOS.

## [0.5.0] - 2026-08-25

First public beta under the name **Paper Chat for Zotero**.

### Added

- Native Zotero 9 sidebar paper chat powered by the official Codex App Server.
- Current PDF, selections, annotations, item notes, local files, and clipboard files as context.
- Persistent per-paper conversations, model and reasoning controls, streaming, stop, rename, and delete.
- Markdown, KaTeX math, tables, code blocks, clickable page references, and resizable chat area.
- Copy and save-to-note actions for individual messages and complete conversations.
- Chinese and English UI following the Zotero locale.
- Reproducible XPI builds, CI checks, release automation, and Zotero update metadata.

### Security

- Removed the development bridge token from source and packages.
- Added a random per-installation bridge token loaded from the local bridge directory.
- Pinned and SHA-256-verified the downloaded official Codex App Server.

### Changed

- Permanent public plugin ID: `paper-chat-for-zotero@suzuka24.github.io`.
- Public package name: `paper-chat-for-zotero.xpi`.
- Bridge install directory: `%LOCALAPPDATA%\PaperChatForZotero`.

### Upgrade note

The public plugin ID differs from `0.4.x` development builds. Remove the development plugin once before installing `0.5.0`; legacy preferences and conversation storage remain readable.
