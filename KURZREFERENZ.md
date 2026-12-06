# HIG-DS v4.1 · Kurzreferenz

Zum Einfügen in andere Chats und Werkzeuge. Vollständiges System: Design-System-Artefakt „iOS Core“ (claude.ai) und dieses Repository. CSS: `https://cdn.jsdelivr.net/gh/KIMIII-DEV/iOS-Core@v4.1.0/dist/hig-ds.css`.

## In 60 Sekunden

1. **Einbinden:** `tokens.css` und `components/bundle.css` (dieses System) – oder aus GitHub: `<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/KIMIII-DEV/iOS-Core@v4.1.0/dist/hig-ds.css">` (Tokens, Bibliothek und Schrift Inter in einer Datei).
2. **Thema setzen:** ohne `data-theme` folgt die Seite dem Gerät (hell/dunkel, erhöhter Kontrast – seit v4.1 ohne Skript). Fest wählen: `<html data-theme="light|dark|light-ic|dark-ic">`.
3. **Bauen aus `hig-*`-Klassen** (Katalog unten) und den Textstil-Klassen (`.body`, `.headline`, `.large-title` …). Werte nur über `var(--token)`, nie freie Hex-Werte oder Pixel.
4. **Vorlage wählen:** Muster-Bildschirme `ScreenSettings`, `ScreenDetail`, `ScreenTabBarApp`, `ScreenSheet`, `ScreenIPadSplit`, `ScreenMacWindow`, `ScreenWebsite`; Medien `MediaSlides`, `MediaDocument`, `MediaFlipchart`, `MediaApparel`, `MediaProduct`, `MediaVoice`.
5. **Vor Abgabe** die Prüfliste abhaken.

## Zwölf Regeln, die den Apple-Eindruck tragen

1. **Zwei Ebenen.** Inhalt liegt deckend unten (Weiß/Schwarz, gruppierte Flächen); Bedienelemente schweben als Liquid Glass darüber (Tab-Leiste, Werkzeugleiste, Sheet, runde Tasten). Kein Glas im Inhalt, kein Glas auf Glas. · 07-materialien, Komponente Materials
2. **Systemschrift.** Auf Apple-Geräten zeichnet das System (SF Pro); überall sonst **Inter** (liegt bei, Lizenz OFL). Größen, Zeilenhöhen und Laufweiten exakt nach der Skala unten; Satzschreibung, keine Versalien-Überschriften. · 05-typografie, `schrift.json`
3. **Eine Akzentfarbe.** Blau für alles Antippbare; Rot nur für Löschen/Fehler, Grün für „an“. Flächen neutral. Für Text immer die AA-Tokens. · 04-farbe
4. **Kapseln und große Radien.** Tasten, Suchfelder, Segmente, Tab-Leiste: Kapsel. Gruppen und Karten: `var(--radius-group)` (26). Sheets: 38/58. · `kit_masse.json`
5. **44 pt Trefferfläche.** Alles Antippbare ist mindestens 44 × 44 pt groß. · 03-barrierefreiheit
6. **Ruhiger Rand.** iPhone-Seitenrand 16 pt, Abstände im 4/8-Raster, viel Weißraum, linksbündig. · 06-layout
7. **Navigation nach Plattform.** iPhone: Tab-Leiste unten (3–5 Tabs) + Werkzeugleiste oben mit großem Titel. iPad/Mac/Web groß: Seitenleiste. Kein Hamburger-Menü. · Komponenten TabBars, Sidebars
8. **Listen statt Kacheln für Einstellungen.** Gruppierte Listen, Zeile ≥ 44 pt, eingerückte Haarlinie, Chevron für Navigation, Schalter für an/aus. · ListsAndTables
9. **Federn statt Kurven.** Übergänge mit `easing-smooth`, Rückmeldung mit `easing-snappy`, je mit passender Dauer; bei „Bewegung reduzieren“ überblenden. · Komponente Motion
10. **Linien-Glyphen.** Einfarbig, 2 px, runde Enden, in Textfarbe oder Akzent. Keine Emoji, keine bunten Illustrationen als Symbole, keine SF Symbols außerhalb von Apple-Plattform-Entwürfen. · 08-icons-bilder-marke
11. **Kurze, klare Sprache.** du-Form, Verben auf Tasten („Sichern“), Fehler mit Ursache und Ausweg. · 10-sprache-datenschutz, MediaVoice
12. **Eine Hauptaktion je Ansicht.** Genau eine gefüllte Taste; alles andere grau, schlicht oder in der Leiste. · Komponente Buttons

