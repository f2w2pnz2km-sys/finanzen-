# Verbesserungs-Ideen für die Finanzen-App

Stand: 02.12.2026 · Recherche aus Ausgaben-Apps (Copilot, Rocket Money, Bobby, Splitwise, Contrax, Auto-Kosten-Apps), Design-Ratgebern und deutschen Haushaltsbuch-Ratgebern.
Grundsatz bleibt: **keine Kontostände**, nur Ausgaben – dunkel, kompakt, alles lokal auf dem iPhone.

**Umgesetzt am 02.12.2026:** 1, 2, 3, 4, 5, 6, 8, 11, 12, 19, 24, 25, 28, 29, 30, 31, 39.

Jede Idee hat eine Nummer. Du kannst mir später einfach sagen: „Mach 1, 4, 7 und 12“.

Aufwand: 🟢 klein · 🟡 mittel · 🔴 groß

---

## A. Navigation & Aufbau – weg von „nur die Leiste“

**1. Startseite als Kachel-Raster (Bento-Layout) 🟡**
Statt 4 gleich großer Fenster: unterschiedlich große Kacheln. Eine große Kachel „Fixkosten pro Monat gesamt“, daneben kleinere (Auto, Dir geschuldet, Wetten, Nächste Abbuchung). **Antippen einer Kachel öffnet direkt den Bereich** – so wird die Übersicht selbst zur Navigation und die Leiste nur noch Nebensache. (Bento-Grids sind laut mehreren Design-Ratgebern 2026 *der* Standard für Finanz-Übersichten.)

**2. Großer „+“-Button mit Schnellauswahl 🟢**
Ein Tipp auf „+“ öffnet ein kleines Menü: *Abo · Ausgabe · Tanken · Schulden · Wette*. Man muss also nicht erst den richtigen Tab suchen, um etwas einzutragen.

**3. Wischen zwischen den Bereichen 🟡**
Nach links/rechts wischen wechselt zwischen Übersicht → Abos → Schulden → Wetten (wie bei Fotos). Leiste bleibt als Orientierung.

**4. Leiste mit „Mehr“-Feld 🟢**
Wenn neue Bereiche dazukommen (z. B. Auto, Ausgaben), passen nicht mehr alle unten hin. Material-Design-Regel: max. 5 Tabs. Lösung: 4 Haupt-Tabs + „Mehr“, das ein Blatt von unten mit den restlichen Bereichen öffnet.

**5. Suche über alles 🟡**
Lupe oben: „Netflix“, „Max“, „Tanken“ eintippen → findet Abos, Schulden, Ausgaben, Wetten gleichzeitig.

**6. Wischgesten auf Zeilen 🟡**
Zeile nach links wischen → Löschen/Pausieren, nach rechts → „Bezahlt“ (bei Schulden) oder „Abbuchung erledigt“.

---

## B. Neue Bereiche & Kategorien (nur Ausgaben)

**7. Neuer Bereich „Ausgaben“ (schnell eintragen) 🟡** – *wichtigste neue Idee*
Für alles, was kein Abo ist: Einkauf, Essen gehen, Tanken, Kleidung, Geschenke … Eintragen in 3 Sekunden:
- Zuerst **großes Zahlenfeld** (Betrag), dann eine Kategorie antippen (Symbole statt Liste), fertig. Datum = heute automatisch.
- „Zuletzt benutzt“-Knöpfe: z. B. „Bäcker 4,50 €“ mit einem Tipp nochmal eintragen.
- Monatsansicht: Summe pro Kategorie als Balken, Vergleich zum Vormonat („+12 % mehr für Essen gehen“).

Vorschlag Kategorien (nach Finanztip / Verbraucherzentrale – nicht zu viele, sonst unübersichtlich):
🛒 Lebensmittel · 🍔 Essen gehen & Lieferdienst · ☕ Unterwegs (Bäcker, Kiosk, Snacks) · 👕 Kleidung · 🧴 Drogerie · 🏠 Haushalt · 🎁 Geschenke · 🎉 Freizeit & Ausgehen · 💊 Gesundheit · 🛠️ Arbeit (Arbeitsschuhe, Kleidung – evtl. steuerlich absetzbar!) · 📦 Online-Bestellungen · ❓ Sonstiges

