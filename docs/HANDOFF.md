# Evolvera – aktueller Übergabestand

## Nachtrag – 24.11.2026, Tageslauf 24.11. belegt, Baseline ergänzt

Sichtung um 13:47 Berlin: lokal `f10e5fe`, Remote-main `056ed83` mit dem
Archivcommit des Tageslaufs; nach Freigabe Fetch und Fast-forward auf `056ed83`.
Baseline und Doku vom 23.11. (`853fbdd`, `f10e5fe`) waren entgegen dem Nachtrag
vom 23.11. schon gepusht (23.11., 10:37 Berlin; CI 45148789527 und Pages
45148789495 erfolgreich). `PRD_1_2.md` und `docs/extensions/EP02-umsetzungsplan.md`
bleiben unversioniert liegen (Betreiber).

- **Tageslauf 24.11.:** Schedule-Lauf 45371000674, gestartet 11:03 Berlin auf
  `f10e5fe`, Build und Deploy erfolgreich; Archivcommit `056ed83` um 11:05
  (Elterncommit `f10e5fe`) mit genau der Werkdatei (+1539) und `index.json` (+5, −0),
  nichts gelöscht, Index mit 6 Werken: Generation 6 „Leuchtfaltung im Schweben“,
  Eltern 22.11. und 23.11., 39 Elemente in 2 Ebenen (Hintergrund geometrisch 2,
  Struktur chaotische Überlagerung 37), statisch, Generator 0.4.0, Renderer 2,
  Lexikon 0.2.0, `traceable`, Revision 9, `isCatchUp: false`, Neuheitsabstand 0,471.
  Wie im Probelauf vom 23.11. Die Läufe 45374929047 (11:27) und 45381360058 (12:08)
  liefen erfolgreich ohne Archivcommit (`HEAD` blieb `056ed83`). Rund 9¾ Stunden
  nach der geplanten Zeit, später als an den Vortagen. Auf Pages sind `index.json`
  und die Werkdatei bytegleich (SHA-256 `68c3fd8f…72e2`).
- **Determinismus:** `planAt` im Speicher auf `f10e5fe` mit den Zeitstempeln des
  Laufs erzeugt Werkdatei und `index.json` bytegleich zum Archiv, `removed` und
  `restored` leer, dieselben zwei Dateien wie im Commit; mit Start 01:17
  unterscheiden sich nur `runStartedAt` und `generatedAt`.
- **Vererbung:** Vom 22.11. zwei Formen: Kreis (`elements.5`, 0,135094 → Element 34)
  und Blob (`elements.11`, Umriss gleich, 0,317562 × 0,236882 → Element 35). Vom
  23.11. zwei Farben (`elements.1.fill.color` `#765cea` → Element 37,
  `elements.8.fill.color` `#6879bd` → Element 38) und eine Form (Rechteck
  `elements.10`, 0,213 × 0,168 → Element 36). Je Elternteil höchstens drei (2 und 3),
  `traceable` erfüllt; alle 17 Einträge in `evolution.decisions` stimmen mit Quell-
  und Zielwert der Dateien überein. Die drei Formen stehen an ihrer alten Stelle in
  der neuen Farbe `#e8faf4` (laut `traits.ts` gehören Art, Umriss und Größe zur Form,
  die Lage nur, wenn sie dort lesbar ist; die Drehung nicht, der Blob steht daher mit
  0° statt 142°). Kein Element gleicht einem Elternelement vollständig; nur die drei
  Formträger gleichen ihrer Quelle in Art, Größe und Lage. Keine Familie geerbt,
  beide Ebenen und der Hintergrund sind neu (Eltern: Farbfeld/geometrisch/chaotisch
  bzw. Mosaik/geometrisch), also keine ganze Ebene. Die fünf Träger sind die obersten
  Elemente 34–38 der Struktur, Deckkraft 1, ohne Überlappung und im Referenzbild
  deutlich sichtbar (heller Blob oben links, heller Kreis links Mitte, helles Rechteck
  Mitte rechts, violettes Quadrat unten links, blaugraues Quadrat unten rechts). Die
  geerbten Farben stehen in der neuen Palette und tragen weitere Elemente (`#6879bd`
  16, `#765cea` 2); das ist Palette, keine weitere Eigenschaft (wie 21.–23.11.).
- **Archiv-Baseline:** Vorher 14 Baseline-Tests grün, danach 16; Manifest um den
  24.11. ergänzt (SHA-256 `68c3fd8f…72e2`, `frozenThrough` 24.11.),
  `markup/2026-11-24.txt` und zwei Bilder `archive-2026-11-24.png` (macOS). Der erste
  Bildlauf meldet für die fehlenden Referenzen erwartungsgemäß 2 Fehler und legt sie
  an, der zweite 12 von 12 grün. Bestehende Einträge und Bilder unverändert
  (SHA-256 der zehn älteren Bilder und fünf Markups vorher und nachher gleich).
- **Prüfungen auf `056ed83` mit Baseline:** `npm run check` grün (476 Tests in
  32 Dateien, Datenprüfung 6 Werke, 1 Favorit), `npm run test:browser` 172 bestanden,
  6 übersprungen.
- **Probelauf 25.11. (nur im Speicher, auf `056ed83`, Revision 9):** Generation 7
  „Ockerbogen / Flimmermosaik“, Eltern 23.11. und 24.11., `traceable`, 38 Elemente in
  3 Ebenen (Hintergrund Farbfeld 2, Struktur generativ 28, Akzent geometrisch 8),
  statisch, Neuheitsabstand 0,451, nichts gelöscht. Geerbt vom 23.11. eine Form
  (Rechteck `elements.9`), vom 24.11. eine Farbe (`#6879bd`) und die Familie
  (`layers.background.family` geometrisch → Akzent). Mit Start 01:17, 08:30 und 11:03
  bis auf die Zeitstempel gleich; gilt nur bei unveränderten Einstellungen.
- **Nicht geprüft:** die Werkseite live im Browser (nur Index und Werkdatei auf
  Pages), Firefox/Safari, der echte Neustart (erstmals am 19.12.).
- **Push:** Baseline und Doku (`6b969c8`, `502aea6`) nach Freigabe gepusht, ohne
  Rebase (keine neuen Remote-Commits); CI 45414045310 und Pages 45414045306
  erfolgreich, kein weiteres Archivwerk.
- **Betreiberentscheidung (24.11.):** Die Serie läuft vom 25.11. bis 18.12. ohne
  tägliche Prüfung; diese Werke werden weder einzeln belegt noch in die Baseline
  aufgenommen, weil der Neustart sie löscht. Die nächste Sitzung prüft den ersten
  Neustart am 19.12. (Startprompt in `docs/NEXT-START.md`). Grundlage: Der
  Tagesworkflow pusht das Archivwerk nach den Vorprüfungen (Format, Lint, Typecheck,
  Vitest) auf `main`; `npm run check`, `worker:test-runtime` und `test:browser`
  laufen erst danach und sperren nur das Pages-Deployment. Die Baseline duldet Werke
  nach `frozenThrough` und verlangt nach dem Neustart nur, dass die alten Dateien
  fehlen. Risiko: Stoppt ein Lauf (Runbook „Lauf ohne Werk“), scheitern auch die
  Läufe der Folgetage an demselben Werkdatum, bis der Betreiber eine Einstellung
  ändert (`src/automation/plan.ts` holt fehlende Tage der Reihe nach); für 0.4.0
  fand die Simulation keinen solchen Fall. Scheitert eine Prüfung nach dem Push,
  bleibt das Werk auf `main`, und Pages bleibt auf dem alten Stand, bis jemand
  nachsieht.
- **Probe Neustart (nur im Speicher, auf `502aea6`, Revision 9, Start 19.12. 01:17
  und 10:30):** Der Plan löscht alle Werke der Serie (lokal 6), holt 25.11. bis 18.12.
  nicht nach, schreibt Generation 1 „Traumfalter im Zwischenraum“ ohne Eltern,
  `isCatchUp: false`, 17 Elemente in 2 Ebenen (Hintergrund generativ 3, Struktur
  chaotisch 14), statisch; Index nur mit ihr, keine Favoritendatei berührt. Da der
  Neustart mit leerer Historie beginnt, hängt das Werk nur von Datum und Einstellungen
  ab; bei unveränderter Revision 9 gilt die Probe auch nach den Werken bis 18.12.
- **Offen:** Neustart am 19.12. belegen; danach Baseline-Einträge und Bilder der
  gelöschten Werke gezielt entfernen und die Baseline um die neue Serie ergänzen.

## Nachtrag – 23.11.2026, Tageslauf 23.11. belegt, Baseline ergänzt

Sichtung um 10:27 Berlin: lokal `0b45470`, Remote-main `cbb8d27` mit dem
Archivcommit des Tageslaufs; nach Freigabe Fetch und Fast-forward auf `cbb8d27`.
Baseline und Doku vom 22.11. (`f10acb3`, `0b45470`) waren entgegen Startprompt und
Nachtrag vom 22.11. schon gepusht (22.11., 12:54 Berlin; CI 45019611990 und Pages
45019612048 erfolgreich). `PRD_1_2.md` und `docs/extensions/EP02-umsetzungsplan.md`
bleiben unversioniert liegen (Betreiber).

- **Tageslauf 23.11.:** Schedule-Lauf 45134080688, gestartet 08:50 Berlin auf
  `0b45470`, Build und Deploy erfolgreich; Archivcommit `cbb8d27` um 08:54
  (Elterncommit `0b45470`) mit genau der Werkdatei (+511) und `index.json` (+5, −0),
  nichts gelöscht, Index mit 5 Werken: Generation 5 „Samtspur / Phosklang“, Eltern
  21.11. und 22.11., 16 Elemente in 2 Ebenen (Struktur Mosaik 13, Akzent
  geometrische Konstellation 3), statisch, Generator 0.4.0, Renderer 2, Lexikon
  0.2.0, `traceable`, Revision 9, `isCatchUp: false`, Neuheitsabstand 0,355
  (Minimum erreicht). Wie im Probelauf vom 22.11. Die Läufe 45137488193 (09:17) und
  45145184631 (10:14) liefen erfolgreich ohne Archivcommit. Rund 7½ Stunden nach der
  geplanten Zeit. Auf Pages enthält `index.json` das Werk, die Werkdatei ist
  bytegleich (SHA-256 `8d1d808e…4764`).
- **Determinismus:** `planAt` im Speicher auf `0b45470` mit den Zeitstempeln des
  Laufs erzeugt Werkdatei und `index.json` bytegleich zum Archiv, `removed` und
  `restored` leer, dieselben zwei Dateien wie im Commit; mit Start 01:17
  unterscheiden sich nur `runStartedAt` und `generatedAt`.
- **Vererbung:** Vom 21.11. eine Farbe (`elements.8.fill.color` `#7e0054` →
  Element 4), vom 22.11. eine Farbe (`elements.0.fill.color` `#98764a` → Element 0)
  und die Familie (`layers.structure.family` geometrisch → Akzent). Je Elternteil
  höchstens zwei, `traceable` erfüllt; alle drei Einträge in `evolution.decisions`
  stimmen mit Quell- und Zielwert der Dateien überein. Kein Element gleicht einem
  Elternelement, auch nicht in Art, Größe und Lage; die drei Akzentelemente
  (gemustertes Rechteck, zwei Ellipsen) sind neu, also keine ganze Ebene geerbt.
  Beide Farbträger sind Mosaikfelder (oben links, Deckkraft 0,70; zweite Reihe,
  Deckkraft 0,75), kein Akzent überdeckt sie, im Referenzbild deutlich sichtbar.
  Die geerbten Farben stehen in der neuen Palette und tragen daher auch die Felder 3
  und 2 (dieses maskiert); das ist Palette, keine weitere Eigenschaft (wie 21./22.11.).
- **Archiv-Baseline:** Vorher 12 Baseline-Tests grün, danach 14; Manifest um den
  23.11. ergänzt (SHA-256 `8d1d808e…4764`, `frozenThrough` 23.11.),
  `markup/2026-11-23.txt` und zwei Bilder `archive-2026-11-23.png` (macOS). Der erste
  Bildlauf meldet für die fehlenden Referenzen erwartungsgemäß 2 Fehler und legt sie
  an, der zweite 10 von 10 grün. Bestehende Einträge und Bilder unverändert
  (SHA-256 der acht älteren Bilder vorher und nachher gleich).
- **Prüfungen auf `cbb8d27` mit Baseline:** `npm run check` grün (474 Tests in
  32 Dateien, Datenprüfung 5 Werke, 1 Favorit), `npm run test:browser` 170 bestanden,
  6 übersprungen.
- **Probelauf 24.11. (nur im Speicher, auf `cbb8d27`, Revision 9):** Generation 6
  „Leuchtfaltung im Schweben“, Eltern 22.11. und 23.11., `traceable`, 39 Elemente in
  2 Ebenen (Hintergrund geometrisch 2, Struktur chaotische Überlagerung 37), statisch,
  Neuheitsabstand 0,471, nichts gelöscht. Geerbt vom 22.11. zwei Formen (Kreis
  `elements.5`, Blob `elements.11`), vom 23.11. zwei Farben (`#765cea`, `#6879bd`)
  und eine Form (Rechteck `elements.10`). Mit Start 01:17 und 08:30 bis auf die
  Zeitstempel gleich; gilt nur bei unveränderten Einstellungen.
- **Nicht geprüft:** die Werkseite live im Browser (nur Index und Werkdatei auf
  Pages), Firefox/Safari, der echte Neustart (erstmals am 19.12.).
- **Offen:** Push von Baseline und dieser Doku nach Freigabe; Läufe ab 24.11. belegen.
  Nach dem 19.12. Baseline-Einträge und Bilder der gelöschten Werke gezielt entfernen.

## Nachtrag – 22.11.2026, Tageslauf 22.11. belegt, Baseline ergänzt

Sichtung um 12:07 Berlin: lokal `5c61cc4`, Remote-main `60d2e41` mit dem
Archivcommit des Tageslaufs; nach Freigabe Fetch und Fast-forward auf `60d2e41`.
Baseline und Doku vom 21.11. (`fc2553d`, `5c61cc4`) waren entgegen dem
Nachtrag vom 21.11. schon gepusht (21.11., 20:39 Berlin; CI 44942105285 und Pages
44942105266 erfolgreich). `PRD_1_2.md` und `docs/extensions/EP02-umsetzungsplan.md`
bleiben unversioniert liegen (Betreiber).

- **Tageslauf 22.11.:** Schedule-Lauf 44996375888, gestartet 08:02 Berlin auf
  `5c61cc4`, Build und Deploy erfolgreich; Archivcommit `60d2e41` um 08:04
  (Elterncommit `5c61cc4`) mit genau der Werkdatei und `index.json`, nichts
  gelöscht, Index mit 4 Werken: Generation 4 „Leuchtsaum“, Eltern 20.11. und 21.11.,
  16 Elemente in 3 Ebenen (Hintergrund Farbfeld 1, Struktur geometrische
  Konstellation 7, Akzent chaotische Überlagerung 8), statisch, Generator 0.4.0,
  Renderer 2, Lexikon 0.2.0, `traceable`, Revision 9, `isCatchUp: false`,
  Neuheitsabstand 0,466. Wie im Probelauf vom 21.11. Die Läufe 44998520764 (08:30)
  und 45001718748 (09:12) liefen erfolgreich ohne Archivcommit. Rund 6¾ Stunden nach
  der geplanten Zeit. Auf Pages enthält `index.json` das Werk, die Werkdatei ist
  bytegleich (SHA-256 `d8e89ea0…95df`).
- **Determinismus:** `planAt` im Speicher auf `5c61cc4` mit den Zeitstempeln des
  Laufs erzeugt Werkdatei und `index.json` bytegleich zum Archiv, `removed` und
  `restored` leer; mit Start 01:17 unterscheiden sich nur `runStartedAt` und
  `generatedAt`.
- **Vererbung:** Vom 20.11. eine Farbe (`elements.14.fill.color` `#98764a` →
  Element 15, Quadrat im Akzent), vom 21.11. eine Form (`elements.54` Kreis mit
  Breite und Höhe 0,257166 → Element 14, Kreis im Akzent in neuer Farbe `#110403`
  und an neuer Stelle). Je Elternteil eine Eigenschaft, `traceable` erfüllt; alle
  vier Einträge in `evolution.decisions` stimmen mit Quell- und Zielwert der Dateien
  überein. Kein Element gleicht einem Elternelement, keine Familie geerbt (die
  geometrische Struktur wie beim 20.11. ist ohne Familienentscheidung neu gezogen).
  Beide Träger liegen zuoberst im Akzent mit Deckkraft 1, überlappen sich nicht und
  sind im Referenzbild deutlich sichtbar (Quadrat oben Mitte, dunkler Kreis oben
  rechts).
- **Archiv-Baseline:** Vorher 10 Baseline-Tests grün, danach 12; Manifest um den
  22.11. ergänzt (SHA-256 `d8e89ea0…95df`, `frozenThrough` 22.11.),
  `markup/2026-11-22.txt` und zwei Bilder `archive-2026-11-22.png` (macOS). Der erste
  Bildlauf meldet für die fehlenden Referenzen erwartungsgemäß 2 Fehler und legt sie
  an, der zweite 8 von 8 grün. Bestehende Einträge und Bilder unverändert.
- **Prüfungen auf `60d2e41` mit Baseline:** `npm run check` grün (472 Tests in
  32 Dateien, Datenprüfung 4 Werke, 1 Favorit), `npm run test:browser` 168 bestanden,
  6 übersprungen.
- **Probelauf 23.11. (nur im Speicher, auf `60d2e41`, Revision 9):** Generation 5
  „Samtspur / Phosklang“, Eltern 21.11. und 22.11., `traceable`, 16 Elemente in
  2 Ebenen (Struktur Mosaik 13, Akzent geometrisch 3), statisch, Neuheitsabstand
  0,355 (Minimum erreicht), nichts gelöscht. Geerbt vom 21.11. eine Farbe, vom 22.11.
  eine Farbe und die Familie (`layers.structure.family` geometrisch → Akzent). Mit
  Start 01:17 und 08:30 bis auf die Zeitstempel gleich; gilt nur bei unveränderten
  Einstellungen.
- **Nicht geprüft:** die Werkseite live im Browser (nur Index und Werkdatei auf
  Pages), Firefox/Safari, der echte Neustart (erstmals am 19.12.).
- **Offen:** Push von Baseline und dieser Doku nach Freigabe; Läufe ab 23.11. belegen.
  Nach dem 19.12. Baseline-Einträge und Bilder der gelöschten Werke gezielt entfernen.

## Nachtrag – 21.11.2026, Tageslauf 21.11. belegt, Serienneustart eingestellt, Konfigurationstest korrigiert

Sichtung um 20:08 Berlin: lokal `3b53c78` (Doku-Commit vom 20.11., ungepusht),
Remote-main `01ab761` mit dem Archivcommit des Tageslaufs. `PRD_1_2.md` und
`docs/extensions/EP02-umsetzungsplan.md` bleiben unversioniert liegen (Betreiber).

- **Tageslauf 21.11.:** Schedule-Lauf 44879927057, gestartet 08:22 Berlin auf
  `e44eff2`, Build und Deploy erfolgreich; Archivcommit `01ab761` um 08:24 mit genau
  der Werkdatei und `index.json`, nichts gelöscht: Generation 3 „Samtflechten /
  Leuchtfieber“, Eltern 19.11. und 20.11., 56 Elemente in 2 Ebenen (Hintergrund
  chaotische Überlagerung 6, Struktur generative Struktur 50), statisch, Generator
  0.4.0, Renderer 2, Lexikon 0.2.0, `traceable`, Revision 8, `isCatchUp: false`,
  Neuheitsabstand 0,481. Wie im Probelauf vom 20.11. Die Läufe 44881576892 (08:43)
  und 44884565614 (09:22) liefen erfolgreich ohne Archivcommit. Wieder rund sieben
  Stunden nach der geplanten Zeit. Die Laufausgabe mit `removed` schreibt der
  Workflow nur nach `$RUNNER_TEMP`, nicht ins Log; belegt über Commit und Nachbau.
- **Determinismus:** `planAt` im Speicher auf `e44eff2` mit den Zeitstempeln des
  Laufs erzeugt alle Werkdateien und `index.json` bytegleich zum Archiv, `removed`
  leer; mit Start 01:17 ist alles außer den beiden Zeitstempeln gleich.
- **Vererbung:** Vom 19.11. eine Farbe (`elements.6.fill.color` `#374563` →
  Element 54, Kreis in der Struktur), vom 20.11. die Familie
  (`layers.background.family` generativ → Struktur) und eine Farbe
  (`elements.14.fill.color` `#98764a` → Element 55, Quadrat). Je Elternteil höchstens
  drei, jede Entscheidung in `evolution.decisions` mit Quell- und Zielwert belegt;
  kein Element des Werks gleicht einem Elternelement, die Formen der Farbträger sind
  neu. Beide Farbträger liegen in der obersten Ebene und sind im Referenzbild deutlich
  sichtbar.
- **Live-Test Serienneustart:** Der Betreiber setzte um 20:17 Berlin auf `/settings`
  das Häkchen mit 30 Tagen und speicherte; `/favorites` nennt danach den nächsten
  Neustart. Commit `a321a89` „Update future generation settings“ von
  `evolvera-betreiber-bummber[bot]`, von GitHub signiert, Elternteil `01ab761`;
  geändert nur `config/generation.json`: Schema 2 → 3, Revision 8 → 9,
  `restartAfterDays` 30; die übrigen 28 Werte (Startdatum, Generierung, Profil)
  unverändert.
- **Befund und Korrektur:** CI 44940108770 und Pages 44940108818 von `a321a89`
  scheiterten an `tests/config-v2.test.ts` („liest die veröffentlichte Konfiguration
  …“), der die echte Datei las und nur Schema 1 und 2 kannte (467 von 468 Tests grün;
  Build, Datenprüfung und Browsertests liefen danach nicht). Pages wurde nicht
  deployt. Ohne Korrektur wäre der Lauf vom 22.11. gestoppt, weil der Tageslauf
  `npm test` vor der Generierung ausführt. Korrektur `6710a98`: Der Test prüft auch
  Schema 3 streng; der Zweig für Schema 1 erwartet `restartAfterDays: null` (seit
  Paket C falsch, aber unbenutzt). Gegenprobe mit den Dateien aus `a321a89`,
  `e44eff2` und `59d05ed` (Schema 3, 2, 1) grün, mit unbekanntem Schlüssel rot.
  Lehre: Tests, die echte Betreiberdaten lesen, müssen jedes speicherbare Schema
  kennen.
- **Prüfungen auf `6710a98`:** `npm run check` grün (468 Tests in 32 Dateien,
  Datenprüfung 3 Werke, 1 Favorit), `npm run test:browser` 164 bestanden,
  6 übersprungen; die Infoseite ist dort mit der echten Schema-3-Konfiguration
  geprüft.
- **Push (Freigabe des Betreibers):** Fetch und Rebase des Doku-Commits (jetzt
  `e2ef41c`), um 20:26 Berlin als Fast-forward `a321a89..6710a98`. CI 44940937761
  und Pages 44940937850 erfolgreich, kein neues Werk. Live ist `index-DBQMU-WI.js`
  gleich dem lokalen Build und enthält `restartAfterDays:30`, woraus `#/ueber`
  „Erster Serienstart 2026-11-19, Neustart alle 30 Tage“ zeigt.
- **Archiv-Baseline:** Vorher 8 Baseline-Tests grün, danach 10; Manifest um den
  21.11. ergänzt (SHA-256 `e2eab94a…3e61`, `frozenThrough` 21.11.),
  `markup/2026-11-21.txt` und zwei Bilder `archive-2026-11-21.png` (macOS). Bestehende
  Einträge und Bilder unverändert.
- **Probelauf 22.11. (nur im Speicher, auf `6710a98`, Revision 9):** Generation 4
  „Leuchtsaum“, Eltern 20.11. und 21.11., `traceable`, 16 Elemente in 3 Ebenen
  (Hintergrund Farbfeld 1, Struktur geometrische Konstellation 7, Akzent chaotische
  Überlagerung 8), statisch, Neuheitsabstand 0,466, nichts gelöscht. Geerbt vom 20.11.
  eine Farbe, vom 21.11. eine Form. Mit Start 01:17 und 08:30 bis auf die
  Zeitstempel gleich; gilt nur bei unveränderten Einstellungen.
- **Nicht geprüft:** `#/ueber` live im Browser (nur Bundle und Browsertest),
  Firefox/Safari, der echte Neustart (erstmals am 19.12.).
- **Offen:** Push von Baseline und dieser Doku nach Freigabe; Läufe ab 22.11. belegen.
  Nach dem 19.12. Baseline-Einträge und Bilder der gelöschten Werke gezielt entfernen.

## Nachtrag – 20.11.2026 (Abend), Paket C (Serienneustart) umgesetzt

- **Entscheidungen des Betreibers:** Option A (automatisch im Tageslauf), Einheit
  Tage, erster Neustart am 19.12.2026, verpasste Läufe nicht nachholen, Titel dürfen
  in einer neuen Serie wiederkehren. Angenommen: 3–365 Tage oder aus, vorbelegt 30.
- **Regel:** Die laufende Serie beginnt mit ihrem ersten Archivwerk und endet N Tage
  später, frühestens am nächsten Werkdatum. Am Neustarttag löscht der Tageslauf alle
  Werke der Serie und erzeugt Generation 1 im selben Archivcommit; ganze Serien ohne
  Lauf werden übersprungen. `seriesStartDate` ist nur noch der Start der ersten Serie;
  der Tageslauf schreibt die Konfiguration nie. `public/favorites/` bleibt unberührt.
- **Umsetzung:** `src/series/restart.ts` (reine Regel), Konfigurationsschema 3 mit
  `restartAfterDays` in `src/art/schema/config.ts`, `archiveStart` in
  `src/automation/archive.ts` (auch für `validate:data`), Löschen im Plan
  (`removed`, `null` in `changes`) und in `commitPlan`, `removed` in der Ausgabe des
  Tageslaufs. Worker: `readSettings` (Konfiguration und laufende Serie am selben
  Commit), Speichern immer als Schema 3 mit optionalem `restartAfterDays`, Favoriten
  mit Serienstart aus dem Archiv und nächstem Neustart. Seiten: „Serienneustart“ auf
  `/settings` mit berechnetem nächstem Termin, Hinweis auf `/favorites`, Infoseite
  der Galerie mit „Erster Serienstart …, Neustart alle N Tage“. Baseline prüft nur die
  laufende Serie und verlangt, dass frühere Werke gelöscht sind. Generator 0.4.0,
  `review-v4.json`, `artReviewV4` und `config/generation.json` unverändert.
- **Prüfungen:** `npm run check` grün (468 Tests in 32 Dateien, Datenprüfung 2 Werke,
  1 Favorit), `npm run test:browser` 164 bestanden, 6 übersprungen,
  `npm run worker:test-runtime` grün. Neu: `tests/restart.test.ts` (Regel, Schema 3,
  Läufe im Speicher mit Neustart, verpassten Läufen und verkürzter Einstellung,
  echter Löschcommit in einem isolierten Repository, Favoritenkopie besteht danach
  die Git-Prüfung), Worker-API für die Tage, Favoriten nach einem Neustart,
  Browserfluss der Einstellungsseite (Häkchen, 30 Tage, „19. Dezember 2026“, Schema 3).
- **Simulation im Speicher** mit echtem Archiv, Generator 0.4.0, Revision 9 und
  30 Tagen: Lauf am 18.12. ergänzt 28 Werke bis Generation 30 („Veluflucht“), Lauf am
  19.12. löscht alle 30 und erzeugt Generation 1 „Traumfalter im Zwischenraum“; der
  Index enthält nur sie. Die echten Werke hängen von Revision und Läufen ab.
- **Nicht geprüft:** der echte Neustart (erstmals am 19.12.), der Worker mit echter
  GitHub-API für die neuen Felder, Firefox/Safari.
- **Commits und Push (Freigabe des Betreibers):** `5bafbb1` (Regel, Schema 3, Lauf,
  Validierung, Baseline), `3f042f0` (Betreiberseiten und Worker), `f329e53`
  (Infoseite), `e44eff2` (Doku). Nach Fetch ohne neue Remote-Commits als Fast-forward
  `dc8dd09..e44eff2` gepusht; CI 44824238324 (164 Browserfälle, 6 übersprungen) und
  Pages 44824238085 erfolgreich.
- **Worker-Deployment (Freigabe des Betreibers):** Neuer Token mit Ablauf 20.11.
  23:59 Berlin; Vorprüfung nur lesend wie zuvor (live `7a13badc…`, Variablen gleich
  der Vorlage). `npm run build:admin` auf `e44eff2`, deployt um 23:03 Berlin: Version
  `bb8431b4-25e0-4a64-9354-3feb8685481c` mit 100 %. Nachprüfung: Bindings
  einschließlich `ASSETS` und beider Secrets, Variablen unverändert, `/health`,
  `/privacy`, `/imprint` 200 ohne Cookies, `/settings` und `/favorites` ohne Sitzung
  mit Anmeldung, beide APIs 401, `admin.js` und `admin.css` byte-gleich mit dem Build.
- **Offen:** Live-Prüfung durch den Betreiber. Er stellt auf `/settings` 30 Tage
  ein, nach Empfehlung erst nach dem Lauf vom 21.11., weil jede Speicherung eine neue
  Revision und damit neue Seeds ergibt; sonst gilt der Probelauf für Generation 3
  nicht. Danach den Einstellungscommit belegen. Nach dem 19.12. Baseline-Einträge und
  Bilder der gelöschten Werke gezielt entfernen.

## Nachtrag – 20.11.2026, Tageslauf 20.11. belegt, Baseline ergänzt, Paket B (Favoritengalerie) live

Sichtung um 14:02 Berlin: lokal `b13727b` (Doku-Commit vom 19.11., ungepusht),
Remote-main `cc1a8ae` mit dem Archivcommit des Tageslaufs. Auf Betreiberfreigabe Fetch
und Rebase des Doku-Commits (jetzt `e7a052b`). `PRD_1_2.md` und
`docs/extensions/EP02-umsetzungsplan.md` bleiben unversioniert liegen (Betreiber).

- **Tageslauf 20.11.:** Schedule-Lauf 44695094031, gestartet 08:27 Berlin auf
  `8381a8c`, Build und Deploy erfolgreich; Archivcommit `cc1a8ae` um 08:30 mit genau
  der Werkdatei und `index.json`: Generation 2 „Traumfieber im Stillstand“,
  47 Elemente in 3 Ebenen (Hintergrund generative Struktur 14, Struktur geometrische
  Konstellation 6, Akzent Mosaik 27), statisch, Generator 0.4.0, Renderer 2, Lexikon
  0.2.0, `traceable`, Revision 8 (Profil „Ruhig“), zweites Ursprungswerk ohne Eltern,
  `isCatchUp: false`, Neuheitsabstand 0,652. Wie im Probelauf vom 19.11. Die Läufe
  44697584115 (08:47) und 44704551726 (09:41) liefen erfolgreich ohne Archivcommit.
  Alle drei starteten wie am 19.11. rund sieben Stunden nach der geplanten Zeit.
- **Determinismus:** `planAt` im Speicher auf `8381a8c` mit den Zeitstempeln des Laufs
  erzeugt Werkdatei und `index.json` bytegleich zum Archiv; mit Start 01:17 ist alles
  außer den Zeitstempeln gleich. Trockenlauf auf HEAD: 0 neu, 0 wiederhergestellt,
  2 Werke, Revision 8.
- **Archiv-Baseline (`a49217b`):** Vorher Baseline-Test mit 5 Tests grün, danach 7;
  Manifest um den 20.11. ergänzt (SHA-256 `e0fe0572…f4da`, `frozenThrough` 20.11.),
  `markup/2026-11-20.txt` und zwei Bilder `archive-2026-11-20.png` (macOS). Bestehende
  Einträge und Bilder unverändert.
- **Push:** Nach erneutem Fetch ohne neue Remote-Commits um 15:10 Berlin als
  Fast-forward `cc1a8ae..a49217b` (`e7a052b`, `a49217b`). CI 44750848170 und Pages
  44750848242 erfolgreich; der Linux-Runner hat die neuen Bilder bestätigt; kein neues
  Werk.
- **Probelauf 21.11. (nur im Speicher, auf HEAD):** Generation 3 „Samtflechten /
  Leuchtfieber“, Eltern 19.11. und 20.11., `traceable`, Revision 8, 56 Elemente in
  2 Ebenen (Hintergrund chaotische Überlagerung 6, Struktur generative Struktur 50),
  statisch. Geerbt vom 19.11. eine Farbe, vom 20.11. die Familie und eine Farbe. Mit
  Start 01:17 und 08:30 bis auf die Zeitstempel gleich; gilt nur bei unveränderten
  Einstellungen.
- **Paket B, Entscheidungen des Betreibers (20.11.):** Option A (Kopie beim Markieren,
  außerhalb des Serienarchivs), Schreibweg 1 (der Worker committet direkt), mit
  Entfernen; nur der Betreiber markiert, in seinem Bereich. Angenommen und nicht
  widersprochen: mehrere Favoriten, Galerie öffentlich unter `#/favoriten`, Eltern der
  Eltern ohne Verweis. Es gilt die Entscheidung vom 18.11. (mit Eltern), nicht die
  Notiz vom 10.11. in `docs/future-series.md` (ohne Eltern).
- **Umsetzung:** `src/archive/favorites.ts` (Schema des Index, Pfade, Eltern aus
  Serienstart und Datum, benötigte Kopien), `workers/admin/favorites.ts` mit
  `GET`/`POST /api/favorites` und Seite `/favorites` (Git-Data-API: ein Commit
  „Update favourite works“, Kopien als dieselben Blobs, Ref nur per Fast-forward, sonst
  409, Nachlesen des Index), `src/admin/FavoritesApp.tsx` (Markieren, Entfernen mit
  Bestätigung, Navigation „Einstellungen · Favoriten“), öffentliche Seite
  `#/favoriten` in `src/app/ArchivePages.tsx` (Navigation nach „Evolution“, damit die
  mobile Schnellleiste gleich bleibt), Prüfung gegen Git in
  `src/automation/favorites.ts` als Teil von `npm run validate:data`, leerer Index
  `public/favorites/index.json`. Der Tageslauf toleriert bei seinem einen
  Wiederholungsversuch auch Favoritencommits (`publishPlan`). Generator 0.4.0,
  `review-v4.json`, `artReviewV4` und `config/generation.json` unverändert.
- **Prüfungen:** `npm run check` grün (450 Tests in 31 Dateien, Datenprüfung
  0 Favoriten), `npm run test:browser` 164 bestanden, 6 übersprungen,
  `npm run worker:test-runtime` grün. Neue Tests: Datenmodell und Git-Prüfung,
  Worker-API mit simuliertem GitHub (Refs, Commits, Bäume, Blobs), Tageslauf mit
  parallelem Favoritencommit, Browser für `#/favoriten` (Desktop und 320 px) und die
  Betreiberseite über HTTPS mit dem echten Worker. Sichtprüfung von `#/favoriten` mit
  Fixture-Werken auf Desktop und 320 px.
- **Commits und Push (Freigabe des Betreibers):** `0c163c9` (Datenmodell und
  Git-Prüfung), `7d6ae30` (Betreiber-API und Seite), `77eb77a` (öffentliche Galerie),
  `44e2b23` (Doku). Nach Fetch ohne neue Remote-Commits um 16:37 Berlin als
  Fast-forward `a49217b..44e2b23` gepusht; CI 44765191931 und Pages 44765192141
  erfolgreich, `favorites/index.json` live leer.
- **Worker-Deployment (Freigabe des Betreibers):** Neuer Token mit Rolle Editor nur
  für `evolvera-admin`, Ablauf 21.11. 01:00 Berlin. Vorprüfung nur lesend: Token
  aktiv, live `6b7e4354…` mit 100 %, Bindings vollständig, alle sechs Variablen gleich
  der Vorlage. `npm run build:admin` auf `44e2b23`, Deployment nach Runbook um 16:45
  Berlin: Version `7a13badc-78ad-4a40-a351-3f97fbe8e44f` mit 100 %, zwei
  Seitendateien neu hochgeladen. Nachprüfung: Bindings einschließlich `ASSETS` und
  beider Secrets, Variablen unverändert, `/health`, `/privacy`, `/imprint` 200 ohne
  Cookies, `/settings` und `/favorites` zeigen ohne Sitzung die Anmeldung,
  `/api/settings` und `/api/favorites` 401, `admin.js` und `admin.css` byte-gleich
  mit dem lokalen Build. Rohausgabe von Wrangler gelöscht.
- **Live-Test des Betreibers:** Um 18:11 Berlin das Werk vom 20.11. markiert.
  Commit `4091b1c` „Update favourite works“ von `evolvera-betreiber-bummber[bot]`,
  von GitHub signiert, Elternteil `44e2b23` (Fast-forward). Geändert nur
  `public/favorites/index.json` (kanonisch, ein Eintrag „Traumfieber im Stillstand“,
  Generation 2, Serie ab 19.11.) und neu `public/favorites/2026-11-19/2026-11-20.json`
  mit demselben Blob `ecb378e2…` wie das Archivwerk, Modus 100644; Archiv unverändert.
  Damit ist der Schreibweg über die echte Git-Data-API belegt. Als Ursprungswerk hat
  der Favorit keine Eltern; Elternkopien entstehen erst bei Generation 3.
- **Befund und Korrektur:** CI 44780838180 und Pages 44780838277 des Favoritencommits
  scheiterten nur am Browsertest „Favoriten … zeigen ohne Auswahl einen leeren
  Zustand“ (Desktop und Mobil), der das echte `index.json` las. Die Datenprüfung in CI
  war erfolgreich („1 Favoriten“). Folge: `#/favoriten` blieb live leer; im Tageslauf
  laufen die Browsertests nach dem Archivcommit, ein neues Werk wäre archiviert, aber
  nicht veröffentlicht worden. Korrektur `83b8292`: Der Test gibt den leeren Index
  selbst vor. Auf `4091b1c` plus Korrektur: `npm run check` grün (450 Tests,
  Datenprüfung 1 Favorit), `npm run test:browser` 164 bestanden, 6 übersprungen;
  `#/favoriten` im gebauten Stand mit dem echten Favoriten auf Desktop und 320 px
  angesehen, ohne Fehler und ohne Überlauf.
