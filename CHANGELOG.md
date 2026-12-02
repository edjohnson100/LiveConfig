# Changelog

All notable changes to **LiveConfig** are documented in this file.

## v1.3.0 — 2026-09-08

**Palette Multi-Monitor Fix.** Resolves the floating palette becoming invisible after Fusion opens on a different monitor than it was last positioned on, plus adds a diagnostic script for troubleshooting display layouts.

### Fixed
* **Palette invisible on a second monitor:** Fusion won't draw a floating palette outside the display its own main window occupies. A saved position on a valid-but-different monitor (e.g., an unplugged docking-station display or undocked multi-monitor setup) was still a valid point on a connected screen, causing Fusion to refuse to draw the palette there. The add-in now reads the real monitor layout and Fusion's own window position from the OS (with no third-party dependencies) and remaps a saved position onto Fusion's actual display when they don't match, keeping the palette's relative position on screen.

### Added
* **PaletteDisplayCheck diagnostic script:** A standalone script (`tools/PaletteDisplayCheck/`) you can add via Fusion's Scripts and Add-Ins dialog to inspect the detected monitor layout, Fusion's window position, the saved palette position, and where it would actually open.

---

## v1.2.2 — 2026-08-08

**Font-control fix.** Font Family and Base Font Size in the Themes tab now reach every control, not just headings and paragraphs.

* Buttons, dropdowns, and text inputs now update their font when you change Font Family or Base Font Size — previously they stayed on the OS/browser default UI font due to how browsers handle font inheritance on form controls.
* UI elements that were hardcoded to fixed pixel sizes (labels, tab buttons, footer, status rows, etc.) now scale proportionally with Base Font Size instead of staying fixed.
* The header theme selector no longer has a hardcoded font size that ignored the Base Font Size control.

---

## v1.2.1 — 2026-08-08

**Accessibility pass.** Legible button text and full keyboard navigation across all three built-in themes.

* Button text stays readable against its background in every theme (Sepia's primary button switches to dark text for WCAG contrast).
* Every interactive control — buttons, the theme selector, and all four collapsible sections (`Snapshots`, `Live Parameters`, `Tracked Features`, `Theme Manager`) — now shows a visible focus ring when navigating with the keyboard, and collapsible headers support Enter/Space activation.
* Custom theme import/export now preserves the contrast and focus-ring tokens so exported themes round-trip cleanly on re-import.

---

## v1.2.0 — 2026-08-02

**Fleet UI Standardization.** Brings LiveConfig's palette UI up to the structural standard shared across the add-in fleet (FingerJointsLive, LiveUtilities, GridfinityGeneratorPlus).

* **New tabbed layout:** **Configs** (`Snapshots`, `Live Parameters`, `Tracked Features`) and **Themes**.
* **Themes tab:** Added Font Family / Base Font Size controls and full `style.css` bundle import/export alongside single-theme `.theme.json` import/export, Remove Selected Theme, and Factory Reset.
* **Header:** Title and version stacked on the left; theme selector moved into the header.
* **Footer:** Centered version footer visible across all tabs.
* **Also included:** Bundles the earlier v1.1.0 work — Theme Manager (`Light`/`Dark`/`Sepia` + custom theme import/export) and palette geometry persistence (remembers size/position/docking state between sessions) — and completes the `toolClip.png` tooltip icon rename.

---

## v1.0.1 — 2025-12-17

* **Fixed:** Resolves a crash when the design contains Text or Boolean user parameters introduced in Fusion.

---

## v1.0.0 — 2025-11-30

* **Initial Release:** Live modeless user-parameter editing, named configuration Snapshots stored inside Fusion design attributes, `CFG_`-prefixed timeline feature suppression toggles, and the `Sink_Strainer_Live_Config_Demo.f3d` sample file.
