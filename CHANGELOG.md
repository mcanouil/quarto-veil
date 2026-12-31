# Changelog

## Unreleased

- fix: An invalid group name or level now stops the render on Quarto 1 too, where it wrote the page before. Correct the name or the level to render the document again. (#39)
- fix: A wrong option no longer makes Quarto 2 end with an error. Both versions of Quarto now show a warning and write the page. (#39)
- docs: Say that Veil is not for confidential content, because hidden content stays in the page source and in the search index. (#38)

## 0.6.0 (2026-12-30)

- feat: Keep the veil state across the pages of a book or a website, in the same browser tab.

## 0.5.0 (2026-12-02)

- feat: Add the `enabled` option under `extensions.veil`.
  Set `enabled: false` in a document and Veil does nothing there: veiled content stays as written and the page holds no Veil configuration.

## 0.4.6 (2026-12-01)

- build: Update the vendored Lua modules to 2.15.0 and the schema module to 2.5.0.
- refactor: Check the attributes of each veiled element against the schema in one pass, by class, identifier and element type.

## 0.4.5 (2026-11-29)

- fix: A slide that a change shows in the scroll view of a narrow window now gets its own page, so the reader can reach it, and a slide that a change hides leaves no empty page.

## 0.4.4 (2026-11-28)

- fix: Fall back to slide level 2 when the writer gives no number for it, so Reveal.js decks render with Quarto 2.
- build: Update the vendored Lua modules to 2.14.0 and the schema module to 2.4.0.

## 0.4.3 (2026-11-23)

- docs: Update the documentation site to atelier 0.15.3.

## 0.4.2 (2026-11-23)

- docs: Update the documentation site to atelier 0.15.2.

## 0.4.1 (2026-11-20)

- docs: Move the documentation site to atelier 0.15 and its terminal preset. (#13)

## 0.4.0 (2026-11-16)

- fix: Hide the Quarto back-to-top link while the popover is open at the bottom of the screen, so the link no longer peeks out from under the popover. (#10)
- fix: Hide the button and the popover while the narrow sidebar of a Quarto website is open, so neither floats over the sidebar. (#10)
- feat: Send a `veil:ready` event on `document` once the runtime has applied the start state, with the same detail as `Veil.state()`. (#11)

## 0.3.0 (2026-11-15)

- feat: Add the `--veil-border`, `--veil-shadow`, `--veil-toast-bg` and `--veil-active-bg` custom properties, so a theme can set every colour of the interface. Each one falls back to the colour it replaces.

## 0.2.1 (2026-11-13)

- fix: Hide the table of contents entry of a hidden section on a Quarto website, where Quarto makes the table of contents links absolute.

## 0.2.0 (2026-11-12)

- feat: Translate the interface text with the Quarto `language` keys, with built-in English and French text.
- build: Require Quarto 1.9.38 or newer.

## 0.1.0 (2026-11-11)

### New Features

- feat: Initial release.
