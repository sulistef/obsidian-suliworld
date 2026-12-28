# Suliworld

An editorial theme for [Obsidian](https://obsidian.md) inspired by [Suliworld 2027](https://www.suliworld.com). Arctic pairs ice blue with plum text in light mode and deep blue with coral links in dark mode.

> [!TIP]
> **Companion plugin: [Suliworld Signifiers](https://github.com/sulistef/obsidian-suliworld-signifiers)**
>
> The theme handles the overall appearance. The companion plugin defines, draws and manages bullet journal signifiers, including their symbols, colors, size and interactions. Configure them in Settings → Suliworld Signifiers.

## Features

- **Arctic light and dark.** Orange underlines mark the active tab.
- **Classic palettes.** Cream and Forest remain available in light mode, Night in dark mode.
- **Floating cards.** Rounded panes float above the canvas in dark mode on desktop.
- **Suliworld fonts.** Suliworld Sans for text and interface, Suliworld Serif for titles and quotes, Suliworld Mono for code, each with true italics and weights from 100 to 900. They are bundled: no network access is needed.
- **Editorial headings.** Suliworld Serif for the note title and H1–H3, an optional H1 divider, an orange mark before H2, a peach chip for H4, a dash for H5 and small caps for H6.
- **Accent titles.** Italic text inside a heading is set in the display serif, in orange:
  `# Slow software. *Why patience ships better apps*`
- **Tinted callouts.** Note in blue, tip in mint, warning in peach, question in lavender, quote in yellow.
- **Tinted blockquotes** in the display font, dark code blocks and embedded note cards.
- **Pill highlights.** `==Highlighted text==` sits in a rounded pill with room around the words, in a warm yellow (deep ochre in dark mode). A highlight that wraps gets one pill per line.
- **Folder colors.** Each folder in the file explorer gets a colored mark and a tinted guide line, automatically or by folder name (see below).
- **Mobile-friendly.** Heading sizes scale down on phones.

### Classic palettes (screenshots from 1.0)

![Cream](images/cream.png)

| Forest variant | Dark mode |
| --- | --- |
| ![Forest variant](images/forest.png) | ![Dark mode](images/dark.png) |

## Video (classic palettes)

A tour of Cream, Forest and Night: warm paper, editorial headings, bundled fonts and note styles.

[![Watch Suliworld: A Warm, Editorial Theme for Obsidian on YouTube](images/video.jpg)](https://www.youtube.com/watch?v=1fKEe4P7Bpg)

## Installation

1. In Obsidian, open **Settings → Appearance → Themes → Manage**.
2. Search for **Suliworld** and select **Install and use**.
3. For the optional appearance controls, install [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) and open its **Suliworld** section.

For manual installation, download `theme.css` and `manifest.json` from the [latest release](https://github.com/sulistef/obsidian-suliworld/releases/latest), place them in `.obsidian/themes/Suliworld/` inside your vault, and select Suliworld in Appearance.

## Companion plugin: Suliworld Signifiers

[Suliworld Signifiers](https://github.com/sulistef/obsidian-suliworld-signifiers) defines and draws bullet journal signifiers and manages their interactions. Install it from **Settings → Community plugins → Browse**, then search for **Suliworld Signifiers**. [Watch the plugin video](https://www.youtube.com/watch?v=4Ah9uRSWrIY).

Configure the Markdown characters, names, symbols, light/dark colors and size in **Settings → Suliworld Signifiers**. The plugin also provides the picker menu, suggestions, Enter behavior and commands, and works with any theme.

Suliworld handles the overall appearance: fonts, palette, layout and general note styles. It leaves task checkboxes standard when the plugin is disabled. Style Settings remains available for the theme’s general options; signifiers no longer require it. Existing signifier customizations saved by Style Settings are imported once by the updated plugin. Update Suliworld Signifiers to **1.1.0 or later before updating the theme to 1.0.3** so the plugin can import them.

## Folder colors

Folders show a small colored mark before their name, and the guide line under an open folder takes the same tint. Subfolders inherit their parent's color, a little lighter. The colors adapt to each variant: deeper on the white Cream sidebar, lighter on the Forest sidebar and in dark mode.

By default, top-level folders take the theme tints in turn: mint, lavender, orange, blue, yellow. To pick a color by folder name instead, add a CSS snippet (Settings → Appearance → CSS snippets) such as:

```css
.nav-folder:has(> .nav-folder-title:is([data-path="Projects"], [data-path="Archive"])) {
    --sw-folder-mark: "";
}

.nav-folder:has(> .nav-folder-title[data-path="Projects"]) { --sw-folder-color: var(--sw-fc-orange); }
.nav-folder:has(> .nav-folder-title[data-path="Archive"]) { --sw-folder-color: var(--sw-fc-grey); }
```

Available colors: `--sw-fc-mint`, `--sw-fc-lavender`, `--sw-fc-orange`, `--sw-fc-blue`, `--sw-fc-yellow`, `--sw-fc-forest`, `--sw-fc-grey`. Folders the snippet doesn't name keep their automatic color.

## Settings

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin to customize the theme:

- Light mode variant: Arctic (default), Cream or Forest
- Dark mode variant: Arctic (default) or Night
- Floating cards: dark mode only, always, or never
- Folder colors: automatic or off
- External link icon: ↗ arrow in the link color, none, or Obsidian's default
- H1 divider: show a thin line below level 1 headings (off by default)
- Drop cap in reading view
- Plain blockquotes and plain embeds

Without Style Settings, the theme uses the defaults listed above.

## Building from source

`theme.css` is generated. Edit `src/theme.css`, then run:

```bash
./build.sh
```

The script embeds the fonts from `fonts/` as base64, because Obsidian themes can't load font files stored next to them. To build and install into one or more vaults at once:

```bash
./build.sh ~/path/to/vault
```

## Releasing

Bump `version` in `manifest.json`, rebuild, commit, then push a tag with the same version (for example `1.0.1`). The release workflow attaches `manifest.json` and `theme.css` to a GitHub release.

## Changelog

### 1.3.0

- Code is now set in Suliworld Mono in every palette, with true italics and code ligatures (`->`, `=>`, `!=`, `<=` and others). Copied text is unchanged. To turn the ligatures off, add a CSS snippet: `.markdown-rendered code, .cm-inline-code, .HyperMD-codeblock { font-variant-ligatures: none; }`.
- IBM Plex Mono and iA Writer Duo are no longer bundled. `theme.css` is about 35 KB lighter.

### 1.2.0

- The theme now uses its own fonts, Suliworld Sans (text, interface, tabs and labels) and Suliworld Serif (titles, quotes and drop caps), in every palette. Both have true italics.
- Removed the six font pairings and their Style Settings options. Selections saved for them no longer have any effect.
- Code keeps its monospaced fonts: IBM Plex Mono in Arctic, iA Writer Duo in the classic palettes.
- `theme.css` is about 115 KB lighter.

### 1.1.0

- Added Arctic light and dark palettes, Fraunces headings and IBM Plex Mono labels and code.
- Existing Style Settings selections are respected. To match the new site, select Arctic and pairing F in both modes.
- Note names above expanded search results and backlinks are readable again in every palette (they blended into the background). Thanks to [@rtm](https://github.com/rtm) for the fix ([#1](https://github.com/sulistef/obsidian-suliworld/pull/1)).
- The matched word in search results and backlinks is readable in the Forest sidebars (it was light text on bright yellow).

### 1.0.4

- Heading fold chevrons line up in the margin instead of covering the H2 square, the H5 dash, or the edge of the H4 pill.
- `theme.css` is about 200 KB lighter: Newsreader ships with its optical size pinned, its weights unchanged.
- `LICENSE` holds the MIT text only, so GitHub recognizes it. The font licenses are unchanged (see [License](#license)).

### 1.0.3

- Make the H1 divider optional and disabled by default, with a toggle in Style Settings.
- Move all signifier rendering and configuration to the Suliworld Signifiers plugin. The theme now handles general appearance only.

### 1.0.2

- Renaming a file or folder in the file explorer shows a readable text field in every variant (the name was white on the field or on the yellow flash).
- With the Suliworld Signifiers companion plugin, every signifier is clickable (click to mark done, right-click or long-press for the menu). The README explains what the theme does alone and what the plugin adds.

### 1.0.1

- Highlights are rounded pills with padding around the text, in stronger colors (warm yellow in light mode, ochre in dark mode). In Live Preview, a highlight containing bold or italic text stays one pill.
- Folder colors in the file explorer: automatic by position, or set by folder name with a snippet. New Style Settings option to turn them off.

### 1.0.0

- First release.

## License

The theme is released under the [MIT License](LICENSE).

The bundled fonts, Suliworld Sans, Suliworld Serif and Suliworld Mono (based on Figtree, Literata and Geist Mono), are licensed under the SIL Open Font License 1.1. See [fonts/OFL.txt](fonts/OFL.txt) for the copyright notices and license.
