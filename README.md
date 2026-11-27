<div align="center">

<img src="docs/logo.png" width="200" alt="Material Multi Themes">

# Material Multi Themes

**28 themes for PhpStorm and every other JetBrains IDE, in one plugin.**<br>
17 dark, 11 light. Each one themes the whole IDE and the editor.

[![Version](https://img.shields.io/badge/version-1.4.2-7BA4F7?style=flat-square)](CHANGELOG.md)
[![Themes](https://img.shields.io/badge/themes-28-C28CE6?style=flat-square)](#themes)
[![IDE](https://img.shields.io/badge/JetBrains%20IDEs-2025.3%2B-5CC8D6?style=flat-square)](#installation)
[![License](https://img.shields.io/badge/license-MIT-B9E08A?style=flat-square)](LICENSE)

[Theme switcher](#theme-switcher) · [Installation](#installation) · [Themes](#themes) · [Supported languages](#supported-languages) · [Changelog](CHANGELOG.md)

</div>

<br>

<p align="center">
  <img src="docs/spacegray-dark.png" alt="Spacegray Dark" width="100%">
</p>

## Theme switcher

Click the theme name in the status bar (bottom right) to open the theme list. Themes are applied as you move through the list, so you can preview them with the arrow keys: <kbd>Enter</kbd> keeps the theme, <kbd>Esc</kbd> goes back to the previous one. The same list is available from <kbd>Tools</kbd> → <kbd>Switch Material Multi Theme…</kbd>.

<p align="center">
  <img src="docs/theme-switcher.png" alt="Theme switcher" width="100%">
</p>

## Accent colors

Checkboxes, radio buttons, default buttons, selections and folder icons follow the accent color of the active theme.

<p align="center">
  <img src="docs/accent-colors.png" alt="Accent colors in Settings" width="100%">
</p>

## Installation

Requires IDE version **2025.3 or newer**.

1. Open <kbd>Settings</kbd> → <kbd>Plugins</kbd> → <kbd>Marketplace</kbd>.
2. Search for **Material Multi Themes** and click <kbd>Install</kbd>.
3. **Spacegray Dark** is applied automatically on first run. Pick another theme from the status bar switcher, or in <kbd>Settings</kbd> → <kbd>Appearance & Behavior</kbd> → <kbd>Appearance</kbd> → <kbd>Theme</kbd>.

<details>
<summary><b>Install from a file</b></summary>

<br>

Download the latest ZIP from [Releases](https://github.com/yunusekim/material-multi-themes/releases), then open <kbd>Settings</kbd> → <kbd>Plugins</kbd> → <kbd>⚙</kbd> → <kbd>Install Plugin from Disk…</kbd> and select it.

</details>

## Themes

### Dark

<table>
<tr><td width="50%" align="center"><img src="docs/abyss.png" alt="Abyss"><br><b>Abyss</b></td><td width="50%" align="center"><img src="docs/tidal.png" alt="Tidal"><br><b>Tidal</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/graphite.png" alt="Graphite"><br><b>Graphite</b></td><td width="50%" align="center"><img src="docs/dusk.png" alt="Dusk"><br><b>Dusk</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/evergreen.png" alt="Evergreen"><br><b>Evergreen</b></td><td width="50%" align="center"><img src="docs/ember.png" alt="Ember"><br><b>Ember</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/orbit.png" alt="Orbit"><br><b>Orbit</b></td><td width="50%" align="center"><img src="docs/carbon.png" alt="Carbon"><br><b>Carbon</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/nocturne.png" alt="Nocturne"><br><b>Nocturne</b></td><td width="50%" align="center"><img src="docs/citron.png" alt="Citron"><br><b>Citron</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/nightfall.png" alt="Nightfall"><br><b>Nightfall</b></td><td width="50%" align="center"><img src="docs/lunar.png" alt="Lunar"><br><b>Lunar</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/arcade.png" alt="Arcade"><br><b>Arcade</b></td><td width="50%" align="center"><img src="docs/slate.png" alt="Slate"><br><b>Slate</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/onyx.png" alt="Onyx"><br><b>Onyx</b></td><td width="50%" align="center"><img src="docs/kelp.png" alt="Kelp"><br><b>Kelp</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/spacegray-dark.png" alt="Spacegray Dark"><br><b>Spacegray Dark</b></td><td width="50%"></td></tr>
</table>

### Light

<table>
<tr><td width="50%" align="center"><img src="docs/paper.png" alt="Paper"><br><b>Paper</b></td><td width="50%" align="center"><img src="docs/azure.png" alt="Azure"><br><b>Azure</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/dune.png" alt="Dune"><br><b>Dune</b></td><td width="50%" align="center"><img src="docs/dawn.png" alt="Dawn"><br><b>Dawn</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/sunrise.png" alt="Sunrise"><br><b>Sunrise</b></td><td width="50%" align="center"><img src="docs/mint.png" alt="Mint"><br><b>Mint</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/blush.png" alt="Blush"><br><b>Blush</b></td><td width="50%" align="center"><img src="docs/glacier.png" alt="Glacier"><br><b>Glacier</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/orchid.png" alt="Orchid"><br><b>Orchid</b></td><td width="50%" align="center"><img src="docs/daybreak.png" alt="Daybreak"><br><b>Daybreak</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/spacegray-light.png" alt="Spacegray Light"><br><b>Spacegray Light</b></td><td width="50%"></td></tr>
</table>

## Supported languages

Any language your IDE supports gets themed. These have dedicated colors:

| | |
|---|---|
| **PHP** | variables, named arguments, heredoc, PHPDoc |
| **HTML / XML** | tags, attributes, entities |
| **CSS / Sass / Less** | selectors, properties, variables, mixins |
| **JavaScript / TypeScript** | functions, parameters, regex, JSX |
| **JSON / YAML** | keys and values |
| **SQL** | tables, columns, procedures |
| **Markdown** | headings, emphasis, code, links |

Diffs, VCS status, inspections, search results, inlay hints, the debugger and the console follow each theme's palette.

## Supported IDEs

PhpStorm · WebStorm · IntelliJ IDEA · PyCharm · GoLand · RubyMine · CLion · Rider · DataGrip · RustRover · Android Studio

## Building from source

```shell
git clone https://github.com/yunusekim/material-multi-themes.git
cd material-multi-themes

./gradlew runIde        # try the themes in a sandbox IDE
./gradlew buildPlugin   # build/distributions/material-multi-themes-<version>.zip
```

Theme files live in [`src/main/resources/themes`](src/main/resources/themes), the switcher in [`src/main/java`](src/main/java).

## Contributing

Found a color that looks off? [Open an issue](https://github.com/yunusekim/material-multi-themes/issues) with a screenshot, the theme name and the language you were using.

## Credits

Several themes are inspired by well-known color schemes: One Dark, Dracula, Monokai, Night Owl, Moonlight, Solarized, SynthWave '84, Arc and the Material Theme family. The palettes here are original variations, not copies. Spacegray is based on [Base16 Ocean](https://github.com/chriskempson/base16).

## License

[MIT](LICENSE) © Yunus Ekim
