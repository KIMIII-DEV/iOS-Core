# Änderungen

## v4.1.0 (2026-12-06)

**Kontrast (AA) – Fehler aus v4 behoben**
- Neu: `accent-red-text-on-gray-aa` (hell `#c61322`, dunkel `#ff6b6d`, hell-IC `#ba1124`, dunkel-IC `#ff7d80`). `hig-btn--destructive` erreichte mit `accent-red-text-aa` auf `fill-tertiary` nur 3,56:1 (hell) bzw. 3,24:1 (hell-IC); jetzt ≥ 4,6:1 in allen vier Themen.
- `accent-blue-text-on-gray-aa`: hell `#0168c4` → `#0164bc`, dunkel `#1a9cff` → `#27a2ff`, hell-IC `#1b61d8` → `#1858c4`. Graue Tasten (`hig-btn`) auf gruppiertem Grau lagen bei 4,35:1 bzw. 3,99:1 (IC).
- `text-secondary-on-gray-aa`: hell `#67676b` → `#646468`, hell-IC → `#5d5d61`. Suchfeld auf Grau lag bei 4,41:1 bzw. 4,01:1 (IC).
- Prüfung: jede Farbe gegen `bg-grouped-primary`, `bg-grouped-secondary` und `fill-tertiary` über beiden, in hell, dunkel, hell-IC, dunkel-IC.

**Regeln, die die Bibliothek selbst gebrochen hat**
- Suchfeld (`hig-search`) ist jetzt eine Kapsel (`radius-capsule`) statt Radius 10 – wie Regel und Kit-Stand.
- Keine festen Radien und Schatten mehr in `hig-*`: neue Tokens `radius-group` (26), `radius-icon-tile` (7), `radius-device-iphone` (44), `radius-mac-window` (16), `radius-mac-sidebar` (18, Annahme), `radius-tile-web` (28, Annahme), `shadow-seg-selected`, `shadow-toggle-knob`, `shadow-mac-lights`.

**Mac aus dem Kit statt geschätzt (A-v4-mac-1 teilweise geschlossen)**
- Quelle: macOS-27-Kit (`macOS_27_2.fig`), jetzt dekodierbar. Fensterradius 16 statt 24 (`radius-mac-window`), Seitenleiste 240 statt 220 (`size-mac-sidebar`), Titel-/Werkzeugleiste 52 bestätigt (`size-mac-toolbar`). Offen bleibt der Radius der schwebenden Seitenleiste.

**Themen ohne Skript**
- Ohne `data-theme` folgt `tokens.css` jetzt `prefers-color-scheme` und `prefers-contrast`. Vorher blieb eine Seite ohne JavaScript immer hell.

**Dokumentation**
- `hig-largetitle` nutzt bewusst `large-title-emphasized` (700) wie der Navigationstitel im Kit; `.large-title` bleibt 400. In Kurzreferenz und DESIGN.md vermerkt.
- Einstellungen auf dem Mac: App-Menü „Einstellungen …“ (⌘,) bzw. Menüleistenextra oben rechts, nie im Dock.
- Feste Version einbinden: `@v4.1.0` statt `@main`.
- `KURZREFERENZ.pdf` ist noch Stand v4.

**Aufgeräumt**
- `.claude/mind.mv2.lock` (Arbeitsdatei) entfernt, `.gitignore` ergänzt.
