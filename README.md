# Praxis

A minimal, squared, translucent Obsidian theme.

## Install

Copy the `Praxis` folder into `<vault>/.obsidian/themes/`, then pick **Praxis**
under **Settings → Appearance → Themes**.

Style Settings is optional but recommended: every color and most spacing knobs
below live in **Settings → Style Settings → Praxis**.

## Features

- **Headings** — solid, centered bar in reading view and Live Preview, with
  adjustable color, opacity and a separate text color per heading level.
- **Blockquotes** — narrow triangle whose vertical side sits on the quote line,
  translucent tinted body, and a separately colorable bar.
- **Emphasis** — bold and italic remain uncolored by default, with color pickers
  and a bold weight slider.
- **Lists** — upside-down triangle bullets in reading and editing views.
- **File bar** — extension-driven icons, transparent panes, and looping rainbow
  indentation columns with editable colors, width and strength.
- **Tabs** — hairline separators between open tabs and a document icon on
  markdown tabs.
- **Surfaces** — square corners everywhere, hairline dividers, minimal chrome.
- **Window translucency** — glass panes whenever `body.is-translucent` is set.

## Translucency requirements

- **macOS:** enable **Settings → Appearance → Translucent window**.
- **Windows:** the native option was removed in Obsidian 1.5.11; a plugin such as
  Pseudo Mica sets the same `is-translucent` class.
- **Linux:** not supported by Electron.

## Style Settings

| Section | Options |
| --- | --- |
| Headings | background color, bar opacity, H1–H6 text colors |
| Blockquotes | quote color, quote bar color, background tint |
| Bold and Italic | bold color, bold weight, italic color |
| File tree | six column colors, column width, column strength, flat-tree toggle |
| Layout | compact layout toggle |

## Known limits

- Indent columns loop for 18 nesting levels; deeper folders keep the last color.
- File icons are driven by the row's `data-path` extension.
- Compact mode's tab height depends on Obsidian honoring `--tab-height`; the
  nav-row spacing applies regardless.


 Hope someone enjoys
