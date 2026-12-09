# Finanzen-App – Hinweise für Claude

Persönliche iPhone-Web-App (PWA) von Lukas. Sprache der App und der Antworten: **Deutsch**, einfach erklärt.

## Aufbau
- `index.html` – die ganze App (HTML, CSS, JS in einer Datei, kein Build-Schritt)
- `sw.js` – Service Worker für Offline-Betrieb. **Bei jeder Änderung `CACHE`-Version hochzählen** (`finanzen-vN`).
- `manifest.webmanifest`, `icons/` – App-Name „Finanzen“ und Logo (Münzen-Symbol)
- Online über GitHub Pages: https://f2w2pnz2km-sys.github.io/finanzen-/ (Branch `main`, Ordner `/`)

## Daten
- Nur lokal im `localStorage` des iPhones, Schlüssel `finanzen-v1-abos`, `finanzen-v1-schulden`, `finanzen-v1-wetten`, `finanzen-v1-auto` (Tankbuch, Werkstatt, Termine), `finanzen-v1-rasur` (Rasierklingen: `stock`, `every` Tage, `min`, `changes`), `finanzen-v1-prefs` (Akzentfarbe, letztes Backup, `tabs` = Reihenfolge, `hide` = Tabs unter „Mehr“).
- Optionale Felder: Abos `end`, `notice`, `hist` (Preis-Verlauf); Schulden `dir` (`them` = mir geschuldet, `me` = ich schulde).
- Sicherheitskopie beim ersten Start von v8: `finanzen-v1-sicherung-v8`. Unlesbare Daten werden als `…-rettung` aufgehoben.
- **Datenformat nicht brechen** – sonst gehen Lukas' Einträge verloren. Neue Felder nur optional hinzufügen und in `fix()` absichern.
- Backup/Wiederherstellen über ⚙️ (Datei oder Text).

## Bereiche (Tabs unten, klein: Übersicht · Abos · Auto · Schulden · Wetten · Mehr)
1. **Übersicht** – Kachel-Raster (Bento): große Kachel Abos/Monat (ohne Auto) mit Farbleiste, Mein Audi, Nächste Abbuchung, Dir geschuldet, Wetten. Kacheln führen in die Bereiche. Darunter Backup-Erinnerung (alle 30 Tage), „Als Nächstes“ (Abbuchungen, Kündigungsfristen, Auto-Termine), Offene Schulden, Gut zu wissen.
2. **Abos** – Name, Betrag, monatlich/jährlich, Kategorie (feste Farbe + Emoji), nächste Abbuchung, Kündigungsfrist + Vertragsende („kündigen bis …“), Preis-Verlauf, Notiz. Kategorie „Auto“ erscheint unter Auto und zählt nicht zu den Abo-Summen.
3. **Auto** („Mein Audi“ – A3 Sportback) – Kosten pro Monat im Schnitt (feste Kosten + Sprit/Werkstatt der letzten 12 Monate), Tankbuch mit Verbrauch (Volltank-Methode) und Kosten pro km, Werkstatt & Pflege, Termine (TÜV, Inspektion, Reifen).
4. **Schulden** – zwei Richtungen: „Mir schuldet man“ und „Ich schulde“. Teilzahlungen und weitere Beträge im Verlauf.
5. **Wetten** – Accounts (Anbieter + E-Mail, **kein Passwort**), Ein-/Auszahlungen, Gewinn/Verlust, Diagramm 6 Monate. **Kein Monatslimit, keine Monatswerte.**
- Fenster (Sheets) lassen sich nach unten wegwischen (`dragClose()`, ab 110 px oder schnell), kein „Abbrechen“ nötig.
- „+“ öffnet immer ein Menü mit allem, was man eintragen kann. Lupe oben = Suche über alles. Wischen oben links/rechts = Bereich wechseln, Zeilen nach links wischen = Aktionen.
- „Mehr“ (öffnet sich bildschirmfüllend, wie Einstellungen/Rasierklingen/Suche): ausgeblendete Bereiche, Rasierklingen, Suche, Farbe & Backup, Leiste anpassen (Tabs verschieben / unter Mehr legen; Übersicht bleibt immer). **Rasierklingen nie auf der Übersicht zeigen** (Nutzerwunsch). Einstellungen: Akzentfarbe (Blau, Grün, Lila, Orange, Audi-Rot), Backup.

## Design-Wünsche des Nutzers
- Immer **dunkles Design**.
- **Kompakt**: Einträge als schmale Zeilen, Antippen öffnet Details/Bearbeiten.
- „+“-Button immer sichtbar; Kein eigener Ausgaben-Bereich (Vorschlag #7 vom Nutzer abgelehnt). Tab-Leiste darf beim Scrollen nicht wackeln (eigener Scroll-Container `#scroller`).

## Nach Änderungen
Im iPhone-15-Pro-Max-Format testen (Playwright), committen und auf `main` pushen. Nutzer danach erinnern: 1–2 Min. warten, App komplett schließen und neu öffnen.