- **Offen:** CI und Pages des Pushes mit Korrektur und dieser Doku belegen und
  `#/favoriten` live ansehen; Token läuft 21.11. 01:00 ab. Nicht geprüft:
  Firefox/Safari. Nächstes Paket C (Serienneustart nach einem Monat), zuerst
  Optionen.

## Nachtrag – 19.11.2026, erster Lauf mit Generator 0.4.0 belegt, Einstellungsseite live (EP-01 P8 und P9)

Sichtung um 13:19 Berlin: lokal `10c4d12` (Doku-Commit vom 18.11., ungepusht),
Remote-main `6b49734` mit dem Archivcommit des Tageslaufs. Auf Betreiberfreigabe
Fetch und Rebase des Doku-Commits (jetzt `6398aa0`). Danach Auftrag: Reihenfolge der
Pakete A (Rest von EP-01), B (Favoritengalerie), C (Serienneustart nach einem Monat).

- **Tageslauf 19.11.:** Schedule-Lauf 44480933708, gestartet 08:36 Berlin auf
  `387e3af`, Build und Deploy erfolgreich; Archivcommit `6b49734` um 08:39 mit genau
  der Werkdatei und `index.json`: Generation 1 „Falterkristall im Zwischenraum“,
  72 Elemente in 3 Ebenen, Generator 0.4.0, Renderer 2, Lexikon 0.2.0, `traceable`,
  Revision 7, Ursprungswerk ohne Eltern, `isCatchUp: false`. Titel und Elementzahl wie
  im Probelauf vom 18.11. Die Schedule-Läufe 44483773735 (08:58) und 44491609517
  (09:54) liefen erfolgreich ohne Archivcommit. Live liefert der Index das Werk.
- **Determinismus:** `planAt` im Speicher auf `387e3af` mit den Zeitstempeln des Laufs
  erzeugt Werkdatei (33.483 Zeichen) und `index.json` bytegleich zum Archiv; mit Start
  01:17 ist alles außer den beiden Zeitstempeln gleich. Trockenlauf auf HEAD: 0 neu,
  0 wiederhergestellt, 1 Werk, Revision 7.
- **Archiv-Baseline (`90628d7`):** Vorher Baseline-Test mit leerem Manifest grün,
  danach 5 Tests; Manifest (SHA-256 `ea3a0bac…556f`, `frozenThrough` 19.11.),
  `markup/2026-11-19.txt` (Renderer 2) und zwei Bilder `archive-2026-11-19.png` (macOS).
  Der Linux-Runner hat beide Bilder im Pages-Lauf 44532338762 bestätigt.
- **Befund und Fix (`c3fdbab`):** Die Vorschau der Einstellungsseite rechnete noch mit
  Generator 0.3.0. Jetzt 0.4.0 (`PREVIEW_GENERATOR`, per Test an den neuesten datierten
  Generator gebunden). Die Hilfetexte zu Dichte, Ebenenzahl, Vererbungsmodus und
  Vorschau beschrieben die Ebenenvererbung von 0.3.0 und sind an 0.4.0 angepasst.
  Belege (Simulation im Speicher, Generator 0.4.0, 24 Ketten × 30 Generationen je
  Variante, Ø Elemente Generation 9–30): `traceable` wechselnd 29,8, sparsam 22,9,
  dicht 34,4; `free` 28,9, 21,9, 34,7. Die Wirkung zeigt sich schon bei den Ursprüngen,
  keine Verzögerung wie bei 0.3.0. Im Modus `free` erben 6,7–7,6 % der Kinder nichts.
  Höchste Ebenenzahl: `traceable` 3 → 30,0, 2 → 27,7; `free` 3 → 29,0, 2 → 26,5,
  1 → 22,3. Generator 0.4.0, `review-v4.json` und `artReviewV4` unverändert.
- **Push:** Nach Fetch ohne neue Remote-Commits um 14:19 Berlin als Fast-forward
  `6b49734..c3fdbab` (`6398aa0`, `90628d7`, `c3fdbab`). CI 44532339016 und Pages
  44532338762 erfolgreich, kein neues Werk.
- **Worker-Deployment (Freigabe des Betreibers):** Neuer account-owned Token, nur für
  `evolvera-admin`, gültig bis 20.11.2026 23:59:59 MEZ, abgelegt in
  `~/.evolvera-operator-setup/cloudflare-auth.json`; Werte nie angezeigt. Lesend
  vorgeprüft: Live-Version `08317969…` vom 03.11., Bindings, Variablen gleich der
  Vorlage. Die ignorierte Vorlage `work/operator-deploy/wrangler.jsonc` hatte keinen
  `assets`-Block; ergänzt (Sicherung außerhalb des Projekts), Dry-Run mit synthetischen
  Secrets erfolgreich. Zwei Versuche scheiterten an `assets-upload-session` („No access
  to the specified resource“), zuerst mit Leserolle, dann mit der danach gewählten
  Rolle; live jeweils unverändert. Mit Rolle **Editor** um 14:30 Berlin deployt:
  Version `6b7e4354-d8b4-4307-b922-24421ef6c20c`, Deployment
  `05ce00c4-3010-41d7-8b49-df46085bb2c0`, 100 %. Lesend nachgeprüft: Bindings
  einschließlich `ASSETS`, beide Secrets, `SESSIONS`, Laufzeitdatum 2026-10-28,
  Logpush und Observability aus, Variablen gleich; `/health`, `/privacy`, `/imprint`
  HTTP 200 ohne Cookies, `/settings` ohne Sitzung zeigt die Anmeldung, `/api/settings`
  ohne Sitzung 401, `/assets/admin.js` gleich dem lokalen Build. Wrangler-Ausgaben
  danach gelöscht.
- **Live-Prüfung des Betreibers:** Anmeldung, Vorschau, Speichern und Abmelden
  funktionieren; die CSP-Konsole wurde nicht gesondert gemeldet. Der Cloudflare-Token
  ist danach vom Betreiber entfernt (bestätigt am 19.11.).
- **Erstes Speichern:** `8381a8c` um 14:40 Berlin („Update future generation
  settings“, `evolvera-betreiber-bummber[bot]`), nur `config/generation.json`:
  Schema 2, Revision 8, Startdatum 19.11., Generierung, Zeitzone und `traceable`
  unverändert. Das Profil entspricht genau dem Schnellprofil „Ruhig“ (Mutation ruhig,
  Muster und Animation selten, Kontrast niedrig, Dichte sparsam, Bewegung dezent);
  Profilregeln ohne Befund. Ausgelöste Läufe: CI 44535788389 und Pages 44535788402
  erfolgreich (Build und Deploy), kein neues Werk; Remote-main auf `8381a8c`.
- **Probelauf 20.11. (nur im Speicher, auf `8381a8c` nach Fetch und Fast-forward):**
  Generation 2 „Traumfieber im Stillstand“, Generator 0.4.0, Revision 8, `traceable`,
  zweites Ursprungswerk ohne Eltern, 47 Elemente in 3 Ebenen (Hintergrund generative
  Struktur, Struktur geometrische Konstellation, Akzent Mosaik), statisch. Mit Start
  01:17 und 08:40 bis auf die Zeitstempel gleich. Gilt nur bei unveränderten
  Einstellungen.
- **P9:** `README.md`, `docs/architecture.md` (Ergänzung Betrieb 19.11.),
  `docs/runbook.md` (Einstellungen ändern, Worker-Deployment, Lauf ohne Werk, offene
  Grenzen), `workers/admin/README.md`, dieser Nachtrag und `NEXT-START`.
- **Prüfungen:** Vor dem Fix `npm run check` 432 Tests und `npm run test:browser` 154
  bestanden, 6 übersprungen. Nach dem Fix `npm run check` 433 Tests,
  `npm run test:browser` 154/6 und `npm run worker:test-runtime` grün.
- **Offen:** Tageslauf 20.11. (Generation 2, erstes Werk mit Profil „Ruhig“ und
  Revision 8) belegen; ab Generation 3 (21.11.) die Vererbung an echten Werken prüfen.
  Nicht geprüft: Einstellungsseite in Firefox/Safari. Nächstes Paket B
  (Favoritengalerie), zuerst Optionen; danach C (Serienneustart nach einem Monat).

## Nachtrag – 18.11.2026, Neustart mit Generator 0.4.0 abgenommen und veröffentlicht

Auftrag des Betreibers (18.11.): Die Vererbung soll nur einzelne Eigenschaften
der beiden letzten Vorfahren weitergeben, nicht Elemente aller Vorgänger. Dazu:
je Elternteil höchstens drei Eigenschaften, die Familie einer Ebene zählt, auch
`free` begrenzt. Testphase: Werke dürfen gelöscht werden, „nie löschen“-Grenzen
entfallen, kein sanfter Übergang. Neustart ab 19.11., leichte Abnahme, Fetch
freigegeben. Geplant ohne Auftrag: Serienneustart nach einem Wert von einem
Monat, Favoritengalerie (Werk und direkte Eltern vom Löschen ausgenommen).

- **Befund vorher:** Generator 0.3.0 nutzte nur die zwei direkten Eltern, erbte
  aber ganze Ebenen mit allen Formen (`traceable` rund 80 % je Ebene). Vererbte
  Ebenen lebten in Simulationen im Schnitt 6,8, höchstens 25 Generationen; das
  verlängerte volle Phasen. Das Werk vom 17.11. war dagegen voll durch Neuaufbau.
- **Git:** Fetch; Remote-Archivcommit `e89e80c` (Werk 18.11.) übernommen, der
  lokale Doku-Commit per Rebase darauf gesetzt (`0504c65`).
- **Generator 0.4.0** (`src/art/generator/v3/traits.ts`): Je Elternteil 0–3
  (`free`) bzw. 1–3 (`traceable`) Eigenschaften: Farbe, Form oder Familie;
  der Rest entsteht wie ein Ursprungswerk. Jede Eigenschaft ist belegt und
  sichtbar (Form und Farbe als Sichtbarkeitsanker, Familie über eine unverdeckte
  lesbare Form ihrer Ebene). Liest sich eine geerbte Farbe nirgends, räumt ein
  Fenster bis zu acht neue Formen weg (nie geerbte). Schema 3 additiv erweitert
  (`recipeV4Schema`), Renderer 2 unverändert, 0.3.0 und seine Fixtures
  unverändert.
- **Simulation:** 3.520 Werke in Standard-, Ruhig-, Wild- und Reduziert-Profil,
  beide Modi: keine Kette ohne Werk, höchster Versuch 11 von 16. Ø Elemente
  Standard `traceable` 29,3, `free` 28,4 (unabhängige Ursprünge ≈ 29;
  0.3.0 `traceable` 33,6 mit Kettenstreuung 23–54).
- **Leichte Abnahme:** `fixtures/preview/review-v4.json`, je Modus 20 Werke im
  Standardprofil, SHA-256
  `2d2f8a7651706d7e54f61ba488adc5bfe761842cd7f668d66e9981cb77cb40e1`;
  in der Galerie als „Abnahme 0.4.0 · …“. `artReviewV4` in
  `config/release.json` fehlt bis zur Freigabe; ohne sie stoppt der Tageslauf
  für 0.4.0 sicher.
- **Löschen:** Der Tageslauf holt gelöschte Werke nicht mehr aus Git zurück;
  veränderte vorhandene Werke weiterhin exakt; Lücke mitten in der Kette stoppt.
- **Neustart:** Werke 04.–18.11. aus `public/artworks` entfernt, als Testdaten
  nach `tests/fixtures/legacy-archive/` verschoben; Index leer;
  `config/generation.json` Revision 7, Start 19.11.2026; Archiv-Baseline leer
  (14 Markup-Dateien und 28 Bilder entfernt). `generatorV4Date` 19.11.
- **Regeln:** `AGENTS.md`, `CLAUDE.md`, `docs/PRD.md`, `PRD-EP01.md` angepasst.
- **Commits (lokal):** `e11c41f`, `5dd73f6`, `901b222`, `df059f1`, `346961c`,
  `a940028`, `e0cc96d` und dieser Doku-Commit.
- **Prüfungen:** `npm run check` grün (429 Tests vor dem Fix, Datenprüfung 0
  Werke, alle Abnahmewerke reproduziert), `npm run test:browser` 152 bestanden,
  6 planmäßig übersprungen. Nach dem Galerie-Fix erneut geprüft (siehe unten).
- **Abnahme:** Der Betreiber hat die 40 Werke am 18.11. abgenommen („Die
  Werke sind so abgenommen“) und den Push freigegeben. `artReviewV4` ist in
  `config/release.json` eingetragen und per Test an die SHA-256 der Fixture
  gebunden. Probelauf auf HEAD für den 19.11. 01:17 (nur im Speicher):
  Generation 1 „Falterkristall im Zwischenraum“, Generator 0.4.0,
  72 Elemente (Ursprungswerk; seine Fülle kommt aus der Dichte `varied`).
- **Push:** Nach Fetch ohne neue Remote-Commits am 18.11. um 10:53 Berlin
  als Fast-forward `e89e80c..387e3af` (11 Commits). CI 44280212199 und Pages
  44280212170 erfolgreich (Build mit Archiv-Lauf, `npm run check`,
  Worker-Test und Browsertests auf dem Linux-Runner); Deployment 11:00 Berlin.
  Live geprüft: `artworks/index.json` leer, `artworks/2026/2026-11-18.json`
  liefert 404. Lokale Vorschau danach beendet.
- **Offen:** Ersten Tageslauf am 19.11. belegen und sichten. Nicht geprüft:
  Firefox/Safari. Die zurückgestellte EP-01-Inbetriebnahme (Worker-Deployment,
  P9) ruht; deren Grenzen „nichts löschen“ gelten nicht mehr.

## Nachtrag – 17.11.2026, EP-01 P8 umgesetzt: Baseline, Bauplan, P8a veröffentlicht, Einstellungsseite und Worker-API committet

Auftrag: P8 „Betreiberoberfläche“ nach `docs/NEXT-START.md`. Der Betreiber
hat die Werke vom 16.11. und 17.11. künstlerisch gesichtet, Fetch und
Fast-forward auf `18172b0` freigegeben und danach den Bauplan mit allen
Empfehlungen freigegeben („Setze deine Empfehlungen um“).

- **Dritter Push vom 16.11.:** `f8c918c` und `4972741` um 14:11 Berlin; CI
  43873390147 und Pages 43873390125 erfolgreich.
- **Tageslauf 17.11.:** Schedule-Lauf 44043585588 auf `4972741`, gestartet
  09:04 Berlin, erfolgreich bis zum Deployment (09:13). Archivcommit
  `18172b0` um 09:07. Werk Gen. 14 „Zinnoberschweben im Morgen“: Schema 3,
  `traceable`, Revision 6, Eltern 15.11. und 16.11., kein Nachholwerk,
  66 Elemente in drei Ebenen (Hintergrund von Elternteil B, Struktur und
  Akzent neu), Abstand 0,2025. SHA-256
  `a53bac27b6ff4325c6aa249714ddb56bbeb56b13b958abf5b684b45bbf8bb1af`, gleich
  der Remote-Datei.
- **Schritt 1 (`edf0a6a`):** Archiv-Baseline um das Werk vom 17.11. ergänzt
  (Manifest, `markup/2026-11-17.txt`, zwei Bilder `archive-2026-11-17.png`,
  `frozenThrough` 17.11.). Vorher alle 29 bestehenden Baseline-Tests grün;
  13 alte Einträge und 26 Bilder unverändert. Die Bilder stammen von macOS und
  sind auf dem Linux-Runner erst nach dem nächsten Push bestätigt.
- **Schritt 2, Simulation zur Dichte (nur im Speicher, Generator 0.3.0
  unverändert):** Kontrolle: Das Werk vom 17.11. aus dem Stand bis 16.11.
  nachgerechnet ergibt dieselbe DNA und denselben Titel. Ergebnis über 35
  Tage im Modus `traceable`, Ø Elemente: echter Start ab 18.11. (6 Verläufe)
  Standard 38,6, sparsam 34,8 (−10 %), höchstens 2 Ebenen 36,1, höchstens
  1 Ebene 49,7 (+29 %), sparsam + 2 Ebenen 32,9, dicht 45,1; synthetische
  Ketten (8) Standard 30,3, sparsam 21,6 (−29 %), 2 Ebenen 32,4, 1 Ebene
  33,6. Eine zweite Matrix (8 Ketten × 30 Tage) ergab sparsam −14 %,
  2 Ebenen −20 %: Die Streuung zwischen Seeds ist groß. Belastbar ist nur:
  „sparsam“ senkt die Zahl der Formen, aber verzögert, weil im Modus
  `traceable` rund 70 % der Ebenen vererbt werden und vererbte Ebenen alle
  Formen behalten; die Ebenenzahl ist kein verlässlicher Hebel. Vorhersage
  für 18.–21.11. mit dem echten Stand: 58, 58, 64, 52 Elemente. Stärker
  wirken nur eine eingeschränkte Familienwahl (nur Farbfeld oder nur
  organisch Ø rund 17) und alle Merkmale aus (Ø 17). Ein Ausdünnen
  vererbter Ebenen bräuchte einen neuen Generator (nicht P8).
- **Fehlerbild des Generators (gefunden in der Simulation):** Ein für das
  Werk gezogenes Merkmal (z. B. Verlauf, Muster, generative Form) muss im
  Kind vorkommen; alle 16 Versuche teilen dieselbe Ziehung. Kann das Kind es
  nicht unterbringen, endet der Lauf mit „Kein gültiges Werk nach den
  deterministischen Versuchen“ (diagnostiziert in einer instrumentierten
  Kopie außerhalb des Projekts: Ausstieg an der Merkmalsprüfung von
  `composeChild`). Mit nur einer Ebene ist diese im Modus `traceable` immer
  vererbt; dort trat das in 4 von 16 Ketten auf. In einer Zufallsprüfung mit
  250 gemischten Profil/Modus-Paaren (rund 10 000 Werke) gab es genau einen
  weiteren Fall: `traceable`, 2 Ebenen, nur Mosaik, dicht, generative Formen
  „oft“. Gezielte Messung mit je 60 Ketten × 30 Tagen: Standard (beide
  Modi), 2 Ebenen, nur Mosaik (auch mit 2 Ebenen), generative Formen
  „immer“, „Ruhig“ und „Wild“ (beide Modi) ohne Fehlschlag; 1 Ebene im
  Modus `traceable` erneut 1 von 60, im Modus `free` 0 von 60. Insgesamt
  scheiterte nur `traceable` mit einer Ebene wiederholt (rund 5 Fälle in
  etwa 3 000 Werken); der Mosaik-Fall blieb vereinzelt. Restrisiko für
  andere Profile ist nicht null, aber nicht messbar erhöht.
  Folge im Betrieb: Derselbe Tag scheitert bei jedem Versuch gleich, die
  Serie stockt, bis sich die Einstellungen ändern (neue Revision, neuer
  Seed). Nichts löschen, nichts neu erzeugen; gemeinsam entscheiden.
- **Bauplan freigegeben**, Unterpakete P8a (Leser und Regeln, Push 1), P8b
  (Worker-API), P8c (Oberfläche und Vorschau, danach Sichtung und Push 2);
  Worker-Deployment mit eigener Freigabe danach. Schnellprofile: „Ruhig“
  (Mutation ruhig, sparsam, Kontrast niedrig, Bewegung dezent, Animation und
  Muster selten; in der Matrix `traceable` Ø 23,2 statt 35,3) und „Wild“
  (Mutation wild, dicht, Kontrast hoch, Bewegung stark, Sprünge an,
  Animation und Muster oft, Effekte, Kurven und generative Formen normal;
  Ø 36,3). Beide ohne Fehlschlag simuliert.
- **P8a umgesetzt (`c63430a` Regelversion 2, `71bdcb0` Leser für Schema 2):**
  - Alle Leser verstehen Schema 1 und 2 über `readGenerationConfig`:
    `prepareRun` (liest den Snapshot einmal vor jeder Generierung; vorher
    las der Pfad von Generator 0.3.0 die Eingabe je Werk neu), der
    Konfliktversuch in `publishPlan`, `scripts/validate-data.ts`, die
    Galerieseite (`initialSettings`). Werke vor dem Generatorwechsel
    entstehen nur mit Schema 1 (verständlicher Abbruch statt falsch
    beschrifteter Snapshot). `assertSeriesGate` braucht nur noch
    Startdatum und Generierung.
  - Regelversion 2 (`settingsIssues` in `src/art/schema/profile.ts`,
    angewandt von `configV2Schema`): `traceable` mit höchstens einer Ebene
    wird mit verständlicher Meldung abgelehnt (A-32). Werke speichern keine
    Regelversion; Snapshots im Schema 3 werden weiter mit Version 1 geprüft
    (`profileIssues`), archivierte Werke bleiben gültig.
  - `config/generation.json` steht in `.prettierignore`: Ein vom Worker
    geschriebenes Schema 2 (Listen über mehrere Zeilen) hätte sonst
    `format:check` und damit den Tageslauf rot gemacht. Gefunden in einer
    isolierten Kopie.
  - Tests: `tests/config-run.test.ts` (Schema 2 mit Standardprofil bytegleich
    zu Schema 1, Profil und Revision in jedem Werk, Snapshot im Nachhollauf,
    kein Archivwerk ändert sich, unmögliche Kombination stoppt vor jedem
    Werk, paralleles Speichern von Schema 2 während des Laufs in isolierten
    Repositories); `tests/config-v2.test.ts` um Regelversion 2 ergänzt;
    `tests/activation.test.ts` nutzt den Kern der veröffentlichten
    Konfiguration als Schema 1 und hängt nicht mehr vom gespeicherten Profil
    ab.
  - **Prüfungen lokal:** `npm run check` erfolgreich mit **428 Tests**,
    Datenprüfung mit 14 Werken; `CI=true npm run test:browser` **180
    bestanden**, sechs bestehende Skips. Zusätzlich in einer isolierten Kopie
    mit einer committeten Schema-2-Konfiguration („Ruhig“, Revision 7):
    Datenprüfung, Trockenlauf, `npm run check` (428) und Browserprüfung (180)
    grün; der nächste Lauf (18.11.) übernimmt Profil und Revision 7.
    `npm run worker:test-runtime` nicht nötig (Worker unverändert).
- **Push 1 vom Betreiber freigegeben und um 21:04 Berlin ausgeführt:**
  `edf0a6a`, `c63430a`, `71bdcb0` und `3c0d709` (Doku) als Fast-forward auf
  `18172b0`; vorher kein Lauf aktiv. CI 44165366329 und Pages 44165366325
  erfolgreich, kein neues Werk; Remote-main auf `3c0d709`. Die Bilder
  `archive-2026-11-17.png` bestehen damit auf dem Linux-Runner.
  `config/generation.json` bleibt Schema 1. Offen: der Tageslauf zum 18.11.
  auf diesem Stand.
- **P8b, Worker-API (`00aeb98`, zusammen mit P8c):**
  - `GET /api/settings` (Revision, Regelversion, Modus mit effektivem
    Profil, CSRF-Token der Sitzung) und `POST /api/settings` (JSON bis
    8 KiB, nur exakte Origin, CSRF, strikte Schlüssel). Schreibbar sind nur
    `inheritanceMode` und die sieben Profilgruppen, vollständig; die
    Prüfung läuft über `writableSettingsSchema` mit `settingsIssues` vor
    jedem Git-Zugriff (422 mit Meldung, A-32). Startdatum, Generierung und
    Zeitzone übernimmt der Worker aus dem gespeicherten Stand. Geschrieben
    wird Schema 2 mit `revision + 1` über `configV2Schema`, nur bei
    Änderung, mit SHA (409 bei Konflikt), Nachlesen des Commits und
    Commit-Nachricht „Update future generation settings“ (A-28).
  - Das Modusformular (`POST /settings/mode`, `saveMode`) ist entfernt;
    `GET /settings` liefert mit Sitzung eine Seitenhülle ohne Inline-Code
    mit CSP `default-src 'none'; script-src 'self'; style-src 'self';
connect-src 'self'; form-action 'self'; frame-ancestors 'none';
base-uri 'none'`. Abmelden bleibt ein natives Formular.
  - Dateien der Seite nur `/assets/admin.js` und `/assets/admin.css` über
    `ASSETS` (`wrangler.jsonc`: `assets` mit `run_worker_first`).
- **P8c, Oberfläche und Vorschau (`00aeb98`):**
  - Eigener Vite-Einstieg `vite.admin.config.ts` → `.admin-build/`
    (gitignored, nicht in `dist`), Teil von `npm run build`.
    `src/admin/`: eine Seite, sieben aufklappbare Bereiche (Komposition
    zuerst und offen, dann Evolution, Formen, Oberfläche, Farbe, Bewegung,
    Experimente), ein Erklärsatz je Schalter, Schnellprofile Standard,
    Ruhig, Wild; Regelverstöße live mit derselben Meldung wie der Worker,
    Hinweise zur Vielfalt, Änderungszusammenfassung gegenüber der
    gespeicherten Revision, Erfolg erst nach bestätigtem Commit, Konflikt
    mit Link zum Neuladen. zod läuft ohne eval (`jitless`).
  - Vorschau: `createPreviewChainV3` mit 8 Probewerken (zwei Ursprünge,
    sechs Kinder), Renderer über `ArtDispatch`, Elementzahl je Probewerk,
    Ø mit Vergleich zum Standardprofil bei gleichen Würfeln, „Neu
    würfeln“; nichts wird gespeichert (A-33).
  - Reine Hilfsfunktionen in `src/operator/profile-form.ts` (Schnellprofile,
    Warnungen, Änderungen). Lokale Sichtung: `npm run admin:review` (ohne
    Anmeldung, Speichern gesperrt, Stand aus `config/generation.json`).
  - Tests: `tests/operator.test.ts` auf die API umgestellt (Seitenhülle und
    CSP, Dateien, Lesen von Schema 1/2, Schreiben als Schema 2 mit fester
    Schlüsselreihenfolge, keine Änderung ohne Commit, 422 ohne Git-Zugriff,
    fremde Schlüssel, Origin, CSRF, Größe, 409, unbestätigter Commit,
    Abmelden); `tests/runtime/worker.ts` prüft in `workerd` Seitenhülle, API
    ohne Sitzung, Regelablehnung, fremde Origin und Schema 2;
    `tests/profile-form.test.ts`; `tests/browser/operator-forms.spec.ts`
    durchläuft Anmeldung, Bereiche, Vorschau, Regelverstoß, Schnellprofil,
    Warnung, Speichern, Konflikt einer veralteten Seite, Tastaturweg, 320 px
    (kein Querscrollen, Touch-Flächen ab 44 px), abgelaufene Sitzung sowie
    keine CSP- oder Skriptfehler.
  - **Prüfungen lokal:** `npm run check` erfolgreich mit **444 Tests**;
    `CI=true npm run test:browser` **180 bestanden**, sechs bestehende
    Skips; `npm run worker:test-runtime` erfolgreich. Bildschirmfotos der
    lokalen Sichtung (Desktop und 320 px) ohne Seitenfehler.
- **Gemeinsame Sichtung (17.11., abends):** Bildschirmfotos der lokalen
  Sichtung (Desktop mit Schnellprofil „Ruhig“, 320 px) vorgelegt; der
  Betreiber hat mit „Mach weiter“ ohne Änderungswunsch fortgesetzt. Ein
  gemeinsamer Commit für Seite und API, weil das Modusformular entfällt und
  ein getrennter Zwischenstand im Browsertest rot wäre.
- **Push 2 vom Betreiber freigegeben und um 21:25 Berlin ausgeführt:**
  `00aeb98` und `ddb8f2e` (Doku, Auftrag für P9) als Fast-forward auf
  `3c0d709`; vorher kein Lauf aktiv. CI 44169156988 und Pages 44169157269
  erfolgreich (auch Bau der Einstellungsseite und Browserablauf auf dem
  Linux-Runner), kein neues Werk; Remote-main auf `ddb8f2e`. Dieser Eintrag
  steht in einem danach angelegten Doku-Commit, der noch ungepusht sein kann.
- **Offen:** Tageslauf zum 18.11. auf diesem Stand belegen;
  Worker-Deployment mit eigener Freigabe (bis dahin zeigt der Live-Worker das
  alte Modusformular, `config/generation.json` bleibt Schema 1); danach das
  erste Speichern durch den Betreiber und P9. Auftrag in
  `docs/NEXT-START.md`.

## Nachtrag – 16.11.2026, erster Lauf mit Generator 0.3.0 belegt, roter Build behoben, Baseline für Schema 3 (Schritte 6 und 7)

Anlass: Der Betreiber meldete am 16.11. gegen 10:15 Berlin einen
fehlgeschlagenen Build. Lokal lag `8d84720` (Doku-Commit, ungepusht),
Remote-main stand auf dem Archivcommit `a7992e9`. Auf Betreiberfreigabe Fetch
und Rebase des Doku-Commits (jetzt `c3a3573`).

- **Tageslauf 16.11.:** Schedule-Lauf 43818820488, gestartet 07:44 Berlin auf
  `056a873`. Der Archivschritt war erfolgreich: Archivcommit `a7992e9` um
  07:46 mit genau einer neuen Werkdatei und `index.json`
  (`git diff --name-status`: `A public/artworks/2026/2026-11-16.json`,
  `M public/artworks/index.json`). Der Lauf endete trotzdem mit Status
  **failure**, weil das anschließende `npm run check` scheiterte (siehe
  unten); deshalb kein Deployment.
- **Werk:** Gen. 13 „Azurkante / Wellenschweben“, wie vorhergesagt. Schema 3,
  Generator 0.3.0, Renderer 2, Lexikon 0.2.0, `traceable`,
  `settingsRevision` 6 wie `config/generation.json`; Snapshot gleich
  Standardprofil mit dem gespeicherten Modus (nachgerechnet); `parentIds`
  14.11. und 15.11. (beide Schema 2, Generator 0.2.0); kein Nachholwerk;
  geplant 01:17, erstellt 07:46 Berlin. `novelty`: Abstandsversion 1,
  Abstand 0,373411, Mindestabstand erreicht. Seed
  `evolvera:0.3.0:2026-11-16:settings-54909d5c…`. 38 Elemente in zwei
  Ebenen; Titelfragmente „Azur“ (14.11.) und „kante“ (15.11.). SHA-256 der
  Werkdatei `aa24c73f728e993f8845fac93f78c1d5dfb99fe724bf063d16814f2d5ed350fc`
  (21 589 Bytes); die Live-Datei hat denselben Hash.
- **Alte Bytes:** Alle zwölf älteren Werkdateien stimmen mit den SHA-256 im
  Manifest der Archiv-Baseline überein; Baseline-Test und Baseline-Bilder in
  CI grün.
- **Ursache des roten Builds:** Zwei Tests nahmen noch an, dass im Archiv nur
  Schema 1 und 2 liegen: `tests/activation.test.ts` las das echte Archiv mit
  `readWorks`, `tests/artwork-v3.test.tsx` prüfte jedes Archivwerk mit
  `artworkSchema`. Generator, Werk und Datenprüfung waren fehlerfrei. Die
  Schedule-Läufe 43823062507 (08:19) und 43828373095 (09:04) scheiterten
  deshalb schon am `npm test` vor dem Archivschritt und schrieben nichts.
  Der Aktivierungsplan hatte die Umstellung vorgesehen, aber erst für „nach
  dem ersten neuen Werk“; dass der erste Lauf dadurch rot wird, war nicht
  bedacht.
- **Behebung (`320e567`):** Der Aktivierungstest startet vom Archivstand vor
  dem Wechsel (nur Werke von Generator 0.2.0, Index bytegleich mit dem vom
  15.11. neu gebaut) und behält dafür `readWorks`; abweichend vom Plan nicht
  `readArchive`, weil die Tests den Wechsel an einem eigenen Datum simulieren
  und eine Basis ohne Schema 3 brauchen. Der Schematest verlangt, dass jedes
  Archivwerk in genau einer der beiden Schemafamilien gültig ist. Kein
  Produktivcode, kein Werk, kein Workflow geändert.
- **Prüfungen lokal am 16.11.2026** (mit dem Werk vom 16.11.):
  `npm run check` erfolgreich mit **414 Tests**, Datenprüfung mit 13 Werken;
  `CI=true npm run test:browser` **176 bestanden**, sechs bestehende Skips;
  `npm run worker:test-runtime` erfolgreich; Trockenlauf: nichts fällig,
  13 Werke. Zusätzlich `readArchive` über das echte Archiv (Belege, Digest
  und Abstand mit voller Historie): erfolgreich.
- **Push am 16.11.2026, vom Betreiber freigegeben:** `c3a3573` und `320e567`
  um 10:30 Berlin als Fast-forward auf `a7992e9`. CI 43840321851 und Pages
  43840321968 (Build und Deploy) erfolgreich; Datenprüfung des Pages-Laufs:
  „13 offizielle Werke, konsistenter Index“. Kein neues Werk; Remote-main
  auf `320e567`. Das Werk war damit von 07:46 bis etwa 10:38 Berlin
  archiviert, aber nicht auf der Website.
- **Live-Website** (16.11., nach dem Deployment, Chromium 1280 px):
  `#/werk/2026-11-16` zeigt das Werk über Renderer 2, ohne Konsolenfehler und
  ohne `svg`/`canvas`/`img`. Herkunft: Eltern A (Gen. 11 „Azurschweben“) und
  B (Gen. 12 „Leuchtkante“) mit Hinweis auf Schema 2, acht Belege (sechs von
  A zu Maßen und Lage, zwei von B zur Füllfarbe), Versuch 1 von 16.
  Rahmenbedingungen: Standardprofil, Revision 6, Abstand 0,373. Die
  Startseite zeigt das Werk. Die künstlerische Sichtung durch den Betreiber
  steht aus.
- **Eingefroren:** Mit diesem Werk sind Renderer 2 und Schema 3 eingefroren
  (`AGENTS.md`).
- **Nicht geprüft:** Firefox, Safari, Mobilgerät und 320 px auf der
  Live-Website.
- **Schritt 7, Archiv-Baseline für Schema 3:**
  `tests/archive-baseline.test.tsx` rendert jetzt über `ArtDispatch` und
  erwartet je Werk die gespeicherte Rendererversion;
  `tests/browser/archive-baseline.spec.ts` liest sie aus der Werkdatei. Vor
  dem Ergänzen liefen alle 27 bestehenden Baseline-Tests mit dem Dispatch
  unverändert grün (Markup der zwölf alten Werke bytegleich). Danach um das
  Werk vom 16.11. ergänzt: Manifesteintrag, `markup/2026-11-16.txt`
  (`data-renderer="2"`) und zwei Bilder `archive-2026-11-16.png`. Die zwölf
  bestehenden Einträge und 24 Bilder sind unverändert; `frozenThrough` ist
  der 16.11. Die zwei neuen Bilder stammen von macOS und sind auf dem
  Linux-Runner erst mit dem nächsten Push bestätigt.
- **Prüfungen lokal nach Schritt 7:** `npm run check` erfolgreich mit
  **416 Tests** (414 + 2 für die Baseline), Datenprüfung mit 13 Werken;
  `CI=true npm run test:browser` **178 bestanden** (176 + 2), sechs
  bestehende Skips; `npm run worker:test-runtime` erfolgreich.
- **Zweiter Push am 16.11.2026, vom Betreiber freigegeben:** drei Commits
  `6414b3f` (Doku Schritt 6), `35ddab4` (Baseline über den Dispatch, Werk
  vom 16.11.) und `eaa1136` (Doku Schritt 7, Auftrag P8), gepusht um 11:19
  Berlin als Fast-forward auf `320e567`; vorher war nichts fällig und kein
  Lauf aktiv. CI 43847758531 und Pages 43847758630 (Build und Deploy)
  erfolgreich: 416 Tests, 178 Browsertests, Datenprüfung mit 13 Werken. Die
  zwei neuen Bilder `archive-2026-11-16.png` und das Markup bestehen auf dem
  Linux-Runner. Kein neues Werk; Remote-main auf `eaa1136`.
- **Offen:** künstlerische Sichtung des Werks vom 16.11. durch den
  Betreiber; Sichtung des Laufs zum 17.11. (zweites Werk im Schema 3, erster
  Schedule-Lauf auf diesem Stand); danach der Auftrag für P8 (in
  `docs/NEXT-START.md`, vom Betreiber am 16.11. gelesen).

## Nachtrag – 15.11.2026, Tageslauf 15.11. auf dem aktivierten Stand belegt, Baseline ergänzt

Sichtung um 14:03 Berlin: lokal `b649471` (Doku-Commit zum Aktivierungs-Push,
ungepusht), Remote-main `d504950` mit dem Archivcommit des Tageslaufs. Auf
Betreiberfreigabe Fetch und Rebase des Doku-Commits (jetzt `a405b35`).

- **Tageslauf 15.11.:** Schedule-Lauf 43686900322, gestartet 07:45 Berlin auf
  `9136f5e`, Status erfolgreich (Build und Deploy), Archivcommit `d504950` um
  07:47 mit genau einer neuen Werkdatei und `index.json`: Gen. 12
  „Leuchtkante“, Eltern 13.11. und 14.11., `traceable`/6, Schema 2,
  Generator 0.2.0, Renderer 1, Lexikon 0.2.0; kein Nachholwerk. Titel wie
  vorhergesagt. Das ist der erste Schedule-Lauf auf dem aktivierten Stand
  (`generatorChangeDate = '2026-11-16'`); er hat wie geplant noch mit
  Generator 0.2.0 erzeugt. Die Schedule-Läufe 43689065568 (08:14) und
  43692174622 (08:56) liefen ebenfalls erfolgreich und archivierten nichts.
- **Alte Bytes:** Die elf älteren Werkdateien stimmen mit den SHA-256 der
  Archiv-Baseline überein (Baseline-Test vor dem Ergänzen grün).
- **Archiv-Baseline:** um das Werk vom 15.11. ergänzt (Manifest, Markup, zwei
  Bilder); die elf bestehenden Einträge und 22 Bilder sind unverändert.
- **Prüfungen lokal am 15.11.2026** (auf `a405b35` mit ergänzter Baseline):
  `npm run check` erfolgreich mit **414 Tests** (412 + 2 für die Baseline),
  Datenprüfung mit zwölf Werken. `CI=true npm run test:browser` gegen den
  frischen Build: **176 bestanden** (174 + 2), sechs bestehende Skips; kein
  bestehendes Referenzbild verändert. `npm run worker:test-runtime`
  erfolgreich. Trockenlauf des Tageslaufs (`--dry-run`): nichts fällig, zwölf
  Werke.
