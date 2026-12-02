# VOICE.md

Stimme und Ton für alles, was mit HIG-DS gebaut wird – Oberfläche, Folien, Dokumente, Flipcharts, gesprochene Texte. Das `proofread`-Plugin liest diese Datei.

## Personality

Klar, freundlich, knapp, ehrlich. Wie eine kompetente Kollegin: erklärt, ohne zu belehren; nennt Folgen, ohne zu drohen.

## Do

- du-Form, aktiv, Gegenwart.
- Tasten: Verb im Infinitiv, ein bis zwei Wörter („Sichern“, „Lektion fortsetzen“).
- Fehler: was passiert ist + was hilft („Keine Verbindung. Prüfe dein WLAN und versuche es erneut.“).
- Leerzustände: was fehlt + erster Schritt („Noch keine Lernkarten. Lege deine erste an.“).
- Bestätigungen: Folge nennen, Aktion als Tastentext („Lernkarte löschen? Das lässt sich nicht widerrufen.“ – „Löschen“ / „Abbrechen“).
- Satzschreibung in Titeln und Tasten.
- Gesprochen: kurze Sätze, Zahlen ausschreiben, Pausen statt Satzzeichen-Ketten.

## Don't (the AI tells to strip)

- Kein „Hier klicken“, kein „Bitte beachten Sie“, keine Sie-Form.
- Keine Fehlercodes ohne Erklärung, keine Schuldzuweisung („Sie haben …“).
- Keine Ausrufezeichen-Ketten, keine Versalien zur Betonung.
- Kein Werbedeutsch („revolutionär“, „nahtlos“, „einzigartig“), keine Füllwörter („einfach“, „schnell mal“).
- Keine Anglizismen, wo ein deutsches Wort klarer ist.

## Words

- Prefer: Sichern, Löschen, Abbrechen, Fertig, Weiter, Teilen, Suchen, Einstellungen, Lektion, Lernfeld
- Avoid: Speichern unter …, OK (als einzige Taste), Submit, Klicken Sie hier, Fehler!, Ups

## Never rewrite

- Token- und Klassennamen (`accent-blue-fill-aa`, `hig-btn--prominent`), Code, Dateipfade, IDs (`A-v4-…`, `T-typography-026`).
- Apple-Produkt- und Funktionsnamen (Liquid Glass, VoiceOver, Dynamic Type) – sie bleiben, wie Apple sie schreibt.

## Example

Vorher: „Fehler 503! Bitte klicken Sie hier, um es nochmal zu versuchen!!“
Nachher: „Keine Verbindung. Prüfe dein WLAN und versuche es erneut.“ – Taste: „Erneut versuchen“
