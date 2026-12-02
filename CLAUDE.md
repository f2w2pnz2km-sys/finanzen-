# Finanzen-App – Hinweise für Claude

Persönliche iPhone-Web-App (PWA) von Lukas. Sprache der App und der Antworten: **Deutsch**, einfach erklärt.

## Aufbau
- `index.html` – die ganze App (HTML, CSS, JS in einer Datei, kein Build-Schritt)
- `sw.js` – Service Worker für Offline-Betrieb. **Bei jeder Änderung `CACHE`-Version hochzählen** (`finanzen-vN`).
- `manifest.webmanifest`, `icons/` – App-Name „Finanzen“ und Logo (Münzen-Symbol)
- Online über GitHub Pages: https://f2w2pnz2km-sys.github.io/finanzen-/ (Branch `main`, Ordner `/`)

## Daten
- Nur lokal im `localStorage` des iPhones, Schlüssel `finanzen-v1-abos`, `finanzen-v1-schulden`, `finanzen-v1-wetten`.
- **Datenformat nicht brechen** – sonst gehen Lukas' Einträge verloren. Neue Felder nur optional hinzufügen und in `fix()` absichern.
- Backup/Wiederherstellen über ⚙️ (Datei oder Text).

## Bereiche (Tabs unten)
1. **Übersicht** – 4 Fenster: Abos/Monat (ohne Auto), Auto/Monat, Dir geschuldet, Wetten gesamt; dazu „Als Nächstes fällig“, „Offene Schulden“, „Gut zu wissen“.
2. **Abos** – Name, Betrag, monatlich/jährlich (automatisch umgerechnet), Kategorie, nächste Abbuchung, Notiz. Kategorie **„Auto“** wird separat als „Mein Auto – Audi A3 Sportback“ geführt und **zählt nicht** zu den Abo-Summen.
3. **Schulden** – Person, Betrag, wofür, Datum; Teilzahlungen und weitere Beträge im Verlauf.
4. **Wetten** – Accounts (Anbieter + E-Mail, **kein Passwort**), Ein-/Auszahlungen einzeln mit Datum, Gewinn/Verlust, Diagramm letzte 6 Monate, interessante Zahlen. **Kein Monatslimit, keine Monatswerte** (vom Nutzer entfernt).

## Design-Wünsche des Nutzers
- Immer **dunkles Design**.
- **Kompakt**: Einträge als schmale Zeilen, Antippen öffnet Details/Bearbeiten.
- „+“-Button immer sichtbar; Tab-Leiste darf beim Scrollen nicht wackeln (eigener Scroll-Container `#scroller`).

## Nach Änderungen
Im iPhone-15-Pro-Max-Format testen (Playwright), committen und auf `main` pushen. Nutzer danach erinnern: 1–2 Min. warten, App komplett schließen und neu öffnen.