## Werte auf einen Blick

### Farben (Kern)

| Token | Rolle | Hell | Dunkel |
|---|---|---|---|
| `bg-primary` | Grundfläche | `#ffffff` | `#000000` |
| `bg-secondary` | Fläche darunter / Kacheln | `#f2f2f7` | `#1c1c1e` |
| `bg-grouped-primary` | Hintergrund gruppierter Listen | `#f2f2f7` | `#000000` |
| `bg-grouped-secondary` | Listen- und Kartenfläche | `#ffffff` | `#1c1c1e` |
| `label-primary` | Text | `#000000` | `#ffffff` |
| `label-secondary` | Apple-Wert sekundär (Referenz) | `#3c3c4399` | `#ebebf5b2` |
| `text-secondary-aa` | sekundärer Text auf Weiß (AA) | `#6e6e72` | `#ebebf5b2` |
| `text-secondary-on-gray-aa` | sekundärer Text auf Grau/Glas/Füllung (AA) | `#646468` | `#ebebf5b2` |
| `separator-non-opaque` | Haarlinie | `#0000001f` | `#ffffff2b` |
| `fill-tertiary` | Feld-/Tastenfläche | `#7676801f` | `#7676803d` |
| `accent-blue` | Akzent (Apple-Wert) | `#0088ff` | `#0091ff` |
| `accent-blue-text-aa` | Link/Akzenttext auf Weiß | `#0176df` | `#0091ff` |
| `accent-blue-text-on-gray-aa` | Link/Akzenttext auf Grau/Glas/Füllung | `#0164bc` | `#27a2ff` |
| `accent-blue-fill-aa` | gefüllte Taste mit weißem Text | `#0176df` | `#0778d3` |
| `accent-green` | Schalter an | `#34c759` | `#30d158` |
| `accent-red-text-aa` | Löschen/Fehlertext | `#e91628` | `#ff4245` |
| `accent-red-text-on-gray-aa` | Löschen/Fehlertext auf Grau/Füllung (z. B. `hig-btn--destructive`) | `#c61322` | `#ff6b6d` |
| `glass-fill` | Glas: Fläche | `#f6f6f6ba` | `#1a1a1af6` |
| `glass-fill-control` | Glas: Steuerelement | `#f0f0f08d` | `#9090902e` |
| `tab-selection` | Auswahlkapsel Tab | `#ededed` | `#121212` |
| `focus-ring` | Fokusring | `#0088ff` | `#0091ff` |

Alle Farben mit IC-Varianten und Belegen: 19-tokens. Regel: Apple-Werte sind Referenz; für Text und gefüllte Tasten die `*-aa`-Tokens, auf Grau und Glas die `*-on-gray-aa`-Tokens (v4-Befund, `aa_grau.json`).

### Schrift – iOS/iPadOS (iOS)

| Stil (Klasse) | Größe/Zeile | Gewicht | Laufweite |
|---|---|---|---|
| `.body` | 17px/22px | 400 | -0.43px |
| `.large-title` | 34px/41px | 400 | 0.4px |
| `.large-title-emphasized` (= `hig-largetitle`, Navigationstitel wie im Kit) | 34px/41px | 700 | 0.4px |
| `.title-1` | 28px/34px | 400 | 0.38px |
| `.title-2` | 22px/28px | 400 | -0.26px |
| `.title-3` | 20px/25px | 400 | -0.45px |
| `.headline` | 17px/22px | 600 | -0.43px |
| `.callout` | 16px/21px | 400 | -0.31px |
| `.subheadline` | 15px/20px | 400 | -0.23px |
| `.footnote` | 13px/18px | 400 | -0.08px |
| `.caption-1` | 12px/16px | 400 | 0px |
| `.caption-2` | 11px/13px | 400 | 0.06px |

Betonte Varianten: `…-emphasized` (Gruppe „iOS – Hervorgehoben“; `headline` ist bereits halbfett). Mac: Klassen `mac-…` (13-pt-Skala). Familien: `--font-sans` = `-apple-system, BlinkMacSystemFont, Inter, system-ui, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`.

