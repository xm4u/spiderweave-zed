# Spiderweave for Zed

Spiderweave is a dark theme for [Zed](https://zed.dev) with near-black navy
surfaces, cool blue-grey text, and muted chromatic accents. It is the official
Zed port of the [Spiderweave](https://github.com/xm4u/spiderweave) color theme.

## Theme

| Theme | Appearance | Background | Surface | Selection | Effect |
| --- | --- | --- | --- | --- | --- |
| Spiderweave | Dark | `#050A14` | `#050A14` | `#1C2D44` | Blurred |

Spiderweave uses an 80%-opaque window background over native blur. Panels, tabs,
the status bar, toolbar, and title bar are translucent overlays of `#050A14`, so
the blur shows through across the whole window.

## Install

### Local theme

Copy the theme into Zed's user themes directory:

```sh
mkdir -p ~/.config/zed/themes
cp themes/spiderweave.json ~/.config/zed/themes/
```

Then run `theme selector: toggle` from the command palette and choose
**Spiderweave**.

On Windows, the directory is `%USERPROFILE%\AppData\Roaming\Zed\themes\`.

### Development extension

1. Open the command palette and run `zed: extensions`.
2. Choose **Install Dev Extension**.
3. Select the root of this repository.

Zed picks up `extension.toml` and the theme in `themes/`.

### Settings

```json
{
  "theme": "Spiderweave"
}
```

## Palette

The palette used by the theme lives in `themes/spiderweave.json` and is
mirrored in [`palette.json`](https://github.com/xm4u/spiderweave/blob/main/palette.json)
in the main repository.

| Role | Color |
| --- | --- |
| Background | `#050A14` |
| Surface | `#050A14` |
| Surface alt | `#101D30` |
| Selection | `#1C2D44` |
| Active line | `#09121F` |
| Border | `#1B2A3E` |
| Tree line | `#52657B` |
| Text | `#CBD6E6` |
| Secondary text | `#A8BBCD` |
| Muted | `#71849D` |
| Red / keywords | `#D97B87` |
| Error | `#E18B91` |
| Blue / functions | `#86B6E0` |
| Cyan / types | `#9CC2CF` |
| Green / strings | `#A4C2A4` |
| Amber / numbers | `#D9B77E` |
| Lavender / constants | `#B7A3D6` |
| Peach / annotations | `#DDA08A` |
| Periwinkle / properties | `#9EAED1` |
| Error background | `#20151F` |
| Warning background | `#211D12` |
| Info background | `#111D2A` |
| Success background | `#132119` |
| Diff add | `#14291F` |
| Diff delete | `#2A1925` |
| Diff change | `#14263A` |

## Transparency

Spiderweave sets `background.appearance` to `blurred`. Its window background is
`#050A14CC` (80% opacity), and every major surface is a translucent overlay on
top of it:

| Surface | Color | Overlay |
| --- | --- | --- |
| Panels and base surfaces | `#050A1426` | 15% |
| Status bar | `#050A14E6` | 90% |
| Title bar | `#050A14E6` | 90% |
| Toolbar and tab bar | `#050A141A` | 10% |
| Active tab | `#050A144D` | 30% |
| Inactive tab, editor, gutter, terminal | transparent | 0% |
| Elevated surfaces | `#101D30E6` | 90% |
| Elements | `#101D3099` | 60% |

With the 80% window tint, panels land around 83% effective opacity and popups
around 98%, so the interface stays readable while the blur remains visible. To
make it more opaque, raise the alpha of `background` in
`themes/spiderweave.json`: `cc` is 80%, `d9` is 85%, and `e6` is 90%. Blur is
supported natively on macOS. On Linux, support depends on the compositor
(KDE Wayland).

## Semantic map

The syntax roles are:

| Syntax role | Color |
| --- | --- |
| Comments and docs | Muted, italic |
| Keywords and control flow | Red |
| Functions and methods | Blue |
| Types, interfaces, and enums | Cyan |
| Strings | Green |
| Raw text and code spans | Secondary text |
| Numbers and booleans | Amber |
| Constants, enum members, and labels | Lavender |
| Properties | Periwinkle |
| Attributes, annotations, decorators, and macros | Peach |
| Operators and parameters | Secondary text |
| Punctuation | Muted |
| Hints | Cyan |
| Errors and deletions | Error red |

UI surfaces follow the same structure: `bg` is the editor and app background,
`surface` is used for panels, status bars, and tabs, and `surface_alt` is used
for elevated surfaces and elements.

Diagnostic and version-control colors use the dedicated backgrounds
(`error_bg`, `warning_bg`, `info_bg`, `success_bg`) and diff backgrounds
(`diff_add`, `diff_delete`, `diff_change`). Terminal ANSI colors use the
semantic accents; their dim and bright shades are interpolated against the
theme's background and foreground.

## Project structure

```text
spiderweave-zed/
├── extension.toml          # Zed extension manifest
├── themes/
│   └── spiderweave.json    # Spiderweave theme
├── README.md
└── LICENSE
```

The theme uses [Zed's theme schema v0.2.0](https://zed.dev/schema/themes/v0.2.0.json).

## Validation

Check the JSON against the official schema:

```sh
curl -fsSL https://zed.dev/schema/themes/v0.2.0.json -o zed-theme-schema.json
npx --yes ajv-cli@5 validate -s zed-theme-schema.json -d themes/spiderweave.json --spec=draft7
```

## License

MIT. See [LICENSE](LICENSE).
