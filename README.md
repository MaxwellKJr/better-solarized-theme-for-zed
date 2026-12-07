# Better Solarized for Zed

A Solarized theme for [Zed](https://zed.dev), inspired by the [Better Solarized](https://github.com/edheltzel/vscode-better-solarized) theme for VS Code by Ed Heltzel ([Marketplace](https://marketplace.visualstudio.com/items?itemName=ginfuru.ginfuru-better-solarized-dark-theme)).

## Variants

| Theme | Appearance |
| --- | --- |
| Better Solarized Dark | Dark |
| Better Solarized Dark Italic | Dark |
| Better Solarized Light | Light |
| Better Solarized Light Italic | Light |

The Light variants use the same syntax colors as the Dark variants, on the Solarized light background.

The Italic variants match the regular ones, but use italics for comments, keywords, types, attributes, parameters, `self`/`this`, symbols, emphasis, link text, labels and hints. Your font needs an italic style for these to show.

## Palette

The main colors used in the regular variants. The Italic variants use the same colors.

### Interface

| Role | Dark | Light |
| --- | --- | --- |
| Background | ![#002B36](assets/swatches/002B36.svg) `#002B36` | ![#FDF6E3](assets/swatches/FDF6E3.svg) `#FDF6E3` |
| Panels & gutter | ![#00212B](assets/swatches/00212B.svg) `#00212B` | ![#EEE8D5](assets/swatches/EEE8D5.svg) `#EEE8D5` |
| Active line | ![#08444E](assets/swatches/08444E.svg) `#08444E` | ![#EEE8D5](assets/swatches/EEE8D5.svg) `#EEE8D5` |
| Text | ![#ACB2BE](assets/swatches/ACB2BE.svg) `#ACB2BE` | ![#586E75](assets/swatches/586E75.svg) `#586E75` |
| Accent | ![#D18200](assets/swatches/D18200.svg) `#D18200` | ![#D18200](assets/swatches/D18200.svg) `#D18200` |
| Cursor | ![#D30102](assets/swatches/D30102.svg) `#D30102` | ![#D30102](assets/swatches/D30102.svg) `#D30102` |

### Syntax

| Role | Dark | Light |
| --- | --- | --- |
| Keywords | ![#6C71C4](assets/swatches/6C71C4.svg) `#6C71C4` | ![#6C71C4](assets/swatches/6C71C4.svg) `#6C71C4` |
| Functions | ![#278BD2](assets/swatches/278BD2.svg) `#278BD2` | ![#278BD2](assets/swatches/278BD2.svg) `#278BD2` |
| Strings | ![#859900](assets/swatches/859900.svg) `#859900` | ![#859900](assets/swatches/859900.svg) `#859900` |
| Numbers & operators | ![#CB4B17](assets/swatches/CB4B17.svg) `#CB4B17` | ![#CB4B17](assets/swatches/CB4B17.svg) `#CB4B17` |
| Types | ![#B48901](assets/swatches/B48901.svg) `#B48901` | ![#B48901](assets/swatches/B48901.svg) `#B48901` |
| Tags | ![#AF8608](assets/swatches/AF8608.svg) `#AF8608` | ![#AF8608](assets/swatches/AF8608.svg) `#AF8608` |
| Brackets & delimiters | ![#29A198](assets/swatches/29A198.svg) `#29A198` | ![#29A198](assets/swatches/29A198.svg) `#29A198` |
| Variables & properties | ![#829496](assets/swatches/829496.svg) `#829496` | ![#657B83](assets/swatches/657B83.svg) `#657B83` |
| Constants | ![#DFC184](assets/swatches/DFC184.svg) `#DFC184` | ![#B58900](assets/swatches/B58900.svg) `#B58900` |
| Enums & titles | ![#D07277](assets/swatches/D07277.svg) `#D07277` | ![#DC322F](assets/swatches/DC322F.svg) `#DC322F` |
| Constructors & variants | ![#73ADE9](assets/swatches/73ADE9.svg) `#73ADE9` | ![#268BD2](assets/swatches/268BD2.svg) `#268BD2` |
| Comments | ![#5D636F](assets/swatches/5D636F.svg) `#5D636F` | ![#93A1A1](assets/swatches/93A1A1.svg) `#93A1A1` |

## Installation

### From the extension gallery

1. Open the Extensions view in Zed (`cmd-shift-x` on macOS, `ctrl-shift-x` on Linux and Windows).
2. Search for **Better Solarized** and click **Install**.
3. Open the theme selector (`cmd-k cmd-t` on macOS, `ctrl-k ctrl-t` on Linux and Windows) and pick a variant.

### From source

1. Clone this repository.
2. In Zed, run **zed: install dev extension** from the command palette and select the cloned folder.
3. Pick a variant from the theme selector.

## Following your system appearance

To switch between light and dark with your OS, set this in your Zed `settings.json`:

```json
{
  "theme": {
    "mode": "system",
    "light": "Better Solarized Light",
    "dark": "Better Solarized Dark"
  }
}
```

Use the `Italic` names instead if you prefer them.

## Contributing

All four variants are defined in [`themes/better-solarized.json`](themes/better-solarized.json). Issues and pull requests are welcome.

## License

[MIT](LICENSE)