### Schrift – Medien (eigene Schicht)

| Stil (Klasse) | Größe/Zeile | Gewicht | Laufweite |
|---|---|---|---|
| `.slide-display` | 96px/104px | 700 | 0 |
| `.slide-title` | 64px/72px | 700 | 0.004em |
| `.slide-headline` | 40px/48px | 600 | 0.01em |
| `.slide-body` | 32px/42px | 400 | 0.013em |
| `.slide-caption` | 24px/30px | 400 | 0.003em |
| `.doc-title` | 40px/48px | 700 | 0.014em |
| `.doc-heading` | 24px/32px | 700 | -0.025em |
| `.doc-subheading` | 18px/24px | 600 | -0.006em |
| `.doc-body` | 14px/21px | 400 | 0.012em |
| `.doc-caption` | 11px/15px | 400 | 0.026em |

### Abstände, Radien, Maße

- Abstände: `layout-margin-iphone` 16px, `layout-margin-ipad` 20px, `space-2` 2px, `space-4` 4px, `space-6` 6px, `space-8` 8px, `space-10` 10px, `space-12` 12px, `space-16` 16px, `space-20` 20px, `space-24` 24px, `space-32` 32px, `space-padding-bezeled` 12px, `space-padding-borderless` 24px, `margin-widget` 16px, `margin-widget-grouped` 11px, `margin-live-activity` 14px, `tvos-safe-area-vertical` 60px, `tvos-safe-area-horizontal` 80px, `visionos-control-center-spacing` 60px, `visionos-control-gap` 16px
- Radien: `radius-sheet-top-iphone` 38px, `radius-sheet-top-ipad` 32px, `radius-sheet-ipad-alt-iphone` 38px, `radius-sheet-ipad-alt-ipad` 38px, `radius-sheet-bottom-iphone` 58px, `radius-sheet-bottom-ipad` 32px, `radius-popover-iphone` 38px, `radius-popover-ipad` 38px, `radius-control-mini` 4px, `radius-control-small` 5px, `radius-control-medium` 6px, `radius-control-large` 7px, `radius-control-xl` 9px, `radius-4` 4px, `radius-6` 6px, `radius-8` 8px, `radius-10` 10px, `radius-12` 12px, `radius-14` 14px, `radius-20` 20px, `radius-24` 24px, `radius-capsule` 1000px
- iPhone (Kit): Gerät 402 × 874 pt (Ecke 44), Statusleiste 62, Werkzeugleiste 54, runde Glas-Taste 44, Tab-Leiste 402 × 95 mit Tabs 72 × 54, Zeile 44 / 60, Symbolfeld 30 (Radius 7), Taste 28 / 34 / 50, Segmente 32, Schalter 64 × 28, Suchfeld 36 (unten 48). · `kit_masse.json`

### Liquid Glass (CSS-Rezept)

```css
.flaeche { background: var(--glass-fill); backdrop-filter: blur(var(--glass-blur-panel)); box-shadow: var(--shadow-glass); }
.taste   { background: var(--glass-fill-control); backdrop-filter: blur(var(--glass-blur-control)); box-shadow: var(--shadow-glass-control); border-radius: 999px; }
@media (prefers-reduced-transparency: reduce) { .flaeche, .taste { backdrop-filter: none; background: var(--bg-secondary); } }
```

Gemessen am Kit-Export: Fläche hell Deckkraft 0.73 (Füllwert 246), dunkel 0.97; Unschärfe `7px` bzw. `3px` (Kit-Frost 16 bzw. 6 – nicht als CSS-Wert übernehmen). Schatten hell: `0px 8px 48px 0px #00000040, 0px 0px 0px 0.5px #00000024, -1.25px 0px 0px -0.75px #00000024, 1.25px 0px 0px -0.75px #00000024, inset 0px 40px 10px -40px #ffffff28, inset 0px -40px 10px -40px #ffffff28`. Ecken: Kit-Radius genügt (mittlere Abweichung 0.513 px); mit `corner-shape` ×1,12 + `superellipse(1.2)` noch genauer. · `glass_kit.json`, `glas_messung.json`, `ecken.json`

### Bewegung

