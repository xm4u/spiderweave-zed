# Spiderweave for Zed

Spiderweave is a dark theme for [Zed](https://zed.dev) with near-black navy
surfaces, cool blue-grey text, and muted chromatic accents. It is the official
Zed port of the [Spiderweave](https://github.com/xm4u/spiderweave) color theme
and includes the near-black **Spiderweave Black** variant with neutral grays
and subtle borders. Both themes use a blurred window by default, with an
optional opaque mode configured in your own settings.

## Themes

| Theme | Appearance | Background | Surface | Selection | Border | Effect |
| --- | --- | --- | --- | --- | --- | --- |
| Spiderweave | Dark | `#050A14` | `#0C1626` | `#1C2D44` | `#1B2A3E` | Blurred |
| Spiderweave Black | Dark | `#080808` | `#101010` | `#2A2A2A` | `#242424` | Blurred |

Both themes use an 80%-opaque window background over native blur. Panels, tabs,
the status bar, toolbar, and title bar are translucent overlays of the
background color, so the blur shows through across the whole window.

Spiderweave Black is the near-black variant: its background is a slightly
lifted `#080808` instead of pure black, its surfaces are neutral near-black
grays, its borders are a barely visible dark gray, and its text is neutral
without a blue cast. It uses the same accent colors as Spiderweave; only the
neutral ramp, borders, selection, and diagnostic and diff backgrounds differ,
with slightly lighter text.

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

Use `"Spiderweave Black"` for the near-black variant. Both themes use a blurred
window by default; see [Opaque background](#opaque-background) to switch to
opaque without editing the theme.

## Palette

The palettes used by the themes live in `themes/spiderweave.json` and
`themes/spiderweave-black.json` and are mirrored in
[`palette.json`](https://github.com/xm4u/spiderweave/blob/main/palette.json) in
the main repository.

| Role | Spiderweave | Spiderweave Black |
| --- | --- | --- |
| Background | `#050A14` | `#080808` |
| Surface | `#0C1626` | `#101010` |
| Surface alt | `#101D30` | `#181818` |
| Selection | `#1C2D44` | `#2A2A2A` |
| Active line | `#09121F` | `#1E1E1E` |
| Border | `#1B2A3E` | `#242424` |
| Tree line | `#52657B` | `#6E6E6E` |
| Text | `#CBD6E6` | `#DEDEDE` |
| Secondary text | `#A8BBCD` | `#BDBDBD` |
| Muted | `#71849D` | `#8C8C8C` |
| Red / keywords | `#D97B87` | `#D97B87` |
| Error | `#E18B91` | `#E18B91` |
| Blue / functions | `#86B6E0` | `#86B6E0` |
| Cyan / types | `#9CC2CF` | `#9CC2CF` |
| Green / strings | `#A4C2A4` | `#A4C2A4` |
| Amber / numbers | `#D9B77E` | `#D9B77E` |
| Lavender / constants | `#B7A3D6` | `#B7A3D6` |
| Peach / annotations | `#DDA08A` | `#DDA08A` |
| Periwinkle / properties | `#9EAED1` | `#9EAED1` |
| Error background | `#20151F` | `#1A1212` |
| Warning background | `#211D12` | `#1A1710` |
| Info background | `#111D2A` | `#141414` |
| Success background | `#132119` | `#111A12` |
| Diff add | `#14291F` | `#121C14` |
| Diff delete | `#2A1925` | `#1F1317` |
| Diff change | `#14263A` | `#161616` |

## Transparency

Both themes set `background.appearance` to `blurred` and share the same
transparency structure. Spiderweave uses a `#050A14CC` window background and
Spiderweave Black uses `#080808CC` (80% opacity). Every major surface is a
translucent overlay on top of the window:

| Surface | Spiderweave | Spiderweave Black | Overlay |
| --- | --- | --- | --- |
| Panels and base surfaces | `#050A1426` | `#08080826` | 15% |
| Status bar | `#050A14E6` | `#080808E6` | 90% |
| Title bar | `#050A14E6` | `#080808E6` | 90% |
| Toolbar and tab bar | `#050A141A` | `#0808081A` | 10% |
| Active tab | `#050A144D` | `#0808084D` | 30% |
| Inactive tab, editor, gutter, terminal | transparent | transparent | 0% |
| Elevated surfaces | `#101D30E6` | `#181818E6` | 90% |
| Elements | `#101D3099` | `#18181899` | 60% |

With the 80% window tint, panels land around 83% effective opacity and popups
around 98%, so the interface stays readable while the blur remains visible. To
make a theme more opaque, raise the alpha of `background` in its theme file:
`cc` is 80%, `d9` is 85%, and `e6` is 90%. Blur is supported natively on macOS.
On Linux, support depends on the compositor (KDE Wayland). To switch to an
opaque window without editing the theme, see
[Opaque background](#opaque-background).

## Opaque background

Both themes ship with `"background.appearance": "blurred"`. If you prefer an
opaque window, add a `theme_overrides` entry to your own Zed `settings.json`
(open it from the command palette with `zed: open settings file`). The override
lives in your settings rather than in the theme, so it is local to your
machine and survives extension updates.

```json
{
  "theme_overrides": {
    "Spiderweave": {
      "background.appearance": "opaque"
    },
    "Spiderweave Black": {
      "background.appearance": "opaque"
    }
  }
}
```

Only the override for the active theme is applied; include both entries so the
window mode follows whichever variant you select. Merge `theme_overrides` into
your existing settings if you already have one. To go back to the default blur,
remove the entry or set `"background.appearance"` back to `"blurred"`.

That override disables native window blur and transparency. Because the themes
use translucent surface overlays, those overlays still composite over the now
opaque window, so the base background becomes slightly darker (roughly
`#040810` for Spiderweave and `#060606` for Spiderweave Black).

For a fully solid opaque look using the palette's surface colors, override the
structural surfaces too:

```json
{
  "theme_overrides": {
    "Spiderweave": {
      "background.appearance": "opaque",
      "background": "#050a14ff",
      "surface.background": "#0c1626ff",
      "elevated_surface.background": "#101d30ff",
      "panel.background": "#0c1626ff",
      "status_bar.background": "#0c1626ff",
      "title_bar.background": "#0c1626ff",
      "title_bar.inactive_background": "#0c1626ff",
      "toolbar.background": "#0c1626ff",
      "tab_bar.background": "#0c1626ff",
      "tab.inactive_background": "#0c1626ff",
      "tab.active_background": "#050a14ff",
      "editor.background": "#050a14ff",
      "editor.gutter.background": "#050a14ff",
      "editor.subheader.background": "#101d30ff",
      "terminal.background": "#050a14ff",
      "terminal.ansi.background": "#050a14ff"
    },
    "Spiderweave Black": {
      "background.appearance": "opaque",
      "background": "#080808ff",
      "surface.background": "#101010ff",
      "elevated_surface.background": "#181818ff",
      "panel.background": "#101010ff",
      "status_bar.background": "#101010ff",
      "title_bar.background": "#101010ff",
      "title_bar.inactive_background": "#101010ff",
      "toolbar.background": "#101010ff",
      "tab_bar.background": "#101010ff",
      "tab.inactive_background": "#101010ff",
      "tab.active_background": "#080808ff",
      "editor.background": "#080808ff",
      "editor.gutter.background": "#080808ff",
      "editor.subheader.background": "#181818ff",
      "terminal.background": "#080808ff",
      "terminal.ansi.background": "#080808ff"
    }
  }
}
```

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
(`diff_add`, `diff_delete`, `diff_change`) of each variant. In Spiderweave
Black, all neutral UI colors are pure grayscale; only the semantic accents and
the subtle diagnostic and diff background tints retain color. Terminal ANSI
colors use the semantic accents; their dim and bright shades are shared across
both themes, while neutral ANSI slots follow each variant's background, surface,
and text colors.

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
