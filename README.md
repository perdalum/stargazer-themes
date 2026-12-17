# Stargazer

Stargazer is a collection of themes for working at night. The palette pairs
near-black backgrounds with deep red panels and warm highlights. Each theme
lives in its own directory. The [changelog](CHANGELOG.md) covers the collection.

Jump to [JetBrains](#jetbrains) or [Obsidian](#obsidian).

## JetBrains

[Stargazer for JetBrains](stargazer-jetbrains/) bundles an IDE theme and a
matching editor color scheme in one plugin. Version **1.0.1** targets IntelliJ
Platform [2024.1 (build 241)](https://plugins.jetbrains.com/docs/intellij/build-number-ranges.html)
and later.

Ember red marks the active tab, focused controls, and the current line number.
The toolbar and status bar are slightly darker than the editor. In code, bold
red keywords stand out against peach function names, amber strings, and muted
italic comments.

| Color | Used for |
| --- | --- |
| `#0D0808` | Editor background and gutter |
| `#562219` | Selected text background and selected controls |
| `#F45B39` | Active tab, focus rings, and current line number |
| `#FF5837` | Keywords |
| `#FFA574` | Function declarations and calls |
| `#E89659` | Strings |
| `#B07566` | Comments |

### Install

From the repository root, package the three plugin files with `zip` on macOS
or Linux.

```sh
cd stargazer-jetbrains
zip -X Stargazer.jar META-INF/plugin.xml Stargazer.theme.json Stargazer.xml
```

1. Open **Settings → Plugins** in the IDE. From the gear menu, choose
   [Install Plugin from Disk](https://www.jetbrains.com/help/idea/managing-plugins.html#install_plugin_from_disk).
2. Select `stargazer-jetbrains/Stargazer.jar` and restart the IDE if prompted.
3. Open **Settings → Appearance & Behavior → Appearance** and choose
   **Stargazer** as the [theme](https://www.jetbrains.com/help/idea/user-interface-themes.html).
   If the editor keeps its previous colors, select **Stargazer** under
   **Editor color scheme** too.

### Customize

- [Stargazer.theme.json](stargazer-jetbrains/Stargazer.theme.json) defines the
  interface palette, controls, tool windows, tabs, and icon colors.
- [Stargazer.xml](stargazer-jetbrains/Stargazer.xml) defines syntax highlighting,
  search matches, file status colors, and console output. It inherits from
  Darcula and includes specific rules for HTML, CSS, and JavaScript.
- [META-INF/plugin.xml](stargazer-jetbrains/META-INF/plugin.xml) registers the
  theme and declares the plugin version and minimum IDE build.

## Obsidian

[Stargazer for Obsidian](stargazer-obsidian/) **1.0.0** requires Obsidian
**1.6.0** or later. It uses deep red text on a near-black background in both
light and dark mode. Prose uses a proportional font, while the interface and
code use monospace. Headings use Chicago when installed and fall back to the
monospace font.

![Stargazer preview showing a note with Chicago headings, links, and code](stargazer-obsidian/preview.jpg)

Open [preview.html](stargazer-obsidian/preview.html) locally in a browser to
see how the theme looks with the fonts on your system.

### Install

1. Create a folder named `.obsidian/themes/Stargazer/` in your vault.
2. Copy [manifest.json](stargazer-obsidian/manifest.json) and
   [theme.css](stargazer-obsidian/theme.css) into that folder.
3. Open **Settings → Appearance → Themes** in Obsidian and select
   **Stargazer**. If it doesn't appear, reopen the vault.

### Use monospace for a single note

Add `tec-terminal` to the note's `cssclasses` property to switch its body
text to monospace and tighten the line spacing.

```yaml
---
cssclasses: [tec-terminal]
---
```

## License

The collection is available under the [MIT License](LICENSE).