| Feder | Kurve | Dauer | Überschwingen | Einsatz |
|---|---|---|---|---|
| smooth | `var(--easing-smooth)` | `740ms` | 0.0 % | Übergänge |
| snappy | `var(--easing-snappy)` | `700ms` | 0.63 % | Antippen, Schalter |
| bouncy | `var(--easing-bouncy)` | `820ms` | 4.6 % | Erfolg, sparsam |
| reduziert | `var(--easing-reduced)` | `200ms` | 0 | „Bewegung reduzieren“ |

### Fokus

`outline: var(--focus-ring-width) solid var(--focus-ring); outline-offset: var(--focus-ring-offset);` – in `hig-*` bereits gesetzt (`:focus-visible`).

## Detailfragen (aus dem Blindtest)

- **Einstellungen erreichen:** iPhone/iPad: runde Glas-Taste oben rechts (`hig-iconbtn` mit `hig-i--gear`), nicht als Text-Link. Mac: im App-Menü „Einstellungen …“ (⌘,); zusätzlich darf ein Menüleistenextra oben rechts sie öffnen (Menü; Bedienfeld nur bei komplexer Funktion) – nie im Dock.
- **Statusleiste in Entwürfen:** `hig-statusbar` mit Uhrzeit 9:41 und den Glyphen `signal`, `wifi`, `battery` (Annahme `A-v4-layout-4`).
- **Karten:** Titel `.headline` oder `.title-3-emphasized`, Metazeile `.footnote` + `hig-secondary`, Fortschritt `hig-progress` (Breite als Inline-Prozent, z. B. `style="width:67%"` – Wert, kein Token).
- **Zeile mit Fortschritt:** `hig-row__main` › `hig-row__title` + `hig-row__meter` (enthält `hig-progress` und den Prozentwert in `.footnote`).
- **Tab-Leiste ohne Such-Taste:** die Glas-Kapsel steht mittig (automatisch); mit Such-Rolle links Kapsel, rechts runde Taste.
- **Um das Gerät:** Fläche `bg-secondary`; das Gerät selbst `hig-device` (Ecke 44, kein erfundener Rahmen).
- **Klassen `hd-`/`hk-`** (v3) zeigen den Kit-Stand als Referenz (z. B. `hd-btn--prominent` in Kit-Blau, mit weißem Text unter AA); für eigene Arbeit immer `hig-*`.

## Was gilt wo (Plattform und Medium)

| Medium | Grundlage | Schrift | Glas | Thema | Vorlage |
|---|---|---|---|---|---|
| iPhone-App | iOS-Skala, Rand 16 | System, sonst Inter | Leisten, Sheets, runde Tasten | alle vier | ScreenSettings, ScreenDetail, ScreenTabBarApp, ScreenSheet |
| iPad | iOS-Skala, Seitenleiste | System, sonst Inter | Seitenleiste, Leisten | alle vier | ScreenIPadSplit |
| Mac | macOS-Skala (13 pt); Fenster Radius 16, Seitenleiste 240, Leiste 52 (Kit macOS 27) | System, sonst Inter | Seitenleiste, Werkzeugleiste | alle vier | ScreenMacWindow |
| Website / Web-App | iOS-Skala + `hig-display`/`hig-lead` | `--font-sans` (Inter als Webfont) | nur Navigation und schwebende Elemente | hell/dunkel nach System, IC per Skript | ScreenWebsite |
| PDF / Dokument | `doc-*`, A4 | Inter eingebettet | nein (flach) | immer hell | MediaDocument |
| Präsentation | `slide-*`, 1920 × 1080 | Inter installieren | nein (flach) | hell, Kapitel dunkel | MediaSlides |
| Flipchart | Zonen, 4 Stifte | Handschrift | nein | Papier | MediaFlipchart |
| Sprache, Stimme | du, Verben, Pausen | – | – | – | MediaVoice |
| Kleidung | 1 Druckfarbe, kleine Marke | Inter Bold (Wortmarke) | nein | – | MediaApparel |
| Produkte, Druck | flach, Radien, 1 Akzent | Inter | nein | hell | MediaProduct |

## Nicht Apple – die häufigsten Fehler