- **Push am 15.11.2026, vom Betreiber freigegeben:** drei Commits `a405b35`
  (Doku zum Aktivierungs-Push), `93f8578` (Baseline 15.11.) und `056a873`
  (Doku 15.11.), gepusht um 14:11 Berlin als Fast-forward auf `d504950`;
  vorher war nichts fällig und kein Lauf aktiv. CI 43717698985 und Pages
  43717699134 erfolgreich. Beim Push entstand kein neues Werk; Remote-main
  blieb auf `056a873`.
- **Nicht geprüft:** Firefox; Live-Website.
- **Offen:** Beleg des ersten Laufs mit Generator 0.3.0 zum 16.11. nach der
  Liste im Aktivierungsplan (Schritt 6), danach Schritt 7 und der Auftrag
  für P8.

## Nachtrag – 14.11.2026, Tageslauf 14.11. und Lexikon 0.2.0 belegt, Baseline ergänzt

Sichtung um 20:42 Berlin: lokal `a3d0bde`, Remote-main `4e36b01` mit dem
Archivcommit des Tageslaufs. Auf Betreiberfreigabe Fetch und Fast-forward;
der uncommittete Aktivierungsstand blieb unberührt.

- **Nachtrag zum 13.11.:** Der Push von `a3d0bde` lief mit CI 43402696576 und
  Pages 43402696312 erfolgreich durch; dabei entstand kein neues Werk.
- **Tageslauf 14.11. (Lexikon-Beleg):** Schedule-Lauf 43567446669, gestartet
  07:39 Berlin auf `a3d0bde`, Status erfolgreich (Build und Deploy),
  Archivcommit `4e36b01` um 07:42 mit genau einer neuen Werkdatei und
  `index.json`: Gen. 11 „Azurschweben“, Eltern 12.11. und 13.11.,
  `traceable`/6, Schema 2, Generator 0.2.0, Renderer 1, **`lexiconVersion`
  0.2.0**, Titelbausteine „Azur“ + „schweben“ (Muster `compound`),
  Elternbaustein „schweben“ vom 12.11.; kein Nachholwerk. Titel, Lexikon und
  Baustein wie im Lexikonbericht vorhergesagt. Das ist der erste Lauf mit
  Lexikon 0.2.0. Die Schedule-Läufe 43569316334 (08:04) und 43572169423
  (08:40) liefen ebenfalls erfolgreich und archivierten nichts.
- **Alte Bytes:** Die zehn älteren Werkdateien stimmen mit den SHA-256 der
  Archiv-Baseline überein.
- **Archiv-Baseline:** um das Werk vom 14.11. ergänzt (Manifest, Markup, zwei
  Bilder); die zehn bestehenden Einträge und 20 Bilder sind unverändert.
- **Prüfungen lokal am 14.11.2026** (auf `4e36b01` mit ergänzter Baseline und
  dem uncommitteten Aktivierungsstand): `npm run check` erfolgreich mit
  **412 Tests** (410 + 2 für die Baseline), Datenprüfung mit elf Werken.
  `CI=true npm run test:browser` gegen den frischen Build: **174 bestanden**
  (172 + 2), sechs bestehende Skips; kein bestehendes Referenzbild verändert.
  `npm run worker:test-runtime` erfolgreich. Trockenlauf des Tageslaufs
  (`--dry-run`): nichts fällig, elf Werke.
- **Push 2 – Aktivierung, am 14.11.2026 vom Betreiber freigegeben:** drei
  Commits `a910f0d` (Baseline), `8fac841` (Doku) und `9136f5e`
  (`generatorChangeDate = '2026-11-16'`, `artReviewV3`, Aktivierungstest,
  `AGENTS.md`, Abnahmebericht), gepusht um 20:49 Berlin als Fast-forward auf
  `4e36b01`; vorher war nichts fällig und kein Lauf aktiv. CI 43634152132 und
  Pages 43634152118 (Build und Deploy) erfolgreich. Beim Push entstand kein
  neues Werk; Remote-main blieb auf `9136f5e`.
- **Nicht geprüft:** Firefox; Live-Website.
- **Offen:** Beleg des Laufs zum 15.11. (erwartet Gen. 12 „Leuchtkante“,
  Generator 0.2.0, erster Lauf auf dem aktivierten Stand) und des ersten
  Laufs mit Generator 0.3.0 zum 16.11. nach der Liste im Aktivierungsplan.

## Nachtrag – 13.11.2026, Tageslauf 13.11. belegt, Baseline ergänzt, Zeitlimit eines Tests

Sichtung um 10:17 Berlin: lokal `d8fdefd` (Doku-Commit zur Veröffentlichung
von P7, ungepusht), Remote-main `4ca3762` mit dem Archivcommit des Tageslaufs.
Auf Betreiberfreigabe Fetch und Rebase des Doku-Commits (jetzt `8b76fb4`).

- **Tageslauf 13.11.:** Schedule-Lauf 43382035036, gestartet 07:55 Berlin auf
  `b98b4a9`, Archivcommit `4ca3762` um 07:58 (genau eine neue Werkdatei und
  `index.json`): Gen. 10 „Chwkante im Zwischenraum“, Eltern 11.11. und 12.11.,
  `traceable`/6, Schema 2, Generator 0.2.0, Renderer 1, Lexikon 0.1.0; Titel
  wie vorhergesagt. Das war der erste Schedule-Lauf auf dem veröffentlichten
  P7-Stand. Die neun älteren Werkdateien stimmen mit den SHA-256 der
  Archiv-Baseline überein.
- **Derselbe Lauf ist nach dem Archivieren fehlgeschlagen:** In
  `npm run check` lief der Test mit echtem Git-Repository
  (`tests/activation.test.ts`, „archiviert vor und nach dem Wechseldatum …“)
  über das Standardlimit von 5 s; 407 von 408 Tests bestanden, Deploy
  übersprungen. Die Schedule-Läufe 43385212430 (08:21 Berlin) und 43391105018
  (09:10) liefen auf `4ca3762` vollständig durch; das Werk ist seit dem
  ersten davon veröffentlicht. Ob der Runner wegen einer Störung langsamer
  war, ist nicht belegt. Behoben durch ein eigenes Zeitlimit von 120 s für
  diesen Test (Lehre aus P3, hier übersehen).
- **Archiv-Baseline:** um das Werk vom 13.11. ergänzt; die neun bestehenden
  Einträge und 18 Bilder sind unverändert.
- **Betreiberentscheidung 13.11.2026:** Werkdatum des Generatorwechsels ist
  der **16.11.2026**. Die Aktivierung selbst (Push 2) ist damit noch nicht
  freigegeben; sie folgt nach dem Beleg des Laufs zum 14.11.
- **Prüfungen lokal am 13.11.2026:** `npm run check` erfolgreich mit
  **410 Tests** (408 + 2 für die Baseline), Datenprüfung mit zehn Werken.
  `CI=true npm run test:browser` gegen den frischen Build: **172 bestanden**
  (170 + 2), sechs bestehende Skips; kein bestehendes Referenzbild
  verändert. `npm run generate:daily -- --dry-run`: nichts fällig.
- **Nicht geprüft:** Firefox; Live-Website; `npm run worker:test-runtime`
  (Worker unberührt).

## Aktueller Abschluss – 12.11.2026, EP-01 P7 „Kunstabnahme und Aktivierung“: abgenommen, gemessen, inaktiver Stand veröffentlicht; Generator 0.3.0 nicht aktiviert

Der Betreiber hat P7 am 12.11.2026 beauftragt. Sichtung vor Beginn (08:33
Berlin): lokal `31788db` (Doku-Commit zur Veröffentlichung von P6, ungepusht),
Remote-main `18445d1` mit dem Archivcommit des Tageslaufs. Auf
Betreiberfreigabe Fetch und Rebase des Doku-Commits (jetzt `10d5bcd`); kein
Push. Bauplan freigegeben.
[Abnahme, Messung, Aktivierungsplan und Grenzen](extensions/EP01-abnahme-7.md).

- **Tageslauf 12.11.:** Schedule-Lauf 43174780077 erfolgreich, gestartet
  08:22 Berlin, Archivcommit `18445d1` um 08:25: Gen. 9 „Chwenchschstille /
  Traumschweben“, Eltern 10.11. und 11.11., `traceable`/6, Generator 0.2.0,
  Renderer 1, Lexikon 0.1.0; Titel wie vorhergesagt.
- **Archiv-Baseline:** um das Werk vom 12.11. ergänzt (`26940d4`); die acht
  bestehenden Einträge und 16 Bilder sind unverändert.
- **Kunstabnahme erteilt (12.11.2026):** 58 neue Werke von Generator 0.3.0
  (40 im Standardprofil in zwei Zwanzigerketten, dazu je sechs für „Ruhig“,
  „Wild“, „Reduziert“), sichtbar als fünf Sammlungen `abnahme-*`. Wortlaut:
  „Die Werke sind so abgenommen“; spätere Änderungswünsche will der Betreiber
  gesondert besprechen. Mindestabstand 0,02 bleibt für beide Modi. Die
  Fixtures `ep01-review.json` und `ep01-review-profiles.json` sind per
  SHA-256 eingefroren (Test). Der Nachweis steht noch **nicht** in
  `config/release.json`; das gehört zur Aktivierung.
- **Lastgrenzen bestätigt (Betreiberentscheidung 7):** Messung mit der neuen
  Seite `#/messung` auf MacBook (Chrome 157) und iPhone 13 (Safari):
  Musterbogen „Lastgrenze“ Median 16,7 bzw. 17 ms, 95 % 16,8 bzw. 17 ms;
  Augenschein „flüssig und gut“. Die Werte aus P2 bleiben; Schema 3 und
  Renderer 2 unverändert. Ein iPhone-Lauf war durch eine Unterbrechung von
  15,7 s nicht verwertbar; zum Lauf mit reduzierter Bewegung liegt nur die
  Rückmeldung „ok“ vor.
- **Verdrahtung gebaut, aber inaktiv:** `generatorChangeDate = null` in
  `src/series/calendar.ts`. `src/automation/plan.ts` erzeugt ab einem Datum
  mit Generator 0.3.0 (Historie höchstens 30 Werke, Standardprofil aus
  `readGenerationConfig`), liest mit `readArchive` und stoppt, wenn Schema 3
  nicht genau ab dem Datum vorkommt. `src/automation/release.ts` kennt das
  optionale Feld `artReviewV3` und verlangt es für 0.3.0. Ohne Datum
  verhält sich der Tageslauf wie bisher: Der neue Planer sagt für 13.11.
  „Chwkante im Zwischenraum“ und für 14.11. „Azurschweben“ (0.2.0) voraus.
- **Neu:** `src/art/generator/acceptance-v3.ts`,
  `scripts/acceptance-fixtures.ts`, `src/preview/acceptance.ts`, zwei
  Fixtures, `src/app/LoadMeasure.tsx`, `src/app/frame-stats.ts`,
  `tests/acceptance-v3.test.tsx`, `tests/frame-stats.test.ts`,
  `tests/activation.test.ts`, `tests/browser/acceptance.spec.ts`,
  `docs/extensions/EP01-abnahme-7.md`.
- **Geändert:** `src/archive/reader.ts`, `src/app/ArchivePages.tsx`,
  `src/app/App.tsx` (Route `/messung`), `src/styles/shell.css`,
  `src/art/schema/chains-v3.ts`, `src/series/calendar.ts`,
  `src/automation/calendar.ts`, `plan.ts`, `release.ts`, `git.ts`,
  `scripts/validate-data.ts`, `package.json` (ein weiterer Aufruf in
  `validate:data`).
- **Prüfungen lokal am 12.11.2026:** `npm run check` erfolgreich mit
  **408 Tests** (385 + 2 für die Baseline + 21); Datenprüfung mit neun
  Werken, alle Fixtures reproduziert; Worker-Bundle unverändert
  (805,92 KiB). `CI=true npm run test:browser` gegen den frischen Build:
  **170 bestanden** (152 + 2 + 16), sechs bestehende Skips; kein bestehendes
  Referenzbild verändert. WebKit (Playwright) für Abnahmesammlungen,
  Schema-3-Ansichten, Musterbogen und Messseite: 46 Fälle ohne Fehler, ohne
  Bildvergleich. `npm run generate:daily -- --dry-run`: nichts fällig.
- **Nicht geprüft:** Firefox (startet in der Sandbox der Sitzung nicht);
  Live-Website; `npm run worker:test-runtime` (Worker unberührt).
- **Veröffentlicht am 12.11.2026, 10:44 Berlin** (Betreiberfreigabe „Setze
  um, was du vorschlägst“; Remote stand unverändert auf `18445d1`, reiner
  Fast-forward, nichts fällig): `10d5bcd` (Doku zu P6), `26940d4`
  (Baseline), `93e7877` (Abnahmewerke), `8ccd570` (Messseite), `948bf61`
  (inaktive Verdrahtung) und `b98b4a9` (Doku zu P7). Vorher lokal zusätzlich
  `npm run worker:test-runtime` erfolgreich. Beide Push-Läufe erfolgreich:
  CI 43194138740 und Pages 43194138581; kein neues Werk, kein Archivcommit,
  Remote-main danach `b98b4a9`. Das ist **nicht** die Aktivierung:
  `generatorChangeDate` ist `null`, `config/release.json` unverändert. Der
  Nachtrag dieser Veröffentlichung ist ein eigener Doku-Commit danach.
- **Noch zu belegen:** der erste Schedule-Lauf auf diesem Stand (Werkdatum
  13.11., erwartet Gen. 10 „Chwkante im Zwischenraum“, Generator 0.2.0).
- **Unverändert:** Generator 0.2.0 und 0.3.0, Titelgenerator, `ArtV1`,
  `ArtRenderer.tsx`, Renderer 2, `artwork.ts`, `artwork-v3.ts`,
  `config/generation.json`, `config/release.json`, Worker, Workflows,
  Archivdateien, `fixtures/preview/phase-*.json`, übrige EP-01-Fixtures,
  bestehende Browserreferenzen, Lockfile. Keine neue Abhängigkeit.

Als Nächstes: den Schedule-Lauf für den 13.11. belegen, danach auf
ausdrückliche Freigabe die Aktivierung mit Wechseldatum (Empfehlung
frühestens 16.11.2026); unabhängig davon den Lauf für
**Werkdatum 14.11.2026** belegen. [Aktueller Startprompt](NEXT-START.md).

## Vorheriger Abschluss – 11.11.2026, EP-01 P6 „Galerie und Detailansicht für Schema 3“ umgesetzt, abgenommen und veröffentlicht

Der Betreiber hat P6 am 11.11.2026 beauftragt. Sichtung vor Beginn (22:39
Berlin): lokal `d7cc35f` (Doku-Commit zur Veröffentlichung von P5, ungepusht),
Remote-main `acd0140`, acht Werke 04.–11.11., nichts fällig. Bauplan mit allen
Empfehlungen freigegeben; die Ansichten hat der Betreiber am selben Abend
abgenommen. Das ist keine Kunstabnahme für Generator 0.3.0 (P7) und keine
Geräteabnahme.
[Aufbau, Texte und Grenzen](extensions/EP01-ansichten-6.md).

- **Veröffentlicht am 11.11.2026, 23:05 Berlin** (Betreiberfreigabe; Remote
  stand unverändert auf `acd0140`, reiner Fast-forward, kein Fetch nötig):
  `d7cc35f` (Doku zu P5), `7f45991` (Probekette mit Umwandlungen), `9c56ae3`
  (Datenprüfung), `0e1d443` (Ansichten), `5aea1d0` (Tests) und `9cb062c`
  (Doku zu P6). Beide Push-Läufe erfolgreich: CI 43108814933 und Pages 43108814953. Damit sind die sechs neuen Referenzbilder auch auf dem
  Linux-Runner bestätigt. Der Nachtrag dieser Veröffentlichung in HANDOFF,
  NEXT-START, Plan und Bericht ist ein eigener Doku-Commit danach.
- **Archiv-Baseline (Schritt 1): nichts ergänzt.** Das Werk vom 12.11. war
  bei Abschluss noch nicht fällig (ab 01:17). Die Ergänzung bleibt der erste
  Schritt der nächsten Sitzung.
- **Neu:** `src/app/WorkProvenanceV3.tsx`, `WorkConditions.tsx`,
  `WorkComposition.tsx`, `work-labels.ts`; `src/preview/ep01.ts` und
  `equal.ts`; `scripts/constraint-fixtures.ts`;
  `fixtures/preview/ep01-constraints.json` (sechs Werke, 55 Umwandlungen);
  `tests/archive-v3.test.tsx`, `tests/browser/schema3-views.spec.ts` und
  sechs Referenzbilder `schema3-detail-<Sammlung>-<Generation>.png`.
- **Geändert:** `src/archive/reader.ts` (liest mit `anyArtworkSchema`, vier
  neue Sammlungen, Prüfer für Schema 3 wird nachgeladen);
  `src/automation/archive.ts` (neue Funktion `readArchive`, `indexText` mit
  weiterem Parametertyp; `readWorks` wörtlich unverändert);
  `scripts/validate-data.ts` (benutzt `readArchive`); `ArchivePages.tsx`,
  `EvolutionBraid.tsx`, `WorkProvenance.tsx`, `WorkTitle.tsx`;
  `src/art/schema/chains-v3.ts` (Schema der neuen Fixture); `shell.css`,
  `detail.css`; `package.json` (ein weiterer Aufruf in `validate:data`).
- **Umfang:** Galerie, Heute, Evolution und Detailansicht stellen Werke im
  Schema 3 über `ArtDispatch` dar; Kacheln bleiben statisch. Vier
  Testsammlungen im Auswahlfeld: EP-01 nachvollziehbar (10), frei (10),
  Übergang (14, gemischt aus Schema 2 und 3) und Umwandlungen (6).
  Aufklappbarer Abschnitt „Rahmenbedingungen“ aus dem Snapshot samt
  Ähnlichkeitsprüfung; alte Werke zeigen Modus, Revision und „in dieser
  Version nicht gespeichert“. Herkunft mit Form und Ebene je Beleg, eigener
  Liste der Umwandlungen und Hinweis bei Eltern im Schema 2. Gespeicherte
  Werkbeschreibung und Liste „Aufbau“ nur bei Schema 3.
- **Betreiberentscheidungen zu P6:** Bauplan mit allen sechs Empfehlungen
  freigegeben; Ansichten abgenommen; der Titelumbruch langer Wörter in der
  Detailansicht wird behoben (Auftrag aus der Sichtung).
- **Titel in der Detailansicht:** Die Schriftgröße richtet sich nach dem
  längsten Wort. Das wirkt auch auf offizielle Werke mit Wörtern ab etwa elf
  Buchstaben (bei 1280 px: 11.11. von 90 auf 86 px, 07.11. von 90 auf 72 px).
  Kunstfläche und Referenzbilder sind unberührt.
- **Prüfungen lokal am 11.11.2026:** `npm run check` erfolgreich mit
  **385 Tests** (366 + 19); Datenprüfung mit acht Werken, alle Fixtures
  reproduziert. `CI=true npm run test:browser` gegen den frischen Build:
  **152 bestanden** (138 + 14), sechs bestehende Skips; Archiv-Baseline
  grün, kein bestehendes Referenzbild verändert. Nach den Doku-Nachträgen
  wurde nur `npm run check` wiederholt.
- **Nicht geprüft:** Firefox, Safari und echte Geräte; Renderlast auf einem
  Mobilgerät (P7); Live-Website; `npm run worker:test-runtime` (Worker
  unberührt).
- **Grenzen:** siehe Bericht; insbesondere rechnet der Leser im Browser
  Kontextdigest und Abstand nicht nach (das tut die Datenprüfung), der
  Tageslauf liest weiter mit `readWorks` und lehnt Schema 3 ab (Umstellung
  in P7), und die Übergangssammlung besteht `readArchive` nicht, weil ihr
  gespeicherter Kontext nur die zwei alten Eltern kennt.
- **Unverändert:** Generator 0.2.0 und 0.3.0, Titelgenerator, `ArtV1`,
  `ArtRenderer.tsx`, Renderer 2, `artwork.ts`, `artwork-v3.ts`,
  `src/automation/plan.ts`, Konfiguration, Worker, Workflows, Archivdateien,
  Archiv-Baseline, `fixtures/preview/phase-*.json`, `ep01-origins.json`,
  `ep01-chains.json`, bestehende Browserreferenzen, Lockfile. Keine neue
  Abhängigkeit.

Als Nächstes: P7 „Kunstabnahme und Aktivierung“ auf ausdrücklichen Auftrag
in einer neuen Sitzung, beginnend mit der Ergänzung der Archiv-Baseline um
die Werke ab 12.11.; unabhängig
davon den Lauf für **Werkdatum 14.11.2026** belegen.
[Aktueller Startprompt](NEXT-START.md).

## Vorheriger Abschluss – 11.11.2026, EP-01 P5 „Vielfalt und Extremprofile“ umgesetzt, gesichtet und veröffentlicht

Der Betreiber hat P5 am 11.11.2026 beauftragt. Sichtung vor Beginn (18:34
Berlin): lokal und Remote synchron auf `b6f0b05` (Korrektur des
P5-Startprompts; CI 43068013686 und Pages 43068013550 erfolgreich), acht
Werke 04.–11.11., nichts fällig. Bauplan freigegeben, Ergebnis am selben Tag
gemeinsam gesichtet.
[Verfahren, Messung und Grenzen](extensions/EP01-vielfalt-5.md).

- **Veröffentlicht am 11.11.2026, 22:23 Berlin** (Betreiberfreigabe; Remote
  stand unverändert auf `b6f0b05`, reiner Fast-forward, kein Fetch nötig):
  `1d29baa` (Abstandsmaß und Fenster), `d5c18a0` (Probeketten und zwei
  Kettenbilder) und `acd0140` (Doku zu P5). `1d29baa` allein ist nicht grün,
  weil die Datenprüfung die neu erzeugte Ketten-Fixture aus `d5c18a0`
  braucht; beide gehören zusammen. Beide Push-Läufe erfolgreich: CI
  43102561677 mit `npm run check` (366 Tests),
  `npm run worker:test-runtime` und `npm run test:browser` (138 bestanden,
  sechs Skips) sowie Pages 43102561790. Damit sind die zwei ersetzten
  Kettenbilder auch auf dem Linux-Runner bestätigt. Der Nachtrag dieser
  Veröffentlichung in HANDOFF, NEXT-START, Plan und Bericht ist ein eigener
  Doku-Commit danach.
- **Archiv-Baseline (Schritt 1): nichts ergänzt.** Seit dem 11.11. gibt es
  kein neues Werk; das Werk vom 12.11. ist erst ab 01:17 fällig. Die
  Ergänzung ist der erste Schritt von P6.
- **Neustart der Serie zurückgestellt:** Der Betreiber hat am 11.11. gefragt,
  ob alle bisherigen Werke gelöscht werden können, damit die Serie mit der
  Neuentwicklung neu beginnt, und sich dann entschieden, vorerst ohne
  Löschen weiterzumachen. Kein Auftrag; nichts gelöscht. Empfehlung aus dem
  Gespräch: falls gewünscht, als Teil der Aktivierung in P7 und nur mit
  ausdrücklicher Freigabe, weil es `AGENTS.md` (historische Werke erhalten),
  Betreiberentscheidung 1 (keine neue Serie) und die Archiv-Baseline berührt.
- **Neu:** `src/art/generator/v3/distance.ts`,
  `src/art/generator/novelty-simulation.ts`, `scripts/novelty-simulation.ts`
  (nicht Teil von `npm run check`), `tests/novelty-v3.test.ts`,
  `docs/extensions/EP01-vielfalt-5.md`.
- **Geändert:** `evolve.ts`, `provenance.ts` und `parents.ts` unter
  `src/art/generator/v3/`, `preview-chain-v3.ts`,
  `tests/evolution-v3.test.ts`.
- **Umfang:** Abstandsmaß Version 1 (Familien 0,25, Palette 0,25, Formarten
  0,15, Füllarten 0,15, Dichte 0,10, Bewegung 0,10; auch gegenüber Schema 1
  und 2). Der Generator nimmt die geordnete Historie als Eingabe (höchstens
  30 Werke, endet mit den Eltern), nimmt in 16 Versuchen den ersten gültigen
  Kandidaten über dem Mindestabstand, sonst den abstandsstärksten mit
  `minimumReached: false`. Das Feld `novelty` ist echt; der Platzhalter
  `NOVELTY_PLACEHOLDER` ist entfallen. `validateEvolutionV3` rechnet Digest,
  Abstand und Vermerk nach. Die Historie geht nicht in den Seed ein.
- **Betreiberentscheidungen zu P5:** Bauplan freigegeben; **Mindestabstand
  0,02 für beide Modi** (keine eigene Schwelle für `free`; in P7 an den
  Abnahmewerken noch einmal ansehen); Extremprofile abgenommen, Profilregeln
  unverändert; `src/automation/plan.ts` bleibt bis P7 unberührt.
- **Messung** (vier Ketten × 365 Tage je Modus): bei 0,02 werden im Modus
  `traceable` 9,3 % der Kandidaten verworfen, im Modus `free` 0,3 %; der
  Mindestabstand wird nie verfehlt, höchstens der sechste Versuch ist nötig.
  Bei 0,22 wären es 60,4 % und 9,5 %.
- **Extremprofile** (18 Ketten mit je 52 Werken): alle fehlerfrei und vom
  strengen Prüfer bestätigt, kein Profil unmöglich, Mindestabstand nie
  verfehlt. Auffällig nur alles `off` im Modus `traceable` mit 27 %
  verworfenen Kandidaten.
- **Probeketten neu erzeugt** (`fixtures/preview/ep01-chains.json`): alle 24
  Werke haben neuen Digest und Abstand; in der Gestalt verändert sind sechs
  (`traceable` Gen. 8–10, Übergangskette Gen. 12–14). Ersetzt wurden nur die
  zwei Bilder `generator-v3-chain-traceable-10.png`; die übrigen zwölf
  Kettenbilder und alle anderen Referenzen sind unverändert.
  `ep01-origins.json` wurde nicht neu erzeugt und reproduziert unverändert.
- **Prüfungen lokal am 11.11.2026:** `npm run check` erfolgreich mit
  **366 Tests** (334 + 32); Datenprüfung mit acht Werken, 40
  Ursprungs-Probewerke und 24 Kettenwerke reproduziert.
  `CI=true npm run test:browser` gegen den frischen Build: **138 bestanden**,
  sechs bestehende Skips. Nach den Nachträgen in Plan, Bericht, HANDOFF und
  NEXT-START wurde nur `npm run check` wiederholt.
- **Nicht geprüft:** Firefox, Safari und echte Geräte; Renderlast auf einem
  Mobilgerät (P7); Live-Website; `npm run worker:test-runtime` (Worker
  unberührt).
- **Grenzen:** siehe Bericht; insbesondere prüft der Generator nicht, ob der
  Aufrufer genug Historie mitgibt (Verdrahtung in P7), die Übergangskette
  kennt nur ihre zwei alten Eltern, und das Abstandsmaß sieht weder Lage
  noch Größe der Formen.
- **Unverändert:** `study.ts`, `evolve.ts` und `provenance.ts` von Generator
  0.2.0, Titelgenerator, `ArtV1`, `artwork.ts`, `artwork-v3.ts`,
  `profile.ts`, Renderer 2, Konfiguration, `src/automation/plan.ts`, Worker,
  Workflows, Archivdateien, Archiv-Baseline, `fixtures/preview/phase-*.json`,
  Atelier, `package.json`, Lockfile.

Als Nächstes: P6 „Galerie und Detailansicht für Schema 3“ auf
ausdrücklichen Auftrag in einer neuen Sitzung, beginnend mit der Ergänzung
der Archiv-Baseline um die Werke ab 12.11.; unabhängig davon den Lauf für
**Werkdatum 14.11.2026** belegen. [Aktueller Startprompt](NEXT-START.md).

## Vorheriger Abschluss – 11.11.2026, EP-01 P4 „Generator 0.3.0, Teil B“ umgesetzt und veröffentlicht

Der Betreiber hat P4 am 11.11.2026 beauftragt. Sichtung vor Beginn (07:51
Berlin): lokal `8ef9dbb` (Doku-Commit zu P3, ungepusht), Remote-main `3f1b6a1`
mit dem Archivcommit des Tageslaufs. Auf Betreiberfreigabe Fetch und Rebase
des Doku-Commits auf `3f1b6a1` (jetzt `8fe6e6d`); kein Push.
**Die Probeketten sind gesichtet:** Der Betreiber hat sie am 11.11.2026
gesichtet; die Startwerte der Vererbung bleiben. Das ist keine Kunstabnahme
für Generator 0.3.0 (P7) und keine Geräteabnahme.
[Verfahren, Messung und Grenzen](extensions/EP01-evolution-3.md).

- **Tageslauf 11.11.:** Schedule-Lauf 42974147412 erfolgreich, gestartet
  07:41 Berlin, Archivcommit `3f1b6a1` um 07:43: Gen. 8 „Chschfieber im
  Morgen“, Eltern 09.11. und 10.11., `traceable`/6, Generator 0.2.0,
  Renderer 1, Lexikon 0.1.0; Titel wie im Lexikonbericht vorhergesagt. Das
  war der erste Schedule-Lauf mit dem Stand P0 bis P3. Start wieder gut sechs
  Stunden nach 01:17.
- **Archiv-Baseline:** um das Werk vom 11.11. ergänzt (`7c81407`); die sieben
  bestehenden Einträge und 14 Bilder sind unverändert.
- **Neu:** `evolve.ts`, `inherit.ts`, `parents.ts`, `provenance.ts` und
  `sha256.ts` unter `src/art/generator/v3/`;
  `src/art/generator/preview-chain-v3.ts`; `src/art/schema/chains-v3.ts`;
  `scripts/chain-fixtures.ts`; `fixtures/preview/ep01-chains.json` mit 24
  Kettenwerken; `src/app/EvolutionChains.tsx`; `tests/evolution-v3.test.ts`,
  `tests/browser/chains.spec.ts` und 14 neue Referenzbilder
  `generator-v3-chain-<Kette>-<Generation>.png`.
- **Geändert:** `artwork-v3.ts` hat das neue Pflichtfeld `evolution.recipe`
  (Betreiberentscheidung; Testfixture und ein Test dazu angepasst);
  `compose.ts` ist in wiederverwendbare Teile zerlegt, `kit.ts` und
  `checks.ts` haben je eine Ergänzung; `Atelier.tsx` zeigt den neuen
  Abschnitt, `shell.css` hat dafür eigene Klassen (`chainv3-*`);
  `package.json` ruft in `validate:data` zusätzlich
  `scripts/chain-fixtures.ts` auf.
- **Umfang:** vollständige Werke im Schema 3 als Ursprung oder Kind zweier
  Eltern; Vererbung je Ebene und Merkmalsgruppe; Belege nur an sichtbaren
  Formen, ohne Raster und Polster; `off` mit `constrained`, `always`;
  Mutationsstärke und Mutationssprünge; Eltern im Schema 2 nur im Speicher;
  Seed mit SHA-256 des vollständigen Snapshots; strenger Prüfer
  `validateEvolutionV3`. `novelty` ist bis P5 ein benannter Platzhalter.
- **Betreiberentscheidungen zu P4:** Bauplan freigegeben; kleines Feld
  `evolution.recipe` im Schema 3; zusätzliche Übergangskette aus vier Werken;
  Startwerte der Vererbung wie im Bericht, nach der Sichtung bestätigt.
- **Prüfungen lokal am 11.11.2026:** `npm run check` erfolgreich mit
  **334 Tests** (317 + 2 für die Baseline + 15); Datenprüfung mit acht
  Werken, Archiv-Baseline grün, 40 Ursprungs-Probewerke und 24 Kettenwerke
  deterministisch reproduziert. `CI=true npm run test:browser` gegen den
  frischen Build: **138 bestanden** (118 + 2 für die Baseline + 18), sechs
  bestehende Skips, kein Wiederholungsversuch; alle bisherigen Referenzen
  unverändert. Messung über je 5 000 Kinder pro Modus im Standardprofil: kein
  Fehlschlag, höchstens der siebte Versuch nötig. Nach den Nachträgen in
  Plan, HANDOFF und NEXT-START wurde nur `npm run check` wiederholt.
- **Veröffentlicht am 11.11.2026, 18:07 Berlin** (Betreiberfreigabe; Remote
  stand unverändert auf `3f1b6a1`, kein Rebase nötig): `8fe6e6d` (Doku zu
  P3), `7c81407` (Baseline), `3358cd7` (Rezept im Schema 3), `a78aed6`
  (Evolution und Belege), `00a25c6` (Probeketten im Atelier) und `bebaca5`
  (Doku zu P4). Beide Push-Läufe erfolgreich: CI 43065133460 mit
  `npm run check` (334 Tests), `npm run worker:test-runtime` und
  `npm run test:browser` (138 bestanden, sechs Skips) sowie Pages 43065133417. Damit sind die 14 neuen Kettenbilder auch auf dem
  Linux-Runner bestätigt. Der Nachtrag dieser Veröffentlichung in HANDOFF,
  NEXT-START, Plan und Bericht ist ein eigener Doku-Commit danach.
- **Lehre:** Ein erster Entwurf holte für den zweiten Elternteil fast immer
  eine neue Belegform dazu (46 % der Beiträge). Erst die Messung zeigte das;
  jetzt tragen zuerst vorhandene Formen den Beitrag (neue Form rund 7 %).
  Außerdem: Neue Kachelraster im Atelier verlängern den Tastaturweg; die
  Ketten sind deshalb je ein Tab-Halt mit Pfeiltasten.
- **Nicht geprüft:** Firefox, Safari und echte Geräte; Renderlast auf einem
  Mobilgerät (P7); Live-Website nicht aufgerufen; `npm run worker:test-runtime`
  lokal nicht ausgeführt (Worker unberührt; in der CI gelaufen).
- **Grenzen:** siehe Bericht; insbesondere Versatzbelege, gemeinsame Farben
  beider Eltern, entfernte Effekte unter `off`, Determinismus nur unter
  Node 24. Die Ketten-Fixture ist bis P7 nicht eingefroren.
- **Unverändert:** `study.ts`, `evolve.ts` (0.2.0), `provenance.ts` (0.2.0),
  Titelgenerator, `ArtRenderer.tsx`, `ArtV1`, `artwork.ts`, Renderer 2,
  Konfiguration, Worker, Workflows, Archivdateien,
  `fixtures/preview/phase-*.json`, `ep01-origins.json`, Musterbogen,
  bestehende Browserreferenzen, Lockfile.

Als Nächstes: P5 „Vielfalt und
Extremprofile“ auf ausdrücklichen Auftrag in einer neuen Sitzung; unabhängig
davon den Lauf für **Werkdatum 14.11.2026** belegen, sobald er stattgefunden
hat. [Aktueller Startprompt](NEXT-START.md).

## Vorheriger Abschluss – 11.11.2026, EP-01 P3 „Generator 0.3.0, Teil A“ umgesetzt und veröffentlicht

Der Betreiber hat P3 am 10.11.2026 beauftragt. Sichtung vor Beginn (23:25
Berlin) und bei Abschluss (23:56 Berlin, API): HEAD/main und Remote-main
`388afd6`, sieben Werke, nichts fällig, kein neuer Lauf. `388afd6` ist der
Doku-Commit nach P2 (CI 42912901856, Pages 42912901879 erfolgreich).
**Sichtung 2 ist erfolgt:** Der Betreiber hat die 40 Probewerke am 10.11.2026
gesichtet und mit „sehr gut“ ohne Änderungswünsche bestätigt. Das ist keine
Kunstabnahme für Generator 0.3.0 (P7) und keine Geräteabnahme.
[Verfahren, Gamut-Behandlung, Messung und Grenzen](extensions/EP01-generator-3.md).

- **Neu:** `src/art/generator/v3/` (`index.ts`, `compose.ts`, `families.ts`,
  `kit.ts`, `palette.ts`, `fills.ts`, `checks.ts`), frei von React, Browser
  und Uhrzeit; `src/art/schema/preview-v3.ts`; `scripts/origin-fixtures.ts`;
  `fixtures/preview/ep01-origins.json` mit 40 Probewerken;
  `src/app/OriginStudies.tsx`; `tests/generator-v3.test.ts`,
  `tests/generator-v3-palette.test.ts`, `tests/browser/origins.spec.ts` und
  zwölf neue Referenzbilder `generator-v3-<id>.png` (sechs Werke, je eine
  Familie, bei 320 px und Desktop).
- **Geändert:** `Atelier.tsx` zeigt den neuen Abschnitt unten im Testatelier;
  `shell.css` hat dafür eigene Klassen (`origin-*`), damit die Tests des
  bisherigen Ateliers unberührt bleiben; `package.json` ruft in
  `validate:data` zusätzlich `scripts/origin-fixtures.ts` auf.
- **Umfang:** nur unabhängige Ursprungswerke im Schema 3. OKLCH-Paletten mit
  vier Strategien und Hex-Ausgabe, Füllungsgen, sechs Familien, Linienbündel
  und Schraffuren, bis zu drei Ebenen, Symmetrie, Dichte, Häufigkeitsstufen
  15 / 40 / 70 %, Einstellungssnapshot im Probewerk, Sichtbarkeitsanker und
  Lastgrenzen als harte Prüfungen mit bis zu 16 deterministischen Versuchen.
- **Betreiberentscheidungen zu P3:** schlankes Vorschauformat statt
  vollständiger Werke (die entstehen in P4); 40 fortlaufende Seeds ohne
  Auswahl; Referenzbilder nur für sechs Werke; ein zusätzlicher Prüfaufruf in
  `package.json`.
- **Prüfungen lokal am 10.11.2026:** `npm run check` erfolgreich mit
  **317 Tests** (292 + 25); Datenprüfung mit sieben Werken, Archiv-Baseline
  grün, 40 Probewerke deterministisch reproduziert.
  `CI=true npm run test:browser` gegen den frischen Build: **118 bestanden**
  (102 + 16), sechs bestehende Skips, kein Wiederholungsversuch; alle
  bisherigen Referenzen unverändert. Messung über 20 000 Seeds im
  Standardprofil: kein Fehlschlag, 92,9 % im ersten Versuch, höchstens der
  siebte Versuch nötig. Nach den Nachträgen in Plan, HANDOFF und NEXT-START
  wurde nur `npm run check` wiederholt.
