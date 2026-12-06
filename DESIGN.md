# DESIGN.md

Das Design System „HIG-DS v4“ (Apple Human Interface Guidelines, iOS/iPadOS 27 und macOS 27) als maschinenlesbare Tokens plus Regeln. Vollständige Werte: `dist/tokens.json`, `dist/tokens.css`; Bibliothek `dist/bundle.css` (Klassen `hig-*`). `/design-lint` liest „Do“ und „Don't“.

## Tokens

```yaml
color:
  light:
    bg-primary: "#ffffff"
    bg-secondary: "#f2f2f7"
    bg-grouped-primary: "#f2f2f7"
    bg-grouped-secondary: "#ffffff"
    label-primary: "#000000"
    text-secondary-aa: "#6e6e72"
    text-secondary-on-gray-aa: "#646468"
    separator-non-opaque: "#0000001f"
    fill-tertiary: "#7676801f"
    accent-blue: "#0088ff"
    accent-blue-text-aa: "#0176df"
    accent-blue-text-on-gray-aa: "#0164bc"
    accent-blue-fill-aa: "#0176df"
    accent-green: "#34c759"
    accent-red-text-aa: "#e91628"
    accent-red-text-on-gray-aa: "#c61322"
    glass-fill: "#f6f6f6ba"
    glass-fill-control: "#f0f0f08d"
    tab-selection: "#ededed"
    focus-ring: "#0088ff"
  dark:
    bg-primary: "#000000"
    bg-secondary: "#1c1c1e"
    bg-grouped-primary: "#000000"
    bg-grouped-secondary: "#1c1c1e"
    label-primary: "#ffffff"
    text-secondary-aa: "#ebebf5b2"
    text-secondary-on-gray-aa: "#ebebf5b2"
    separator-non-opaque: "#ffffff2b"
    fill-tertiary: "#7676803d"
    accent-blue: "#0091ff"
    accent-blue-text-aa: "#0091ff"
    accent-blue-text-on-gray-aa: "#27a2ff"
    accent-blue-fill-aa: "#0778d3"
    accent-green: "#30d158"
    accent-red-text-aa: "#ff4245"
    accent-red-text-on-gray-aa: "#ff6b6d"
    glass-fill: "#1a1a1af6"
    glass-fill-control: "#9090902e"
    tab-selection: "#121212"
    focus-ring: "#0091ff"
type:
  sans: '-apple-system, BlinkMacSystemFont, Inter, system-ui, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif'
  rounded: 'ui-rounded, -apple-system, BlinkMacSystemFont, Inter, system-ui, "Segoe UI", sans-serif'
  mono: 'ui-monospace, Menlo, Consolas, "Liberation Mono", monospace'
  files: [dist/fonts/InterVariable.woff2, dist/fonts/InterVariable-Italic.woff2]   # Inter, SIL OFL 1.1
  scale:
    body: {size: 17, line: 22, weight: 400, tracking: "-0.43px"}
    large-title: {size: 34, line: 41, weight: 400, tracking: "0.4px"}   # Navigationstitel hig-largetitle nutzt large-title-emphasized (700) wie das Kit
    title-1: {size: 28, line: 34, weight: 400, tracking: "0.38px"}
    title-2: {size: 22, line: 28, weight: 400, tracking: "-0.26px"}
    title-3: {size: 20, line: 25, weight: 400, tracking: "-0.45px"}
    headline: {size: 17, line: 22, weight: 600, tracking: "-0.43px"}
    callout: {size: 16, line: 21, weight: 400, tracking: "-0.31px"}
    subheadline: {size: 15, line: 20, weight: 400, tracking: "-0.23px"}
    footnote: {size: 13, line: 18, weight: 400, tracking: "-0.08px"}
    caption-1: {size: 12, line: 16, weight: 400, tracking: "0px"}
    caption-2: {size: 11, line: 13, weight: 400, tracking: "0.06px"}
space:
  base: 4          # Raster 4/8; iPhone-Seitenrand 16
radius:
  control: 999     # Kapsel: Tasten, Suchfelder, Segmente, Tab-Leiste
  group: 26        # var(--radius-group): gruppierte Listen, Karten
  mac-window: 16   # var(--radius-mac-window), Kit macOS 27
  sheet-top: 38
  sheet-bottom: 58
  icon-tile: 7     # Symbolfeld 30 × 30
size:
  hit-target: 44
  button: [28, 34, 50]
  row: [44, 60]
glass:
  panel: {fill: var(--glass-fill), blur: "7px", shadow: var(--shadow-glass)}
  control: {fill: var(--glass-fill-control), blur: "3px", shadow: var(--shadow-glass-control)}
motion:
  smooth: {easing: var(--easing-smooth), duration: "740ms"}
  snappy: {easing: var(--easing-snappy), duration: "700ms"}
  bouncy: {easing: var(--easing-bouncy), duration: "820ms"}
  reduced: {easing: linear, duration: "200ms"}
```

## Type scale

iOS-Skala oben (px = pt), betonte Varianten `…-emphasized`, Mac-Skala `mac-…` (13 pt Grundgröße), Medien `slide-*` (1920 × 1080) und `doc-*` (A4). Gewichte: 400, 600, 700 – Obergrenze 700. Eine Schriftfamilie (System bzw. Inter) plus Mono für Code.

## Do

- Inhalt deckend, Bedienelemente als Liquid Glass darüber (Tab-Leiste, Werkzeugleiste, Sheet, runde Tasten).
- Eine Akzentfarbe (Blau) für Antippbares; Rot nur für Löschen/Fehler; Grün für „an“.
- Text mit `*-aa`-Tokens, auf Grau, Glas und Steuerelement-Füllungen mit `*-on-gray-aa` (Löschen dort: `accent-red-text-on-gray-aa`).
- Tasten, Suchfelder, Segmente und Tab-Leiste als Kapsel; Gruppen und Karten mit `var(--radius-group)` (26).
- Trefferflächen mindestens 44 × 44.
- Abstände im 4/8-Raster; iPhone-Rand 16.
- Bewegung mit `easing-smooth`/`easing-snappy` und passender Dauer; bei reduzierter Bewegung überblenden.
- Linien-Glyphen (`hig-i`), einfarbig.
- Genau eine gefüllte Haupttaste je Ansicht.

## Don't (the lint reads this)

- Kein `box-shadow` unter Inhaltskarten; Schatten nur über die Glas-Tokens (`shadow-glass*`).
- Kein `backdrop-filter` außerhalb der Bedienebene; kein Glas auf Glas.
- Keine Verläufe (insbesondere blau-violett), kein Neon, kein Glühen.
- Keine Schriftstärke über 700, keine weitere Schriftfamilie, keine Versalien-Überschriften.
- Kein Abstand außerhalb des 4er-Rasters.
- Kein Eckenradius unter 7 bei Bedienelementen; keine eckigen Tasten.
- Keine Akzentfarbe auf großen Flächen außer der einen Haupttaste und Symbolfeldern.
- Keine freien Hex-Werte im Code – nur `var(--token)`.
- Keine SF-Pro- oder SF-Symbols-Dateien, kein Apple-Logo, kein „iOS“ in eigenen Marken.