**8. Eigener Bereich „Mein Audi“ 🟡**
Das Auto ist schon getrennt – das könnte ein richtiger Bereich werden (Auto-Apps wie „My Car Expense“, „PitSync“ machen genau das):
- **Tankbuch**: Datum, Liter, Preis, km-Stand → App rechnet **Verbrauch (l/100 km)** und **Kosten pro km** aus. Interessant für die Fahrten Selm ↔ Lünen.
- **Werkstatt/Wartung**: Ölwechsel, Reifen, Inspektion, Reparaturen mit Datum und km.
- **Termine mit Erinnerung**: **TÜV/HU**, Inspektion, Reifenwechsel (O bis O: Oktober–Ostern), Versicherungswechsel (Stichtag 30.11.).
- **Feste Kosten**: Versicherung, Kfz-Steuer, Finanzierung/Leasing (falls vorhanden), Parken, Waschanlage.
- Kachel „Auto kostet dich wirklich X €/Monat“ (fest + Tanken + Werkstatt zusammen).

**9. Mehr Abo-Kategorien 🟢**
Aktuell: Streaming, Musik, Handy & Internet, Versicherung, Sport & Fitness, Software & Cloud, Auto, Zeitung, Gaming, Sonstiges.
Ergänzen: **Wohnen & Nebenkosten** (Miete, Strom, Gas, Rundfunkbeitrag), **Mitgliedschaften** (Verein, Gewerkschaft, ADAC), **Bank & Karten** (Kontoführung, Kreditkarte), **Kredite & Raten**, **Sparpläne/Vorsorge**, **Lieferdienste & Shopping-Abos** (Amazon Prime, Lieferando+), **Spenden**.
Plus: **eigene Kategorien anlegen** (häufig gewünschte Funktion in Haushaltsbuch-Apps).

**10. Jahreskosten / „Rücklagen-Rechner“ 🟢**
Viele Kosten kommen nur 1× im Jahr (Kfz-Versicherung, Kfz-Steuer, ADAC, Amazon Prime …). Idee aus den „Sinking Funds“ (YNAB, NerdWallet): App zeigt **„Leg jeden Monat X € zurück, dann tut der Januar nicht weh“** und einen Kalender, in welchem Monat welche große Abbuchung kommt.

---

## C. Abos noch schlauer machen

**11. Kündigungsfrist & Laufzeit 🟢**
Neue Felder: *Vertragsende* und *Kündigungsfrist* (z. B. 1 Monat / 3 Monate). Die App zeigt dann: „**Spätestens kündigen bis 31.01.**“ – nicht nur das Ablaufdatum (häufigster Fehler laut Vertragsmanager-Ratgebern: Erinnerung kommt zu spät).

**12. Preis-Verlauf 🟢**
Wenn du den Betrag eines Abos änderst, merkt sich die App den alten Preis: „Netflix: 13,99 € → 15,99 € (+14 %) seit März“. Rocket Money macht genau das automatisch. Hilfreich, weil Preiserhöhungen oft per Mail kommen, die keiner liest.

**13. Probe-Abo-Wächter 🟢**
Haken „Kostenlose Probezeit bis …“ → steht ganz oben in „Als Nächstes fällig“ in Rot, damit man nicht in ein Bezahl-Abo rutscht.

**14. Abo pausieren / „Brauche ich das noch?“ 🟢**
Status: aktiv · pausiert · gekündigt (läuft noch bis …). Gekündigte bleiben im Verlauf, damit man sieht, wie viel man **durch Kündigen gespart** hat („Gespart dieses Jahr: 96 €“).

**15. Nutzungs-Check 🟡**
Einmal im Monat fragt die App kurz: „Hast du Disney+ diesen Monat genutzt? 👍/👎“. Nach 2× 👎: Hinweis „Kündigen spart 120 €/Jahr“.

