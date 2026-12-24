# Spiderweave for Zed

Spiderweave is a dark theme for [Zed](https://zed.dev) with near-black navy
surfaces, cool blue-grey text, and muted chromatic accents. It is the official
Zed port of the [Spiderweave](https://github.com/xm4u/spiderweave) color theme
and includes the OLED-friendly **Spiderweave Black** variant.

## Themes

| Theme | Appearance | Background | Surface | Selection | Effect |
| --- | --- | --- | --- | --- | --- |
| Spiderweave | Dark | `#050A14` | `#050A14` | `#1C2D44` | Blurred |
| Spiderweave Black | Dark | `#000000` | `#000000` | `#1B2C43` | Blurred |

Both themes use an 80%-opaque window background over native blur. Panels, tabs,
the status bar, toolbar, and title bar are translucent overlays of the
background color, so the blur shows through across the whole window.

Spiderweave Black is the OLED variant: its background is pure black while its
surfaces keep a faint blue tint. It uses the same accent colors as Spiderweave;
only the neutral ramp, borders, selection, and diagnostic and diff backgrounds
differ, with slightly lighter text.

## Install

### Local themes

Copy the themes into Zed's user themes directory:

```sh
mkdir -p ~/.config/zed/themes
cp themes/spiderweave.json themes/spiderweave-black.json ~/.config/zed/themes/
```

Then run `theme selector: toggle` from the command palette and choose
**Spiderweave** or **Spiderweave Black**.

On Windows, the directory is `%USERPROFILE%\AppData\Roaming\Zed\themes\`.

### Development extension

1. Open the command palette and run `zed: extensions`.
2. Choose **Install Dev Extension**.
3. Select the root of this repository.

Zed picks up `extension.toml` and both themes in `themes/`.

### Settings

```json
{
  "theme": "Spiderweave"
}
```

Use `"Spiderweave Black"` for the OLED variant.

## Palette

The palettes used by the themes live in `themes/spiderweave.json` and
`themes/spiderweave-black.json` and are mirrored in
[`palette.json`](https://github.com/xm4u/spiderweave/blob/main/palette.json) in
the main repository.

| Role | Spiderweave | Spiderweave Black |
| --- | --- | --- |
| Background | `#050A14` | `#000000` |
| Surface | `#050A14` | `#000000` |
| Surface alt | `#101D30` | `#0C1422` |
| Selection | `#1C2D44` | `#1B2C43` |
| Active line | `#09121F` | `#07101C` |
| Border | `#1B2A3E` | `#18263A` |
| Tree line | `#52657B` | `#566A82` |
| Text | `#CBD6E6` | `#D0DAE9` |
| Secondary text | `#A8BBCD` | `#ACC0D2` |
| Muted | `#71849D` | `#7589A2` |
| Red / keywords | `#D97B87` | `#D97B87` |
| Error | `#E18B91` | `#E18B91` |
| Blue / functions | `#86B6E0` | `#86B6E0` |
| Cyan / types | `#9CC2CF` | `#9CC2CF` |
| Green / strings | `#A4C2A4` | `#A4C2A4` |
| Amber / numbers | `#D9B77E` | `#D9B77E` |
| Lavender / constants | `#B7A3D6` | `#B7A3D6` |
| Peach / annotations | `#DDA08A` | `#DDA08A` |
| Periwinkle / properties | `#9EAED1` | `#9EAED1` |
| Error background | `#20151F` | `#1A101A` |
| Warning background | `#211D12` | `#1B170E` |
| Info background | `#111D2A` | `#0E1824` |
| Success background | `#132119` | `#0F1B14` |
| Diff add | `#14291F` | `#102218` |
| Diff delete | `#2A1925` | `#23141F` |
| Diff change | `#14263A` | `#102133` |

## Transparency

Both themes set `background.appearance` to `blurred` and share the same
transparency structure. Spiderweave uses a `#050A14CC` window background and
Spiderweave Black uses `#000000CC` (80% opacity). Every major surface is a
translucent overlay on top of the window:

| Surface | Spiderweave | Spiderweave Black | Overlay |
| --- | --- | --- | --- |
| Panels and base surfaces | `#050A1426` | `#00000026` | 15% |
| Status bar | `#050A14E6` | `#000000E6` | 90% |
| Title bar | `#050A14E6` | `#000000E6` | 90% |
| Toolbar and tab bar | `#050A141A` | `#0000001A` | 10% |
| Active tab | `#050A144D` | `#0000004D` | 30% |
| Inactive tab, editor, gutter, terminal | transparent | transparent | 0% |
| Elevated surfaces | `#101D30E6` | `#0C1422E6` | 90% |
| Elements | `#101D3099` | `#0C142299` | 60% |

With the 80% window tint, panels land around 83% effective opacity and popups
around 98%, so the interface stays readable while the blur remains visible. To
make a theme more opaque, raise the alpha of `background` in its theme file:
`cc` is 80%, `d9` is 85%, and `e6` is 90%. Blur is supported natively on macOS.
On Linux, support depends on the compositor (KDE Wayland).

## Semantic map

Both themes share the same syntax roles and accent colors:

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
(`diff_add`, `diff_delete`, `diff_change`) of each variant. Terminal ANSI
colors use the semantic accents; their dim and bright shades are shared across
both themes, while neutral ANSI slots follow each variant's background,
surface, and text colors.

## Project structure

```text
spiderweave-zed/
├── extension.toml              # Zed extension manifest
├── themes/
│   ├── spiderweave.json        # Spiderweave theme
│   └── spiderweave-black.json  # Spiderweave Black theme
├── README.md
└── LICENSE
```

The themes use [Zed's theme schema v0.2.0](https://zed.dev/schema/themes/v0.2.0.json).

## Validation

Check the themes against the official schema:

```sh
curl -fsSL https://zed.dev/schema/themes/v0.2.0.json -o zed-theme-schema.json
npx --yes ajv-cli@5 validate -s zed-theme-schema.json -d "themes/*.json" --spec=draft7
```

## License

MIT. See [LICENSE](LICENSE).