| Statt … | … so |
|---|---|
| Blau-violette Verläufe, Neon, Glühen | einfarbige Flächen, eine Akzentfarbe |
| Glas auf Karten, Glas über Glas, Glas im Text | Glas nur für schwebende Bedienelemente |
| Schlagschatten unter Karten (Material-Look) | deckende Karte auf gruppiertem Grau, ohne Schatten |
| eckige Tasten (Radius 4–8), Umrandungstasten | Kapsel, gefüllt (Haupttaste) oder grau |
| fremde Schriften (Roboto, Poppins, Montserrat …), Versalien | System bzw. Inter, Skala dieses Systems, Satzschreibung |
| Laufweite auf Gefühl | Laufweite aus der Skala (z. B. Body −0,43 px) |
| gefüllte oder bunte Symbole, Emoji als Icons | Linien-Glyphen 2 px |
| Hamburger-Menü auf dem iPhone | Tab-Leiste unten |
| zentrierte Listen, fehlende Chevrons, Checkbox für an/aus | linksbündige Zeilen, Chevron, Schalter |
| graue Schrift unter 4,5:1 | `text-secondary-aa` / `text-secondary-on-gray-aa` |
| „Hier klicken“, Sie-Form, Fehlercodes | Verb auf der Taste, du-Form, Ursache + Ausweg |
| Hover-Sprünge, Wackeln, lange Animationen | Federn aus diesem System, reduziert = überblenden |
| SF Pro / SF Symbols als Webfont, Apple-Logo, „iOS“ auf eigenen Produkten | Systemschrift über `-apple-system`, sonst Inter; eigene Marke |

## Prüfliste vor Abgabe

- [ ] Nur Tokens (`var(--…)`) und `hig-*`-Klassen; keine freien Farben/Pixel.
- [ ] Inhalt deckend, Bedienebene Glas; nirgends Glas auf Glas.
- [ ] Eine Akzentfarbe, genau eine Haupttaste je Ansicht.
- [ ] Textstile aus der Skala; keine Versalien; Laufweite aus den Tokens.
- [ ] Tasten, Suchfelder, Segmente als Kapsel; Gruppen/Karten Radius 26.
- [ ] Trefferflächen ≥ 44 pt.
- [ ] Text ≥ 4,5:1 (groß ≥ 3:1) in hell, dunkel und beiden IC-Themen.
- [ ] Fokusring sichtbar; Reihenfolge logisch; alle Symboltasten mit `aria-label`.
- [ ] `prefers-reduced-motion` und `prefers-reduced-transparency` berücksichtigt (in `hig-*` enthalten).
- [ ] Zustände nie nur über Farbe.
- [ ] Navigation passend zur Plattform (Tab-Leiste / Seitenleiste).
- [ ] Texte: du-Form, Verben, keine Fehlercodes.
- [ ] Keine Apple-Marken, -Schriftdateien oder SF Symbols in Web, Druck, Kleidung, Produkten.
- [ ] Druck/PDF im hellen Thema, Farben über Lab-Werte abgestimmt.

## Schrift und Lizenz

Apples Schriften (SF Pro, SF Compact, SF Mono, New York, SF Arabic, Hebrew, Armenian, Georgian) dürfen laut ihren Lizenzen nur für Entwürfe von Bedienoberflächen für Apple-Betriebssysteme genutzt werden – nicht für Websites, Dokumente, Grafik, Produkte und nicht weitergegeben werden. Deshalb: Auf Apple-Geräten zeichnet `-apple-system` die Systemschrift; überall sonst lädt **Inter 4.001** (Achsen Gewicht 100–900, optische Größe 14–32; Dateien unter `fonts/`, Lizenz SIL OFL 1.1 unter `assets/Schrift`). Kalibrierung: Die Kit-Laufweiten passen für Inter ohne Zuschlag (Median 0.0 em, Mittel 0.0009 em). · `schrift.json`

## Komponenten-Katalog `hig-*`