**16. Kosten anders darstellen 🟢**
Neben „pro Monat“ auch „**pro Jahr**“ und „**pro Tag**“ anzeigen, und „Du arbeitest X Stunden im Monat für deine Abos“ (Stundenlohn einmal in den Einstellungen eintragen – kein Kontostand, nur eine Zahl).

---

## D. Schulden runder machen

**17. Zahlungsziel & Erinnerung 🟢**
Feld „Wann wollte er/sie zahlen?“ → überfällige Schulden rot markieren, Tage seit dem Leihen anzeigen.

**18. Erinnerung per WhatsApp/Nachricht 🟢**
Knopf „Erinnern“ öffnet das iPhone-Teilen-Menü mit fertigem Text: „Hey Max, kurze Erinnerung: offen sind noch 40 € für Tanken (12.11.) 🙂“.

**19. Auch „Ich schulde“ 🟡**
Zweite Richtung: was *du* anderen schuldest. Übersicht dann: „Dir geschuldet 120 € · Du schuldest 30 €“.

**20. Ausgabe teilen 🟡**
Wie Splitwise, nur einfach: Beim Eintragen einer Ausgabe „mit Max geteilt (50/50)“ → Max' Anteil landet automatisch bei Schulden.

---

## E. Wetten – Übersicht & Schutz

**21. Freiwilliges Warn-Signal (kein Limit) 🟢**
Du hast das Monatslimit bewusst entfernt – das bleibt so. Optional nur ein dezenter Hinweis, wenn z. B. 3 Einzahlungen an einem Tag kommen. Kann man auch weglassen.

**22. Info-Karte „Gut zu wissen“ 🟢**
In Deutschland gilt anbieterübergreifend ein Einzahlungslimit von **1.000 € im Monat** (LUGAS, GlüStV 2021 §6c), und es gibt die Sperrdatei **OASIS** (Selbstsperre, mind. 3 Monate). Nur als Info, nicht als Vorschrift.

**23. Gewinn/Verlust pro Anbieter & Jahr 🟢**
Ranking: „Bester Anbieter / schlechtester Anbieter“, Jahresbilanz 2026 vs. 2025, längste Serie ohne Einzahlung.

---

## F. Design schöner & runder

**24. Einheitliche Symbole & Farben je Kategorie 🟢**
Jede Kategorie bekommt ein festes Emoji/Icon und eine Farbe (Streaming = lila, Auto = blau, …). Zeilen, Balken und Diagramme nutzen dieselben Farben → man erkennt alles auf einen Blick.

**25. Logos der Anbieter 🟡**
Statt nur Text: erster Buchstabe in farbigem Kreis (wie bei Kontakten) – funktioniert offline und sieht sofort „App-mäßiger“ aus.

**26. Ringdiagramm (Donut) für die Verteilung 🟢**
Auf der Übersicht: „Wofür geht dein Geld monatlich?“ als Ring mit Gesamtbetrag in der Mitte. Copilot (Apple Design Award) zeigt genau so etwas.

**27. Kalender-Ansicht 🟡**
Monatskalender mit Punkten an den Tagen, an denen etwas abgebucht wird. Tag antippen → was kommt. Sehr übersichtlich für „Wann wird's eng im Monat?“.

**28. Sanfte Animationen & Haptik 🟢**
Zahlen zählen beim Öffnen kurz hoch, Blätter gleiten weich rein, Erfolgs-Häkchen nach dem Speichern. Wirkt hochwertiger. (Vibration ist in iPhone-Web-Apps nur eingeschränkt möglich.)

**29. Leer-Zustände & Texte freundlicher 🟢**
Statt „Keine Einträge“: „Noch keine Abos – tipp auf + und trag dein erstes ein 🙂“. Einheitliche Wörter (immer „Abbuchung“, nicht mal „fällig“, mal „Zahlung“).

**30. Größere Zahlen, ruhigere Flächen 🟢**
Copilot-Prinzip „ruhig und aufgeräumt“: Wichtigste Zahl groß, Rest kleiner und grauer, weniger Rahmen, mehr Abstand, abgerundete Ecken überall gleich.

