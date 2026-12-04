# OLG Stäfa – Newsletter-Mastervorlage

Version 1.0 · Layoutgrundlage: versandte Dezember-Ausgabe 2026. Diese Ausgabe bleibt unverändert.

## Neue Monatsausgabe erstellen
1. `Newsletter_Vorlage.html` kopieren, beispielsweise nach `2027/01/Newsletter_Januar_2027.html`. Die Masterdatei nie mit Monatsinhalten überschreiben.
2. Alle Platzhalter in doppelten geschweiften Klammern ersetzen, auch im HTML-Titel und Footer. Unbenutzte Beitragsblöcke und Rubriken vollständig löschen. Nummerierung bei Bedarf anpassen.
3. Grusstext ohne Überschrift; optionales Gedicht zentriert, kursiv und mit getrennten Strophen.
4. Beiträge mit Bildern: Titel über volle Breite, Bild erst neben dem Fliesstext. Die Beispielillustration ist nur ein Layoutmuster und muss ersetzt oder entfernt werden. Bildabstand 12 px am Desktop, 10 px bei schmaleren Desktopfenstern, 8 px bei mobiler Stapelung. Automatische proportionale Anpassung an die Texthöhe bei unterstützten Clients. Für andere Clients feste Fallback-Bildbreite 110 px; bei kurzen Texten manuell reduzieren.
5. Monatsbilder und Dokumente öffentlich per HTTPS verlinken, im jeweiligen Monatsordner ablegen. Das Original-Vereinslogo ist über eine festgeschriebene GitHub-Revision eingebunden und bleibt dadurch unabhängig von späteren Änderungen am Dezember-Ordner.
6. Buttons tabellenbasiert gestalten. Termine und Meldeschlüsse untereinander. Links, Daten, Bildbeschreibungen und alle Platzhalter prüfen.
7. Vor dem Versand Testmail aus dem tatsächlichen Versandprogramm an Handy, neues Outlook und klassisches Outlook senden.

## Responsive Layout
- Desktop: 680 px maximale Newsletterbreite, 580 px maximale Inhaltsbreite, ergibt bei voller Breite 50 px Innenabstand pro Seite.
- Handy: 100 % verfügbare Breite, 0 px horizontaler Aussenrand, lediglich 5 px Sicherheitsabstand pro Textseite. Die Breiten werden direkt über fluide HTML-Tabellen und Inline-max-width geregelt. Keine festen 50-px-Paddings in Beitragszeilen.
- Klassisches Outlook: bedingte MSO-Tabellen mit 680 bzw. 580 px Desktopbreite. Rechteckige Ecken sind dort eine bewusst akzeptierte Rückfalllösung; keine grossen VML-Textboxen mit fixen Höhen.
- Wenn ein Mailprogramm Inline-CSS oder bedingte Kommentare entfernt, kann die Darstellung abweichen. CSS-Regeln für Bildskalierung, mobile Stapelung und Typografie sind Verbesserungen, keine Voraussetzung für die grundlegende Breitenlogik in Clients mit Inline-max-width-Unterstützung.

## Gestaltungsregeln
- Clubfarben Dunkelblau #142e4c und Gelb #f7c948.
- Barlow Condensed, Aptos Narrow, Arial Narrow, Segoe UI, Helvetica Neue, Helvetica, sans-serif. Gedicht Georgia.
- Nummerierte Hauptrubriken mit identischer oberer und unterer Linie und gelbem Akzent.
- Beiträge ohne graue Rahmen, dunkelblauer linker Titelakzent, keine kleinen Übertitel.
- Linksbündiger Fliesstext, gerundeter Header und Gedichtrahmen in unterstützten Clients.
- Keine Änderungen an bereits versandten Ausgaben.
