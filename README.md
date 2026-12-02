# iOS Core · HIG-DS v4

Persönliches Design System nach Apples Human Interface Guidelines und den Apple Design Resources (iOS/iPadOS 27, macOS 27) – zum Einbinden in Websites, Lernplattformen, Prototypen und zum Übertragen auf Folien, Dokumente, Flipcharts, Kleidung und Produkte.

## Schnellstart

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/KIMIII-DEV/iOS-Core@v4.0.0/dist/hig-ds.css">
<body class="hig">
  <button class="hig-btn hig-btn--prominent">Sichern</button>
</body>
```

Thema: `<html data-theme="light|dark|light-ic|dark-ic">` (automatisches Umschalten: Skript in KURZREFERENZ.md, Abschnitt „Einbinden“).

## Inhalt

| Datei | Zweck |
|---|---|
| `KURZREFERENZ.md` / `.pdf` | Bauanleitung: Regeln, Werte, Was gilt wo, Fehlerliste, Prüfliste |
| `DESIGN.md` | Tokens (YAML) und Do/Don't für Werkzeuge wie `/design-lint` |
| `VOICE.md` | Stimme und Ton |
| `llms.txt` | Einstieg für Sprachmodelle |
| `dist/` | `hig-ds.css` (alles), `tokens.css`, `bundle.css`, `tokens.json`, `fonts/` (Inter + OFL) |
| `examples/` | 15 Beispiele (Muster-Bildschirme, Medien), `index.html` |

## In anderen Chats verwenden

1. Das Design-System-Artefakt „iOS Core“ anhängen **oder** `KURZREFERENZ.md` in den Chat kopieren.
2. Den Satz ergänzen: „Baue ausschließlich mit `https://cdn.jsdelivr.net/gh/KIMIII-DEV/iOS-Core@v4.0.0/dist/hig-ds.css` (Klassen `hig-*`, Tokens `var(--…)`) und halte die Prüfliste ein.“

## Rechtliches

- Apple, iOS, macOS, SF Pro, SF Symbols und Liquid Glass sind Marken bzw. geschützte Werke von Apple Inc. Dieses Repository enthält keine Apple-Schriften, -Symbole, -Logos oder Kit-Grafiken und gibt den HIG-Wortlaut nicht wieder.
- Schrift: Inter © The Inter Project Authors, SIL Open Font License 1.1 (`dist/fonts/OFL.txt`).
- Für die eigenen Inhalte ist noch keine Lizenz festgelegt.