**31. Wählbare Akzentfarbe 🟢**
Dunkles Design bleibt, aber in ⚙️ Akzentfarbe wählen (Grün, Blau, Lila, Orange, Audi-Rot).

---

## G. Übersicht & Auswertung

**32. „Dein Monat“-Rückblick 🟡**
Am Monatsanfang eine Karte: „November: Abos 84 €, Auto 210 €, Ausgaben 430 €, gegenüber Oktober −6 % 🎉“.

**33. Jahres-Rückblick („Wrapped“) 🟡**
Im Dezember: größte Ausgabe-Kategorie, teuerster Monat, meistgetanktes Datum, gekündigte Abos, gesparte Summe – zum Durchwischen wie Spotify Wrapped.

**34. Kleine Hinweise („Nudges“) 🟢**
Nur wenn sinnvoll, nicht nervig: „Diese Woche schon 60 € für Essen gehen – mehr als sonst“. Design-Ratgeber nennen das den Trend 2026: ruhige, hilfreiche Tipps statt kalter Tabellen.

**35. Spar-Challenge (optional) 🟡**
„Kein-Geld-ausgeben-Tage“ im Kalender abhaken, Serie (🔥 5 Tage) sammeln, Monatsziel z. B. 10 Tage. Apps wie „NoSpend“ arbeiten genau so.

---

## H. iPhone-Funktionen

**36. Erinnerungen als Mitteilung 🔴**
Seit iOS 16.4 können Home-Bildschirm-Web-Apps Push-Mitteilungen senden („Morgen wird Spotify abgebucht“, „TÜV in 4 Wochen“). **Aber:** Das braucht einen kleinen Server, der die Nachricht schickt – die App ist bisher komplett offline. Machbar, aber größerer Schritt.
Einfachere Alternative 🟢: Knopf „In Kalender eintragen“ → erzeugt einen iPhone-Kalender-Termin mit Erinnerung (geht komplett ohne Server).

**37. Zahl auf dem App-Symbol 🟡**
Kleine rote Zahl auf dem Finanzen-Symbol = Anzahl Abbuchungen in den nächsten 3 Tagen (Badge, ebenfalls ab iOS 16.4, braucht Mitteilungs-Erlaubnis).

**38. Kurzbefehl „Ausgabe eintragen“ 🟡**
Über die Kurzbefehle-App einen Button auf den Home-Bildschirm oder die Aktionstaste des 15 Pro Max legen, der direkt die Eingabe öffnet. Hinweis aus der Recherche: Direkt-Links in Web-Apps funktionieren auf dem iPhone noch nicht immer zuverlässig – müsste man testen.

**39. Automatisches Backup-Erinnern 🟢**
Da alles nur auf dem iPhone liegt: Einmal im Monat Hinweis „Letztes Backup vor 34 Tagen – jetzt sichern?“ (Datei landet in iCloud Drive). Schützt vor Datenverlust.

**40. Face ID / Code-Sperre 🟡**
Beim Öffnen 4-stelliger Code (Face ID geht in Web-Apps nur eingeschränkt), damit niemand am Handy deine Wetten/Schulden sieht.

---

## Meine Top-Empfehlung (falls du nicht alles willst)

1. **#7 Ausgaben-Bereich** – der größte Gewinn, weil endlich alle Ausgaben drin sind.
2. **#1 + #2 Kachel-Startseite & Schnell-Plus** – löst „nicht mehr nur über die Leiste“.
3. **#8 Mein Audi** – Tankbuch + TÜV-Termin, passt perfekt zu deinem Pendeln.
4. **#11 + #12 + #14 Kündigungsfrist, Preis-Verlauf, gekündigt/gespart** – macht die Abos wirklich nützlich.
5. **#24 + #26 Farben/Symbole + Ringdiagramm** – sofort schöner.
6. **#39 Backup-Erinnerung** – damit nie Daten verloren gehen.

---

## Quellen