- **Veröffentlicht am 11.11.2026, 00:10 Berlin: f4e292b77c00c9e21c4635ac42b9406abc4e3d94**,
  in drei regulären Fast-forward-Pushes auf Betreiberfreigabe (Remote jeweils
  vorher per API unverändert bestätigt, kein Fetch nötig). Sechs Commits:
  `28092ab` (Paletten und Füllungen), `2d98046` (Generator), `a45da38`
  (Probewerke im Atelier, Tests, zwölf Bilder), `6ab3f45` (Berichte),
  `fbac451` und `f4e292b` (Korrekturen, siehe unten).
  [CI 42921134780](https://github.com/bummber/evolvera/actions/runs/42921134780)
  und [Pages 42921134852](https://github.com/bummber/evolvera/actions/runs/42921134852)
  (Build und Deploy) erfolgreich: je **118 Browserfälle bestanden/sechs
  bestehende Skips**, 40 Probewerke reproduziert. Damit bestehen die auf macOS
  erzeugten zwölf Bilder auch auf dem Linux-Runner. Beim Push kein neues Werk
  und kein Archivcommit; Remote-main danach `f4e292b`.
- **Zwei Fehlversuche davor, main war von 23:59 bis 00:17 Berlin rot:**
  Push 1 (`6ab3f45`, 23:59): CI 42919429281 und Pages 42919429410 im Build
  gescheitert, Deploy übersprungen. Ein Massentest des Generators (1500 Seeds)
  brauchte auf dem Runner 7 s und überschritt das Standardlimit von 5 s;
  behoben in `fbac451` (Zeitlimit 120 s für diese Testgruppe). Push 2
  (`fbac451`, 00:05): CI 42920330470 und Pages 42920330440 erneut im Build
  gescheitert. `tests/routing.test.tsx` fand beim Direktlink `#/atelier` die
  Überschrift nicht rechtzeitig, weil das Atelier beim Laden die 40 Probewerke
  mitprüfte; behoben in `f4e292b`: Der Abschnitt wird nachgeladen
  (`OriginStudies` als eigener Chunk, Atelier-Paket 101 kB statt 411 kB). In
  beiden Fehlversuchen wurde nichts veröffentlicht und nichts archiviert.
  Lehre: Lokale Laufzeiten sagen wenig über den Runner; neue Massentests
  brauchen ein eigenes Zeitlimit, große Fixtures einen eigenen Chunk.
- **Nicht geprüft:** Firefox, Safari und echte Geräte; Renderlast der
  erzeugten Werke auf einem Mobilgerät (P7); Live-Website nicht aufgerufen. Der erste Schedule-Lauf
  seit P0 (Werkdatum 11.11.) stand bei Abschluss noch aus.
- **Grenzen:** Determinismus ist nur unter Node 24 geprüft; Zahlen sind auf
  sechs Nachkommastellen gerundet, Winkelfunktionen sind zwischen Engines
  nicht garantiert bitgleich. Bei rund jedem fünften Werk kommt für den Anker
  eine eigene Form dazu. Die Fixture ist bis P7 nicht eingefroren.
- **Unverändert:** `study.ts`, `evolve.ts`, `provenance.ts`, Titelgenerator,
  `ArtRenderer.tsx`, `ArtV1`, `artwork.ts`, `artwork-v3.ts`, Renderer 2,
  Konfiguration, Worker, Workflows, Archivdateien,
  `fixtures/preview/phase-*.json`, Musterbogen, bestehende Browserreferenzen,
  Lockfile. Archiv-Baseline nicht erweitert (noch kein Werk nach dem 10.11.).

Als Nächstes: P4 „Generator 0.3.0, Teil B“ auf
ausdrücklichen Auftrag in einer neuen Sitzung; unabhängig davon den Lauf für
**Werkdatum 14.11.2026** belegen, sobald er stattgefunden hat.
[Aktueller Startprompt](NEXT-START.md).

## Vorheriger Abschluss – 10.11.2026, EP-01 P2 „Renderer 2 und Musterbogen“ umgesetzt und veröffentlicht

Der Betreiber hat P2 am 10.11.2026 beauftragt. Stand vor Beginn (21:31 Berlin)
und bei Abschluss (22:51 Berlin, API): HEAD/main und Remote-main `2a24d64`,
sieben Werke, kein neuer Lauf. P2 ist umgesetzt und veröffentlicht (siehe unten).
**Sichtung 1 ist erfolgt:** Der Betreiber hat den Formen- und
Oberflächenkatalog am 10.11.2026 gesichtet und mit „Das Ergebnis ist gut“ ohne
Änderungswünsche bestätigt. Das ist keine Kunstabnahme für Generator 0.3.0
(P7) und keine Geräteabnahme.
[Technik, Browserunterstützung, Messung und Grenzen](extensions/EP01-renderer-2.md).

- **Neu:** `ArtRendererV2.tsx`, `ArtV2.module.css`, `v2/geometry.ts`,
  `v2/paint.ts` und `motion.ts` unter `src/art/renderer/`;
  `src/art/schema/catalog.ts`; Musterbogen `fixtures/preview/ep01-catalog.json`
  mit sieben Bögen; `tests/renderer-v2.test.tsx`,
  `tests/browser/catalog.spec.ts` und 14 neue Referenzbilder
  `renderer-v2-<Bogen>.png` (320 px und Desktop).
- **Geändert:** `ArtDispatch.tsx` gibt Version 2 an Renderer 2; `ArtStage.tsx`
  benutzt den Dispatch und kann seinem Abspielschalter einen Namen geben, weil
  das Atelier jetzt mehrere Bühnen zeigt; `Atelier.tsx` und `shell.css` zeigen
  den Musterbogen unten im Testatelier; `artwork-v3.ts` prüft Lastgrenzen,
  Musterwinkel und Maskenrichtung; ein Dispatch-Test in
  `tests/artwork-v3.test.tsx` angepasst.
- **Technik:** Alle Umrisse sind berechnete `clip-path: polygon()` oder
  `border-radius`, Füllungen und Muster sind CSS-Verläufe, ein DOM-Knoten je
  Element, kein `<img>`, `<svg>`, `<canvas>`, kein `url(...)` (A-34 durch Tests
  belegt). `clip-path: path()` wird nicht benutzt.
- **Prüfungen lokal am 10.11.2026:** `npm run check` erfolgreich mit
  **292 Tests** (265 + 27), Datenprüfung mit sieben Werken, Archiv-Baseline
  grün. `CI=true npm run test:browser` gegen den frischen Build:
  **102 bestanden** (86 + 16), sechs bestehende Skips; alle bisherigen
  Referenzen unverändert. `npm run worker:test-runtime` erfolgreich. Nach den
  Nachträgen in HANDOFF und NEXT-START wurde nur `npm run check` wiederholt.
- **Browser:** Chromium und WebKit (Playwright) zeigen alle Bögen ohne
  Seitenfehler und im Sichtvergleich übereinstimmend. **Firefox nicht
  geprüft** (startet in der Sandbox der Sitzung nicht), echte Geräte nicht
  geprüft. Unterstützung laut MDN Browser Compat Data im Technikbericht.
- **Lastgrenzen:** Startwerte des Plans als harte Schemaprüfung. Messung in
  Chromium ohne Bildschirm mit CPU-Drosselung bis Faktor 6 ohne Auffälligkeit;
  sie misst nur den Hauptthread und ersetzt keine Messung auf einem
  Mobilgerät (P7).
- **Veröffentlicht am 10.11.2026, 23:00 Berlin: e4567f2a662988741d5898493882093e60e0502a**,
  regulärer Fast-forward-Push von `2a24d64` (Remote vorher per API unverändert
  bestätigt, kein Fetch nötig). Drei Commits: `34355fb` (Renderer 2),
  `9f2a0fa` (Musterbogen im Atelier, Tests, 14 Bilder), `e4567f2` (Berichte).
  [CI 42910501876](https://github.com/bummber/evolvera/actions/runs/42910501876)
  und [Pages 42910501402](https://github.com/bummber/evolvera/actions/runs/42910501402)
  (Build und Deploy) erfolgreich: je **292 Tests** und **102 Browserfälle
  bestanden/sechs bestehende Skips**, ohne Wiederholungsversuch. Damit bestehen
  die auf macOS erzeugten Musterbogen-Bilder auch auf dem Linux-Runner. Beim
  Push kein neues Werk und kein Archivcommit; Remote-main danach `e4567f2`.
  Der Musterbogen ist seitdem auch im veröffentlichten Testatelier sichtbar.
- **Nicht geprüft:** Live-Website nicht aufgerufen. Der erste Schedule-Lauf
  seit P0 (Werkdatum 11.11.) steht aus.
- **Unverändert:** Generator, Titelgenerator, `ArtRenderer.tsx`, `ArtV1`,
  `artwork.ts`, Konfiguration, Worker, Workflows, Archivdateien,
  `fixtures/preview/phase-*.json`, bestehende Browserreferenzen, Lockfile.
  Archiv-Baseline nicht erweitert (noch kein Werk nach dem 10.11.).

Als Nächstes: P3 „Generator 0.3.0, Teil A“ auf ausdrücklichen Auftrag in einer
neuen Sitzung; unabhängig davon den Lauf für **Werkdatum 14.11.2026** belegen,
sobald er stattgefunden hat. [Aktueller Startprompt](NEXT-START.md).

## Vorheriger Abschluss – 10.11.2026, EP-01 P1 „Verträge“ umgesetzt und veröffentlicht

Der Betreiber hat am 10.11.2026 den Lexikon-Beleg als Voraussetzung aufgehoben
und P1 beauftragt. Stand vor Beginn: HEAD/main und Remote-main `48f55fc`
(API, 21:12 Berlin), danach lokal `dafd124` (Aufhebung der Voraussetzung in
Plan, HANDOFF und NEXT-START; noch nicht gepusht). P1 ist rein ergänzend: Die
laufende Serie benutzt keinen der neuen Verträge.

- **Betreiberentscheidungen zu P1:** Schlüssel und Standardprofil aus
  `PRD_1_2.md` Abschnitt 8.4 (das im Plan genannte Varianz-Dokument liegt nicht
  im Projekt); Regelversion 1 nur mit den zwei Pflichtregeln; neuer Leser nur
  ergänzen, bestehende Stellen nicht umstellen.
- **Neu:** `src/art/schema/profile.ts` (Profil, Standardprofil, Regelmodul),
  `configV2Schema` und `readGenerationConfig` in `src/art/schema/config.ts`,
  `src/art/schema/artwork-v3.ts` (DNA und Werk im Schema 3, Belegpfade,
  `constrained`, `validateArtworkV3`, `anyArtworkSchema`),
  `src/art/renderer/ArtDispatch.tsx`. Tests: `tests/config-v2.test.ts`,
  `tests/artwork-v3.test.tsx`, Fixture `tests/fixtures/artworks-v3.ts`.
- **Einzige geänderte Bestandsdatei im Code:** `src/art/schema/config.ts`,
  nur Ergänzungen am Dateiende und ein Import; `configSchema` (Schema 1) ist
  unverändert. Der Worker bündelt diese Datei mit (Dry-run 805,92 KiB statt
  801,32 KiB), benutzt die Ergänzungen aber nicht.
- **Abweichungen vom Planwortlaut**, im Plan unter P1 festgehalten: Schema 3
  in eigener Datei statt in `artwork.ts`; `artworkSchema` bleibt die Union aus
  1 und 2, Schema 3 kommt über `anyArtworkSchema` dazu; Dispatch und Leser sind
  noch nirgends eingebaut. Vorläufig bis P2/P4/P5: Wertebereiche des
  Vokabulars, Feld `novelty`, fehlendes Evolutionsrezept, Lastgrenzen über 120
  Elemente hinaus.
- **Prüfungen lokal am 10.11.2026:** `npm run check` erfolgreich mit
  **265 Tests** (207 + 58); alle sieben Archivwerke und die 40 Testwerke
  validieren unverändert, Archiv-Baseline grün. `CI=true npm run test:browser`
  gegen den frischen Build: **86 bestanden**, sechs bestehende Skips.
  `npm run worker:test-runtime` erfolgreich. Nach den Nachträgen in Plan,
  HANDOFF und NEXT-START wurde nur `npm run check` wiederholt.
- **Veröffentlicht am 10.11.2026, 21:24 Berlin: 2a24d646856b49af64b3be141f6b227c2e2f1cb6**,
  regulärer Fast-forward-Push von `48f55fc` (Remote vorher per API unverändert
  bestätigt, kein Fetch nötig). Vier Commits: `dafd124` (Voraussetzung
  aufgehoben), `16f9a3f` (Profil und Konfigurationsschema 2), `019d2ce`
  (Werkschema 3 und Dispatch), `2a24d64` (Plan, HANDOFF, NEXT-START).
  [CI 42894962254](https://github.com/bummber/evolvera/actions/runs/42894962254)
  und [Pages 42894962290](https://github.com/bummber/evolvera/actions/runs/42894962290)
  (Build und Deploy) erfolgreich: je **265 Tests** und **86 Browserfälle
  bestanden/sechs bestehende Skips**, Datenprüfung mit sieben Werken. Beim
  Push kein neues Werk und kein Archivcommit; Remote-main danach `2a24d64`.
- **Nicht geprüft:** Live-Website und echter Worker (kein Worker-Upload; der
  veröffentlichte Worker ist unverändert). Der erste Schedule-Lauf mit der
  Archiv-Baseline und dem P1-Stand (Werkdatum 11.11.) steht noch aus.
- **Unverändert:** Generator, Titelgenerator, `ArtRenderer.tsx`, `ArtV1`,
  `artwork.ts`, Konfigurationsdateien, Worker-Code, Workflows, Archivdateien,
  `fixtures/preview`, Browserreferenzen, Lockfile. Die Archiv-Baseline wurde
  nicht erweitert, weil es noch kein Werk nach dem 10.11. gibt.

Als Nächstes: P2 „Renderer 2 und Musterbogen“ nur auf ausdrücklichen Auftrag;
unabhängig davon den Lauf für **Werkdatum 14.11.2026** belegen, sobald er
stattgefunden hat. [Aktueller Startprompt](NEXT-START.md).

## Vorheriger Abschluss – 10.11.2026, EP-01 beauftragt, P0 umgesetzt und veröffentlicht

Lesende Sichtung am 10.11.2026 um 18:35 Berlin: HEAD/main und Remote-main
(GitHub-API, ohne Fetch) beide `a258422`, sieben Werke 04.–10.11., `traceable`/6,
nichts fällig, letzte acht Läufe (Push, CI und Pages) erfolgreich. Der Betreiber
hat EP-01 und daraus ausschließlich das Arbeitspaket P0 beauftragt.
[Umsetzungsplan](extensions/EP01-umsetzungsplan.md), Betreiberentscheidungen in
Abschnitt 7.

- **Regeln angepasst:** `AGENTS.md` führt EP-01 als beauftragt, nennt die
  Fachquelle (PRD v1.1 mit EP-01 und Umsetzungsplan; `PRD_1_2.md` Hintergrund,
  unversioniert), die paketweise Arbeit mit Sichtung und die Archiv-Baseline.
  Im Plan steht jetzt, dass der Lexikon-Beleg zum 14.11. Voraussetzung für P1
  ist, nicht für P0.
- **Archiv-Baseline (A-36), eingefroren bis 10.11.2026:**
  `tests/fixtures/archive-baseline/manifest.json` hält SHA-256, Generation und
  Titel der sieben Werkdateien; `markup/<Datum>.txt` die serialisierte Ausgabe
  von Renderer 1 je Werk. `tests/archive-baseline.test.tsx` prüft Bytes,
  Renderer-Ausgabe, den Index und unerwartete Dateien (17 Tests).
  `tests/browser/archive-baseline.spec.ts` vergleicht je Werk ein Bild bei
  320 px und Desktop: 14 neue Bilder `archive-<Datum>.png`; die sechs
  bestehenden Referenzen `renderer-v1-*` sind unverändert.
- **Verträglichkeit mit dem Tageslauf:** Zusätzliche Werkdateien mit späterem
  Datum werden geduldet. `index.json` wird nicht per Hash geprüft, weil sie sich
  täglich ändert, sondern darauf, dass die eingefrorenen Einträge unverändert
  enthalten sind. Die CSS-Modul-Suffixe des Testlaufs hängen vom Pfad des
  Checkouts ab und werden deshalb aus dem Vergleich herausgenommen. In einer
  isolierten Kopie geprüft: ein zusätzliches Werk 11.11. samt Indexzeile
  besteht; ein geändertes Byte, eine fremde ältere Datei und ein geänderter
  Indextitel schlagen jeweils gezielt fehl.
- **Grenze der Baseline:** Werke ab dem 11.11. sind erst geschützt, wenn die
  Baseline bewusst ergänzt wird (Befehl im Kopf der Testdatei). Das ist als
  erster Schritt von P1 vorgesehen.
- **Prüfungen lokal am 10.11.2026:** `npm run check` erfolgreich mit
  **207 Tests** (190 + 17), Datenprüfung mit sieben Werken, Build und
  Worker-Dry-run. `CI=true npm run test:browser` gegen den frischen Build:
  **86 bestanden** (72 + 14), sechs bestehende Skips. Nach den abschließenden
  Nachträgen in HANDOFF und NEXT-START wurde `npm run check` wiederholt, die
  Browsersuite nicht.
- **Veröffentlicht am 10.11.2026, 20:56 Berlin: 834845273023efea10099600ef69cc6f4c6161f8**,
  regulärer Fast-forward-Push von `a258422` (Remote vorher per API unverändert
  bestätigt, kein Fetch nötig). Vier Commits: `5949b0e` (future-series),
  `bb66924` (Umsetzungsplan), `b8095bd` (Archiv-Baseline), `8348452` (Regeln,
  HANDOFF, NEXT-START).
  [CI 42890298475](https://github.com/bummber/evolvera/actions/runs/42890298475)
  und [Pages 42890298848](https://github.com/bummber/evolvera/actions/runs/42890298848)
  (Build und Deploy) erfolgreich: je **207 Tests** und **86 Browserfälle
  bestanden/sechs bestehende Skips**, darunter alle 14 neuen Bildvergleiche auf
  dem Linux-Runner ohne Wiederholungsversuch. Beim Push kein neues Werk und
  kein Archivcommit; Remote-main danach `8348452`.
- **Nicht geprüft:** Der erste Schedule-Lauf mit der Baseline (Werkdatum
  11.11.) steht noch aus; die Verträglichkeit mit einem neuen Tageswerk ist
  bisher nur lokal simuliert. `npm run worker:test-runtime` lokal nicht
  ausgeführt (keine Workeränderung). Live-Website nicht aufgerufen.
- **Unverändert:** Generator, Titelgenerator, Renderer, Schemata,
  Konfiguration, Worker, Workflows, Archivdateien, `fixtures/preview`,
  Lockfile. Kein Fetch, Pull, Workflowstart oder Deployment.
- `docs/future-series.md` enthält den vorgemerkten Wunsch Favoriten,
  Löschschalter und Serienneustart vom 10.11.; er ist kein Teil von EP-01.

Nachtrag 10.11.2026: Der Betreiber hat den Lexikon-Beleg zum 14.11. als
Voraussetzung für P1 aufgehoben. Der Beleg bleibt ein eigener Schritt, sobald
der Lauf stattgefunden hat; Arbeitspakete dürfen auf Auftrag schon vorher
beginnen und veröffentlicht werden. Folge: Weicht der Titel am 14.11. ab, ist
zuvor veröffentlichter Code, den der Tageslauf benutzt, als mögliche Ursache
mitzuprüfen. Doku-Push `48f55fc` (CI 42891194079, Pages 42891193825) erfolgreich.

Als Nächstes: P1 „Verträge“ auf ausdrücklichen Auftrag; unabhängig davon den
Lauf für **Werkdatum 14.11.2026** belegen. [Aktueller Startprompt](NEXT-START.md).
P1 bis P9 sind nicht begonnen.

## Vorheriger Abschluss – 10.11.2026, sieben Werke und Titel-Lexikon 0.2.0 veröffentlicht

Lesende Sichtung am 10.11.2026 um 17:11 Berlin, danach auf Betreiberauftrag
Fetch, Rebase zweier lokaler Commits auf den Remote-Archivstand, Umsetzung der
Titelregel und regulärer Push. Kein Force-Push, kein manueller Workflowstart,
kein Gate-/Moduswechsel, kein Worker-Upload.

- **Archiv: sieben Werke, lückenlos 04.11.–10.11.2026.** Die fünf neuen
  Werke stammen aus Schedule-Läufen und liegen in den Archivcommits fc37f32
  (06.11., Gen. 3 „Chrauschen“), ad1fc8d (07.11., Gen. 4 „Chrchschweben im
  Stillstand“), 4d3c975 (08.11., Gen. 5 „Chrfieber“), f834f58 (09.11., Gen. 6
  „Chschweif / Eisweben“) und fbc5fd4 (10.11., Gen. 7 „Chwende im Ungefähren“).
  Alle `traceable`, Revision 6, Familie mosaic. Startdatum 04.11., Generierung
  und Serienfreigabe unverändert true.
- **Der Zeitplan 01:17 startet nicht pünktlich.** Täglich drei erfolgreiche
  Schedule-Läufe, der erste archiviert. Archivcommits um 07:58 (06.11.), 07:11,
  07:17, 07:49 und 08:29 Berlin (10.11.), also sechs bis sieben Stunden nach
  dem geplanten Termin. `isCatchUp` ist bei 06.11. und 10.11. `false`, weil der
  Lauf im selben Berliner Tageszyklus startet. GitHub Actions bleibt best effort.
- **Erster Vererbungsnachweis erbracht.** Unabhängig vom Projektvalidator
  nachgerechnet: Bei allen fünf Werken sind die Eltern n−2 und n−1, alle
  Quellwerte stehen in der Eltern-DNA, alle Zielwerte in der Kind-DNA, die
  Operatoren gehen auf. Gen. 3 erbt je ein sichtbares Merkmal: Breite vom 04.11.
  (0,247285 → 0,25, Offset) und Farbe `#3c47b4` vom 05.11. (Kopie); die Basis
  ist eine Neuschöpfung mit 21 Formen. Belege je Werk (A/B): 1/1, 1/3, 3/3,
  4/2, 1/1. Nicht geprüft: Bytegleichheit zwischen Git, Pages-Artefakt und
  Livestand für die neuen Werke.
- **Titel-Lexikon 0.2.0 ab Werkdatum 14.11.2026.** Lexikon 0.1.0 vererbte
  Buchstabenreste und hielt alle Titel bei „Ch“ fest. Die neue Regel vererbt
  ganze Bausteine; 0.1.0 bleibt für frühere Werkdaten, Vorschauketten und die
  40 Testwerke unverändert. Kein Archivwerk, `config/release.json` oder PRD
  geändert. Der Betreiber hat die Titelvorschau mit „Titel passen“ abgenommen.
  [Maßgeblicher Bericht](title-lexicon-0.2.0.md).
- **Veröffentlicht: 4eae70074d6d42e461f8b578fbc31658f3c52bb9**, Fast-forward
  auf fbc5fd4, fünf Commits: Claude-Code-Einrichtung (`CLAUDE.md`, Formathook,
  Skill `/sichtung`), `PRD_1_2.md` in `.prettierignore`, Titelregel, Bericht und
  Abnahmenachtrag. Lokal vorher `npm run check` mit **190 Tests**, Browser
  **72 bestanden/sechs bestehende Skips** und workerd-/SQLite-Test erfolgreich.
  [CI 42854900251](https://github.com/bummber/evolvera/actions/runs/42854900251)
  und [Pages 42854899353](https://github.com/bummber/evolvera/actions/runs/42854899353)
  (Build und Deploy) erfolgreich. Beim Push kein neues Werk und kein
  Archivcommit. Die Live-Website wurde nicht aufgerufen;
  `npm run test:acceptance` nicht ausgeführt.
- Dieser Abschnitt und die Nachträge vom 05.11. wurden am 10.11.2026 auf
  Betreiberauftrag als reiner Docs-Push nachgereicht.
  `docs/PRD_v1.1_backup.md` wurde am 10.11.2026 versehentlich mit Commit
  2196c38 versioniert und veröffentlicht; der Betreiber hat entschieden, dass
  die Datei im Repository bleibt. `PRD_1_2.md` bleibt unversioniert und
  unverändert; ihre Rolle ist nicht geklärt.

Als Nächstes den Lauf für **Werkdatum 14.11.2026** belegen: erwartet ist
Gen. 11 „Azurschweben“ mit `lexiconVersion` 0.2.0 und Elternbaustein „schweben“
vom 12.11. Davor sind für 11.–13.11. noch drei Titel mit 0.1.0 vorhergesagt
(„Chschfieber im Morgen“, „Chwenchschstille / Traumschweben“, „Chwkante im
Zwischenraum“). Weicht ein Titel ab, zuerst Ursache klären, nichts neu erzeugen.
README und `docs/architecture.md` wurden am 10.11.2026 auf den Betriebsstand
gebracht; ältere Phasenabschnitte der Architektur bleiben als historisch stehen.

Nachtrag 10.11.2026, auf Betreiberauftrag gepusht: `config/release.json` weist
die Titelabnahme als `titleReview` aus, und der Tagesplaner verlangt sie für
Lexikon 0.2.0 ([Bericht](title-lexicon-0.2.0.md)).

Der Betreiber hat am 10.11.2026 angekündigt, dass zu einem noch offenen
Zeitpunkt alle bestehenden Werke gelöscht werden sollen, weil das Projekt
umgebaut wird. Dafür liegt noch kein Auftrag vor; bis dahin gelten die
Erhaltungsregeln aus `AGENTS.md` unverändert.

## Vorheriger Abschluss – 05.11.2026, Zeitumstellung veröffentlicht

Der Betreiber hat die konkrete Veröffentlichung mit **„Freigegeben“** genehmigt.
Den geprüften Remote-Archivcommit **d50f685** ausschließlich per Fetch/Fast-forward
übernommen; beide Ursprungswerke und alle vorhandenen Arbeitsdateien erhalten.
Danach exakt die 20 freigegebenen Dateien in **c85811308896ffada595aea4c10605c3a0e6be6b**
committed und regulär gepusht. Direkter Elterncommit d50f685, vollständiger
173-Dateien-Commitbaum bytegleich zum isoliert geprüften Kandidaten.
Kein Force-Push, zusätzlicher manueller Workflow, Gate-/Moduswechsel oder Worker-Upload.

- **Ab Werkdatum 06.11.2026: 01:17 Europe/Berlin**, Nachholversuche 01:47/02:23.
  Die beiden bisherigen Werke behalten ihre 04:00-Termine und Originalbytes.
  Startdatum 04.11., traceable/6, Generierung/Serienfreigabe und beide
  Repositoryschalter weiterhin true. Genau zwei offizielle Werke; beim Push
  keine neue Generation und kein weiterer Archivcommit.
- [CI 42010783208](https://github.com/bummber/evolvera/actions/runs/42010783208)
  und [Pages 42010782945](https://github.com/bummber/evolvera/actions/runs/42010782945)
  erfolgreich. Je **187 Tests**, **72 Browserfälle/sechs bestehende bewusste Skips**,
  workerd-/SQLite-Test und deaktivierter Worker-Dry-run erfolgreich.
  Gebaut und veröffentlicht wurde tatsächlich c858113.
- Pages-Artefakt **13406488686**, ZIP-SHA-256
  `7ebd24d85c550015174906ff5a904f5902087823e985016a0d60e405fbea0be2`.
  Alle **24 öffentlichen Dateien** bytegleich zum Artefakt und geprüften lokalen
  Build; beide Werkdateien und Index gleichzeitig bytegleich zum Git-Stand.
  Deployment **7571197263**, erfolgreich um **11:31:44 Berlin**.
- Anonyme Liveprüfung **zehn Kombinationen bei 320/1440 Pixeln**: Heute, Galerie,
  beide Werkdetails und Herkunft passen zum Zwei-Werke-Archiv. Rhythmusangabe
  01:17 im DOM; historische Werktermine weiterhin 04:00. Keine Überläufe,
  Seitenfehler, Bild-/SVG-/Canvas-Kunst, fremden Abrufe oder Schreibrequests.
- HEAD/main und gespeichertes origin/main nach Push auf c858113. Ursprüngliches
  zusätzliches PRD-Backup unverändert/unversioniert, nicht in den 20 Dateien.
  Die fünf früher uncommittierten Ergebnisdokumente sind jetzt mitgesichert.
  Vier neue Abschlussnachträge (dieser Bericht, HANDOFF, NEXT-START, Runbook)
  bleiben anschließend lokal uncommittiert; kein weiterer Ergebniscommit/Push.

Der erste Lauf mit dem neuen Zeitplan ist erst **06.11.2026 ab 01:17 Berlin**
fällig: Generation 3 mit den beiden Ursprüngen als Eltern. Die Veröffentlichung
belegt noch keinen pünktlichen Start oder Zuverlässigkeitsgewinn dieses Fensters.
Der frühere Schedule-Lauf 42007979961 um 11:06 Berlin belegt nur den stark
verspäteten alten Zeitplan. Vor einem nächsten Arbeitspaket zuerst gemeinsam
frisch lesend sichten; keine pauschale Wiederholung alter Kunst-/Login-/Cookieabnahmen,
neue Designrunde, Phase 5 oder EP-01. Worker, Secrets und Sitzungen erhalten.

## Historische Vorbereitung dieser Veröffentlichung

## Aktuell – 05.11.2026, Zeitumstellung lokal vorbereitet

Auf Betreiberauftrag Tageswechsel ab Werkdatum **06.11.2026 auf 01:17 Berlin**
umgestellt; Nachholtermine 01:47/02:23. [Maßgeblicher Bericht](schedule-change.md).
Isoliert geprüft: Gesamtcheck **187 Tests**, Build und Worker-Dry-run erfolgreich;
Browser **72 bestanden/sechs bestehende Skips**, Kunstreferenzen unverändert.
Originalwerke bytegleich; keine neue reale Generation durch lokale Prüfungen.
Noch nicht veröffentlicht: kein neuer Commit, Fetch/Merge/Pull, Push oder
Deployment der Zeitumstellung. Lokaler HEAD und gespeichertes origin/main 7e19cdf;
tatsächliches Remote zuletzt d50f685 mit zwei echten Ursprungswerken.
Manuelle Nachholung 42006857612 und später Schedule 42007979961 erfolgreich;
Schedule erst um 11:06 Berlin angelegt. Keine pünktliche Automatik behaupten.
Beide Originalwerke, Startdatum, traceable/6 und aktive Gates erhalten.

Zuerst Bericht/Prüfstand lesen und Bestand frisch lesend sichten. Ein nächster
Veröffentlichungsschritt muss den neueren Remote-Archivstand erhalten und ist
konkret freizugeben. Keine alte lokale Archivversion pushen. Die nachfolgenden
Übergaben/Prüfprompts bleiben historische Nachweise, keine neuen Aufträge.
PRD-Backup unverändert als ursprünglichen PRD-Stand erhalten; das aktuelle PRD
enthält nun die gezielte Zeitergänzung. Keine weitere Sicherung, Modusrunde,
Designrunde, Worker-/Secret-/Sitzungsänderung, Phase 5 oder EP-01.

Stand: 04.11.2026. Aktueller Betreiberauftrag hat Vorrang. Die öffentliche
**Galerie und offizielle Serie mit abgenommenem Werkbuch-Design sind veröffentlicht und geprüft**.
Der Betreiberworker ist seit
03.11.2026 separat veröffentlicht und aktiviert; der Betreiber hat den erfolgreichen
GitHub-Login, Abmelden/Neuanmelden und inzwischen die Modusrunde bis traceable/5
bestätigt. Einzelne Nachweise und Grenzen stehen im neuesten Block unten.
Cloudflare-Konto und lesende Codex-MCP-Verbindung
sind inzwischen vorhanden und geprüft. Offizieller Serienstart am 04.11.2026; siehe neuesten Block.
Die GitHub App wurde am 03.11. separat freigegeben, registriert und ausschließlich
auf `bummber/evolvera` installiert; die lokale Secret-Ablage ist inzwischen bestätigt,
der Worker ist inzwischen samt beiden Secrets und SQLite-Sitzungsspeicher eingerichtet.
Auf anschließenden Fortsetzungsauftrag sind Datenschutzhinweise und unabhängige
Pages-/Worker-Aktivierungsgates lokal umgesetzt. Die Textdurchsicht für die gewählte
Worker-Adresse wurde anschließend ausdrücklich bestätigt; lokale Anbieterprüfung
inzwischen abgeschlossen. Lokale Integration und aktueller Auftragsumfang siehe unten.

## Aktuelle Chat-Übergabe – 04.11.2026, Status für den neuen Chat am 05.11. notiert

Auf Betreiberwunsch ausschließlich den aktuellen Abschluss und den Prüfauftrag für
morgen dokumentiert. Kopierbarer [Startprompt für den 05.11.](NEXT-START.md).
Lokaler lesender Abgleich bei dieser Übergabe (04.11.2026, 18:01:17 MEZ): HEAD/main und
gespeichertes origin/main weiter **`7e19cdf17eeac668ab884743e81400096c310358`**,
traceable/6, Startdatum 04.11.2026, Generierung/Serienfreigabe true, lokal genau ein
Werk „Irifalter“, Generation 1 ohne Eltern. Keine neue Remote-/Actions-/Liveprüfung
in diesem reinen Übergabeschritt. Letzter tatsächlicher Remote-/Gate-Endabgleich
bleibt **04.11.2026, 17:53:45 MEZ** aus dem nachfolgenden Startabschluss.

- Fünf uncommittierte Ergebnisdokumente samt zusätzlichem unversioniertem
  bytegleichem PRD-Backup erhalten. Jetzt nur HANDOFF und NEXT-START ergänzt;
  kein Commit, Fetch/Merge, Push, Workflowstart, Deployment oder Gatewechsel.
  Vier Sicherungsarchive erhalten; die fünf Ergebnisdateien sind darin noch nicht
  als anschließender Ergebnisstand gesichert. Kein neuer Sicherungsauftrag.
- Morgen **zuerst nur lesen**: tatsächlichen Remote getrennt vom lokalen Stand
  abgleichen; der geplante Tageslauf darf Remote-main weitergeschrieben haben.
  Ablauf mit event:schedule, Archivcommit, gebautem Stand und Pages nachweisen.
  Erwartet für 05.11. ab 04:00 Berlin: zweites unabhängiges Ursprungswerk ohne
  Eltern, unveränderte Originalbytes des ersten Werks, passender Index/Live-Stand.
  Vor 04:00 noch nicht fällig; Best-effort-/Nachholtermine einordnen, keine
  zusätzlichen Läufe oder Rücksetzungen zur Diagnose starten.
- Nächste offene Nachweise: erster zeitgesteuerter Betrieb am 05.11., erste
  tatsächliche Vererbung mit Generation 3 am 06.11.; später nur bei gesondertem
  Auftrag Wirkung eines Moduswechsels auf ein Folgewerk. Kein solcher Wechsel
  jetzt beauftragt. Die fünf Ergebnisdokumente separat sichern/versionieren wäre
  ein eigener nächster Schritt, keine stillschweigende Ausführung durch den Prompt.
- Erfolgreichen Start samt Wiederholung, Kunst-/Geräte-/Cookieprüfungen erhalten;
  keine pauschale Wiederholung. Keine neue Designrunde, Phase 5, EP-01, Worker-/
  Secret-/Sitzungsänderung oder Neubeauftragung eines Chat-Monitors.

Die bestehende ausdrückliche Serienfreigabe gilt; die alten Regeln „Startdatum offen,
Generierung aus“ sind Vorstartstände. Nicht ungefragt wiederherstellen. Ein neueres
Remote-Archiv niemals mit dem lokalen Archiv oder synthetischen Prüfdaten überschreiben.
Dokumentationscheck dieses Übergabeschritts im isolierten Klon des echten
Archivcommits erfolgreich: `npm run check`, **167 Tests**, Format/Lint/Typen,
Daten-/Fixtureprüfung, Build und deaktivierter Worker-Dry-Run. Alle **23 Builddateien
bytegleich** zum bereits veröffentlichten Startartefakt. Kein zusätzlicher lokaler
Browser-/Runtime-Lauf für reine Dokumentation. Alle übrigen Arbeitsdateien,
Konfigurationen, Archivbytes, lokaler HEAD und gespeichertes origin/main gegenüber
dem Schrittanfang unverändert, PRD-Backup weiter bytegleich. Abschließenden reinen
Prüfvermerk anschließend gezielt format-/diffgeprüft; keinen weiteren Gesamtcheck
nach diesem Vermerk behaupten. Belege temporär unter
`/private/tmp/evolvera-next-chat-20261105-5fnsy2u0`.

## Vorherige Chat-Übergabe – 04.11.2026, offizielle Serie gestartet und geprüft

Die vorgelegte vollständige Serienstart-Vorlage wurde mit **„Freigabe erteilt“**
ausdrücklich genehmigt und ausgeführt. [Dauerhafter Startbericht](series-start-preparation.md).

- Aktivierungscommit `4406b4f0b15d4932ab778f3968c7530cfa8d27e9` mit exakt 15 Dateien regulär veröffentlicht;
  neue verifizierte Sicherung `2026-11-04-pre-series-52e4342.tar.gz`,
  117215 Bytes, SHA-256 `09b95288605248132579b58b2c32fe871ec90fc5ba7e06967a9f1212c7c66a73`.
  Drei ältere Sicherungen und zusätzliches bytegleiches PRD-Backup erhalten.
- Echt jetzt **traceable/6**, Startdatum **2026-11-04**, Generierung **true**,
  `seriesAuthorized:true`, Pages **true**, Automatisierung **true**.
  Erster Archivcommit **`7e19cdf17eeac668ab884743e81400096c310358`**, genau zwei Archivdateien:
  **„Irifalter“**, Werkdatum 04.11.2026, Generation 1, keine Eltern, traceable/6,
  geplant 04:00 MEZ, erzeugt 17:41:11.767 MEZ, keine mehrtägige Nachholung.
- CI 41869682779 und Pages 41869682632 erfolgreich. Pages tatsächlich vom
  Archivcommit gebaut/veröffentlicht; je 167 Tests, 70 Browserfälle/sechs
  bestehende Skips und workerd/SQLite erfolgreich. Artefakt 13343412899,
  alle 23 öffentlichen Dateien bytegleich. Zwölf anonyme Livefälle bei 320/1440
  bestanden, keine Fremdabrufe/Schreibrequests/Cookies/Seitenfehler/Überläufe.
- Wiederholung 41870657793 mit deploy:false erfolgreich: kein neues Werk, kein
  Archivcommit, Head/Originalbytes unverändert, Deployment übersprungen. Gleiche
  Testzählungen, alle 23 Build- und öffentlichen Dateien bytegleich.
- Exakt geprüften Archivcommit lokal per Fetch/Fast-forward übernommen, keine
  unsichtbaren Fremdänderungen und kein weiterer Commit. **HEAD/main und origin/main
  synchron `7e19cdf17eeac668ab884743e81400096c310358`**. Nicht wieder auf leeres Archiv oder Revision 5 zurücksetzen.
- Genau fünf neue Ergebnisdokumente bleiben uncommittiert: series-start-preparation,
  HANDOFF, NEXT-START, pre-series-acceptance, Runbook. PRD-Backup zusätzlich
  unversioniert/bytegleich. Keine weitere Commit-/Pushfreigabe aus dem Abschluss.

Der nächste vorgesehene Tageslauf ist **05.11.2026 ab 04:00 Berlin**, zweiter
unabhängiger Ursprung. Künftigen Lauf nicht als bereits nachgewiesen behandeln;
Actions best effort. Keine neue Designrunde, Phase 5, EP-01, Worker-/Secret-/
Sitzungsänderung oder Modusrunde. Alte Abnahmen und bekannte Restgrenzen erhalten.
Keine Vollzertifizierung durch begrenzte Tests. Neue Ergebnisdokumente sind noch
nicht in der Sicherung vor Aktivierung enthalten. Abschließender Gesamtcheck aller
fünf Ergebnis-/Startdokumente im isolierten Klon des echten Archivcommits erfolgreich:
`npm run check`, 167 Tests, Format/Lint/Typen, Daten-/Fixtureprüfung, Build und
deaktivierter Worker-Dry-Run. Alle 23 Builddateien bytegleich zum veröffentlichten
Artefakt und Wiederholungsbuild. Keine zusätzliche lokale Browser-/Runtime-Suite
für diese Dokumente. Frischer lesender Endabgleich 17:53:45 MEZ: beide lokalen und
Remote-Head 7e19cdf, aktive Gates, traceable/6 und genau ein Werk unverändert;
alle vier Sicherungen per SHA-256 und PRD-Backup bytegleich bestätigt. Reinen
abschließenden Ergebnisnachtrag gezielt format-/diffgeprüft, kein weiterer
Gesamt-/Browser-/Runtime-Lauf danach behauptet.

## Vorherige Chat-Übergabe – 04.11.2026, Serienstart mit Datum heute vorbereitet

Auf „Mach weiter“ die nächste eigenständige Serienstart-Vorlage isoliert geprüft.
Der Betreiber wählte auf die konkrete Datumsrückfrage **„heute“ = 04.11.2026 Berlin**.
Das erlaubt noch keine Aktivierung oder Veröffentlichung. Maßgebliche neue Vorlage:
[series-start-preparation.md](series-start-preparation.md), genaue 15-Dateien-Auswahl,
Sicherungsvorschlag, Gateänderungen und Ausführungs-/Stoppplan.

Echtes HEAD/main weiter `52e4342`, traceable/5, Generierung false, Startdatum null,
Serienfreigabe false, Archiv leer. Kein echter Commit, Fetch/Merge, Push, Deployment,
Workflowstart, Variablenwechsel oder neuer Moduswechsel. Die fünf bisherigen
Ergebnisdokumente und das unversionierte bytegleiche PRD-Backup erhalten.

Im isolierten Klon ohne Remote aktive Revision 6/Datum 04.11./Serienfreigabe mit
synthetischem Erstwerk geprüft: Gesamtcheck 167 Tests, Browser 70 bestanden/sechs
bestehende Skips, zusätzliche anonyme Anzeigeprüfung je sechs Kombinationen bei
320/1440. Reiner Laufplan: heute genau ein unabhängiger Ursprung, Wiederholung ohne
Änderungen, zweiter unabhängiger Ursprung erst 05.11. ab 04:00, Originalbytes und
Snapshot erhalten. Synthetische Konfiguration/Werke niemals ins echte Archiv kopieren.

Startblocker korrigiert: Formatierung überspringt kanonische Archivbytes mit
positivem/negativem Regressionstest; zwei Leerzustands-Browsertests verwenden einen
explizit leeren Index; Statusaussagen von Heute/Über/Testwerken folgen der
Konfiguration. Sieben Korrekturdateien auch lokal übernommen, ohne echte Gates zu
ändern. Kein Renderer-/Kunst-/Generator-/Worker-Eingriff oder Designpaket.

Zweiter isolierter Klon mit allen 13 Arbeitsdateien, echten weiterhin geschlossenen
Gates und leerem Archiv: `npm run check` mit 167 Tests sowie die drei geänderten
Browserdateien gegen den Build mit zehn bestandenen Fällen. Kein zusätzlicher
vollständiger Browser-/Runtime-Lauf für diesen Stand. Publikationsgate am aktiven
Kandidaten technisch erfolgreich. Abschließend Remote/Dateien/Flags um 17:26:56 MEZ
ausschließlich lesend bestätigt: beide Heads 52e4342, traceable/5, false/null/false,
Archiv leer, Pages true, Automation nicht gesetzt. 13 Arbeitsdateien plus PRD-Backup
bleiben uncommittiert; ein Aktivierungscommit würde genau 15 Dateien umfassen. Belege temporär unter `/private/tmp/evolvera-series-prep-20261104-ojraw5iz`;
der dauerhafte Bericht bleibt maßgeblich. Alte Kunst-/Cookie-/Gerätetests erledigt,
keine neue umfassende externe Abnahme. Heute nach 04:00 hieße Aktivierung sofortiges
Erstwerk. Vorlage verfällt bei Berliner Datumswechsel; keine ungefragte Nachholung.
Vor einer externen Aktion genaue Aktivierungs-/Publikationsfreigabe einholen.

## Vorherige Chat-Übergabe – 04.11.2026, L-01 veröffentlicht und geprüft

Der Betreiber hat die genaue Sieben-Dateien-Sicherung, einen lokalen Commit,
regulären Push samt zwei vorhandenen Commits und die ausgelösten CI-/Pages-Läufe
mit Nachkontrolle durch **„ja“** freigegeben. Dieser Umfang ist erledigt.
[Dauerhafter Veröffentlichungsbericht](gallery-publication-preparation.md).

- HEAD/main und origin/main synchron auf **`52e43423d8ccfa40ff07e55bd10c0318eb609d3b`**,
  Elterncommit `02f9d6f`. Genau sieben freigegebene Dateien committed, regulärer
  Fast-forward-Push von `a66d0b4` samt `2ffb420`/`02f9d6f`, insgesamt 19 Dateidifferenzen.
  Keine Historienumschreibung, kein weiterer Commit oder Push aus dieser Freigabe.
- Neue verifizierte Sicherung:
  `/Users/abrocker/ai_o_projects/evolvera-local-backups/2026-11-04-pre-pages-L01-02f9d6f.tar.gz`,
  91.796 Bytes, SHA-256
  `66b9e1ad151f2735ee243a882e57854eb7fa333c2ae1396cc798ad51f403bd98`.
  Sieben Dateien plus Manifest byteweise geprüft; beide älteren Archive erhalten.
  PRD-Backup weiter zusätzlich unversioniert und bytegleich, in keinem Archiv/Commit
  aufgenommen. Neues Archiv enthält noch nicht die fünf jetzigen Ergebnisnachträge.
- [CI 41857781816 erfolgreich](https://github.com/bummber/evolvera/actions/runs/41857781816),
  [Pages 41857781840 Build/Deploy erfolgreich](https://github.com/bummber/evolvera/actions/runs/41857781840),
  exakt für `52e4342`. Beide Läufe: 166 Tests, 70 Browserfälle, sechs bewusste Skips;
  workerd/SQLite erfolgreich. Tatsächliche Laufzählungen verifiziert, Generierung
  im Pages-Lauf übersprungen. Keine erneute opt-in-Drei-Engine- oder Kunstabnahme.
- Artefakt `13337733414`: alle 22 öffentlichen Dateien bytegleich zum Laufartefakt
  und zum geprüften lokalen Build. Anonyme Liveprüfung zehn Ansichts-/Breitenkombinationen
  bei 320/1440 Pixeln plus verzögerter Ladestatus bei 320 bestanden; korrekter Link,
  Revision 5, leeres offizielles Archiv, keine Fremdabrufe/Schreibrequests/Cookies/
  Seitenfehler/Überlauf. Heute 320 und Einstellungen 1440 sichtbar gesichtet.
  Ein Request-Aufräumfehler des temporären Prüfskripts vor dem endgültigen Erfolg
  korrigiert; keine Produktänderung oder zweite Veröffentlichung dafür.
- Remote-Endstand frisch per Git und GitHub-Dateien/Gates bestätigt: traceable/5,
  Generierung false, Startdatum null, `seriesAuthorized:false`, Archiv leer,
  Pages true, Tagesautomatisierungsvariable nicht gesetzt. Worker, Secrets und
  Sitzungen administrativ unverändert; keine echte Anmeldung oder Modusspeicherung.
- Genau fünf neue Ergebnis-/Startdokumentupdates bleiben uncommittiert: HANDOFF,
  NEXT-START, gallery-publication-preparation, pre-series-acceptance und Runbook.
  CSS und neuer Ladetest sind veröffentlicht und bleiben unverändert. Kein zusätzlicher
  Ergebniscommit/Push, keine neue Sicherungsfreigabe aus diesem Abschluss ableiten.

Dokumentations-Gesamtcheck der fünf Ergebnisnachträge im isolierten Klon des
veröffentlichten Commits erfolgreich: `npm run check`, **166 Tests**, Format/Lint/
Typen, Daten-/Vorschauprüfung, Build und deaktivierter Worker-Dry-Run. Alle 22
Builddateien weiterhin bytegleich zum veröffentlichten Artefakt. Keine zusätzliche
lokale Browser-/Runtime-Suite für diese reinen Dokumente. Reinen Ergebnisnachtrag
anschließend gezielt format-/diffgeprüft, kein weiterer Gesamtcheck danach behauptet.
Temporäre Belege unter `/private/tmp/evolvera-release-L01-20261104-a47ypnzd` sind
keine dauerhafte Ablage. Der Bericht und Git enthalten den maßgeblichen Stand.
Keine zusätzliche lokale Browser-/Runtime-Runde für diese reinen Dokumente behaupten.

Vor dem nächsten Paket gemeinsam den veröffentlichten Stand und die Restgrenzen
sichten. Kleine Schriftverschiebungen, keine umfassende WCAG-/Sitzungs-/GPU-/Feldabnahme
und die frühere ungeklärte Konfliktursache bleiben ausgewiesen. Erst danach eine
spätere eigenständige Serienfreigabe mit zukünftigem Datum, aktueller Revision,
genauen Dateien und Actions-Schalter vorbereiten. Keine Aktivierung, neue Designrunde,
Phase 5 oder EP-01. Die bisherigen Kunst-/Geräte-/Login-/Cookie-Modustests sind erledigt.

## Vorherige Chat-Übergabe – 04.11.2026, Veröffentlichung konkret vorbereitet

Auf **„Mach weiter“** nach dem Korrekturabschluss den im vorigen Block benannten
Sicherungs-/Commit-/Push-/Pages-Umfang konkret vorbereitet. Vollständige Vorlage
und Dateiauswahl in [gallery-publication-preparation.md](gallery-publication-preparation.md).
Noch keine Freigabe oder Ausführung von Sicherung, Commit, Fetch/Merge, Push oder
Deployment. Keine externe Einstellung geändert.

- HEAD/main weiterhin `02f9d6f6595d7ed0d783c32eb865f3c4758e889a`, gespeichertes
  origin/main `a66d0b4`. Remote-main jetzt frisch per `git ls-remote` und Branch-API
  ebenfalls `a66d0b49041149d3734a2e5bee2b56a5fc6f30b6`, kein Ref-Update.
- Repository öffentlich, main Standardbranch und laut Branch-API nicht geschützt.
  Pages ist als Workflow-Veröffentlichung eingerichtet. Umgebung github-pages
  erlaubt main; nur Branchregel, keine gelesene Reviewer-/Wartezeitregel.
  Pages-Schalter true, Tagesautomatisierungsvariable nicht gesetzt. Keine neuen
  CI-/Deploy-/Liveworker-/Cookie-/Sitzungsnachweise aus diesen Metadaten ableiten.
- Genau sieben lokale Arbeitsdateien uncommittiert: HANDOFF, NEXT-START,
  gallery-publication-preparation, pre-series-acceptance und Runbook unter docs,
  src/styles/shell.css sowie neuer tests/browser/loading-stability.spec.ts.
  Die sechs vorherigen Arbeiten erhalten, nur den Veröffentlichungsbericht
  zusätzlich fortgeschrieben. PRD-Backup extra unversioniert/bytegleich.
- Zur Freigabe: neue Sicherung
  `/Users/abrocker/ai_o_projects/evolvera-local-backups/2026-11-04-pre-pages-L01-02f9d6f.tar.gz`
  mit genau sieben Dateien plus Manifest/Byteprüfung; vorhandene Archive erhalten.
  Danach genau ein lokaler Sieben-Dateien-Commit auf 02f9d6f und regulärer
  Fast-forward-Push einschließlich `2ffb420`/`02f9d6f`, insgesamt drei lokale Commits.
  Vollständiger Unterschied zu Remote umfasst 19 Dateien, nicht nur den CSS-Fix.
- Push startet beide vorhandenen CI-/Pages-Workflows. Bei unveränderten Gates
  Generierungsschritt übersprungen; kein Serienwerk, keine Modusrevisionserhöhung,
  kein Worker-Upload. Frischer Vorabgleich bleibt Teil der späteren Ausführung;
  bei Abweichung stoppen, keine Historienumschreibung oder blinde Integration.
- CSS und neuer Ladetest bytegleich zum zuvor geprüften Korrekturstand mit
  166 Tests und 70 bestandenen Browserfällen/sechs bewussten Skips, sechs
  unveränderten Kunstreferenzen. Die neun Kaltstartmessungen bleiben gültig;
  keine neue lokale Browser-/Runtime-/Kunst-/Geräte-/Cookie-Runde nur für diese Texte.
  Konfiguration, Worker, Workflows, Archiv, Lockfile und PRD bytegleich zu Remote;
  traceable/5, Generierung false, Startdatum null, Serienfreigabe false, Index leer.

Prüfung dieser Veröffentlichungsvorbereitung im isolierten Klon bestanden:
`npm run check:publication` und `npm run check` mit **166 Tests**, Format/Lint/Typen,
Daten-/Vorschauprüfung, Build und deaktiviertem Worker-Dry-Run. Alle **22 Builddateien
bytegleich** zum mit 70 Browserfällen geprüften Korrekturstand. Kein neuer lokaler
Browser-/Runtime-Lauf für diese Texte; reinen Ergebnisnachtrag anschließend gezielt
format-/diffgeprüft, keinen weiteren Gesamtcheck danach behauptet.
Keine vollständige WCAG-/Sitzungs-/GPU-/Feldabnahme oder neue Serienfreigabe. Kleine schriftbedingte
Restverschiebungen und frühere ungeklärte Konfliktursache bleiben dokumentiert.
Nächster Schritt: genau diese Vorlage gemeinsam sichten und die sieben Dateien,
Sicherung, drei zu pushenden Commits sowie ausgelöste CI-/Pages-Nachkontrolle
ausdrücklich freigeben lassen. Keine Aktivierung, Designrunde, Phase 5 oder EP-01.

## Vorherige Chat-Übergabe – 04.11.2026, L-01 lokal korrigiert

Der Betreiber hat den konkret vorgelegten lokalen Korrektur-/Prüfumfang mit
**„Freigegeben“** beauftragt. Ergebnis: zusätzliche Platzreservierung ausschließlich
während der Ladezustände in shell.css und neuer Regressionstest; App.tsx/index.html
bleiben nach Variantenvergleich unverändert. Keine neue Designrunde oder Abhängigkeit.
[Vollständiger Vergleich und Grenzen](pre-series-acceptance.md#lokale-korrektur-l-01--04112026).

- Dominanter Footer-Sprung in den drei gemessenen Szenarien beseitigt. Je drei
  abschließende Kaltstarts unter denselben Bedingungen wie zuvor: CLS Heute
  `0,10348 → 0,00140`, Galerie `0,12316 → 0,02108`, bewegtes Testwerk
  `0,10648 → 0,00018`. Ansichtsbereitschaft Median `1,953 / 2,562 / 2,573 s`,
  gegenüber vorher −4 bis +8 ms Unterschied. Kleine Restverschiebungen dokumentiert;
  keine Feld-/GPU-/INP-Abnahme oder vollständige Restabnahme daraus ableiten.
- Nur vier zusätzliche CSS-Zeilen in `src/styles/shell.css`. Direkter Ladestatus
  im main reserviert `100svh` für beide Phasen (Routenmodul und Archivdaten).
  Nach Laden gilt wieder das bestehende Layout. Vorhandene Archivo-Schrift als
  preload isoliert geprüft: CLS null, aber im orientierenden Heute-Lauf rund
  eine halbe Sekunde langsamere Ansichtsbereitschaft; deshalb nicht übernommen.
- `tests/browser/loading-stability.spec.ts` neu: neun Ansichts-/Breitenkombinationen
  und 18 kontrollierte Ladephasen bei 320/390/1440 Pixeln. Gegenprobe am unveränderten
  Vorher-Build scheitert am tatsächlichen Footerfehler (784 statt mindestens 900 Pixel).
  Mit Korrektur beide Projektfälle bestanden. Testnavigation auf eindeutige
  Dokument-Queries berichtigt, damit jeder Fall tatsächlich das Modul neu lädt.
- HEAD/main weiter `02f9d6f6595d7ed0d783c32eb865f3c4758e889a`, gespeichertes
  origin/main `a66d0b4`, main zwei lokale Commits voraus. Sechs lokale Arbeitsdateien:
  die vier erhaltenen Dokumentupdates plus shell.css und neuer Browsertest.
  Zusätzlich PRD-Backup unversioniert/bytegleich. Bestehende Sicherungsarchive
  unverändert, enthalten diese sechs Updates nicht. Keine neue Sicherungsfreigabe.
- Generator, Titelgenerator, Renderer, Archiv, Kunstdateien, Referenzen, Worker,
  Konfiguration und Lockfile unverändert. Kein echter Login-/Modus-/Cookiezugriff,
  kein Remote-/Variablenabgleich, Git-Commit, Fetch/Merge, Push oder Deployment.
  Weiter traceable/5, Generierung false, Startdatum null, `seriesAuthorized:false`,
  offizielles Archiv leer. Frühere Konfliktursache weiter ungeklärt.

Abschließende Prüfungen dieses Korrekturpakets bestanden: `npm run check` mit
**166 Tests**, Format/Lint/Typen, Daten-/Vorschauprüfung, Build und deaktiviertem
Worker-Dry-Run. Danach `CI=true npm run test:browser`: **70 bestanden**, sechs
bewusste Skips, alle sechs Kunstreferenzen unverändert. Geladene Heute-/Galerie-
Screenshots außerdem bytegleich zum Vorherstand. Isolierter Klon, synthetische
Zugänge, keine kopierten Secret-Dateien; Workerausgaben außerhalb dist/Git.
Reiner Ergebnisnachtrag danach gezielt format-/diffgeprüft, kein weiterer Gesamt-/
Browserlauf danach behauptet. Keine zusätzliche Worker-Runtime-/Drei-Engine-Suite.
Varianten, Gegenprobe und Messungen nur temporär unter
`/private/tmp/evolvera-loading-fix-20261104-dmbutejs`, dauerhafte Ergebnisse im Bericht.

Nächster Schritt nach gemeinsamer Sichtung: genauen lokalen Sicherungs-/Commit-/
Push-/Pages-Umfang des gesamten Standes vorbereiten und separat freigeben lassen.
Diese Korrekturfreigabe enthält keinen solchen Auftrag. Keine erneuten Kunst-,
Geräte- oder Cookie-Modustests; keine Phase 5, EP-01 oder Serienaktivierung.

## Vorherige Chat-Übergabe – 04.11.2026, gezielte Restabnahme mit Befund L-01

Nach konkreter Vorlage hat der Betreiber das lokale Prüf-/Berichtspaket mit
**„Freigegeben“** beauftragt. Zugänglichkeit, Zuordnung vorhandener Autorisierungs-
nachweise und Leistung wurden im vereinbarten Umfang geprüft. Ergebnisse und
Messmethoden stehen in der [Abnahmematrix](pre-series-acceptance.md#gezielte-lokale-restabnahme-am-04112026).
Produktänderungen sind ausdrücklich anschließend vorzulegen; keine bereits erteilte
Freigabe für den unten vorgeschlagenen Korrekturschritt.

- Git unverändert: HEAD/main `02f9d6f6595d7ed0d783c32eb865f3c4758e889a`, gespeichertes
  origin/main `a66d0b4`, main zwei lokale Commits voraus. Die vier bisherigen
  Dokumentupdates bleiben uncommittiert und wurden um die Ergebnisse ergänzt.
  PRD-Backup zusätzlich unversioniert/bytegleich, beide Sicherungsarchive erhalten.
  Keine neue Git-/Remote-/Cloudaktion oder echte Modusspeicherung.
- Isolierter Repositoryklon, nur vorhandene Testwerke, Node 24.21.0 und installiertes
  Playwright/Chromium. Build erfolgreich, erster Versuch durch Sandbox-EPERM am
  tsx-Socket blockiert, Wiederholung mit lokalen Prozessrechten erfolgreich.
  Keine Secret-Dateien übernommen, keine Abhängigkeit oder Kunstreferenz geändert.
- Zugänglichkeit: 15 Seiten-/Breitenkombinationen bei 320/390/1440 Pixeln sowie
  zwei Mobilmenüs. 1.235 Textkontrastmessungen ohne Unterschreitung, 302 Seiten-
  und 50 Menü-Fokusbeobachtungen; mobile Ziele mindestens 44 × 44 Pixel. Beschreibungen
  beider Hauptwerke in sechs Chromium-Zugänglichkeitsbäumen bestätigt. Kein
  bestätigter Fehler im geprüften Umfang, keine vollständige WCAG-/Screenreader-
  oder neue Geräteabnahme. Menüselektor und Dock-Überdeckungsannahme des ad-hoc-
  Skripts wurden korrigiert, keine Produktänderung oder gelockerte Anforderung.
- Autorisierung: PRD 9.5/A-19/A-21/A-25 mit Code und den bestehenden Tests zugeordnet;
  keine neue konkrete Lücke erkannt, kein zusätzlicher Login-/Sitzungs-/Cloudlauf.
  Frühere Konfliktursache weiter ungeklärt; bestehende Cookie-/Modusrunde bleibt erledigt.
- Leistung: je drei Kaltstarts von Heute, Galerie und vorhandenem bewegtem Werk,
  390 × 844 Pixel, 150 ms Latenz, 1,6 Mbit/s Download, 0,75 Mbit/s Upload, CPU-Faktor 4.
  Ansichtsbereitschaft im Median 1,945 / 2,566 / 2,571 s; LCP 1,620 / 2,048 / 1,396 s.
  **Offen L-01:** reproduzierbare Layoutverschiebung, CLS 0,10348 / 0,12316 / 0,10648.
  Zusätzlicher Diagnoselauf je Szenario: größter sichtbarer Sprung am Footer beim
  Nachladen, weitere an Wortmarke/Überschrift bzw. gallery-tools. Keine Kausalanteile
  durch Variantenvergleich bewiesen. Konkreter Ansatz: Ladeplatzhalter/Platzreservierung
  und Schriftwechsel in App.tsx/shell.css; noch keine Korrektur umgesetzt.
- Galerie zwölf ruhende Kacheln, bewegtes Hauptwerk 54 Elemente/21 laufend, zusätzliche
  Vorschauen ruhend. Drei-Sekunden-rAF-Stichprobe ohne Abstand über 50 ms; keine
  tatsächliche GPU-/Geräte-FPS-Messung oder INP-Abnahme. Fremdabrufe, Schreibrequests,
  Cookies und Seitenfehler in den lokalen Messläufen null. Keine neue Designrunde,
  Kunst-, Cookie-, Geräte- oder vollständige Browser-/Worker-Runtime-Runde.

Dokumentations-Gesamtcheck dieses Ergebnispakets im isolierten Klon erfolgreich:
`npm run check`, **166 Tests** einschließlich bestehender synthetischer
Autorisierungstests, Format/Lint/Typen, Daten-/Vorschauprüfung, Build und deaktivierter
Worker-Dry-Run. Reiner Ergebnis-/Präzisierungsnachtrag danach gezielt format-/diffgeprüft;
kein weiterer Gesamtcheck oder regulärer Browser-/Runtime-Lauf danach behauptet.
Messskripte, JSON, Screenshots und Playwright-Traces liegen nur temporär unter
`/private/tmp/evolvera-rest-review-20261104-0o8rdrwo`; der Abnahmebericht enthält den
dauerhaften Ergebnisstand. Kein vollständiger Chrome-Performance-/GPU-Trace.

Nächster abgegrenzter Schritt nach gemeinsamer Sichtung: Korrekturvorschlag L-01
für `src/app/App.tsx`, `src/styles/shell.css` und einen gezielten verzögerten
Lade-Browsertest konkret freigeben lassen. Anschließend wäre der gleiche lokale
Messvergleich samt vorgeschriebenen Checks sinnvoll. Veröffentlichung und Serien-
freigabe bleiben getrennte spätere Aufträge. Aktuell weiter traceable/5,
Generierung false, Startdatum null, `seriesAuthorized:false`, Archiv leer.
Kein neuer Commit, Push, Deployment, Moduswechsel, Phase 5 oder EP-01.

## Vorherige Chat-Übergabe – 04.11.2026, Revision 5 lokal integriert

Nach genauer Vorlage hat der Betreiber mit **„ja“** eine neue Sicherung, einen
gezielten Fetch und genau zwei lokale Commits freigegeben. Dieser Umfang ist erledigt.
Die anschließende Freigabe **„Freigegeben“** gilt ausschließlich dem Dokumentations-
abschluss in HANDOFF, NEXT-START, Runbook und Abnahmematrix sowie der konkreten
Restabnahmeliste mit `npm run check`. Kein weiterer Commit, Push, Deployment,
Moduswechsel oder Serienstart ist daraus beauftragt.

- Sicherungscommit `2ffb420619d7e8fc42d4f0b0eaa8338e84d2e36c` enthält exakt die
  17 zuvor benannten Arbeitsdateien. Alle Eingangsbytes sind darin erhalten;
  das zusätzliche PRD-Backup wurde nicht aufgenommen.
- Gezielter Fetch von `origin/main`: `a66d0b49041149d3734a2e5bee2b56a5fc6f30b6`.
  Elternfolge `d844e3f → 2534192 → a66d0b4` geprüft; beide Remotecommits ändern
  ausschließlich Modus/Revision in `config/generation.json`. Unmittelbar vor dem
  lokalen Merge denselben Remote-HEAD nochmals mit `git ls-remote` bestätigt.
- Lokales HEAD/main jetzt `02f9d6f6595d7ed0d783c32eb865f3c4758e889a`, Mergeeltern
  `2ffb420` und `a66d0b4`. Gespeichertes `origin/main` auf `a66d0b4`, main zwei
  lokale Commits voraus. Kein Push. Im jetzigen Dokumentationspaket kein neuer
  Fetch oder Remoteabgleich; gespeicherte Referenz und letzter Livebefund unterscheiden.
- Unabhängiger temporärer Repositoryklon ohne übernommene Secret-Dateien, nur
  synthetische Testzugänge. Kandidat konfliktfrei; alle 17 Dateien bytegleich.
  Geprüfter Kandidat und finaler Mergecommit haben denselben Git-Baum
  `baa7b8621e333ddb865b8236779f2d80dcb27560`. Zusätzlich zum Sicherungscommit wurde
  ausschließlich die Remote-Modusdatei übernommen, Blob
  `488c9842d8dc53e66a70c251227a5b3140bed98c`.
- Lokal jetzt **traceable/Revision 5**, Generierung false, Startdatum null,
  `seriesAuthorized:false`, offizielles Archiv leer. Produktionscode, Worker,
  Generator, Renderer, Kunst, Referenzen und Lockfile unverändert. Liveworker,
  Secrets und SQLite-Sitzungen erhalten; kein Worker-Upload oder Livezugang.
- Neue Sicherung:
  `/Users/abrocker/ai_o_projects/evolvera-local-backups/2026-11-04-pre-integration-d844e3f.tar.gz`,
  86.264 Bytes, SHA-256
  `7acadd0aa8c38e3919a28991b72053114d4b70154a844d2c1d49ccdaa46ff281`.
  Exakt 17 Dateien plus Manifest, anschließend byteweise geprüft. Das alte Archiv
  mit SHA-256 `a5e4da144a884eff2ece43028a2d1f343e1c51d2807c76dd9fb4ef996810e932`
  bleibt unverändert. Beide Archive enthalten nicht die jetzt folgenden vier
  Dokumentupdates. PRD-Backup weiterhin unversioniert und bytegleich zu PRD.md.
- Tatsächlich am Integrationskandidaten bestanden: `npm run check:publication`,
  `npm run check` mit **166 Tests**, Datenprüfung, Build und deaktiviertem Worker-
  Dry-Run; `npm run worker:test-runtime` mit echtem lokalem workerd/SQLite;
  `CI=true npm run test:browser` mit **68 bestanden**, sechs bewussten Skips,
  Kunstreferenzen unverändert. Erster Publikationsprüfversuch durch Sandbox-EPERM
  am tsx-IPC-Socket blockiert; mit lokalen Prozessrechten erfolgreich wiederholt.
  Die Zusatzsuite in drei Engines, Kunst-, Geräte- und echten Cookie-/Speichertests
  wurden nicht erneut ausgeführt; ihre bisherigen Nachweise gelten weiter.

Prüfung dieses Dokumentationspakets: `npm run check` mit **166 Tests**, Format/Lint/
Typen, Daten-/Vorschauprüfung, Build und deaktiviertem Worker-Dry-Run erfolgreich.
Ausgeführt im unabhängigen temporären Repositoryklon mit genau den vier Dokument-
updates, ohne kopierte Secret-Dateien, nur synthetischen Testzugängen und Worker-
ausgaben außerhalb dist/Git. Kein zusätzlicher Browser-/Runtime-/Cloudlauf für diese
Dokumentation. Reiner Ergebnisnachtrag anschließend gezielt format-/diffgeprüft;
kein weiterer Gesamtcheck danach behauptet. Die vier Ergebnis-/Starttexte bleiben
lokal uncommittiert. Temporäre Integrationsbelege unter
`/private/tmp/evolvera-integration-20261104-s6zeie_9` sind keine dauerhafte Ablage;
dieser Bericht und Git enthalten den maßgeblichen Ergebnisstand.

Nächster abgegrenzter Schritt: die [konkrete Restabnahmeliste](pre-series-acceptance.md#konkrete-restabnahmeliste-nach-lokaler-integration)
gemeinsam sichten. Sie benennt vorhandene Nachweise, noch gezielt zu klärende
PRD-Anforderungen, spätere Stabilisierung und erst nach Aktivierung mögliche
Betriebsnachweise. Keine neue Prüfung oder Abnahme allein durch diese Liste.
Veröffentlichung der lokalen Commits und eine spätere Serienfreigabe jeweils
separat mit genauen Dateien, Revisionen und Folgen vorbereiten. Keine neue
Designrunde, Phase 5 oder EP-01. [Aktueller Startprompt](NEXT-START.md).

## Vorherige Chat-Übergabe – 04.11.2026, echte Modusrunde und Sicherung abgeschlossen

Der Betreiber hat nach konkreter Vorlage mit **„Leg los“** A (zwei Moduswechsel samt
Git-/CI-/Pages-Folgen) und B (genau benanntes lokales Sicherungsarchiv) freigegeben.
Beide Schritte sind vollständig erledigt. Der folgende Auftrag fragt nach Sicherung
und neuem Startprompt; deshalb jetzt ausschließlich Ergebnis-/Übergabedokumentation.
Kein neuer Remoteabgleich in diesem abschließenden Übergabeschritt. Frühere Freigaben
sind erledigt und erteilen keinen weiteren Speicher-, Commit-, Push- oder Deployauftrag.

- Betreiber bestätigt im privaten iPhone-Safari-Ablauf free/4 und danach traceable/5.
  Cookieeinstellung gemäß Durchführung nach Anleitung; keine eigene Cookie-/Sitzungseinsicht.
  [Vollständiger Ergebnisbericht](operator-cookie-check.md). Echte Geräte-/Kunst-/
  Login-/Logoutprüfungen und diesen Speichertest nicht pauschal wiederholen.
- Hinwechsel: `25341921a5224d8addc70965b40ad695a6780523`, Elterncommit `d844e3f`,
  04.11.2026 14:15:41 MEZ; Rückwechsel: `a66d0b49041149d3734a2e5bee2b56a5fc6f30b6`,
  Elterncommit `2534192`, 14:24:12 MEZ. Beide ändern nur Modus/Revision in
  `config/generation.json`. Beide CI-/Pages-Läufe erfolgreich, Generierung jeweils
  übersprungen; je 22 öffentliche Dateien bytegleich zum jeweiligen Laufartefakt.
  Worker-Health danach HTTP 200, configurationReady:true; kein Worker-Upload.
- **Remote zuletzt traceable/Revision 5**, Generierung false, Startdatum null,
  seriesAuthorized:false, offizielles Archiv leer. Pages-Schalter true,
  Automatisierungsschalter beim Speichertest nicht gesetzt. Kein offizielles Folgewerk.
- **Lokal HEAD/main und gespeichertes origin/main weiterhin exakt**
  `d844e3fd623c19ce3185e1e9f165536aab0b5606`, lokale Konfiguration traceable/3.
  origin unverändert `https://github.com/bummber/evolvera.git`. Kein Fetch/Pull/Merge/
  Reset oder lokaler Commit. Zwei Remote-Moduscommits noch bewusst zu integrieren;
  Revision 5 niemals mit der lokalen Revision 3 überschreiben. Git-status-Vergleich
  mit dem gespeicherten origin/main beweist aktuell keine Remote-Synchronität.
- Alle 17 Arbeitsdateien bleiben uncommittiert (12 versioniert geändert, 5 neu);
  PRD-Backup zusätzlich unversioniert/bytegleich. Bestehende Test-/Ergebnisarbeiten
  erhalten. Übergabe aktualisiert nur sieben bereits enthaltene Dokumente: README,
  HANDOFF, NEXT-START, Cookiebericht, Abnahmematrix, Phase-4-Bericht und Runbook.
  Produktionscode, Konfiguration, Lockfile und Kunst unverändert.
- **Lokales Sicherungsarchiv freigegeben, erstellt und verifiziert:**
  `/Users/abrocker/ai_o_projects/evolvera-local-backups/2026-11-04-stand-d844e3f.tar.gz`,
  82.061 Bytes, SHA-256
  `a5e4da144a884eff2ece43028a2d1f343e1c51d2807c76dd9fb4ef996810e932`.
  Genau 17 Arbeitsdateien plus BACKUP-MANIFEST.json mit Basiscommit/Prüfsummen;
  Inhalt byteweise geprüft, PRD-Backup ausgeschlossen. Vor dem jetzigen Dokumentations-
  nachtrag erneut alle 17 Dateien bytegleich zum Archiv bestätigt. Dieses Archiv
  wird nicht überschrieben und enthält noch nicht die jetzigen sieben Dokumentupdates.
  Keine zusätzliche Archiv- oder lokale Commitfreigabe daraus ableiten.
- Vorherige lokale Prüfungen: 166 Tests/Gesamtcheck, vollständige Zusatzsuite sechs
  bestanden in drei Engines, zwei reguläre Formularfälle zusätzlich; reguläre
  68er-Suite mit sechs bewussten Skips/sechs unveränderten Kunstreferenzen und
  workerd/SQLite als frühere Nachweise. Die neuen Remote-Läufe verwenden den
  versionierten Remote-Code; die 17 lokalen Arbeiten/opt-in-Zusatzsuite sind dort
  nicht veröffentlicht. Keine lokalen Testzahlen auf die Remote-Läufe übertragen.
- Restgrenzen: frühere zusätzliche Konfliktursache ungeklärt, umfassende WCAG-/
  Sitzungs-/Performanceabnahme und offizieller Betriebsnachweis offen. Logout nach
  der neuen Modusrunde nur empfohlen, nicht zusätzlich bestätigt; früherer echter
  Login-/Logout-/Reloadnachweis bleibt erledigt. Keine neue Designrunde, Phase 5,
  EP-01 oder Aktivierung. Bestehenden Worker/Secrets/SQLite-Sitzungen erhalten.

Nächster abgegrenzter Schritt nach gemeinsamer Sichtung: sicheren lokalen Abgleich
mit den zwei Remote-Moduscommits vorbereiten, sämtliche 17 Dateien erhalten und
konkreten Sicherungs-/Integrationsumfang samt Prüfungen vorlegen. Ein zusätzlicher
lokaler Sicherungscommit oder die Integration braucht den passenden Folgeauftrag;
kein Push/Deployment aus diesem Startprompt. Erst danach verbleibende Abnahmegrenzen
und eine spätere eigenständige Serienfreigabe gemeinsam sichten.
[Aktueller kopierbarer Startprompt](NEXT-START.md).

Prüfung der sieben Übergabedokumente: `npm run check` vollständig erfolgreich mit
**166 Tests**, Format/Lint/Typen, Daten-/Vorschauprüfung, Build und deaktiviertem
Worker-Dry-Run. Erster Sandboxlauf nach bestandenen 166 Tests am lokalen tsx-IPC-Socket
mit EPERM blockiert; Wiederholung mit lokalen Prozessrechten erfolgreich. Kein neuer
lokaler Browser-/Worker-Runtime-Lauf und kein Remoteabgleich für diese reinen Dokumente.
Archivprüfsumme unverändert; genau sieben Dokumente unterscheiden sich jetzt vom
Archiv, übrige zehn Arbeitsdateien bytegleich. Dateiauswahl/Git-Zustand unverändert,
PRD-Backup unversioniert und bytegleich. Diese Ergebniszeile danach gezielt format-/
diffgeprüft; kein weiterer Gesamtcheck nach dem reinen Ergebnisnachtrag behauptet.

Vollständiger lokaler Arbeitsbestand außerhalb des PRD-Backups (17 Dateien):

```text
README.md
docs/HANDOFF.md
docs/NEXT-START.md
docs/gallery-publication-preparation.md
docs/operator-cookie-check.md
docs/phase-4-results.md
docs/pre-series-acceptance.md
docs/publication-preparation.md
docs/runbook.md
package.json
playwright.acceptance.config.ts
scripts/test-worker-runtime.ts
tests/acceptance/prestart.spec.ts
tests/browser/operator-forms.spec.ts
tests/fixtures/browser.ts
tests/operator.test.ts
tests/runtime/worker.ts
```

## Vorherige Chat-Übergabe – 04.11.2026, Wechsel in neuen Chat vorbereitet

Betreiber fragt nach Fortsetzung und einem neuen Startprompt. Dieser Schritt umfasst
ausschließlich Übergabedokumentation; keine neue Prüfung am Livezugang, kein
Modusspeichern, Commit, Push, Deployment oder Serienstart daraus ableiten.
[Aktueller kopierbarer Startprompt](NEXT-START.md). Frühere Startprompts/Freigaben
sind historisch und erweitern den Auftrag nicht.

- Lokales main/HEAD und gespeicherte origin/main-Referenz exakt
  **`d844e3fd623c19ce3185e1e9f165536aab0b5606`**. origin unverändert
  `https://github.com/bummber/evolvera.git`. Kein neuer Remoteabgleich in diesem
  Übergabeschritt; bei Bedarf frisch lesend prüfen, keinen Fetch/Pull/Reset erzwingen.
- Werkbuch samt Betreiber-Link öffentlich veröffentlicht; CI/Pages und alle 22
  öffentlichen Builddateien für d844e3f geprüft. Aktuelle lokale Restabnahme ändert
  weder Produktbuild noch Kunst/Generator/Renderer/Daten/Konfiguration/Lockfile.
- **Sämtliche lokalen Restabnahme- und Ergebnisarbeiten bleiben uncommittiert.**
  Genau 17 Arbeitsdateien zusätzlich zum bewusst unversionierten bytegleichen
  PRD-Backup; siehe Liste unten. Frühere fünf Veröffentlichungs-Ergebnisdokumente
  sind darin erhalten und weitergeführt. Kein Sicherungscommit aus diesem
  Übergabeauftrag ableiten. Ein sinnvoller späterer lokaler Sicherungsschritt muss
  zuerst mit genauem Umfang zur eigenen Freigabe vorgelegt werden.
- Kunstabnahme der 40 Testwerke und zehn Designpakete abgeschlossen. Echte iPhone-/
  Safari-Prüfung einschließlich gespeicherter Webapp ohne Auffälligkeiten bestätigt.
  Anschließend echter Login/Logout nach Cookieprüfanleitung im privaten iPhone-
  Safari bestätigt; Reload nach Logout zeigt das Formular nicht wieder. Diese
  Prüfungen nicht pauschal erneut verlangen. Keine umfassende Offline-/WCAG- oder
  Sitzungsabnahme daraus ableiten.
- Firefox-Profilstartfehler behoben durch ausschließlich temporäre eigene
  MOZ_APP_DATA-Ablage in tests/fixtures/browser.ts für macOS/Firefox; keine private
  Profilnutzung, HOME-Änderung oder zusätzlichen Schutzrechte. Vorhandene gepinnte
  Firefox-/WebKit-Testbrowser installiert; keine normale Firefox-Installation nötig.
- Letzte Nachweise: Gesamtcheck/Publikationsprüfung mit **166 Tests**, Datenprüfung,
  Build und deaktiviertem Worker-Dry-Run erfolgreich. Vollständige Zusatzsuite
  **sechs bestanden** in Chromium/Firefox/WebKit (120 Seiten-/Breitenkombinationen,
  drei synthetische Login-/Formularläufe). Zwei gezielte reguläre Chromium-
  Formularfälle zusätzlich bestanden. Die reguläre 68er-Suite mit sechs bewussten
  Skips/sechs unveränderten Kunstreferenzen und echte workerd-/SQLite-Runtime sind
  vorherige erfolgreiche Nachweise, kein neuer Voll-/Runtime-Lauf nach den reinen
  Ergebnisnachträgen. Erneut erforderliche Checks passend zum tatsächlichen Schritt.
- Noch getrennt offen: **echte Modusspeicherung unter derselben Cookieeinstellung**.
  Frühere echte Modusrunde traceable/1 → free/2 → traceable/3 ist nachgewiesen;
  zusätzliche damalige Konfliktanzeige nicht abschließend erklärt. Lokale Stale-
  Formularfälle reproduzieren eine Möglichkeit, beweisen aber nicht den damaligen
  Auslöser. Kein weiterer echter Speichervorgang beauftragt; er könnte Git-Commit
  und Pages auslösen. Erst konkreten Ablauf samt Rückwechsel, erwarteten Revisionen,
  Remote-/CI-/Pages-Nachweisen und eigenständiger Freigabe vorbereiten.
- Generierung false, Startdatum null, traceable/Revision 3, Serienfreigabe false,
  offizielles Archiv leer. Spätere Serienfreigabe/Datum/Actions-Schalter unabhängig.
  Erster offizieller geplanter Lauf und Wiederholung erst nach Aktivierung prüfbar.
  Kein Phase-5-/EP-01-Start oder neue Designrunde aus diesem Startprompt.
- Worker/Secrets/Sitzungen unverändert erhalten; Anmeldung und Anbieterprüfung sind
  eingerichtet, keine neue allgemeine Einrichtungs-/Secret-Runde. Für den nächsten
  Galerie-/Speichertest kein Worker-Upload oder Cloudflare-Verwaltungstoken nötig.
  Befristeter Verwaltungstoken endet am 04.11.2026 um 23:59:59 MEZ; falls später
  tatsächlich erforderlich, Gültigkeit vorher frisch lesend prüfen. Keine Rechte/
  Tokens neu einrichten oder Ablauf umgehen; MCP bleibt lesend.

Für diesen reinen Übergabeschritt `npm run check` erneut vollständig erfolgreich:
166 Tests, Datenprüfung, Build und deaktivierter Worker-Dry-Run. Format-/Diff-/
Backupprüfung erfolgreich, alle 17 Arbeitsdateien erhalten. Kein neuer Browser-/
Runtime-/Remote-Nachweis; abschließende Ergebniszeile gezielt formatgeprüft.

Vollständiger lokaler Bestand außerhalb des PRD-Backups (17 Dateien):

```text
README.md
docs/HANDOFF.md
docs/NEXT-START.md
docs/gallery-publication-preparation.md
docs/operator-cookie-check.md
docs/phase-4-results.md
docs/pre-series-acceptance.md
docs/publication-preparation.md
docs/runbook.md
package.json
playwright.acceptance.config.ts
scripts/test-worker-runtime.ts
tests/acceptance/prestart.spec.ts
tests/browser/operator-forms.spec.ts
tests/fixtures/browser.ts
tests/operator.test.ts
tests/runtime/worker.ts
```

## Vorherige Chat-Übergabe – 04.11.2026, Restabnahme lokal ergänzt

Neuester Betreiberbefund am 04.11.: Echten Cloudtest auf iPhone/Safari im Privatmodus
nach der Cookieprüfanleitung durchgeführt. Anmelden und Abmelden funktionieren;
auch Reload nach Logout zeigt das Formular nicht wieder. Dieser begrenzte Cloudtest
ist damit bestätigt. Keine eigene Sitzungs-/Cookieeinsicht oder Speicherung durch
den Agenten; Modusspeichern unter dieser Cookieeinstellung nicht bestätigt oder
beauftragt. [Ergebnis](operator-cookie-check.md). Generierung/Serienstart unverändert aus.
Reiner Ergebnisnachtrag: `npm run check` danach mit 166 Tests, Datenprüfung, Build
und deaktiviertem Worker-Dry-Run erfolgreich; kein neuer Browser-/Runtime-Lauf.

Neuester Nachtrag: Firefox-Startproblem gezielt eingegrenzt und im Testaufbau mit
eigenen temporären Anwendungsdaten (`MOZ_APP_DATA`, nur macOS/Firefox) behoben.
`tests/fixtures/browser.ts` bereinigt die Daten nach Browserende; keine persönlichen
Profile oder macOS-Schutzrechte geändert, keine zusätzliche Installation nötig.
Vollständiges `CI=true npm run test:acceptance` nun **sechs bestanden** in Chromium,
Firefox und WebKit: 120 Seiten-/Breitenkombinationen und drei synthetische Login-/
Formularläufe. Historische Vier-Fälle-/Firefox-Fehlerhinweise weiter unten sind überholt.
[Eingegrenzte Ursache und Nachweise](pre-series-acceptance.md#firefox-startproblem--isoliert-behoben).
[Anleitung und inzwischen bestätigtes Cloud-Ergebnis](operator-cookie-check.md)
liegen vor; Anmeldung/Callback/Logout ohne echte Modusspeicherung.
Publikationsprüfung und Gesamtcheck mit 166 Tests, Build und deaktiviertem
Worker-Dry-Run erneut erfolgreich. Die gemeinsame Fixture zusätzlich mit den
zwei regulären Chromium-Formularfällen geprüft. Kein erneuter 68er-Voll- oder
Worker-Runtime-Lauf; deren bestehende Nachweise bleiben erhalten. Firefox-Testdaten
vollständig bereinigt, Produktbuild weiterhin bytegleich; nur lokale Tests/Docs geändert.

Nachtrag am 04.11.: Betreiber bestätigt **„Auf iphone mit Safari getestet und als
Webapp gespeichert. Keine Auffälligkeiten“**. Echte iPhone-/Safari-Durchsicht damit
als Betreiberbefund dokumentiert; kein offener Smartphonecheck mehr. Keine umfassende
Safe-Area-/Offline-Abnahme daraus ableiten. Firefox und Cloud-Anmeldung/Logout
sind inzwischen durch die neueren Nachträge belegt, Seriengates unverändert.
Nur Dokumentation angepasst.
Danach `npm run check` mit 166 Tests, Datenprüfung, Build und deaktiviertem
Worker-Dry-Run erneut erfolgreich; keine neue Browser-/Runtime-Suite.

Nach gemeinsamer Sichtung auf „Bitte mach weiter“ ausschließlich lokale Restabnahme
ergänzt. HEAD/main und gespeichertes origin/main weiter `d844e3f`; fünf vorherige
Ergebnisdokumente erhalten. Keine Produktions-/Design-/Kunst-/Generatoränderung,
kein neuer Commit/Push/Deployment, kein Zugriff auf reale Secrets oder Sitzungen.
Generierung false, Startdatum null, traceable/Revision 3, Serienfreigabe false,
offizielles Archiv leer. In diesem Paket kein neuer GitHub-Head-/Verwaltungsabgleich.

[Neue Abnahmematrix A-01 bis A-27, Ergebnisse, offene Punkte und Start-/Fehlerplan](pre-series-acceptance.md).
README und Phase-4-Bericht auf den veröffentlichten Stand gebracht; historische
Einrichtungsanweisungen im Runbook ausdrücklich markiert. Serienstart nur als
gesondert freizugebenden späteren Ablauf konkretisiert, ohne Datum oder Gateänderung.

Gezielt ergänzt: Doppelabsenden nach erfolgreichem Commit ergibt Konflikt ohne
zweiten PUT; echter workerd/SQLite prüft Objekttrennung und absoluten Login-/
Sitzungsablauf. Synthetischer Top-Level-Login über zwei lokale Origins mit PKCE,
nativen Formularen, veraltetem Zweittab, Logout und abgelaufener Sitzung.
Neue opt-in Abnahme `npm run test:acceptance`, bestehende Referenzsuite unverändert.
Chromium mit eingeschränkten Drittanbieter-Cookies und WebKit: vier Fälle bestanden,
80 zusätzliche Seiten-/Breitenkombinationen. 166 Unit-/Integrationstests, Runtime
und reguläre 68 Browserfälle erfolgreich; sechs bewusste Skips und unveränderte
sechs Kunstreferenzen. Details und Zwischenfehler des Testaufbaus im neuen Bericht.

Native öffentliche Desktop-Safari-Stichprobe erfolgreich: Heute, Einstellungen,
Werkdetails beider Modi, Herkunftsnavigation, Animationspause und Datenschutz;
eigener Prüftab geschlossen. Kein Cloudlogin/Modusspeichern. Der frühere Firefox-
Profilstartfehler trotz leerem Profil ist durch obigen Nachtrag im isolierten
Testaufbau behoben; keine Schutzfunktionen deaktiviert. Der zunächst noch
ungeprüfte Smartphonecheck ist durch obigen iPhone-/Safari-Nachtrag inzwischen bestätigt.
Echte Modusspeicherung unter der Cookieprüfeinstellung, umfassende Geräte-/WCAG-/Sitzungs-/Performanceabnahme
und Nachweise des offiziellen Betriebs bleiben offen. Die frühere zusätzliche
Konfliktanzeige ist trotz lokal reproduzierbarer Möglichkeit nicht abschließend erklärt.

Alle Arbeiten einschließlich Tests/Statusdokumenten bleiben uncommittiert; Backup
weiter unversioniert und bytegleich. Bestehende gepinnte Playwright-Version und Lockfile
erhalten; nur passende Testbrowser im lokalen Cache ergänzt. Nach Ergebnisdokumenten
Gesamtcheck erneut erfolgreich mit 166 Tests, Build und deaktiviertem Worker-Dry-Run;
endgültige Zusatzabnahme vier bestanden. Abschließende Ergebniszeile gezielt auf
Format/Diff geprüft, Backup bytegleich; kein neues Arbeitspaket oder
Phase-5-/EP-01-/Serienstart daraus ableiten.

## Vorherige Chat-Übergabe – 04.11.2026, Werkbuch veröffentlicht

Betreiber hat den konkret vorgelegten Commit-/Push-/Pages-Umfang mit
**„Die Freigabe ist erteilt“** beauftragt. Genau acht benannte Dateien lokal in
**`d844e3fd623c19ce3185e1e9f165536aab0b5606`** gesichert, Elterncommit `53b7521`;
anschließend regulärer Fast-forward-Push samt allen sechs vorhandenen lokalen
Commits von `f793247` auf `d844e3f`. Kein Force-Push, kein weiterer Commit.
Lokales main und origin/main synchron, Remote nach Liveprüfung frisch bestätigt.

[CI](https://github.com/bummber/evolvera/actions/runs/41784921705) und
[Pages](https://github.com/bummber/evolvera/actions/runs/41784921688) für genau diesen
Commit erfolgreich. Build/Deploy abgeschlossen, Generierung ausdrücklich übersprungen.
Die [öffentliche Galerie](https://bummber.github.io/evolvera/) zeigt jetzt das
abgenommene Werkbuch-Design; Einstellungen führen zum bestehenden Betreiberworker.
Alle **22 öffentlichen Builddateien bytegleich** zum freigegebenen lokalen Build.
Anonyme Live-Chromium-Prüfung von Heute/Einstellungen/Über/Datenschutz bei 320/1440 px
erfolgreich, korrektes Linkziel, keine automatischen Fremdabrufe, Schreibzugriffe,
Cookies, Seitenfehler oder horizontaler Überlauf. Zwei Liveaufnahmen sichtbar gesichtet.
Pages-Browsersuite: **68 bestanden**, sechs bewusste Skips. Bisheriger lokaler
Gesamtcheck mit 165 Tests und echter Runtime erfolgreich; Details im Bericht.

traceable/Revision 3, Generierung false, Serienstart null, Serienfreigabe false,
offizielles Archiv leer. Worker-Health nach Veröffentlichung configurationReady:true;
kein Worker-Upload, Zugriff auf Secrets/Verwaltungstoken, Login oder Modusspeichern.
Safari/Firefox, reale Geräte/Safe-Area, umfassende WCAG-/Sitzungsabnahme bleiben offen;
frühere zusätzliche Konfliktanzeige nicht abschließend erklärt. GitHub-Hinweise zu
Actions-Nodeversion/Ubuntu-Migration sind nicht blockierend; keine ungeprüften Updates.

[Vollständiger Veröffentlichungsbericht und Grenzen](gallery-publication-preparation.md).
Nur diese Ergebnisdokumentation samt NEXT-START/Runbook/Publikationsbericht bleibt
nach dem freigegebenen Push zusätzlich uncommittiert; PRD-Backup weiterhin
unversioniert und bytegleich. Kein zweiter Commit/Push aus der erledigten Freigabe.
Nach der Ergebnisdokumentation `npm run check` mit **165 Tests**, Datenprüfung,
Build und deaktiviertem Worker-Dry-Run erneut erfolgreich; Format-/Diff-/Backupprüfung
erfolgreich. Keine zusätzliche Browser-/Runtime-Suite für die reinen Dokumente.
Abschließende Ergebniszeile anschließend gezielt formatgeprüft.
Vor dem nächsten Arbeitspaket gemeinsam den veröffentlichten Stand sichten.

## Vorherige Chat-Übergabe – 04.11.2026, Galerie lokal vorbereitet

Nach lesendem Wiedereinstieg und gemeinsamer Sichtung mit „Fahre fort“ ausschließlich
lokale Vorbereitung umgesetzt: `config/operator.json` verweist auf den bestehenden
geprüften Betreiberworker; vorhandener Link öffnet dessen `/settings`. Veraltete
Galerie-Statushinweise in App/Datenschutz korrigiert, Einstellungsanzeige als Stand
dieser Galerieversion erklärt. Keine neue Designrunde; gemeinsamer Datenschutztext,
Version und Durchsichtsdaten unverändert. Kein neuer Worker-Upload erforderlich.

HEAD bleibt `53b7521`, main sechs Commits vor dem heute lesend bestätigten Remote
`f793247`; CI/Pages dort erfolgreich. Pages-Schalter true, Automatisierungsschalter
nicht gesetzt. Öffentliche Galerie und Worker-Routen mit Browser-User-Agent HTTP 200,
Health `configurationReady:true`; keine neue Anmeldung oder Speicherung.
Erste Python-Abrufe ergaben 403, erfolgreiche curl-Kontrollabrufe davon getrennt.
Keine aktuelle Worker-Versionskennung oder vollständige Sitzungsabnahme behauptet.

Neu geprüft: `check:publication` erfolgreich, `npm run check` mit **165 Tests**,
Datenprüfung, Build und deaktiviertem Worker-Dry-Run erfolgreich. Erster Sandboxversuch
am tsx-Socket blockiert, Wiederholung mit lokalen Prozessrechten erfolgreich.
Lokaler `worker:test-runtime` erfolgreich; `CI=true npm run test:browser` am neuen
Build **68 bestanden**, sechs bewusste Doppelaufruf-Skips, sechs Kunstreferenzen
unverändert. Einstellungsaufnahmen aller fünf Breiten sowie vollständige Desktop-/
320px-Ansicht gesichtet. Übliche Geräte-/WCAG-/Sitzungsgrenzen bleiben offen.

[Vollständiger Kandidat, acht lokale Dateien und späterer Freigabeumfang](gallery-publication-preparation.md).
Die vorhandenen Pausenänderungen erhalten und weitergeführt; Backup unversioniert
und bytegleich. Kein Commit, Push, Deployment, Zugriff auf Secrets oder Moduswechsel.
`traceable`/3, Generierung false, Startdatum null, Serienfreigabe false, Archiv leer.
Ein späterer main-Push würde auch alle sechs bisherigen lokalen Commits veröffentlichen
und Pages auslösen; dafür liegt weiterhin keine Freigabe vor.

## Vorherige Chat-Übergabe – Pause am 03.11.2026, Wiedereinstieg am 04.11.

Betreiber möchte pausieren und morgen in einem neuen Chat fortsetzen. Dieser
Auftrag umfasst ausschließlich Standdokumentation und einen neuen Startprompt;
**keine weiteren Commits, Pushes, Deployments oder Produktänderungen**.
[Aktueller kopierbarer Startprompt](NEXT-START.md). Historische Blöcke erweitern
den Auftrag nicht; zuerst diesen neuesten Stand verwenden.

- Bestehendes Projekt `/Users/abrocker/ai_o_projects/evolvera`, `origin`
  `https://github.com/bummber/evolvera.git`. Lokales `main` jetzt exakt auf
  **`53b7521cf027964c34091646432ba721514bd3c1`** (Mergecommit), sechs Commits
  vor `origin/main` **`f7932479a839a6176160eabe4edc675133aacafb`**. Eltern
  `238cbdaee1eab859b7e12cbd097abcbc35126e74` (Sicherungscommit mit exakt 22 Dateien)
  und `f793247`. Alle vier früheren lokalen Commits und Arbeiten erhalten.
- Vor diesem Pausenauftrag war der versionierte Arbeitsbaum sauber; einzig
  `docs/PRD_v1.1_backup.md` bewusst unversioniert und bytegleich. Dieser Nachtrag
  und NEXT-START bleiben **zusätzlich uncommittiert**. Kein dritter lokaler Commit
  aus den bereits vollständig ausgeführten zwei Commitfreigaben ableiten.
- **Lokale und Remote-Modusdatei traceable/Revision 3**, Generierung false,
  Serienstart null, Serienfreigabe false, offizielles Archiv leer. 40 Testwerke
  separat abgenommen. Keine Kunst-/Generator-/Archivänderung und keine neue Designrunde.
- Zehn Werkbuch-Designpakete bereits positiv gesichtet, lokal gesichert und
  integriert, aber **noch nicht veröffentlicht**. Öffentliche Pages-Galerie zuletzt
  auf `f793247` mit bisherigem Design. CI/Pages erfolgreich, Generierung übersprungen;
  öffentliches HTML und vier Startassets gegen isolierten Remote-Build geprüft.
  Keine neue Remote-/Liveprüfung in diesem reinen Pausenauftrag behaupten.
- Liveworker `https://evolvera-admin.alexander-brocker.workers.dev` zuletzt Version
  `08317969-9743-4a86-84c2-a57afd3b7e75`. Login, Abmelden/Neuanmeldung und echte
  Modusrunde traceable/1 → free/2 → traceable/3 bestätigt. Zusätzliche Konfliktanzeige
  beim Hinwechsel nicht abschließend erklärt; gültiger Moduscommit nachgewiesen.
  Snapshot-Testfehler gezielt auf GitHub behoben. Details in `operator-form-fix.md`
  und `operator-mode-test.md`. Kein weiterer Worker-Upload erforderlich.
- Galerie-`adminOrigin:null` und versionierter Workerstandard bewusst deaktiviert;
  Liveworker separat über ignorierte Vorlage bereitgestellt. Anmeldung nicht als Demo
  darstellen. Nächstes Arbeitspaket: nach gemeinsamer Bestandssichtung den Galerie-Link
  zum geprüften Betreiberworker und die separate Veröffentlichung des abgenommenen
  Werkbuch-Designs vorbereiten. Noch keine Publikationsfreigabe; zuerst den vollständigen
  konkreten Umfang prüfen und vorlegen. Kein Serienstart daraus ableiten.
- Anbieterprüfung und Datenschutzfassung `2026-11-03.1` abgeschlossen/dokumentiert;
  `providerReviewedOn:2026-11-03`. Keine neue allgemeine Vertrags- oder Secret-Runde.
  Private Originaldateien außerhalb des Repositories unter
  `~/.evolvera-operator-setup/` erhalten, keine Werte ausgeben oder erneut anfordern.
  Befristeter Cloudflare-Verwaltungstoken läuft **04.11.2026, 23:59:59 MEZ** ab.
  Morgen vor einer nötigen Verwendung Zeit/Gültigkeit und Zielzustand lesend prüfen;
  keinen Ablauf umgehen, keine Rechte oder neuen Tokens ungefragt einrichten.
  Für die nächste Galerie-/Pages-Vorbereitung keinen Worker-Upload erzwingen.
- Letzter vollständiger Nachweis im tatsächlichen zusammengeführten Stand vor dem
  Mergecommit: `check:publication` Exit 0, `npm run check` mit **165 Tests**, Datenprüfung,
  Build/Worker-Dry-Run erfolgreich; echter lokaler `worker:test-runtime` erfolgreich;
  `test:browser` am gebauten Stand mit `CI=true`: **68 bestanden**, sechs bewusste
  Doppelaufruf-Skips, sechs Kunstreferenzen unverändert. Ergebnisdokumentation danach
  gezielt format-/diffgeprüft. Node 24.21.0 gemäß `.nvmrc`, Lockfile unverändert.
  Safari/Firefox, reale Geräte/Safe-Area, umfassende WCAG-/Sitzungs-/Negativfallabnahme
  bleiben offen. Temporäre Kopien/Protokolle unter `/private/tmp` sind nicht dauerhaft
  garantiert; erforderliche Nachweise stehen in den Projektberichten.

In diesem Pausenschritt ausschließlich HANDOFF und NEXT-START aktualisiert.
`npm run check` erneut vollständig erfolgreich mit **165 Tests**, Datenprüfung,
Build und deaktiviertem Worker-Dry-Run; Format-/Diff-/Backupprüfung erfolgreich.
Keine neue Browser-/Runtime-Suite für die reine Dokumentation; deren letzter
Nachweis stammt aus dem tatsächlichen Integrationsschritt vor `53b7521`.
Keine neue GitHub-/Cloud-Zustandsprüfung, keine weiteren Commits oder Veröffentlichungen.

## Vorheriger Stand – 03.11.2026, lokaler Stand zusammengeführt

Betreiber hat genau die zwei vorgelegten lokalen Commits mit **„Freigabe erteilt“**
beauftragt; Push/Deployment bleiben ausgenommen. Zuerst Sicherungscommit
**`238cbdaee1eab859b7e12cbd097abcbc35126e74`** mit exakt 22 benannten Dateien
erstellt. Alle vorherigen vier lokalen Commits und Arbeiten erhalten; PRD-Backup
ausgeschlossen und bytegleich.

Danach frischer GitHub-Head-/Konfigurationsabgleich, Fetch von `origin/main` auf
**`f7932479a839a6176160eabe4edc675133aacafb`** im bestehenden Repository und
konfliktfreie Zusammenführung mit `--no-commit --no-ff`. Testfix bereits identisch;
nur die Modusdatei wurde zusätzlich bytegleich von Remote übernommen. **Auch die
reale lokale Konfiguration jetzt traceable/Revision 3.** Generierung false,
Startdatum null, Serienfreigabe false, Archiv leer, Galerie-Origin null und
versionierter Worker deaktiviert.

Abschließender lokaler Mergecommit hat die Eltern `238cbda` und `f793247`;
aktuellen Hash mit `git log -1` lesen. Keine Historienumschreibung, kein Pull/Reset
oder Force-Push. Nach Abschluss ist lokales main sechs Commits vor origin/main.
[Vollständiger Bericht und frühere isolierte Nachweise](integration-preparation.md).
Die alten Hinweise „ungefetchtes origin/main“ und „lokal Revision 1“ in den
folgenden historischen Blöcken sind erledigt.

Kein Push, Pages-/Worker-Deployment oder weiterer Moduswechsel. Die bestehende
öffentliche Galerie bleibt auf `f793247`, das neue Werkbuch-Design weiterhin lokal;
Liveworker zuletzt `08317969-9743-4a86-84c2-a57afd3b7e75`. Keine Secrets gelesen
oder verändert. PRD-Backup unversioniert erhalten.

Vor dem nächsten Arbeitspaket gemeinsam den gesicherten Stand sichten. Danach
Galerie-Link zum geprüften Betreiberworker und die separate Veröffentlichung des
bereits abgenommenen Designs vorbereiten. Keine neue Designrunde und keine
Serienfreigabe daraus ableiten.

Im tatsächlichen zusammengeführten Arbeitsbaum vor dem Mergecommit geprüft:
`check:publication` Exit 0, `npm run check` mit **165 Tests**, Datenprüfung, Build
und Worker-Dry-Run erfolgreich. `worker:test-runtime` erfolgreich;
`test:browser` am gebauten Stand mit `CI=true`: **68 bestanden**, sechs bewusste
Doppelaufruf-Skips, sechs Kunstreferenzen unverändert. Kein neuer manueller
Design-/Gerätenachweis. Ergebnisdokumentation danach gezielt format-/diffgeprüft.
Alle 22 Eingangsdateien bytegleich im Sicherungscommit erhalten; weitere
Eingangsdateien ausser freigegebener Modus-/Statusanpassung unverändert.

## Vorheriger Stand – 03.11.2026, lokale Zusammenführung isoliert geprüft

Auf „Wie geht es weiter“ den lokalen Abgleich vorbereitet, ohne Commit, Push oder
Deployment. GitHub rein lesend bestätigt: weiterhin `f793247`, drei Commits seit
`9ad1fa7`, insgesamt nur Modusdatei und Snapshot-Test verändert. Lokales HEAD bleibt
`5afbe7b` mit vier lokalen Commits und allen bisherigen uncommittierten Arbeiten.

In temporärer Kopie des vorhandenen Repositories beide vorhandenen Historien ohne
neue Commits per `git merge-tree` konfliktfrei kombiniert, alle berücksichtigten
lokalen Arbeitsdateien bytegleich überlagert und Remote traceable/Revision 3 erhalten.
Unversioniertes PRD-Backup ausgeschlossen und im eigentlichen Projekt bytegleich
erhalten. **Eigentlicher Arbeitsbaum weiterhin traceable/1; noch kein tatsächlicher Merge.**

Kombinierter Kandidat geprüft: `check:publication` Exit 0, `npm run check` mit
**165 Tests**, Datenprüfung, Build und Worker-Dry-Run erfolgreich; echter lokaler
workerd-/SQLite-Test erfolgreich; Browser am kombinierten Build **68 bestanden,
sechs bewusste Doppelaufruf-Skips**, sechs Kunstreferenzen unverändert. Nur
synthetische Daten und isolierte Test-Repositories, keine neue Designrunde.

[Vollständiger Kandidat, Prüfnachweise und genaue Dateiauswahl](integration-preparation.md).
Nächster Freigabepunkt: **genau zwei lokale Commits** – Sicherung der benannten
22 Dateien, danach kontrollierte Zusammenführung mit Remote einschließlich Revision 3
und erforderlicher Prüfungen in einem Mergecommit. Kein Push oder Deployment,
kein Galerie-Link oder Serienstart aus dieser Vorbereitung ableiten.
Die bestehende Sperre für lokale Commits bleibt bis zur ausdrücklichen Freigabe.

Nach der Vorbereitung Statusdokumente auch im isolierten Kandidaten aktualisiert
und dort Formatprüfung erfolgreich. Im eigentlichen Projekt `npm run check` nach
Dokumentation erneut erfolgreich mit **165 Tests**, Datenprüfung, Build und
deaktiviertem Worker-Dry-Run. Keine neue Browser-/Runtime-Suite nach den reinen
Dokumentationsänderungen; obige Nachweise stammen aus dem kombinierten Kandidaten.

## Vorheriger Stand – 03.11.2026, Rückwechsel traceable/3 gespeichert

Betreiber hat den einmaligen Rückwechsel free/2 → traceable/3 samt Moduscommit und
CI-/Pages-Folge mit **„ja“** freigegeben, selbst gespeichert und meldet
**„Nachvollziehbare Vererbung Revision 3“**. Lesend auf GitHub bestätigt:
[`f793247`](https://github.com/bummber/evolvera/commit/f7932479a839a6176160eabe4edc675133aacafb),
03.11.2026, **23:02:39 Uhr MEZ**, Elterncommit `75f11ae`, ausschließlich
`config/generation.json` geändert. Remote **traceable/Revision 3**, Generierung false,
Startdatum null, Serienfreigabe false. Keine Speicherung durch den Agenten.

[CI](https://github.com/bummber/evolvera/actions/runs/41727228799) und
[Pages](https://github.com/bummber/evolvera/actions/runs/41727228841) für genau diesen
Commit **erfolgreich**; Build/Deploy erfolgreich, Generierung korrekt übersprungen.
Öffentlich HTTP 200, HTML und vier initiale Assets bytegleich zum isolierten
Remote-Build mit traceable/3; Archiv weiter leer. Remote-main und Seriengates erneut
lesend bestätigt. Keine neue manuelle Browser-/Geräteabnahme.
[Vollständiger Modusbericht](operator-mode-test.md).

Lokales HEAD `5afbe7b`, vier lokale Commits seit `9ad1fa7`, ungefetchte
`origin/main`-Referenz weiterhin `9ad1fa7`. Tatsächliches Remote inzwischen drei
Commits weiter (Hinwechsel, Testfix, Rückwechsel). Lokale Modusdatei weiter
traceable/1; **Remote-Revision 3 beim späteren Abgleich erhalten**. Alle bisherigen
Arbeiten und PRD-Backup erhalten. Kein lokaler Commit/Push/Merge/Reset, kein
Worker-Update oder Serienstart aus diesem Prüfschritt.

Nach Abschluss der Nachprüfung nächsten Arbeitsschritt gemeinsam sichten:
lokalen Stand mit Remote-Änderungen geordnet zusammenführen und separat eine
Veröffentlichung des bereits abgenommenen Werkbuch-Designs vorbereiten.
Keine neue Designrunde und keine implizite Publikationsfreigabe.

Nach Statusdokumentation `npm run check` erneut erfolgreich mit **165 Tests**,
Format/Lint/Typen, Datenprüfung, Build und deaktiviertem Worker-Dry-Run.
Keine neue lokale Browser-/Runtime-Suite für die reine Dokumentationsänderung;
GitHub-Läufe und öffentliche HTTP-/Byteprüfungen sind die neuen externen Nachweise.

## Vorheriger Stand – 03.11.2026, gezielter CI-Testfix veröffentlicht

Betreiber hat ausschließlich den Ein-Datei-Testfix samt CI-/Pages-Folge mit
**„Freigabe erteilt“** beauftragt. Einmalig via GitHub-Contents-API als
[`75f11ae`](https://github.com/bummber/evolvera/commit/75f11aed4481a56b67ece6bdff67354053857ab6)
übernommen; Elterncommit `4f1186f8280d9db25b261a9de13dc081cd35e060`.
Vorher frischer Head-/Datei-SHA-Abgleich, danach genau eine geänderte Datei
`tests/evolution.test.ts` und bytegleicher geprüfter Inhalt bestätigt.

Keine lokalen Design-/Worker-/Dokumentationsdateien mit veröffentlicht, kein
weiteres Worker-Deployment. Modusdatei auf GitHub bytegleich: **free/Revision 2**,
Generierung aus, Startdatum null. Lokale Modusdatei weiter traceable/1.
[CI](https://github.com/bummber/evolvera/actions/runs/41726299381) und
[Pages](https://github.com/bummber/evolvera/actions/runs/41726299386) **erfolgreich**
für genau diesen Commit. Pages-Build/Deploy erfolgreich, Generierungsschritt korrekt
übersprungen. Öffentliche Pages-GETs HTTP 200; HTML und vier initiale Assets bytegleich
zum isolierten Remote-Build mit free/2 und Testfix, offizieller Index weiter leer.
Remote-main und unveränderte Modusdatei danach erneut lesend bestätigt.
[Vollständiger Bericht](operator-mode-test.md).

Lokales HEAD `5afbe7b` und alle Arbeiten erhalten, keine lokale Git-Mutation;
`origin/main` weiter ungefetchter Stand `9ad1fa7`, tatsächliches Remote jetzt zwei
Commits weiter. Nicht blind pullen, zurücksetzen oder force-pushen. Kein weiterer
Moduswechsel, Rückwechsel oder Serienstart aus dieser Freigabe ableiten.

Nach Statusdokumentation lokal `npm run check` erneut erfolgreich mit **165 Tests**,
Format/Lint/Typen, Datenprüfung, Build und deaktiviertem Worker-Dry-Run. Keine neue
lokale Browser-/Runtime-Suite für diese reine Dokumentationsänderung. Erfolgreiche
GitHub-Läufe und HTTP-/Bytevergleich sind die neuen externen Nachweise.

## Vorheriger Stand – 03.11.2026, free/2 gespeichert, CI-Testfix lokal

Betreiber meldet Speicherkonflikt und bestätigt nach erneutem Laden **„Maximale
Freiheit Revision 2“**. GitHub ausschließlich lesend geprüft: `main` jetzt
`4f1186f8280d9db25b261a9de13dc081cd35e060`, Commit 03.11., 22:45:47 Uhr MEZ,
nur `config/generation.json` geändert. **Remote: free/Revision 2**; Generierung false,
Startdatum null, Serienfreigabe false, offizieller Index leer. Kein weiterer
Speicherversuch oder Rückwechsel durch den Agenten; keine Freigabe dafür abgeleitet.

Konfliktursache nicht abschließend nachgewiesen; ein zweites Absenden der alten
Revision ist plausibel, aber nicht als Tatsache dokumentiert. Der Moduscommit selbst
ist nachgewiesen. Beide ausgelösten Workflows scheitern an einem Test, der die echte
Betreiberkonfiguration übernimmt, aber fest traceable/1 erwartet. Pages-Deploy wurde
übersprungen, bisherige Veröffentlichung bleibt bestehen.

Lokal nur `tests/evolution.test.ts` auf feste synthetische Einstellungen umgestellt.
Keine Generator-/Kunst-/Archiv-/Worker- oder Konfigurationsänderung in diesem Schritt.
Auf altem Remote-Code in isoliertem Git-Repository mit synthetischem free/2 exakt
reproduziert; nach dem Testfix 131 Tests, Build/Datenprüfung, separater Worker-Dry-Run,
Runtime und 32 Browserfälle erfolgreich. Danach synthetisch traceable/3: 131 Tests
erfolgreich. Relativer Worker-Ausgabepfad im isolierten Gesamtcheck zunächst blockiert,
separater absoluter Ausgabepfad innerhalb des Testrepos erfolgreich.
[Vollständige Nachweise und konkreter Freigabevorschlag](operator-mode-test.md).

Abschließend im aktuellen Projekt `npm run check` erfolgreich: **165 Tests**,
Format/Lint/Typen, Datenprüfung, Build und deaktivierter Worker-Dry-Run.
Keine neue aktuelle Browser-/Runtime-Suite für die reine Test-/Dokumentationsänderung;
die oben genannten neuen 32 Browserfälle/Runtime stammen ausdrücklich aus dem
isolierten alten Remote-Code. Format-/Diff-/Backupprüfung erfolgreich.

**Testfix noch nicht auf GitHub.** Nächster gesonderter Vorschlag: ausschließlich
die eine Testdatei auf Remote-main übernehmen, samt einem Commit und möglichen
CI-/Pages-Läufen. Keine lokale Design-/Worker-Veröffentlichung, kein Modusrückwechsel
oder Serienstart daraus ableiten. Bis dahin nicht erneut speichern.

Lokales HEAD weiter `5afbe7b`, reale lokale Konfiguration weiter traceable/1.
Die lokale `origin/main`-Referenz bleibt ungefetchter Stand `9ad1fa7`; tatsächliches
Remote ist nun einen Moduscommit weiter, lokale vier Commits und uncommittierte
Arbeiten vollständig erhalten. Kein Pull/Reset/Merge/Commit/Push ausgeführt.

## Vorheriger Stand – 03.11.2026, Live-Logout bestätigt

Nach Veröffentlichung des Formular-Fixes hat der Betreiber auf den vorgelegten
Testablauf (Einstellungen frisch laden, abmelden, erneut laden, dann neu anmelden)
mit **„Funktioniert“** geantwortet. Der Abmelde-/Neuanmeldetest ist damit durch den
Betreiber bestätigt. Aktive zuletzt geprüfte Cloudversion bleibt
`08317969-9743-4a86-84c2-a57afd3b7e75`; kein weiteres Deployment erforderlich.

Dieser Nachtrag dokumentiert ausschließlich die Rückmeldung, keine eigene
Sitzungseinsicht oder neue Cloudprüfung. Die frühere Logoutstörung ist für diesen
Praxisablauf behoben bestätigt. Umfassende Sitzungsabnahme, Ablauf, Konflikte,
negative Cloud-Authentifizierungsfälle und Safari/Firefox bleiben offen.

Echte Modusspeicherung bleibt ungeprüft und nicht freigegeben; ein solcher Test
kann Git-Commits und Pages-Läufe auslösen und wird vor Durchführung gesondert
vorgelegt. Nächsten Arbeitsschritt gemeinsam sichten. Kein Commit/Push,
Pages-Update, Tokenwiderruf oder Serienstart aus der Rückmeldung ableiten.
Generierung false, Serienstart null, Serienfreigabe false, traceable/Revision 1,
leeres offizielles Archiv und Galerie-Origin null unverändert. Alle Arbeiten erhalten.

Für diesen reinen Dokumentationsnachtrag `npm run check` erneut erfolgreich mit
**165 Tests**, Datenprüfung, Build und deaktiviertem Worker-Dry-Run. Keine externe
Abfrage und keine neue Browser-/Runtime-Suite; Format-/Diff-/Backupprüfung erfolgreich.

## Vorheriger Stand – 03.11.2026, Formular-Fix veröffentlicht

Betreiber hat das konkrete Worker-Code-Update mit **„Freigabe erteilt“** beauftragt.
Einmalig auf dem bestehenden `evolvera-admin` ausgeführt, am **03.11.2026 um
22:38 Uhr MEZ**, Exit 0. Aktive Version `08317969-9743-4a86-84c2-a57afd3b7e75`,
100 Prozent Traffic; Deployment-ID `7b452a7b-678c-4444-a98c-e82f46ff8d85`.
[Bericht, Ursache, Tests und Grenzen](operator-form-fix.md).

- Vorher Token/Gültigkeit, erwartete alte Liveversion, Variablen, Secret-Bindings,
  SQLite und Logging nur lesend bestätigt. Token aktiv bis 04.11.2026, 23:59:59 MEZ.
- Nur Code mit vorhandener ignorierter Vorlage hochgeladen, keine Secretdatei
  gelesen/hochgeladen und keine Rotation. Danach beide bisherigen Secret-Bindings,
  **derselbe SQLite-Namespace**, Migration `v1`, Variablen und Laufzeitdatum bestätigt.
  workers.dev aktiv; Preview URLs/Logpush aus, keine Tail-Consumer, Observability
  weiterhin deaktiviert/API `null`. Wrangler-Dateilogs und Telemetrie aus.
- `/health`, `/privacy`, `/imprint` per öffentlichem curl-GET: jeweils HTTP 200,
  keine Cookies, `no-store`, `no-referrer` und Schutzheader bestätigt. Health bereit;
  Rechtstextfragmente exakt gleich zur durchgesehenen Fassung `2026-11-03.1`.
- **Echter Logout des korrigierten Workers noch offen.** Betreiber soll die
  Einstellungen frisch laden, abmelden und erneut laden: danach muss die
  Anmeldeansicht erscheinen. Anschließend selbst erneut anmelden, nichts speichern.
  Keine Sitzung/Cookies/Codes vom Agenten gelesen, kein Live-Modusschreibtest.
- Kein Commit/Push, Pages-Update oder Generierung. Alle lokalen Arbeiten erhalten;
  HEAD `5afbe7b`, vier lokale Commits vor bekanntem `origin/main`, kein GitHub-Abgleich.
  Galerie-Origin null; Generierung false, Startdatum null, Serienfreigabe false,
  traceable/Revision 1 und offizielles Archiv leer. Private Originaldateien erhalten.

Der vorige Reparaturschritt prüfte unveränderten Code mit 165 Tests, echtem lokalen
workerd/SQLite und 68 bestandenen Browserfällen (sechs bewusste Doppelaufruf-Skips).
Dieses Deployment ändert daran keine Implementierung. Die hier neue Cloudprüfung
ist ausschließlich lesend; umfassende Sitzungsabnahme und Safari/Firefox bleiben offen.

Nach der Deployment-Dokumentation `npm run check` erneut vollständig erfolgreich
mit **165 Tests**, Datenprüfung, Build und deaktiviertem Worker-Dry-Run.
Keine neue Browser-/Runtime-Suite; deren Nachweis stammt aus dem Reparaturschritt.
Dateivergleich seit Beginn dieses Deploymentauftrags: ausschließlich die fünf
zugehörigen Statusdokumente geändert, keine Dateien gelöscht; Format-/Diff- und
bytegleiche PRD-Backupprüfung erfolgreich.

## Vorheriger Stand – 03.11.2026, Logoutfehler lokal behoben

Nach erfolgreichem Login meldet der Betreiber beim Abmelden „Vorgang nicht bestätigt.“;
„Einstellungen neu laden“ zeigt die weiterhin gültige Sitzung. **Kein erfolgreicher
Logout.** Lokal mit echtem Chromium reproduziert: native Formular-POSTs unter
`no-referrer` senden `Origin:null`; die bisherige Originprüfung weist sie mit
HTTP 403 ab, bevor ein Widerruf stattfindet. Auch Modusspeicherung betroffen;
kein echter Modusschreibversuch erfolgt.

Lokal korrigiert: zusätzlich zur exakten Origin nur `Origin:null` zusammen mit
`Sec-Fetch-Site:same-origin`, `Sec-Fetch-Mode:navigate` und
`Sec-Fetch-Dest:document` akzeptieren. Sitzung und CSRF bleiben verpflichtend,
`no-referrer` und Datenschutzfassung unverändert. Neue negative Unitfälle,
workerd-/SQLite-Nachweise und native Browserformulare mit synthetischen Daten.
[Ursache, Prüfumfang und konkretes Update](operator-form-fix.md).

Tatsächlich geprüft: `npm run check` mit **165 Tests**, Datenprüfung, Build und
Worker-Dry-Run erfolgreich; `worker:test-runtime` einschließlich Formularlogout
und abgewiesener fremder Herkunft erfolgreich. `test:browser` am gebauten Stand:
**68 bestanden, sechs bewusste Doppelaufruf-Skips**, sechs Kunstreferenzen unverändert.
Aktive Upload-Vorlage mit synthetischen Secrets erneut per Dry-Run erfolgreich.
Keine neue Cloudprüfung; Browsernachweis Chromium Desktop/320px, nicht Safari/Firefox.

**Korrektur noch nicht veröffentlicht.** Cloudworker unverändert; bis zum
freigegebenen Update keinen Modus speichern. Nächster Freigabepunkt ist nur das
beschriebene Code-Update mit bestehenden Secrets/Speicher, danach lesende
Health-/Rechtstextprüfung und Logouttest durch den Betreiber. Kein Commit/Push,
Pages-Update oder Serienstart. Vorhandene Arbeiten und bytegleiches PRD-Backup
erhalten. HEAD weiter `5afbe7b`, vier lokale Commits vor bekanntem `origin/main`;
keine Remoteabfrage in diesem Reparaturschritt.

## Vorheriger Stand – 03.11.2026, Betreiberlogin bestätigt

Der Betreiber meldet: **„Die Authorisierung per Github war erfolgreich. Ich sehe
die Einstellungen und habe nichts gespeichert“**. Damit ist der erste echte Login
bis zur Einstellungsansicht durch den Betreiber bestätigt. Kein eigener Zugriff
des Agenten auf Sitzung, Cookies, Callback-Code oder Tokens; keine Geheimnisse
angefordert oder ausgegeben. Laut vorhandener Implementierung setzt die sichtbare
Einstellungsansicht auch das erfolgreiche Lesen der GitHub-Moduskonfiguration voraus.
Dies ist ein positiver Praxisnachweis aus der Betreiberbestätigung, keine neue
automatisierte Cloudprüfung und keine umfassende Sitzungsabnahme.

Kein Modus gespeichert; kein Speichertest oder weiterer Pages-Lauf beauftragt.
Abmelden/Widerruf, Ablauf, Konflikte und reale negative Authentifizierungsfälle
bleiben offen. Nächsten Arbeitsschritt gemeinsam sichten; eine Modusspeicherprüfung
mit möglichem Git-Commit/Pages-Lauf benötigt einen passenden weiteren Auftrag.
Galerie-Veröffentlichung, Commit/Push, Tokenwiderruf, Generierung und Serienstart
sind aus dieser Rückmeldung nicht freigegeben. Alle bisherigen Arbeiten erhalten;
nur die lokale Statusdokumentation aktualisiert. Seriengates unverändert gesperrt.

Für diesen Statusnachtrag `npm run check` erneut vollständig erfolgreich mit
**155 Tests**, Datenprüfung, Build und deaktiviertem Worker-Dry-Run. Keine externe
Abfrage, neue Bereitstellung oder Browser-/Runtime-Suite; Implementierung unverändert.
Format-/Diffprüfung erfolgreich, PRD-Backup bytegleich erhalten.

## Vorheriger Stand – 03.11.2026, Worker veröffentlicht

Der Betreiber hat die konkret vorgelegten drei Schritte mit **„Ich gebe die Schritte
frei“** beauftragt: erstmaliger gemeinsamer Worker-/Secret-Upload, SQLite-Speicher
und Anmeldeaktivierung nur für `bummber`, anschließend lesende Nachprüfung.
Diese Freigabe wurde ausgeführt; **keinen weiteren Erstupload wiederholen**.

- Neuer `evolvera-admin` unter
  `https://evolvera-admin.alexander-brocker.workers.dev`, Deployment am
  **03.11.2026 um 22:12 Uhr MEZ**. Deployment-ID
  `ea0224e4-267b-4605-bb03-b6ccc8a09080`, aktive Version
  `86dadc05-c9fd-4a9c-ab23-15a3494a58ee` mit 100 Prozent Traffic.
- Vorher erneut ausschließlich GET: Token aktiv bis **04.11.2026, 23:59:59 MEZ**,
  Zielworker noch nicht vorhanden, erwartete Account-Subdomain. Danach einmaliger
  Upload mit projektlokalem Wrangler 4.154.0 und der bestehenden ignorierten Vorlage
  `work/operator-deploy/wrangler.jsonc`; beide echten Secrets gemeinsam über die
  geschützte externe JSON-Datei. Wrangler-Dateilogs und Telemetrie deaktiviert;
  keine Secretwerte oder rohen Wrangler-Ausgaben ausgegeben. Exit 0.
- Cloudzustand lesend bestätigt: genau ein Worker; beide Secret-Bindings vorhanden,
  Variablen entsprechen der Vorlage, feste Betreiber-ID `46008719`, Binding
  `SESSIONS`/Klasse `Sessions`, SQLite-Namespace, Migration `v1`, Laufzeitdatum
  `2026-10-28`. workers.dev aktiv, Preview URLs aus, Logpush aus, keine Tail-Consumer.
  Deaktivierte Observability wird von der API als fehlendes Feld beziehungsweise
  `null` zurückgegeben, nicht als explizites `false`. Gegen separate Script-Settings
  und die Behandlung fehlender Observability im installierten Wrangler geprüft;
  keine zusätzliche Änderung oder zweites Deployment erforderlich.
- Öffentliche GETs auf `/health`, `/privacy`, `/imprint`: jeweils **HTTP 200**,
  keine Cookies, `no-store`, `no-referrer` und Sicherheitsheader bestätigt.
  Health meldet `configurationReady:true`. Rechtstextfragmente SHA-256-gleich zur
  lokalen, durchgesehenen gemeinsamen Fassung `2026-11-03.1`; kein Entwurfshinweis.
  Alle drei Seiten zusätzlich im nativen Browser sichtbar geprüft. Python-urllib
  erhielt zuvor Cloudflare 1010/HTTP 403; normale Browsernavigation und curl
  funktionieren. Keine Schutzregel abgeschwächt.
- Echten Login **nicht gestartet**, keine OAuth-/Sitzungsabnahme und kein
  Modusspeichertest behauptet. Nächster Schritt ist der direkte Login durch den
  Betreiber über `/login`; noch keinen Modus speichern. GitHub-App-Schlüsselpaar,
  Callback und echte Sitzungen sind erst damit praktisch nachweisbar.
- `main`/HEAD `5afbe7b`, vier lokale Commits vor bekanntem `origin/main` erhalten;
  kein neuer Remoteabgleich, Commit oder Push. Alle vorhandenen Arbeiten erhalten.
  Nur Dokumentation zum erfolgten Upload fortgeschrieben. Versionierter
  Workerstandard bleibt deaktiviert; Galerie-`adminOrigin:null`. Kein Pages-Update.
- Generierung `false`, Serienstart `null`, `seriesAuthorized:false`, Modus
  `traceable`, Revision 1, offizielles Archiv leer. Die 40 Testwerke bleiben separat
  abgenommen. Keine Kunst-, Generator-, Archiv-, UI- oder Sitzungscodeänderung.
- Private Originaldateien nicht überschrieben oder gelöscht. Der temporäre Token
  bleibt bis zum dokumentierten Ablauf unverändert; Aufräumen/Widerruf ist ein
  gesonderter Betreiberauftrag, keine neuen Zugangsdaten anfordern.

[Uploadbericht und Prüfgrenzen](operator-first-upload.md),
[aktueller Wiedereinstieg](NEXT-START.md). Frühere offene Uploadfreigaben und
Erstupload-Anweisungen in den folgenden historischen Blöcken sind erledigt.

Abschließend `npm run check` vollständig erfolgreich: Format/Lint/Typen,
**155 Tests**, Daten-/Vorschauprüfung, Build und Worker-Dry-Run des deaktivierten
Projektstandards. `check:publication` unmittelbar vor dem Upload erfolgreich.
Keine neue Browserregressions- oder synthetische Worker-Runtime-Suite, da nur
Dokumentation geändert wurde; die drei öffentlichen Worker-Seiten wurden wie oben
beschrieben live geprüft. Letzter lokaler Runtime-/Galerie-Browsernachweis bleibt
der Anbieterprüfschritt mit 66 Browserfällen und sechs bewussten Doppelaufruf-Skips.
Safari/Firefox, echte Geräte/Safe-Area, umfassende WCAG-Abnahme und Cloud-Login offen.

## Vorherige Chat-Übergabe – 03.11.2026, vor Uploadfreigabe

Auf Betreiberwunsch aktuellen Stand und Startprompt für einen neuen Chat festhalten.
**Dieser Übergabeauftrag erteilt keine Upload-/Aktivierungsfreigabe.** Es wurde zuvor
konkret um diese Freigabe gebeten, der Betreiber hat stattdessen die Übergabe gewünscht.
Im neuen Chat an genau diesem Punkt fortsetzen; keine neue Design-, Vertrags- oder
Secret-Eingaberunde beginnen. [Kopierbarer Startprompt](NEXT-START.md).

- Bestehendes Projekt `/Users/abrocker/ai_o_projects/evolvera`, `main`, HEAD
  **`5afbe7b`**, vier lokale Commits vor dem bekannten `origin/main` (`9ad1fa7`).
  `origin` bleibt `https://github.com/bummber/evolvera.git`. Kein neuer Remoteabgleich.
  Die zehn positiv gesichteten Werkbuch-Pakete sind in `5afbe7b` lokal gesichert;
  das Werkbuch-Design ist nicht veröffentlicht. Die nachfolgenden Anbieter-/Upload-
  Vorbereitungen liegen **uncommittiert** vor, einschließlich `provider-review.md`
  und `operator-first-upload.md`. Sämtliche Änderungen und unversionierten Dateien
  erhalten. PRD-Backup unversioniert und bytegleich; nicht aufnehmen/formatieren.
- Lokale Anbieterprüfung abgeschlossen, `providerReviewedOn:2026-11-03`;
  Betreiber-Datenschutzfassung `2026-11-03.1` mit bestätigter Textdurchsicht.
  `npm run check:publication` zuletzt **Exit 0**. Keine alte Begrüßungsmail oder
  zusätzliche Vertragsurkunde verlangen. Nachweise/Grenzen in [provider-review.md](provider-review.md).
  Keine anwaltliche Freigabe oder vollständige persönliche DPA-Lektüre behaupten.
- GitHub App ist registriert und nur auf `bummber/evolvera` installiert.
  Der Betreiber hat beide GitHub-App-Geheimnisse lokal geschützt abgelegt:
  `~/.evolvera-operator-setup/worker-secrets.json`. Befristeter Cloudflare-Zugang:
  `~/.evolvera-operator-setup/cloudflare-auth.json`. Beide Dateien außerhalb von Git;
  0700/0600 und erwartete Struktur ohne Wertausgabe geprüft. Keine Secrets erneut
  anfordern oder anzeigen; kein `cat`, kein Debugtrace, keine Werte in Befehlsargumenten.
- Token-Policy vor manueller Erstellung im Browser geprüft: ausschließlich
  **Workers Admin im Zielkonto**. Echte lesende API-Prüfung danach: Token active,
  Ablauf **04.11.2026 23:59:59 MEZ**, 0 Worker, erwartete Account-Subdomain.
  Im neuen Chat Uhrzeit/Ablauf sowie aktuellen Zielzustand erneut nur lesend prüfen.
  Vorhandenen gültigen Token nutzen, abgelaufenen nicht umgehen; MCP bleibt lesend.
- Der versionierte Workerstandard ist **deaktiviert**. Die separate ignorierte
  Upload-Vorlage `work/operator-deploy/wrangler.jsonc` ist synthetisch per Dry-Run
  geprüft und sieht die direkte Anmeldeaktivierung vor. `synthetic-secrets.json`
  dort ist ausschließlich Testmaterial, niemals für einen echten Upload verwenden.
  Reale Dateien ausschließlich über geschützte Tool-Eingabe verwenden. Lokale
  Runtime-/Auth-Tests bleiben isoliert und verwenden ausschließlich synthetische Daten.
  Echte lesende Anbieterprüfungen sind davon getrennt.
- Bereits konkret vorgelegter Umfang: neuen `evolvera-admin` unter
  `https://evolvera-admin.alexander-brocker.workers.dev` samt beiden GitHub-App-Secrets
  und SQLite-Sitzungsspeicher bereitstellen, Anmeldung nur für Betreiber `bummber`
  aktivieren; danach Health und öffentliche Rechtstexte lesend prüfen. **Offene
  Betreiberfreigabe für genau diesen Upload-/Aktivierungsschritt.** Keine Galerie-
  Veröffentlichung oder Modus-Speichertests daraus ableiten; Moduscommits auf `main`
  können Pages auslösen. Details in [operator-first-upload.md](operator-first-upload.md).
- Letzter tatsächlicher Prüfstand: `npm run check` mit **155 Tests**, Datenprüfung,
  Build und Worker-Dry-Run; im Anbieterprüfschritt zudem lokaler
  `npm run worker:test-runtime` erfolgreich und `npm run test:browser` mit **66
  bestanden, sechs bewussten Doppelaufruf-Skips**. Sechs Kunstreferenzen unverändert;
  100 Seiten-/Breitenkombinationen ohne horizontalen Dokumentüberlauf. Keine neue
  manuelle Bildsichtung. Safari/Firefox, reale Geräte/Safe-Area, umfassende WCAG-
  Abnahme und echte Anmeldung bleiben offen; Evolution zeigt Werk und geladene Eltern.
- Generierung `false`, Startdatum `null`, `seriesAuthorized:false`, Modus `traceable`,
  Revision 1, offizielles Archiv leer. Kunstabnahme der 40 Testwerke bleibt separat
  erhalten. Galerie-Origin null; kein Worker-Upload, Git-Push oder Tarifwechsel.

In diesem Übergabeschritt ausschließlich HANDOFF und NEXT-START aktualisiert.
`npm run check` erneut vollständig erfolgreich mit **155 Tests**, Datenprüfung,
Build und Worker-Dry-Run; Format-/Diff-/Backupprüfung erfolgreich. Keine neue
Browser-/Runtime-Suite für die reine Dokumentation; deren letzter Nachweis ist oben
ausdrücklich zugeordnet.
Keine neuen Commits, externen Aufrufe, Ressourcen, Rechte oder Deployments.
Temporäre Helfer und generierte Typen unter `/private/tmp` sind nicht dauerhaft
garantiert. Die private Secret-Ablage liegt dagegen im Benutzerverzeichnis und ist
kein Projektartefakt; vorhandene Dateien vor einer Neuerzeugung ohne Wertausgabe prüfen.

## Vorheriger Stand – Uploadzugang lesend geprüft am 03.11.2026

Betreiber bestätigt lokal abgelegten Cloudflare-Token. Ordner-/Dateirechte 0700/0600,
Eigentümer, Struktur und Zielkonto-Zuordnung ohne Wertausgabe geprüft. Ausschließlich
GET-Prüfungen mit dem echten Token: **active**, gültig bis **04.11.2026 23:59:59 MEZ**,
**0 Worker**, `evolvera-admin` noch nicht vorhanden; Account-Subdomain passt.
`npm run check:publication` erneut Exit 0. Kein externer Schreibaufruf.
[Vollständiger Umfang und Prüfgrenzen](operator-first-upload.md#lesende-vorprüfung-mit-dem-bereitgestellten-token).

Vorbereiteter nächster Auftrag: neuen `evolvera-admin` mit beiden geschützten GitHub-
App-Secrets, SQLite-Sitzungsspeicher und öffentlicher workers.dev-Route hochladen,
direkte Betreiberanmeldung aktivieren, danach Health/Rechtstexte lesend prüfen.
**Diesen Upload-/Aktivierungsauftrag noch nicht erteilt.** Galerie-Push und echte
Modusspeichertests mit möglichem Pages-Lauf sind ausgenommen. Keine neue Serie oder
Generierung; übrige Gates erhalten. Vor Upload Zielzustand frisch lesen.
Änderungen weiterhin lokal uncommittiert; kein Push/Deployment oder neue MCP-Rechte.
Token und GitHub-App-Secrets nie im Chat, Git, Logs oder lokalen Tests verwenden.
Die strukturelle Prüfung und die genannten echten lesenden Anbieteraufrufe sind
keine synthetischen Runtime-Tests und kein Login-Nachweis.

## Vorheriger Stand – Secret-Ablage bestätigt, Upload vorbereitet am 03.11.2026

Betreiber meldet „Die lokale Secret-Datei ist erstellt“. Ordner 0700, Datei 0600,
Eigentümer und erwartete JSON-/PKCS#8-Hüllenstruktur ohne Wertausgabe geprüft.
Keine echte Authentifizierung oder Verwendung der Secrets in lokalen Tests.
[Konkrete Upload-Vorlage, Tokenumfang und Prüfgrenzen](operator-first-upload.md).

Die separate Vorlage unter ignoriertem `work/operator-deploy/` ist synthetisch per
Worker-Dry-Run geprüft und sieht nach gesondertem Auftrag direkte Anmeldung am
Worker vor. Der versionierte Workerstandard ist weiterhin deaktiviert; Galerie-
Origin null. Noch kein Uploadtoken vorhanden oder externe Ressource angelegt.
Vorschlag für die erstmalige Anlage: befristeter account-owned Token, nur Zielkonto,
Workers-Produktrolle Admin; anschließend Editor nur auf dem angelegten Worker.
Vor Tokenanlage den Umfang zeigen, Tokenwert ausschließlich lokal unsichtbar eingeben.
Keine neue MCP-Berechtigung, kein breites Wrangler-OAuth oder Tarifwechsel.

Anbieterprüfung und frühere Tests bleiben erhalten. Keine Commits, Pushes,
Deployments, Generierung oder Serienaktivierung. Der nächste Betreiberauftrag
muss Tokenanlage und anschließend den konkreten Upload-/Aktivierungsumfang abdecken;
Modusspeichertest mit möglichem Pages-Lauf bleibt separat. PRD-Backup erhalten.

## Vorheriger Stand – lokale Anbieterprüfung am 03.11.2026

Nach Checkpoint `5afbe7b` Konto-/Vertragsprüfung auf Fortsetzungsauftrag abgeschlossen.
Betreiber bestätigt Workers Free per Screenshot, vorhandene Subdomain und direkte
GitHub-Anmeldung bei Cloudflare; keine Begrüßungsmail vorhanden. Abschnitt 6.1
persönlich gelesen und weitere Vorbereitung gewünscht. Die öffentlichen
Self-Serve-/DPA-/Datenschutztexte und der tatsächliche Datenfluss wurden erneut
geprüft. [Nachweise und Grenzen](provider-review.md).

`providerReviewedOn:2026-11-03` lokal dokumentiert; gemeinsame Datenschutzfassung
und Textversion unverändert. Keine vollständige persönliche DPA-Lektüre oder
historische Vertragsannahme aus der Rückmeldung abgeleitet. Die Betreiberfunktion
speichert kurzlebige Anmelde-/Sitzungsdaten; die gegenteilige Annahme des Betreibers
im Chat ausdrücklich korrigiert. Keine externe Einrichtung daraus abgeleitet.

Nächster abgegrenzter Schritt nach Sichtung: sicherer GitHub-App-Schlüssel-/Secret-Ablauf
gemäß [operator-secrets.md](operator-secrets.md), gesondert konkret beauftragen.
Keine neuen Schlüssel, Secrets, Cloudflare-Schreibrechte, Workerroute, Commits,
Pushes oder Deployments in diesem Prüfschritt. Galerie-Origin null, Worker aus,
Generierung aus, Startdatum null und Serienfreigabe false unverändert.
Öffentlicher Stand nicht neu geprüft oder verändert. Die folgenden Vermerke
beschreiben die früheren Prüfstände mit damals noch offener Anbieterprüfung.

Tatsächlich geprüft: `npm run check` mit **155 Tests**, Build und Worker-Dry-Run;
`npm run worker:test-runtime` lokal mit isoliertem Speicher/synthetischen Daten;
`npm run test:browser`: **66 bestanden, sechs bewusste Doppelaufruf-Skips**, sechs
Kunstreferenzen unverändert. `npm run check:publication` jetzt **Exit 0**.
Kein Abschwächen der Gates; negative Unit-/Runtime-Fälle bleiben erhalten.
Alle Änderungen dieses Prüfschritts uncommittiert. PRD-Backup bytegleich erhalten.

## Vorheriger Stand – lokaler Werkbuch-Checkpoint am 03.11.2026

Nach dem Wiedereinstieg wurde ein ausschließlich lokaler Werkbuch-Checkpoint
vorgeschlagen: bestehende Browsersuite am gebauten Stand ausführen, Dateiauswahl
sichten und lokal sichern. Der Betreiber hat diesen nächsten Schritt mit
„Mach weiter“ beauftragt. Dies erweitert den vorherigen reinen Bestandsauftrag
um die lokale Sicherung, nicht um Push, Veröffentlichung oder externe Einrichtung.
Die positive Designsichtung bleibt abgeschlossen; keine neue Designrunde.

- Ausgangsstand erneut geprüft: bestehendes Projekt, `main`, HEAD `8a324da`,
  drei lokale Commits vor dem bekannten `origin/main`, `origin` unverändert
  `https://github.com/bummber/evolvera.git`. Kein neuer Remoteabgleich.
- Die vorhandene Werkbuch-Umsetzung einschließlich Komponenten, CSS, lokalen
  Schriftpaketen/OFL-Lizenzen, Tests und Designdokumentation wird gezielt mit
  Commit-Titel `chore: checkpoint reviewed Werkbuch design locally` gesichert.
  Den resultierenden Hash mit `git log -1` lesen. Das PRD-Backup bleibt
  unversioniert und bytegleich; Build-, Browser- und Workerausgaben bleiben ignoriert.
  In diesem Checkpoint keine Produkt-, Kunst-, Daten- oder Konfigurationsänderung;
  nur der bestehende Stand und aktualisierte Übergabedokumentation.
- Node 24.21.0/npm 12.2.0. `npm run check` erneut vollständig erfolgreich:
  Format/Lint/Typen, **155 Tests**, Datenprüfung, Produktionsbuild und lokaler
  Worker-Dry-Run. Nach dem Build `npm run test:browser`: **66 bestanden, sechs
  bewusste Doppelaufruf-Skips**. Sechs unveränderte Kunstreferenzen bestanden;
  100 Seiten-/Breitenkombinationen bei 320/390/768/1024/1440 px ohne horizontalen
  Dokumentüberlauf, externe Requests oder `img/svg/canvas`. Tastatur/Fokus,
  lange Titel, Reduced Motion und Menügrenze erneut automatisiert geprüft.
  Keine neue manuelle Bildsichtung oder Designabnahme daraus ableiten.
- Worker-/Sitzungscode unverändert; kein separater `worker:test-runtime`-Lauf.
  Der bestehende Browserfall nutzte einen isolierten lokalen Worker mit
  temporärem Speicher und synthetischen Daten. Safari/Firefox, physische Geräte,
  echte Safe-Area und vollständige WCAG-Abnahme bleiben offen.
- `npm run check:publication` erneut erwarteter Exit 1, ausschließlich
  „Cloudflare-Vertrag und Kontoeinstellungen noch zu prüfen.“
  `providerReviewedOn:null`; Secrets, Worker-Bereitstellung und echte Anmeldung
  weiterhin offen. Keine externe Prüfung oder Einrichtung in diesem Schritt.
- Generierung `false`, Startdatum `null`, `seriesAuthorized:false`, Modus
  `traceable`, Revision 1 und offizielles Archiv leer. Kunstabnahme der 40
  Testwerke bleibt separat erhalten. Geschützte Kunst-/Archiv-/Daten-/Betreiber- und
  Konfigurationspfade sowie Referenzbilder gegenüber dem Ausgangs-HEAD unverändert.

Nächster Vorschlag nach gemeinsamer Sichtung des Checkpoints: die offene
Cloudflare-Vertrags-/Kontoprüfung als eigenen **lesenden** Auftrag abgrenzen
(tatsächlicher Vertragspartner, wirksame Bedingungen/DPA, Logging-Einstellungen).
Keine Vereinbarung annehmen, Rechte erweitern, Secrets erzeugen oder deployen.
Eine tatsächliche Durchsicht erst nach ihrem Nachweis dokumentieren; gegebenenfalls
Textversion und Textdurchsicht erneuern. Veröffentlichung und Betreiber-Einrichtung
bleiben eigene Aufträge. Ein Push auf `main` kann Pages starten.

## Vorheriger Wiedereinstieg nach positiver Designsichtung – 03.11.2026

Der Betreiber hat nach Abschluss von Paket 10 bestätigt: „Ich habe mir die Änderungen
angeschaut und sie sehen gut aus.“ Der lokale gestalterische Stand der **zehn
Werkbuch-Pakete ist damit positiv gesichtet**. Der anschließende Auftrag umfasst nur
die Statusdokumentation und einen Startprompt für einen neuen Chat im selben Projekt.
Keine weitere Gestaltung, Implementierung, Sicherungscommits oder Veröffentlichung
aus dieser Rückmeldung ableiten. Frühere Vorschläge zur gemeinsamen Designsichtung
in der folgenden Paketchronik sind durch diese Rückmeldung erledigt.

- Bestehender Ordner `/Users/abrocker/ai_o_projects/evolvera`, `main`, HEAD `8a324da`,
  `origin` `https://github.com/bummber/evolvera.git`. Drei lokale Commits seit dem
  bekannten `origin/main`; kein neuer Remoteabgleich. Sämtliche Designänderungen,
  Schriften, neuen Komponenten, CSS- und Testdateien liegen **uncommittiert** vor.
  Auch unversionierte Dateien erhalten; insbesondere PRD-Backup nicht aufnehmen
  oder formatieren. Dies ist eine dokumentierte Übergabe, kein neuer Git-Checkpoint.
- Letzter UI-Prüfstand aus Paket 10: **155 Tests** im Gesamtcheck; **66 Browserfälle
  bestanden, sechs bewusste Doppelaufruf-Skips**. 100 Seiten-/Breitenkombinationen
  bei 320/390/768/1024/1440 px ohne horizontalen Dokumentüberlauf, sechs unveränderte
  Kunstreferenzen. Details und Einschränkungen in [design-implementation.md](design-implementation.md#paket-10--feinschliff).
  Safari/Firefox, physische Geräte, echte Safe-Area und vollständige WCAG-Abnahme offen;
  Evolution zeigt bewusst das ausgewählte Werk mit bereits geladenen Eltern,
  kein vollständiges Gesamtarchiv-Geflecht.
- Generierung `false`, Startdatum `null`, `seriesAuthorized:false`, Modus `traceable`,
  Revision 1, offizielles Archiv leer. Die frühere Abnahme der 40 Testwerke bleibt
  unabhängig von der Designsichtung und Serienfreigabe erhalten.
- Öffentlicher Pages-Stand zuletzt dokumentiert `9ad1fa7`; das neue Werkbuch-Design
  ist ausschließlich lokal. GitHub App registriert/installiert; Secrets, Worker-
  Bereitstellung und echte Anmeldung weiterhin offen. Keine externe Einrichtung
  in diesem Dokumentationsschritt erneut geprüft.
- Textdurchsicht für die geplante Betreiber-Origin/Version bestätigt;
  `providerReviewedOn:null`. `npm run check:publication` jetzt erneut ausgeführt:
  erwarteter Exit 1, ausschließlich „Cloudflare-Vertrag und Kontoeinstellungen noch
  zu prüfen.“ Ein späterer Push auf `main` kann den vorhandenen Pages-Workflow starten;
  weder Push noch Secretbefehle oder Deployment sind aus diesem Stand freigegeben.
- In diesem Übergabeschritt nur Dokumentation geändert. `npm run check` mit 155 Tests,
  Build und Worker-Dry-Run erneut erfolgreich; Formatierung und `git diff --check`
  geprüft. Kein neuer Browser-/Worker-Runtime-Lauf, da UI/Routing und Worker unverändert.
  PRD-Backup weiterhin bytegleich; geschützte Kunst-/Daten-/Betreiberpfade unverändert.

[Kopierbarer Startprompt für den nächsten Chat](NEXT-START.md). Zunächst Bestand
prüfen und den nächsten abgegrenzten Schritt vorschlagen. Externe Voraussetzungen
und technische Restprüfungen getrennt benennen; aus der Designsichtung keine
Veröffentlichungs-, Anmelde- oder Serienfreigabe ableiten.

## Werkbuch-Designauftrag – 03.11.2026

Der anschließende ausdrückliche Designauftrag ersetzt die frühere Warteanweisung
unten: zehn Pakete planen, ausschließlich **Paket 1 (Tokens/lokale Schrift) und
2 (Preview-Leiste/Header/Desktopnavigation/Footer)** lokal umsetzen. Quelle eindeutig
`docs/design-system.md`, vollständig gelesen und nur mit Prettier formatiert.
[Umsetzungsstand, Schriftbegründung, Prüfungen und Folgeauftrag](design-implementation.md).
Die Schriftdatei wurde vor dem Einbau binär auf `wdth` 62–125 geprüft. Kunst,
Generatoren, Daten, Referenzbilder, Betreiberlogik und sämtliche Gates bleiben erhalten.
PRD-Backup unverändert und unversioniert; keine Commits, Pushes oder Deployments.
Vor **Paket 3 (mobiles Overlay und Dock)** den Stand gemeinsam sichten; kein weiterer
Designumfang aus diesem Vermerk ableiten. Externe Einrichtung weiterhin zurückgestellt.
Abschließend `npm run check` mit 149 Tests, Build und Worker-Dry-Run erfolgreich;
`npm run test:browser`: 40 bestanden, sechs doppelte Aufrufe bewusst übersprungen.
100 Ansichten über alle fünf Breiten ohne horizontalen Überlauf; Kontaktbögen und
Footer gesichtet. Sechs Kunstreferenzen unverändert bestanden. Prüfgrenzen und
Testkorrekturen stehen im verlinkten Umsetzungsvermerk.

**Anschließender Folgeauftrag:** Nach gezeigtem Stand und vorgeschlagenem Auftrag
für Paket 3 antwortete der Betreiber „ok“. Darauf ausschließlich **Paket 3** lokal
fortgesetzt: dunkles natives Details-Overlay, Fokus-/Scrollbindung, Dock unter
1000 px mit erhaltenen Testsammlungslinks, Safe-Area und Platz unter dem Inhalt.
Generatoren, Kunst, Daten, Betreiberlogik und sämtliche Gates bleiben erhalten;
keine neuen Abhängigkeiten, Commits, Pushes oder Deployments. Prüfstand und
Grenzen im [Umsetzungsvermerk](design-implementation.md#paket-3--mobiles-overlay-und-dock).
Paket 3 abschließend geprüft: `npm run check` mit 149 Tests, Build und Worker-Dry-Run;
`npm run test:browser` mit **44 bestanden, sechs bewussten Doppelaufruf-Skips**.
Alle fünf Breiten ohne horizontalen Überlauf; Overlay/Dock und Kontaktbögen gesichtet,
sechs Kunstreferenzen unverändert. Safari/Firefox, echte Geräte/Safe-Area offen.
Vor Paket 4 gemeinsam sichten und neuen abgegrenzten Auftrag entgegennehmen.

**Paket 4 anschließend ausdrücklich lokal beauftragt:** gemeinsame Buttons/Links,
Infochips/Badges, native Felder und Leer-/Fehlerzustände nach Werkbuch 7.6–7.9/7.20.
Umsetzung in separatem Shell-Baustein-CSS und vorhandenen UI-Komponenten. Texte,
Routen, Bedienelemente und Betreiber-Sperre erhalten; keine Filterfunktion, keine
neuen Abhängigkeiten, keine Kunst-/Daten-/Renderer-/Konfigurationsänderung.
Prüfungen und Grenzen im [Umsetzungsvermerk](design-implementation.md#paket-4--gemeinsame-bausteine).
Paket 4 abgeschlossen: `npm run check` mit 149 Tests, Build und Worker-Dry-Run;
`npm run test:browser`: **46 bestanden, sechs bewusste Doppelaufruf-Skips**.
Alle fünf Breiten ohne horizontalen Überlauf, Kontaktbögen und Leer-/Fehlerzustände
gesichtet; sechs Kunstreferenzen unverändert. Grenzen wie Safari/Firefox und echte
Geräte weiter offen; keine vollständige WCAG-Abnahme behauptet.
Paket 5 erst nach gemeinsamer Sichtung und neuem Auftrag. Alles weiterhin lokal,
kein Commit, Push oder Deployment; Veröffentlichung und Seriengates unverändert.

**Paket 5 anschließend lokal fortgesetzt:** Nach „es geht und sieht gut aus“ und
„ok, leg los“ ausschließlich Heute und Bühnenrahmen umgesetzt. Mobile Bühne vor
dem Text, ab 1000 px rechts; CSS-Schnittmarken, Materialetikett und tatsächliche
Generation bei vorhandenen Werken. Bestehende Leertexte/Überschriften erhalten,
Serieninfo dunkel gestaltet. Kein Countdown, keine neue Funktion oder Abhängigkeit.
ArtStage, Kunst, Daten, Referenzbilder und Betreiberlogik unverändert. Details und
Evolution behalten ihren bisherigen Aufbau. Prüfstand und Grenzen im
[Umsetzungsvermerk](design-implementation.md#paket-5--heute-und-bühnenrahmen).
`npm run check` mit 149 Tests, Build und Worker-Dry-Run erfolgreich;
`npm run test:browser`: **48 bestanden, sechs Doppelaufruf-Skips**. 100 Ansichten
über fünf Breiten ohne horizontalen Überlauf; Kontaktbögen und volle leere Heute-Seite
sowie Testwerk-Heroaufnahmen gesichtet. Alle sechs Kunstreferenzen unverändert.
Safari/Firefox, physische Geräte und echte Safe-Area bleiben offen.
Vor Paket 6 gemeinsam sichten: nächster abgegrenzter Auftrag ist Galerie und
Werkkarten, mit erhaltenen Such-/Seiten-/Sammlungs-URLs und ruhiger Kunst. Kein
neuer Filter. Alles weiterhin lokal, kein Commit, Push, Deployment oder Serienstart.

**Paket 6 danach mit „du kannst starten“ freigegeben:** Galerie und Werkkarten
lokal gestaltet. Zweispaltiger Desktopkopf, Linien am Zähler, erstes Werk der
jeweiligen Seite/Suche hervorgehoben, vier Desktopspalten und zwei versetzte mobile
Kartenspalten. Hochformatige Kartenrahmen zeigen die quadratische Kunst vollständig;
ArtRenderer unverändert. Suche, zwölf plus acht Werke, Pagination, Fehlerzustände,
Sammlungslinks und zugängliche Kartennamen erhalten. Keine zusätzliche Datenabfrage,
Filterfunktion oder neue Abhängigkeit. Prüfstand im
[Umsetzungsvermerk](design-implementation.md#paket-6--galerie-und-werkkarten).
`npm run check` mit 149 Tests, Build und Worker-Dry-Run erfolgreich;
`npm run test:browser`: **50 bestanden, sechs Doppelaufruf-Skips**. Alle fünf
Breiten und volle Galerieaufnahmen gesichtet; 100 Ansichten ohne horizontalen
Überlauf. Sechs Kunstreferenzen unverändert. Safari/Firefox und echte Geräte offen.
Nächster Vorschlag nach gemeinsamer Sichtung: Paket 7, Werkdetail mit Herkunft,
Titel-DNA und Werkdaten aus vorhandenen Werten. Kein Paket 8, keine neue Funktion.
Alles weiterhin lokal, Serie aus; kein Commit, Push oder Deployment.

**Paket 7 danach mit „Du kannst starten“ freigegeben:** Werkdetail lokal gestaltet,
mobil Bühne zuerst, auf Desktop links; Eltern-Klammer aus tatsächlichen Referenzen,
Merkmalsbelege mit A/B und dekorativen Zielwertvorschauen, Titel-DNA nur aus
gespeicherten Fragmenten. Mehrdeutige/überlappende Fundstellen bleiben unmarkiert,
Legende bleibt. Neun Werkdatenfelder unverändert und standardmäßig offen.
Keine Teilenfunktion; ArtStage, Kunst, Daten und Betreiberlogik unverändert.
Heute und Evolution behalten ihre Darstellung; keine neuen Abhängigkeiten.
[Umsetzungsstand und Grenzen](design-implementation.md#paket-7--werkdetail-herkunft-und-werkdaten).
`npm run check`: **153 Tests**, Build und Worker-Dry-Run erfolgreich;
`npm run test:browser`: **52 bestanden, sechs Doppelaufruf-Skips**. Sechs
Kunstreferenzen unverändert. Alle fünf Breiten ohne horizontalen Überlauf;
Kontaktbögen und zusätzliche ganze Detailaufnahmen gesichtet. Safari/Firefox,
physische Geräte und echte Safe-Area weiter offen.
Vor Paket 8 gemeinsam sichten: Vorschlag Evolution nach Werkbuch mit bestehender
Auswahl, tatsächlichen Beziehungen und Sammlungslinks. Kein Paket 9, keine neue
Funktion oder Generierung. Alles lokal, kein Commit, Push, Deployment oder Serienstart.

**Paket 8 danach mit „Bitte starte 8“ beauftragt:** Evolution lokal als vertikaler/
horizontaler Zopf des ausgewählten Werks mit seinen bereits geladenen Eltern.
Semantische Liste, CSS-Linien, ruhige echte Vorschauen, drei Desktopkarten und
erhaltene Auswahl/Belege/Metadaten/Nachfolger. A/B aus tatsächlichen Eltern-IDs;
abweichende Zuordnung der Werkbuch-Skizze nicht übernommen. Kein Gesamtarchiv-Laden
oder vorgetäuschter durchgehender Pfad zu den Ursprüngen. Ursprung 1/2 ohne Kanten;
Werkauswahl auch bei Ladefehler nutzbar. h1-Texte erhalten, ArtStage/Renderer unverändert.
[Umsetzung und Grenzen](design-implementation.md#paket-8--evolution).
`npm run check`: **155 Tests**, Build und Worker-Dry-Run erfolgreich;
`npm run test:browser`: **56 bestanden, sechs Doppelaufruf-Skips**. Sechs
Kunstreferenzen unverändert, 100 Ansichten über fünf Breiten ohne horizontalen
Dokumentüberlauf. Kontaktbögen und ganze Evolutionsansichten gesichtet. Safari/Firefox,
echte Geräte und Gesamtarchiv-Geflecht offen. Keine neuen Abhängigkeiten oder
Änderungen an Kunst, Daten, Konfiguration oder Betreiberlogik. Alles lokal, kein
Commit, Push, Deployment oder Serienstart.
Nach gemeinsamer Sichtung nächster Vorschlag: Paket 9, Über und Einstellungen im
Rahmen bestehender Logik. Keine neue Anmeldung, Speicherfunktion oder Generierungsschalter.

**Paket 9 danach mit „bitte starte paket 9“ beauftragt:** Über-Seite mit fünf
Kapiteln, Hash-Router-Sprungmarken und rein erklärenden HTML/CSS-Diagrammen;
Originaltexte und Überschriften erhalten. Einstellungen als Status-/Zugangsansicht
mit zwei nativen gesperrten Moduskarten aus dem tatsächlichen Konfigurationswert.
Bestehende Auth-Bedingung und Betreiber-Sperre erhalten; keine Sitzung, Speicherung
oder Generierungsschalter. Keine neuen Abhängigkeiten, Kunst-/Daten-/Backendänderung.
[Umsetzung und Prüfgrenzen](design-implementation.md#paket-9--über-und-einstellungen).
`npm run check`: **155 Tests**, Build und Worker-Dry-Run erfolgreich;
`npm run test:browser`: **60 bestanden, sechs Doppelaufruf-Skips**. Alle fünf
Breiten ohne horizontalen Überlauf, sechs Kunstreferenzen unverändert. Kontaktbögen
und ganze Informationsseiten auf Desktop/Mobil gesichtet. Sprungmarken mit Fokus,
Reload und gleichem Ziel geprüft; Moduskarten ändern beim Klick nichts. Safari/Firefox,
echte Geräte, Safe-Area und echte Betreiberanmeldung weiter offen.
Nach gemeinsamer Sichtung Paket 10 vorschlagen: Feinschliff der bestehenden Shell,
Tastatur/Fokus, Reduced Motion und Kontraste. Alles weiterhin lokal, kein Commit,
Push, Deployment oder Serienstart.

**Paket 10 mit „ok, mach den Feinschliff“ lokal beauftragt:** ausgeglichene
Informationsüberschriften und begrenzte automatische Worttrennung langer Werktitel.
Originaltexte, Titel-DNA und Kunst erhalten. Drei neue Browserfälle je Projekt
prüfen 30 Tastaturdurchläufe bis zum Footer über fünf Breiten, 15 lange Titelansichten,
Reduced Motion und die Menügrenze 999/1000 px. Kontrast-/Trefferflächenstichproben
ohne Befund im erfassten Umfang; kein vollständiges WCAG-Audit.
[Prüfungen, Zwischenstände und Grenzen](design-implementation.md#paket-10--feinschliff).
`npm run check`: **155 Tests**, Build und Worker-Dry-Run erfolgreich;
`npm run test:browser`: **66 bestanden, sechs Doppelaufruf-Skips**. Alle fünf
Breiten ohne horizontalen Dokumentüberlauf; Kontaktbögen und lange Titel gesichtet.
Sechs Kunstreferenzen unverändert. Safari/Firefox, echte Geräte/Safe-Area, vollständige
WCAG-Abnahme und externe Betreiberprüfung bleiben offen. Keine neuen Abhängigkeiten
oder Änderungen an Kunst, Generatoren, Daten, Konfiguration oder Betreiberlogik.
Zehn Gestaltungspakete lokal umgesetzt; nächster Schritt ist gemeinsame Sichtung
und Designabnahme. Kein weiteres Paket automatisch starten, kein Commit, Push,
Deployment, Serienstart oder Generierung aus diesem Stand ableiten.

## Übergabe an den neuen Design-Chat – 03.11.2026 (vorheriger Stand)

**Aktueller Betreiberauftrag:** Den erreichten Stand sichern. Der Betreiber möchte
vor der nächsten Veröffentlichung das Design anpassen und gibt den konkreten
Designprompt in einem neuen Chat. **Jetzt keine Designänderung beginnen.**
Cloudflare-Vertragsprüfung, Secret-Anlage und Deployment sind vorerst nicht das
nächste Arbeitspaket; erst den neuen Designauftrag entgegennehmen und den Stand
gemeinsam sichten. Die bereits öffentliche Pages-Testversion bleibt auf `9ad1fa7`;
eine neue Veröffentlichung oder ein Serienstart ist nicht freigegeben.

Der gesamte in diesem Chat erarbeitete lokale Stand wird als Sicherungscommit
mit Titel `chore: checkpoint operator privacy work before design handoff` erhalten.
Er enthält App-Einrichtungsnachweis, Datenschutzvorbereitung/-gates, Tests und die
bestätigte Textdurchsicht. Kein Push. Vor der Sicherung: `main`, zwei lokale Commits
`5056ed7`/`d9f921b` vor `origin/main`; nach der Sicherung den neuen Commit zusätzlich
über `git log` prüfen. `origin` bleibt `https://github.com/bummber/evolvera.git`.

Für den neuen Chat maßgeblich:

- `AGENTS.md`, diese HANDOFF und `docs/PRD.md` v1.1 lesen. Der neue Designprompt
  bestimmt den Designumfang. Die frühere Auswahl Design A darf nicht als bereits
  erteilter Auftrag für die neue Gestaltung behandelt werden. EP-01 bleibt zurückgestellt.
- `docs/design-system.md` wurde während dieser Arbeit unversioniert vorgefunden,
  weder inhaltlich ausgewertet noch geändert oder als verbindliche Quelle übernommen.
  Es bleibt **außerhalb des Sicherungscommits**. Erst anhand des neuen Prompts klären,
  welche Rolle es spielen soll. `docs/PRD_v1.1_backup.md` ebenfalls unversioniert
  erhalten und bytegleich mit der PRD; nicht automatisch aufnehmen oder formatieren.
- Lokal enthält `config/legal.json` den vorbereiteten Scope `pages-and-operator`.
  Textdurchsicht für die ausgewählte Worker-Origin ist am 03.11. mit Version
  `2026-11-03.1` bestätigt. `providerReviewedOn:null` bleibt offen; Veröffentlichung
  und Worker-Anmeldung deshalb weiterhin gesperrt. Ändert der Designauftrag auch
  Datenschutztext oder Datenfluss, Version/Durchsicht entsprechend erneuern.
- GitHub App registriert und nur auf `bummber/evolvera` installiert. Noch keine
  Secrets, privaten Schlüssel, zusätzliche Cloudflare-Rechte oder Worker-Bereitstellung.
  Galerie-Origin null, `ADMIN_ORIGIN` leer, `ENABLED=false`. Serienstart null,
  Generierung aus, Serienfreigabe false, Modus `traceable`, Revision 1, Archiv leer.
- Kunst bleibt HTML/CSS. Generator-/Rendererhistorie, archivierte Daten und die
  abgenommenen 40 Testwerke erhalten. UI-Designänderungen dürfen alte Kunst nicht
  unbeabsichtigt verändern; bestehende sechs Kunstreferenzen nicht still ersetzen.
- Letzte Einzelprüfungen erfolgreich: Lint, Typen, **149 Tests**, Datenprüfung, Build,
  Worker-Dry-Run und **35 Browserfälle**, ein doppelter Worker-Aufruf bewusst übersprungen.
  Echter workerd-/SQLite-Lauf zuletzt im Datenschutzpaket erfolgreich. Der Gesamtcheck
  stoppt aktuell bereits bei Prettier an `docs/design-system.md`, beim Sichern erneut
  genauso ausgeführt. Formatprüfung dieser HANDOFF und `git diff --check` erfolgreich.
  `check:publication` stoppt nur an der offenen Cloudflare-Kontoprüfung.
  Für diese reine Sicherung keine neuen UI-/Worker-Laufzeitnachweise behaupten.
- Lokale Vorschauprozesse wurden auf 4173 (gebauter Galeriestand) und 8787
  (deaktivierter Worker) gestartet. Im neuen Chat Erreichbarkeit prüfen; Persistenz
  über den Chat-/App-Wechsel nicht voraussetzen. Bei Bedarf Projektbefehle verwenden.

## Öffentliche Vorschau und Git

- Live: https://bummber.github.io/evolvera/
- 40 getrennte Testwerke: https://bummber.github.io/evolvera/#/kunstpruefung
- Bestehender Ordner `/Users/abrocker/ai_o_projects/evolvera/`, Branch `main`,
  `origin` `https://github.com/bummber/evolvera.git`. Repository öffentlich.
- Veröffentlichter Commit: `9ad1fa797210680e4348e2da5c487c2b37037960`.
- [Normale GitHub-CI erfolgreich](https://github.com/bummber/evolvera/actions/runs/41524513299).
- [Erstes Pages-Deployment erfolgreich](https://github.com/bummber/evolvera/actions/runs/41524588435),
  inklusive Build, Tests, Upload, Prüfung des aktuellen Commits und Deploy.
- Pages-Quelle `workflow`, HTTPS erzwungen. `PAGES_DEPLOYMENT_ENABLED=true` gesetzt.
  Dadurch sind künftige freigegebene Pushes auf `main` auch Veröffentlichungsvorgänge.
  `EVOLVERA_AUTOMATION_ENABLED` nicht gesetzt, geplante Tagesläufe bleiben aus.
- Dokumentationsnachtrag `5056ed7` und die anschließende Einrichtungsvorbereitung
  werden nur lokal versioniert. Kein weiterer Push/Pages-Lauf beauftragt.
  Git und Umfang der lokalen Folgecommits vor dem Wiedereinstieg prüfen.
- Unversionierte `docs/PRD_v1.1_backup.md` ist identisch mit `docs/PRD.md` und wurde
  erhalten; nicht still in einen Commit aufnehmen.

## Betreiberentscheidungen und Quellen

Quelle bleibt `docs/PRD.md` v1.1; Root-v1.0 historisch. `AGENTS.md` beachten.
Design A ist ausgewählt. Die 40 bisherigen Testwerke beider Modi sind ausdrücklich
abgenommen; Versionen/Digests in `config/release.json` und `docs/art-review.md`.

Am 02.11. wurden nacheinander ausdrücklich freigegeben: erster privater Push samt
CI, öffentliche Repositorysichtbarkeit, dann Push der Impressums-/Datenschutzseiten
und erstes Pages-Testdeployment. Der letzte Auftrag umfasst die bestätigten Angaben
in `config/legal.json`. Deutschland, Kunst ohne Einnahmen; Kontaktdaten nicht aus
Profilen abgeleitet. `reviewedOn:2026-11-02`. Keine anwaltliche Rechtsprüfung behauptet;
Erreichbarkeit des neuen E-Mail-Postfachs nicht durch Testversand des Agenten geprüft.

Die neue PRD v1.2 aus dem anderen Ordner wurde ausschließlich ausgewertet. Das
abgeleitete [Erweiterungspaket EP-01](extensions/PRD-EP01.md) bleibt für später
vorgemerkt: höhere Varianz, Verläufe, Linien und Kurven. Nicht implementieren,
keine neue Serie und keine Neugenerierung alter Werke. Siehe `docs/future-series.md`.

## Verfügbarer Funktionsstand

Heute, Galerie mit Suche/Pagination, Werkdetails, Herkunft mit tatsächlichen Eltern
und Nachfolgern, Über-Seite, deaktivierter Betreiberzugang, Impressum und Datenschutz.
`#/kunstpruefung` zeigt 20 Werke je Modus; `#/atelier` und `#/evolutionslabor` bleiben.
Testdaten liegen separat, simulierte Januar-2000-Daten, nie offizielles Archiv.
Hash-Query `sammlung=traceable|free` wählt nur die Testsammlung, keine Konfiguration.
Kunst ausschließlich HTML/CSS, Hauptwerk mit Pause/reduzierter Bewegung, Kacheln statisch.
Bestehende Generatoren/Renderer, Daten und sechs Kunstreferenzen unverändert erhalten.

Worker lokal implementiert: GitHub-App-PKCE/State, feste numerische Betreiber-ID,
SQLite-Sitzung, CSRF/Origin, Logout, eingeschränkte Git-Modusspeicherung mit
SHA/Revision und Commitverifikation. Reale GitHub App inzwischen registriert und
installiert; noch keine Secrets oder Workerroute, kein echter Login-Nachweis.
Lokal ergänzte Worker-Routen `/privacy` und `/imprint` funktionieren auch deaktiviert
ohne Anmeldung. Die gemeinsame Datenschutzfassung wird ebenfalls in der Galerie
gerendert. Fehlende Durchsicht blockiert Pages-Publikation und direkte Worker-Anmeldung.

Tagesplaner/Git-Adapter lokal implementiert: Berliner 04:00-Zyklus, Nachholung,
Snapshot, unabhängige Ursprünge, ganze Historie prüfen, Originalbytes restaurieren,
atomarer Archivcommit und begrenzter Konflikt-Retry ohne Force-Push. Heute liest
bei Fokus/Rückkehr und in sichtbaren Tabs alle 60 Sekunden neu.

## Prüfstand der veröffentlichten Pages-Fassung vom 02.11.

Node 24.21.0, npm 12.2.0. Lokal `npm run check` mit **131 Tests**, Format, Lint,
Typen, Daten-/Vorschauprüfung, Build und Worker-Dry-Run erfolgreich.
`npm run test:browser`: **32 Fälle** Desktop/320px Chromium, bestehende sechs
Kunstreferenzen unverändert. `npm run check:publication` nach Freigabe erfolgreich.

Dieselben Prüfungen einschließlich echtem workerd-/SQLite-Laufzeittest auch auf
GitHub erfolgreich. Der Archiv-/Generierungsschritt wurde dort korrekt übersprungen.
Frühere reine Logiktests nutzen isolierte Git-Repositories und synthetische Secrets,
keine echten GitHub-Schreibzugriffe. 365 Testtage je Modus weiterhin enthalten.

Live zusätzlich ohne Anmeldung geprüft: HTTPS/HTTP 200, HTML und initiale JS-/CSS-
Assets bytegenau zum lokalen Build, `artworks/index.json` HTTP 200 mit richtigem
JSON-Typ und null Werken. Im Browser Startseite, Footer/Impressum/Datenschutz,
Testübersicht, nachvollziehbare Galerie und Werkdetails beider Modi samt Elternbelegen.
Bei gemessenen 320 CSS-Pixeln kein horizontaler Überlauf der geprüften Werkansicht,
keine `img`-/`svg`-/`canvas`-Knoten. Temporäre Browsergrößen zurückgesetzt.

GitHub meldet eine nicht blockierende Node-20-Abkündigung innerhalb der verschachtelten
Upload-Action; Lauf verwendet erzwungen Node 24 und ist erfolgreich. Runner-Image-Migration
ebenfalls nur Hinweis. Keine ungeprüfte Abhängigkeitsänderung vorgenommen.

## Weiterhin gesperrt und offen

`seriesAuthorized:false`, Startdatum `null`, Generierung `false`, Standard `traceable`,
Revision 1, offizieller Index leer. Betreiber-Origin `null`, Worker `ENABLED=false`.
Keine Cloudflare-Ressourcen oder Secrets eingerichtet. Keine Secrets in Frontend,
Git, Logs oder Chat; niemals im Chat anfordern.

Das Cloudflare-Konto wurde vom Betreiber selbst angelegt. Die erfolgreiche
MCP-Anmeldung verbindet Codex mit Cloudflare; sie ist **nicht** die spätere
GitHub-Betreiberanmeldung von Evolvera. Worker, App-Secrets und öffentliche
Worker-Origin sind weiterhin nicht eingerichtet. Workers Free und vorhandene
Account-Subdomain wurden am 03.11. lesend im Dashboard verifiziert; siehe unten.
2FA-Status weiterhin nicht geprüft.

Offen: echte Betreiberanmeldung und Modusspeicherung über GitHub/Cloudflare,
blockierte Drittanbieter-Cookies, reale Konflikt-/Sitzungstests, geplanter Tageslauf
und Nachholung nach späterer Aktivierung. Safari/Firefox, physische Smartphones und
GPU-/FPS-Profiling noch offen. Kein lokales `actionlint`. Keine vollständige Phase-4-
Cloud-Abnahme, kein Phase-5-Start. Erstes Pages-Deployment ist keine Serienfreigabe.

## Nächster abgegrenzter Schritt

Am 02.11.2026 wurde auf Folgeauftrag ausschließlich lokal die echte Betreiberanmeldung
vorbereitet. [Einrichtungsvorlage](operator-setup.md) enthält konkrete App-Felder,
Rechte, noch offene Kontowerte und getrennte Freigaben; der
[Datenschutzentwurf](operator-privacy-draft.md) dokumentiert Datenfluss, Cookies und
die noch erforderliche Ergänzung der öffentlichen Hinweise/Publikationsprüfung.
Runbook aktualisiert, bestehende Implementierung und sämtliche Konfiguration erhalten.
Die Vorbereitung wird auf Wunsch des Betreibers vor der Unterbrechung bis morgen
als weiterer lokaler Dokumentationscommit gesichert. `5056ed7` bleibt erhalten.
Kein Push oder Deployment; PRD-Backup nicht mitversionieren.

Lesend über GitHub-API bestätigt: Remote weiterhin `9ad1fa7`, Repository öffentlich,
Pages-Variable true, Tagesautomatisierungsvariable fehlt, `main` ungeschützt und keine
Rulesets. Betreiber `bummber` hat numerische ID `46008719`; bei Einrichtung gegen
das tatsächlich angemeldete Konto prüfen. Diese GitHub-Leseprüfung erfolgte vor
der späteren MCP-Einrichtung; keine neue Remoteprüfung beim Sichern behauptet.
Keine Secrets gelesen. PRD-Backup weiterhin unversioniert und bytegleich.

Erneut tatsächlich geprüft: `npm run check` mit 131 Tests, Build und Worker-Dry-Run;
`npm run worker:test-runtime` mit echtem lokalem workerd/SQLite;
`npm run check:publication` für den bisherigen Pages-only-Umfang. Alles erfolgreich.
`npm run generate:daily -- --dry-run`: 0 neue, 0 restaurierte, 0 offizielle Werke.
Der erste Check wurde beim lokalen tsx-Socket von der Sandbox gestoppt; Wiederholung
mit lokalen Prozessrechten erfolgreich. Kein neuer Browserlauf, da nur Dokumentation
geändert wurde; bisherige 32 Browserfälle sind der vorherige Nachweis.
Vor dem abendlichen Sicherungscommit nochmals `npm run check` erfolgreich ausgeführt;
kein neuer Browser- oder Worker-Sitzungslauf für die reinen Dokumentationsänderungen.

## Cloudflare-MCP und lokale Entwicklungswerkzeuge

Auf ausdrücklichen Folgeauftrag die
[offizielle Cloudflare-Agent-Anleitung](https://developers.cloudflare.com/agent-setup/prompt.md)
abgerufen und den Codex-Teil eingerichtet:

- 19 offizielle Skills aus `cloudflare/skills`, Quellcommit
  `1a33048817d06df12882cb881dfc754e7039954a`, unter
  `/Users/abrocker/.codex/skills/` installiert; vorhandene Skills erhalten.
- MCP `cloudflare` mit URL `https://mcp.cloudflare.com/mcp` in der persönlichen
  Codex-Konfiguration registriert. Bestehende MCP-Einträge unverändert.
- Nach Abbruch des standardmäßig zu breiten OAuth-Dialogs nur `offline_access`,
  `user:read`, `account:read` gewählt. Betreiber hat die Verbindung im Browser
  bestätigt. CLI meldete erfolgreichen OAuth-Abschluss; keine Tokens dokumentiert.
- Codex wurde anschließend vom Betreiber neu gestartet. Alle vier MCP-Werkzeuge
  tatsächlich erfolgreich geprüft: `whoami` erkennt eine Benutzeridentität,
  `execute` mit `GET /accounts` liefert Erfolg und genau ein Konto, `search` findet
  API-Endpunkte/Berechtigungen, `docs` liefert Dokumentationssuchergebnisse.
- Bei der anschließenden MCP-Funktionsprüfung keine Schreibaufrufe, Ressourcenerstellung,
  zusätzlichen Rechte, Tarifänderung oder Deployments. Die optionale `cf`-CLI wurde
  nicht installiert; Wrangler bleibt
  projektlokal gepinnt. Konto-/Profilkennungen, E-Mail und OAuth-Daten nicht ins Repo.

Die Skills/MCP-Konfiguration und OAuth-Anmeldedaten liegen außerhalb des
Projekt-Repositories und werden durch dessen Git-Commit nicht mitgesichert.
Ein MCP-Lesetest belegt weder den Workers-Free-Tarif noch Worker-Deploymentbereitschaft.

## Wiedereinstieg – 03.11.2026

Auf Auftrag anhand dieses Vermerks fortgesetzt. Git vor Änderungen geprüft: `main`
mit zwei lokalen Dokumentationscommits `5056ed7`/`d9f921b` vor `origin/main`, nur das
unversionierte PRD-Backup vorhanden und bytegleich erhalten. GitHub-API am 03.11.
erneut lesend geprüft: Remote bleibt `9ad1fa797210680e4348e2da5c487c2b37037960`;
angemeldetes Konto `bummber`, numerische ID `46008719`. Keine erneute Prüfung von
Pages-Variable, Branchschutz oder Rulesets in diesem Schritt behauptet.

MCP `GET /accounts` erneut erfolgreich, genau ein Konto. API-Schema nennt für
Abonnements Billing Read und für Subdomain Workers Scripts Read; diese Aufrufe
nicht ausgeführt und keine zusätzlichen Rechte angefordert. Stattdessen vorhandenes
Cloudflare-Dashboard lesend geöffnet: **Workers Free**, „Current plan“, 0 US-Dollar,
100.000 Requests/Tag, 10 ms CPU pro Aufruf. Vorhandene Account-Subdomain
`alexander-brocker.workers.dev`; Workers-&-Pages-Übersicht meldet keine Projekte.
Keine Konto-/Profilkennung oder E-Mail ins Projekt übernommen.

Der Betreiber hat für die Einrichtungsvorlage
`https://evolvera-admin.alexander-brocker.workers.dev` ausgewählt. Noch keine Worker-
Adresse eingerichtet oder Erreichbarkeit geprüft. `ADMIN_ORIGIN` bleibt leer,
Galerie-Origin null, `ENABLED=false`; alle Seriengates unverändert. Nur lokale
Dokumentation fortgeschrieben, kein Commit/Push, keine Secrets oder Deployments.
Die [Einrichtungsvorlage](operator-setup.md) enthält die aktualisierten Werte.

Am 03.11. tatsächlich neu geprüft: Node 24.21.0/npm 12.2.0, `npm run check`
erfolgreich mit 131 Tests, Format/Lint/Typen, Daten-/Vorschauprüfung, Build und
lokalem Worker-Dry-Run. Erster Sandboxlauf nach bestandenen Tests am tsx-Socket
blockiert, Wiederholung mit lokalen Prozessrechten erfolgreich. Kein neuer Browser-
oder Worker-Sitzungstest, da nur Dokumentation geändert wurde. PRD-Backup bytegleich,
keine offizielle Generierung und keine Änderung an Implementierung/Konfiguration.

## GitHub App – separat freigegeben und eingerichtet am 03.11.

Nach konkreter Vorlage ausdrücklich Registrierung und Installation freigegeben;
Secrets, Worker-Deployment und Push waren ausgenommen. GitHub verlangte Sudo-
Bestätigung, die der Betreiber selbst im Browser vorgenommen hat.

- App **Evolvera Betreiber bummber**, Slug `evolvera-betreiber-bummber`, Eigentümer
  `bummber`, Installierbarkeit **Only on this account**.
- App-ID `5595636`, Client-ID `Iv23liYblHBrFsNZZllG`, Installations-ID `178198041`.
  Diese Kennungen sind nicht geheim; nur dokumentiert, keine Worker-Konfiguration geändert.
- Homepage `https://bummber.github.io/evolvera/`; einziger Callback
  `https://evolvera-admin.alexander-brocker.workers.dev/auth/callback`, Wildcards aus.
- Webhooks aus, keine Events, Device Flow aus, OAuth während Installation aus,
  Setup URL leer; ablaufende User-Tokens bei Registrierung aktiviert gelassen.
- GitHub meldet erfolgreiche Installation auf `bummber`. Persistierte Installation
  zeigt **Only select repositories**, genau **`bummber/evolvera`** und ausschließlich
  **Contents read/write**, **Metadata read-only**. Keine App-Installation auf anderen
  Repositories; keine Administration-/Actions-/Workflows-/Pages-Rechte oder Bypässe.
- Kein privater Schlüssel und kein Client-Secret erzeugt, gelesen oder übertragen;
  GitHub ließ die Installation trotz vorherigem Hinweis auf den noch fehlenden
  privaten Schlüssel abschließen. Keine Authentifizierungs- oder Schreibprüfung.
- [App-Einstellungen](https://github.com/settings/apps/evolvera-betreiber-bummber),
  [Installation](https://github.com/settings/installations/178198041).

Contents gilt repositoryweit; der Worker begrenzt den Schreibpfad zusätzlich im Code.
Keine Cloudflare-Berechtigung erweitert, keine Anmeldung aktiviert, kein Deployment,
Push oder offizielles Werk. PRD-Backup erhalten. Nur lokale Dokumentation angepasst;
anschließend erneut `npm run check` mit 131 Tests, Daten-/Vorschauprüfung, Build
und Worker-Dry-Run erfolgreich. `git diff --check` erfolgreich, PRD-Backup weiterhin
bytegleich. Kein neuer App-Browserregressions- oder Worker-Sitzungslauf, da weder
UI/Routing noch Worker-/Sitzungscode geändert; GitHub-Einrichtung im Browser geprüft.

## Datenschutz lokal vorbereitet – weiterer Auftrag am 03.11.

Hinweise zu Anmeldung, Datenfluss, Cookies, Cloudflare/Empfängern, Speicherdauer,
Rechten und Rechtsgrundlagen lokal umgesetzt. Gemeinsamer Text in
`src/site/operator-privacy-content.ts`; eigene Durchsicht in neuer
`config/operator-privacy.json`, an die geplante Worker-Origin und Textversion
`2026-11-03.1` gebunden. Alle drei Nachweise waren zunächst null. Nach ausdrücklicher
Betreiberbestätigung ist `reviewedOn:2026-11-03`, `reviewedVersion:2026-11-03.1`
gesetzt; `providerReviewedOn` bleibt null. `config/legal.json` lokal auf
`privacyScope:pages-and-operator` vorbereitet;
bestätigter Kontakt und früheres Pages-Durchsichtsdatum unverändert erhalten.
Keine Durchsicht, Vertragsannahme oder Rechtsprüfung aus dem Auftrag abgeleitet.

Pages-Prüfung verlangt die neue Durchsicht und Cloudflare-Vertrags-/Kontoprüfung.
Auch bei vollständigen technischen Zugangswerten sperrt der Worker ohne passenden
Nachweis `/login`; `/health` liefert 503. Rechtstexte auf `/privacy` und `/imprint`
bleiben ohne Sitzung/Cookies und ohne GitHub-Aufruf erreichbar. Alle Worker-HTML-Seiten
verlinken sie. Eingesetzte Texte werden vor HTML-Ausgabe maskiert; Schemaauswertung
läuft in workerd ohne dynamischen JIT-Code. Kein erweiterter Git-Zugriff.

Tatsächlich geprüft: `npm run check` mit **149 Tests**, Format/Lint/Typen, Datenprüfung,
Build und Worker-Dry-Run erfolgreich. `npm run worker:test-runtime` mit lokalem
workerd/SQLite erfolgreich, einschließlich Rechtstextrouten und Datenschutzgate.
`npm run test:browser`: **35 bestanden, 1 bewusst übersprungen**. Der neue synthetische
Worker-Browserfall prüft Desktop und 320px gemeinsam; deshalb keine Verdopplung im
Mobilprojekt. Sechs bestehende Kunstreferenzen unverändert. Keine Cloud-Auth-Abnahme.
`npm run check:publication` erwartungsgemäß Exit 1 mit genau den zwei offenen Durchsichten.

Zusätzlich gebaute Galerie-Datenschutzfassung und deaktivierte Worker-Datenschutzseite
im lokalen Chrome geöffnet und sichtbar geprüft. Lokale Vorschauen zur Durchsicht:
`http://127.0.0.1:4173/evolvera/#/datenschutz` und `http://127.0.0.1:8787/privacy`.
Keine veröffentlichten URLs. Automatisierte Worker-Tests verwenden isolierten
temporären SQLite-Speicher und synthetische Zugangsdaten.

Der [vorbereitete Secret-Ablauf](operator-secrets.md) sieht später eine geschützte
JSON-Datei außerhalb des Repositories vor. Lokales Wrangler 4.154.0 bestätigt
`deploy --secrets-file` für einen gemeinsamen Code-/Secret-Upload; nur Hilfe/Anleitung
gelesen, kein Upload. Keine Schlüssel, Secrets, zusätzlichen Rechte, Commits, Pushes
oder Deployments; alle Seriengates, Archiv und Betreiberkonfiguration unverändert.
PRD-Backup bleibt unversioniert und bytegleich.

Die ausdrückliche Betreiberbestätigung lautet: „Ich bestätige die Textdurchsicht der
Datenschutzhinweise für die Betreiberanmeldung unter
evolvera-admin.alexander-brocker.workers.dev.“ Nur diese Textdurchsicht dokumentiert;
keine Anbieter-/Kontoprüfung, Vertragsannahme oder Veröffentlichung daraus abgeleitet.
Datenschutztext und Textversion selbst unverändert. Zusätzlich vorgefundene
unversionierte `docs/design-system.md` erhalten, nicht verändert oder mitversioniert.

Nach Textbestätigung erneut geprüft: `check:publication` Exit 1 ausschließlich wegen
offener Cloudflare-Vertrags-/Kontoprüfung. `npm run check` stoppt bei Prettier an der
neu vorgefundenen `docs/design-system.md`; deren Formatierung nicht ungefragt geändert.
Formatprüfung der eigenen geänderten Dateien und `git diff --check` erfolgreich.
Die übrigen Prüfungen separat erfolgreich: Lint, Typen, 149 Tests, Datenprüfung,
Build, Worker-Dry-Run und 35 Browserfälle (1 Doppelaufruf bewusst übersprungen).
Kein neuer Worker-Sitzungslauf, da nur Durchsichtsdaten/Dokumentation und die erwartete
verbleibende Browsermeldung geändert wurden. Keine zusätzliche Freigabe dokumentiert.

**Späterer Einrichtungsschritt nach dem nun gewünschten Designpaket:** Zum Cloudflare-Konto
gehörenden Vertragspartner, wirksame Bedingungen/DPA und Logging-Vorgaben konkret
prüfen; erst danach die Durchsicht dokumentieren. Sicherer Secret-Ablauf und konkretes
Deployment bleiben gesondert zu beauftragen. Bei Textänderungen Version/Durchsicht
erneuern. Das Runtimegate verhindert keine direkten Code-Uploads.
Cloudflare nennt für Worker-Neuanlage Workers-Admin auf Produktebene, für spätere
Updates genügt Worker-Editor. Keine zusätzlichen Rechte allein aus diesem Vermerk ableiten.

Die Textdurchsicht gilt für die gemeinsame Fassung in Galerie und Worker an der
genannten Origin. `check:publication` blockiert wegen der offenen Kontoprüfung weiterhin,
aber keinen direkten Worker-Code-Upload.
`wrangler secret put/delete` deployt unmittelbar; echte Moduscommits auf `main`
lösen Pages aus. Beides deshalb nur mit konkretem Auftrag. Eine deaktivierte
Bereitstellung/Healthprüfung ist noch kein Login-Nachweis. Echte Geräteprüfung der
öffentlichen Vorschau bleibt ebenfalls offen.

Kontoregistrierung, Sicherheitsberechtigungen und konkrete externe Einrichtung nicht
allein aus diesem Dokument ableiten. Serienstartdatum und Generierung bleiben eine
spätere eigenständige Entscheidung. EP-01 bleibt zurückgestellt.

## Wiedereinstieg

`AGENTS.md`, diesen Vermerk, `docs/PRD.md`, `docs/runbook.md`,
`docs/first-pages-deployment.md` und `docs/publication-preparation.md` lesen; Git prüfen.
Lokal `npm run dev`. `npm run generate:daily -- --dry-run` liest den Git-Commit,
ändert weder Dateien noch Remote. Historische Schäden niemals neu auswürfeln.
