# Studio Sommer_gram

Web-App zum Instagram-Konto sommer_gram: Archiv, Reel-Werkstatt, Zahlen. Geplant und gepostet wird hier nichts, das läuft im Claude-Chat über Metricool.

Dieses Repo ist öffentlich, also keine Zugangsdaten und nichts Persönliches. Den aktuellen Stand hält `STAND.md` fest. Design und Begründungen stehen ausführlich in `UMBAU.md`.

## So läuft die App

- Live: https://8gcbdy8y5g-cyber.github.io/studio/ (GitHub Pages, Branch `main`)
- `index.html`: Archiv (Startseite), Zahlen, Einstellungen
- `werkstatt.html`: Reels schneiden, rendern und teilen
- `galerie.css` ist die einzige Quelle für das Aussehen, `galerie.js` für die Navigation
- `studio-firebase.js`: Anmeldung, Firestore und `window.studioAPI`
- `sw.js`: Cache-Nummer bei jeder Änderung hochzählen (zuletzt v33)

## Nicht kaputt machen

Die Aufgabe „Instagram-Abgleich abends“ schreibt täglich über die App in die Datenbank. Sie braucht:

1. `window.studioAPI` mit `who`, `list`, `get`, `set`, `update`
2. die Adresse `#analytics-<igId>`, die das Detail öffnet
3. Einfügen eines Bildes (Cmd+V) im offenen Detail, Ziel `[data-sbfile]`
4. Typ und Datum als Text im Detail

Finger weg auch von `firebase-config.js`, der Anmeldung und den Icons.

## Vor jedem Push

1. Skripte mit `node --check` prüfen.
2. In 390 × 844 und 1440 × 900 öffnen, ohne Fehler in der Konsole.
3. Bilder von iPhone und Mac im Chat zeigen, dann nach Freigabe veröffentlichen.

## Gestaltung

Ruhig und fotografisch. Creme `#FBFAF7`, Text `#1A1917`, genau ein Akzent in Ziegelorange `#A8461A`. Überschriften in Instrument Serif, der Rest in Inter. Keine Karten, Verläufe oder Schatten.
