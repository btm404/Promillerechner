# Promillerechner

Blutalkohol als Richtwert – ab wann Grenzwerte überschritten sind und wann
sie wieder unterschritten werden, für Bier, Wein und Spirituosen. Als
einzelnes HTML-Dokument, ohne Server, ohne Tracking, ohne externe
Abhängigkeiten.

**Live:** https://www.btm404.de/Promillerechner/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Person** | Geschlecht, Alter, Größe und Gewicht bestimmen das Körperwasser (Watson) |
| **Magen** | Nüchtern, kleine oder volle Mahlzeit – beeinflusst Anstieg und Höchstwert |
| **Getränke** | Bier, Wein, Sekt, Wodka, Whisky, Rum oder eigenes Getränk; Menge, Alkoholgehalt und Uhrzeit je Getränk, bis zu 30 Einträge, auch über Mitternacht |
| **Warnung** | Höchstwert mit Uhrzeit und eine Warnzeile: ab wann die maßgebliche Grenze überschritten ist (0,5 ‰, unter 21 Jahren 0,0 ‰) und wann sie frühestens wieder unterschritten wird; ab 2,0 ‰ und ab 3,0 ‰ deutliche Warnungen |
| **Darf ich noch?** | Für 0,0 / 0,3 / 0,5 / 1,1 / 1,6 ‰: überschritten ab (mit welchem Getränk) und wieder darunter frühestens; Hinweis auf Restalkohol am nächsten Morgen |
| **Verlauf** | Diagramm mit Mittelwert und vorsichtiger Kurve, Grenzlinien und Markierung „jetzt“ |
| **Ab welchem Glas?** | Wie viel bis zu einer gewählten Grenze bei gegebener Trinkdauer geht, je Getränk in Gläsern |
| **Druckansicht** | Ergebnisbericht für A4 oder PDF mit Datum der Berechnung – immer in der hellen Darstellung |
| **Teilen** | Link mit allen Eingaben und der Getränkeliste |
| **Darstellung** | Hell- und Dunkelmodus „Kartentisch bei Nacht“; folgt der Geräteeinstellung, im Zahnrad umschaltbar |

---

## Bedienung

Angaben zur Person eintragen, den Magen wählen und Getränke antippen. Jedes
Getränk erscheint als Zeile mit Menge, Alkoholgehalt und Uhrzeit; die Uhrzeit
ist beim ersten Getränk die aktuelle (auf 5 Minuten abgerundet), danach
jeweils 30 Minuten nach dem vorigen Getränk.
Uhrzeiten, die früher liegen als das vorige Getränk, gelten als nach
Mitternacht. Alle Ergebnisse aktualisieren sich bei jeder Eingabe.

„Drucken / als PDF“ öffnet den Druckdialog des Browsers. „Teilen“ erzeugt
einen Link mit den Eingaben hinter „#“ – dieser Teil wird nicht an einen
Server übertragen; wer den Link erhält, sieht die Werte. Das Zahnrad oben
rechts wechselt zwischen Auto, Tag und Nacht; die Wahl wird nicht
gespeichert.

Sämtliche Berechnungen laufen ausschließlich im Browser; Eingaben werden weder
gespeichert noch übertragen.

---

## Annahmen & Grenzen

Unverbindliche Modellrechnung. Ersetzt keine ärztliche Beratung und keine
Messung. Kein Freibrief: Auch unter den Grenzwerten kann Fahruntüchtigkeit
vorliegen – wer getrunken hat, fährt nicht.

- **Alkohol:** Gramm = Menge (ml) × Vol.-% / 100 × 0,8 g/ml.
- **Körperwasser nach Watson (1980):** Mann = 2,447 − 0,09516 × Alter +
  0,1074 × Größe + 0,3362 × Gewicht; Frau = −2,097 + 0,1069 × Größe +
  0,2466 × Gewicht (in der Originalformel ohne Alter).
- **Anstieg je Getränk (Widmark):** ‰ = 0,8 × Gramm / (1,055 × Körperwasser)
  × (1 − Resorptionsdefizit); 0,8 ist der Wasseranteil des Blutes, 1,055 g/ml
  seine Dichte.
- **Zwei Kurven:** Mittelwert mit Resorptionsdefizit 10/20/30 %, Anflutung
  30/60/90 min (nüchtern/kleine/volle Mahlzeit) und Abbau 0,15 ‰/h;
  vorsichtig mit 10 %, 30 min und 0,10 ‰/h. Alle Aussagen zu Grenzwerten,
  die Einordnung und „Ab welchem Glas?“ nutzen die vorsichtige Kurve.
- **Ab welchem Glas:** Gramm = (Grenze + 0,10 × Trinkdauer) × 1,055 ×
  Körperwasser / (0,8 × 0,9), Gläser abgerundet.
- **Grenzwerte (Deutschland):** 0,0 ‰ in der Probezeit und unter 21
  (§ 24c StVG); ab 0,5 ‰ Ordnungswidrigkeit für Kraftfahrzeuge einschließlich
  E-Scooter (§ 24a StVG); ab 0,3 ‰ mit Ausfallerscheinungen oder Unfall
  Straftat (§ 316 StGB); ab 1,1 ‰ (Kraftfahrzeuge) bzw. 1,6 ‰ (Fahrrad)
  absolute Fahruntüchtigkeit nach der Rechtsprechung.
- **Wirkung:** Einordnung nach den üblichen Stufen, u. a. ADAC (Wirkung von
  Alkohol, Alkoholvergiftung): ab etwa 0,2 ‰ nachlassende Reaktion, ab
  2,0 ‰ Betäubungsstadium, ab etwa 3,0 ‰ Lebensgefahr.
- **Nicht berücksichtigt:** Gewöhnung, Krankheiten, Medikamente, Müdigkeit,
  Restalkohol vom Vortag. Der tatsächliche Abbau liegt meist zwischen 0,1 und
  0,2 ‰ je Stunde, das Resorptionsdefizit zwischen 10 und 30 %. Nur eine
  Messung zeigt den echten Wert.
- Eingaben ab 18 Jahren.

Stand der Grenzwerte und Quellen: Dezember 2026.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Diagramm als Inline-SVG; vollständig offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- `index.html` ist minifiziert.

---

## Schriften

Saira Stencil One – © 2019 The Saira Stencil Project Authors, SIL Open Font License 1.1.
Barlow Condensed – © 2017 The Barlow Project Authors, SIL Open Font License 1.1.
Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