| Klasse | Zweck | Maß |
|---|---|---|
| `hig`, `hig--grouped` | Wurzel: Schrift, Farbe, Fokus | Body 17/22 |
| `hig-glass`, `hig-glass-control`, `hig-glass-idle`, `hig-glass-tinted` | Liquid Glass | siehe Rezept |
| `hig-btn` + `--sm/--md/--lg`, `--prominent/--gray/--plain/--destructive/--glass`, `--wide`, `--icon` | Tasten | 28 / 34 / 50 |
| `hig-iconbtn`, `hig-iconbtn--tinted`, `hig-btngroup` | runde Glas-Tasten, Gruppe in einer Kapsel | 44 |
| `hig-device`, `hig-statusbar`, `hig-topbar`, `hig-largetitle`, `hig-subtitle`, `hig-scrolledge(--bottom)`, `hig-homeindicator` | iPhone-Rahmen und Leisten | 402 × 874, 62, 54 |
| `hig-tabbar`, `hig-tabbar__group`, `hig-tab`, `hig-tabbar__round` | Tab-Leiste als Glas-Kapsel | 72 × 54, rund 62 |
| `hig-section`, `hig-section__header/__footer`, `hig-list(--icons)`, `hig-row(--tall/--action/--destructive)`, `hig-row__icon/__main/__title/__sub/__detail/__chev`, `hig-pill` | gruppierte Listen | Radius 26, Zeile 44 / 60 |
| `hig-toggle`, `hig-seg(--lg)`, `hig-search(--glass)`, `hig-progress`, `hig-badge`, `hig-chip` | Steuerelemente | 64 × 28, 32/50, 36/48 |
| `hig-card`, `hig-card__media/__body` | Karten (Inhalt) | Radius 26 |
| `hig-scrim`, `hig-sheet(--large)`, `hig-sheet__grabber/__bar/__title` | Sheets | 38 / 58 |
| `hig-ipad`, `hig-sidebar-float`, `hig-sidebar-row` | iPad | 1210 × 834 |
| `hig-mac`, `hig-mac-window`, `hig-mac-sidebar`, `hig-mac-lights`, `hig-mac-toolbar`, `hig-mac-row`, `hig-mac-heading` | Mac | 13 pt |
| `hig-web`, `hig-webnav`, `hig-wrap`, `hig-hero`, `hig-display`, `hig-lead`, `hig-grid`, `hig-tile`, `hig-eyebrow` | Web | 980 px |
| `hig-slide(--dark)`, `hig-slide__foot`, `hig-page`, `hig-page__foot` | Folie, A4-Seite | 1920 × 1080, 794 × 1123 |
| `hig-appear`, `hig-pop` | Erscheinen mit Feder | smooth / bouncy |
| `hig-i hig-i--<name>` (+ `--sm/--lg`) | Linien-Glyphen (Maske, Farbe = Textfarbe) | 22 px |

Glyphen (45): `chevron-right`, `chevron-left`, `chevron-down`, `chevron-updown`, `plus`, `minus`, `xmark`, `check`, `search`, `share`, `info`, `ellipsis`, `house`, `book`, `cap`, `play`, `person`, `bell`, `sliders`, `calendar`, `clock`, `star`, `heart`, `trash`, `compose`, `mic`, `photo`, `lock`, `sidebar`, `arrow-up-right`, `globe`, `chart`, `grid`, `folder`, `doc`, `wifi`, `signal`, `battery`, `bubble`, `bolt`, `tshirt`, `shippingbox`, `speaker`, `gear`, `pencil-tip` – Definition in `components/bundle.css` (Abschnitt „Icons“).

## Einbinden

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/KIMIII-DEV/iOS-Core@v4.1.0/dist/hig-ds.css">
<script>
  const dk = matchMedia('(prefers-color-scheme: dark)'), ic = matchMedia('(prefers-contrast: more)');
  const set = () => document.documentElement.dataset.theme = (dk.matches ? 'dark' : 'light') + (ic.matches ? '-ic' : '');
  set(); dk.addEventListener('change', set); ic.addEventListener('change', set);
</script>
<body class="hig">…</body>
```

Für andere Chats und Werkzeuge: `DESIGN.md`, `KURZREFERENZ.md`, `VOICE.md` und `llms.txt` im GitHub-Repository KIMIII-DEV/iOS-Core fassen diese Bauanleitung zusammen.

## Wo steht was

Belege und Herleitung: 19-tokens (alle Tokens), 20-komponenten-index, 21-quellen-mapping (Quellen, Annahmen v4), 22-befunde (offene Fragen, v4-Befunde), 23-admin-archiv (Versionen). Lokale Manifeste (`manifests/v4/*.json`) enthalten alle per Skript gemessenen Zahlen.
