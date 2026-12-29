# OLG Stäfa – Newsletter-Mastervorlage

Version 1.4 · Layoutgrundlage: versandte Dezember-Ausgabe 2026. Diese Ausgabe bleibt unverändert. Die Zentrierung von Header und Footer wurde am 15.12.2026 anhand der Sonderausgabe durch den Nutzer im ClubDesk-Editor bestätigt.

## Neue Monatsausgabe erstellen
1. `Newsletter_Vorlage.html` kopieren, beispielsweise nach `2027/01/Newsletter_Januar_2027.html`. Die Masterdatei nie mit Monatsinhalten überschreiben.
2. Alle Platzhalter in doppelten geschweiften Klammern ersetzen, auch im HTML-Titel und Footer. Unbenutzte Beitragsblöcke und Rubriken vollständig löschen. Nummerierung bei Bedarf anpassen.
3. Grusstext ohne Überschrift; optionales Gedicht zentriert, kursiv und mit getrennten Strophen. Danach der Kasten «Nicht verpassen» mit den nächsten zwei bis vier Fristen; ohne Fristen ganz entfernen. In Beiträgen steht das Datum im hellen Feld und der Meldeschluss im gelben Feld darunter; nicht benötigte Felder entfernen.
4. Beiträge mit Bildern: Titel über volle Breite, Bild erst neben dem Fliesstext. Die Beispielillustration ist nur ein Layoutmuster und muss ersetzt oder entfernt werden. Bildabstand 12 px am Desktop, 10 px bei schmaleren Desktopfenstern, 8 px bei mobiler Stapelung. Automatische proportionale Anpassung an die Texthöhe bei unterstützten Clients. Für andere Clients feste Fallback-Bildbreite 110 px; bei kurzen Texten manuell reduzieren.
5. Bilder und PDFs im öffentlichen Repository [OLG-Staefa-Newsletter_Dateien](https://github.com/nicobrechbuehl-star/OLG-Staefa-Newsletter_Dateien) unter `JJJJ/MM/` ablegen, nicht in diesem Repository. Die URL lautet immer `https://nicobrechbuehl-star.github.io/OLG-Staefa-Newsletter_Dateien/JJJJ/MM/dateiname`. Dateinamen klein schreiben, ohne Leerzeichen und Umlaute. Keine Dateien mit privaten Kontaktangaben ablegen. Nach dem Versand nichts verschieben, umbenennen oder löschen. Der Header mit dem Vereinslogo liegt dort unter `allgemein/` (`header-olg-staefa-flach.png`, ohne Schriftzug, weil «OLG Stäfa» direkt darunter steht).
6. Vorschautext ganz oben ausfüllen: ein Satz mit höchstens etwa 80 Zeichen, der im Posteingang neben dem Betreff erscheint, zum Beispiel «Ski-Weekend: jetzt anmelden bis 12. Januar». Buttons tabellenbasiert gestalten. Höchstens ein gelber Button pro Ausgabe, für den wichtigsten Aufruf; alle anderen sind dunkelblau. Termine und Meldeschlüsse untereinander. Links, Daten, Bildbeschreibungen und alle Platzhalter prüfen.
7. Vor dem Versand Testmail aus dem tatsächlichen Versandprogramm an Handy, neues Outlook und klassisches Outlook senden.

## Daten ohne automatische Links eingeben
Viele Mailprogramme machen aus Datumsangaben blaue, unterstrichene Links. Deshalb im Quellcode nach jedem Trennzeichen eines Datums das unsichtbare Zeichen `&zwnj;` einfügen, auch im Fliesstext, in Listen und im Kasten «Nicht verpassen»:
- `12.&zwnj;01.&zwnj;2027`
- `23.&zwnj;–&zwnj;24.&zwnj; Januar &zwnj;2027`
- `bis 12.&zwnj;01.`

Nicht in den Betreff, den Vorschautext oder Link-Adressen einfügen. Datumsfelder und Listen haben zusätzlich die Klasse `nolink`: Entsteht trotzdem ein Link, erscheint er in Mailprogrammen, die diese Regel unterstützen, in Textfarbe und ohne Unterstrich.

## ClubDesk-kompatible Zentrierung
- Header: Untertitel und Haupttitel jeweils in separaten, zentriert positionierten HTML-Tabellen (`align="center"`, `width:auto`, `margin:0 auto`). Text in `span`-Elementen statt `h1` oder `p`.
- Footer: Datumszeile und Linkzeile ebenfalls jeweils in einer eigenen zentrierten Tabelle. Beide Zeilen bleiben als Text bzw. klickbare Links erhalten.
- Diese Tabellenstruktur nicht durch gewöhnliche Absätze oder Überschriften ersetzen. Die alleinige Textausrichtung wurde beim Einfügen in ClubDesk nicht zuverlässig übernommen.
- Fliesstext und Beitragstitel bleiben linksbündig; die Seitenränder stehen unter «Responsive Layout».

## Responsive Layout
- Desktop: 680 px maximale Newsletterbreite, 580 px maximale Inhaltsbreite, ergibt bei voller Breite 50 px Innenabstand pro Seite.
- Handy: 100 % verfügbare Breite, 0 px horizontaler Aussenrand, 12 px Sicherheitsabstand pro Textseite. Bewusst nicht mehr: Outlook und womöglich andere Mailprogramme fügen am Handy einen eigenen Rand hinzu, der sich dazuaddiert und den Text sonst in die Mitte quetscht. Die Breiten werden direkt über fluide HTML-Tabellen und Inline-max-width geregelt. Keine festen 50-px-Paddings in Beitragszeilen.
- Klassisches Outlook: bedingte MSO-Tabellen mit 680 bzw. 580 px Desktopbreite. Rechteckige Ecken sind dort eine bewusst akzeptierte Rückfalllösung; keine grossen VML-Textboxen mit fixen Höhen.
- Wenn ein Mailprogramm Inline-CSS oder bedingte Kommentare entfernt, kann die Darstellung abweichen. CSS-Regeln für Bildskalierung, mobile Stapelung und Typografie sind Verbesserungen, keine Voraussetzung für die grundlegende Breitenlogik in Clients mit Inline-max-width-Unterstützung.

## Gestaltungsregeln
- Clubfarben Dunkelblau #142e4c und Gelb #f7c948.
- Schriftreihenfolge: Barlow Condensed (Webschrift), dann schmale Systemschriften: Bahnschrift Condensed (Windows), Avenir Next Condensed (iPhone, Mac), Roboto Condensed und sans-serif-condensed (Android), Aptos Narrow, Arial Narrow. Zuletzt Segoe UI, Helvetica Neue, Helvetica, sans-serif. Gedicht Georgia.
- Klassisches Outlook erhält die schmale Windows-Schrift über einen eigenen `[if mso]`-Stilblock im Kopf. Diesen Block beim Kopieren nicht entfernen.
- Schriftgrössen: Fliesstext, Terminlisten, Buttons und Gedicht 14 px, Datums- und Meldeschluss-Feld 13 px, Rubrik-Übertitel 11 px.
- Datum: helles Feld #f4f7fa wie bei den Rubrikbalken, mit dunkelblauer, fetter Schrift. Gelb bleibt den Fristen vorbehalten.
- Meldeschlüsse: gelbes Feld #f7c948 mit dunkelblauer, fetter Schrift, als Tabellenzelle aufgebaut.
- Nummerierte Hauptrubriken (01 bis 07) auf hellem Balken #f4f7fa mit gelbem Strich #f7c948 zwischen Nummer und Titel. Die Nummer steht zentriert in einem 62 px breiten Feld. Für das klassische Outlook halten feste Abstandszeilen über und unter der Nummer sie in der Mitte: Alle drei Zellen haben oben und unten 11 px Innenabstand und 47 px Inhaltshöhe. Diese Werte nur gemeinsam ändern. Rubriktitel 24 px (Handy 22 px), Beitragstitel 20 px. Der Kasten «Nicht verpassen», der Gedichtrahmen und weitere Hinweiskästen haben denselben Hintergrund #f4f7fa. «Nicht verpassen» unterscheidet sich durch den gelben Strich ganz links.
- Beiträge ohne graue Rahmen, dunkelblauer linker Titelakzent, keine kleinen Übertitel.
- Linksbündiger Fliesstext, gerundeter Header und Gedichtrahmen in unterstützten Clients.
- Keine Änderungen an bereits versandten Ausgaben.