- Ausgaben-Apps allgemein: [NerdWallet](https://www.nerdwallet.com/p/best/finance/expense-tracker-apps), [TechRadar](https://www.techradar.com/best/best-expense-trackers), [Penny Hoarder](https://www.thepennyhoarder.com/budgeting/best-expense-tracking-app/), [getfinny](https://getfinny.app/blog/best-expense-tracker-apps-2026)
- Copilot-Design: [copilot.money FAQ](https://www.copilot.money/faq), [Apple Developer – Copilot](https://developer.apple.com/articles/copilot-money), [9to5Mac](https://9to5mac.com/2024/10/31/copilot-money-review-ipad-cash-flow-tags/)
- Kategorien: [Finanztip Haushaltsbuch](https://www.finanztip.de/haushaltsbuch/), [Verbraucherzentrale](https://www.verbraucherzentrale.de/haushaltsbuch), [Studyflix](https://studyflix.de/medizin/haushaltsbuch-5949?topic_id=465), [Commerzbank](https://www.commerzbank.de/privatkunden/wissen/ratgeber/grundwissen/so-fuehren-sie-ein-haushaltsbuch/), [buhl finanzblick](https://www.buhl.de/finanzblick/?p=817)
- Navigation: [Nielsen Norman Group](https://www.nngroup.com/articles/mobile-navigation-patterns/), [Smashing Magazine](https://smashingmagazine.com/2019/08/bottom-navigation-pattern-mobile-web-pages), [UX Planet](https://uxplanet.org/bottom-tab-bar-navigation-design-best-practices-48d46a3b0c36)
- Dashboard-Design: [Ailleron UX-Trends 2026](https://ailleron.com/insights/ux-and-ui-trends-for-2026-design-in-the-age-of-ai/), [Muzli Dashboards 2026](https://www.muz.li/blog/best-dashboard-design-examples-inspirations-for-2026), [Contra – Finance App](https://contra.com/p/AEksOA6r-a-softer-way-to-manage-money-with-ai)
- Abos/Verträge: [Rocket Money – Preiserhöhung](https://www.rocketmoney.com/learn/personal-finance/is-there-an-app-that-can-tell-me-when-my-subscription-price-increased), [Rocket Money – Abo-Apps](https://www.rocketmoney.com/learn/personal-finance/best-subscription-management-apps), [Contrax](https://apps.apple.com/de/app/contrax-vertrag-manager/id1606515007), [fynk – Fristen](https://fynk.com/de/blog/saas-vertraege-verlaengerung/), [teltarif – Preiserhöhung](https://www.teltarif.de/recht/kuendigung/preiserhoehung.html)
- Rücklagen: [YNAB Sinking Fund](https://www.ynab.com/blog/what-is-a-sinking-fund), [PocketGuard](https://pocketguard.com/blog/sinking-funds/), [NerdWallet](https://www.nerdwallet.com/finance/learn/nerdwallet-sinking-fund-savings)
- Auto: [My Car Expense](https://apps.apple.com/app/id6444238404), [PitSync](https://play.google.com/store/apps/details?id=com.pitsync.app), [WrenchTime](https://apps.apple.com/app/id6749767537)
- Schulden teilen: [Splitwise](https://apps.apple.com/us/app/splitwise/id458023433)
- Spar-Challenge: [NoSpend](https://apps.apple.com/us/app/id6760283408), [Lunch Money Feedback](https://feedback.lunchmoney.app/calendar/p/gamification-with-challenges-and-accomplishments)
- Wetten-Regeln: [GlüStV §6c](https://www.gesetze-bayern.de/Content/Rtf/StVGlueStV2021-6c?all=False), [GGL FAQ](https://gluecksspiel-behoerde.de/images/231207%20-%20FAQ_Anbieter_deutsch.pdf), [EVZ Spielersperre](https://www.evz.de/themen/einkaufen-digitales/gluecksspiel/spielersperre/)
- iPhone-Web-Apps: [WebKit – Web Push](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/), [MagicBell PWA iOS](https://www.magicbell.com/blog/pwa-ios-limitations-safari-support-complete-guide), [Apple Kurzbefehle URL](https://support.apple.com/guide/shortcuts/apda283236d7/ios), [Discourse – webapp://](https://meta.discourse.org/t/pwa-launched-via-webapp-always-loads-homepage-not-intended-path/375036)
