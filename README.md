# Website – Ali Kiratli

Statische Website (HTML/CSS/JS, ohne Build-Schritt). Zum Ansehen `index.html` im Browser öffnen.

## Sprachen
- Deutsch: `index.html`
- Englisch: `en/index.html`
- Türkisch: `tr/index.html`

Alle drei Seiten nutzen dieselben Bilder/CSS/JS in `assets/`. **Änderungen (Links, neue Bücher, App-Releases)
immer in allen drei Dateien vornehmen.** Impressum und Datenschutz gibt es nur auf Deutsch (rechtlich ausreichend).

## Vor dem Veröffentlichen
1. **Amazon-Links**: Erledigt – alle Links zeigen direkt auf die Produktseiten (`amazon.de/dp/ASIN`). Autorenseite: https://www.amazon.de/stores/author/B0HNXRCQNM/allbooks
2. **Impressum**: Erledigt – Anschrift wie im Denkwerk-Buch (Heckinghauser Str. 202, 42289 Wuppertal).
3. **Datenschutz**: Erledigt – Hosting über GitHub Pages eingetragen.

## Wenn Denkwerk / PrüfPilot erscheinen
Im Abschnitt „Apps“ ist der fertige Google-Play-Button jeweils als Kommentar vorbereitet:
Badge auf `badge-live` / „Bei Google Play“ ändern, `<span class="btn btn-disabled">` löschen, Kommentar entfernen.
- Denkwerk: `https://play.google.com/store/apps/details?id=de.denkwerk.app`
- PrüfPilot: `https://play.google.com/store/apps/details?id=de.pruefpilot.pruefpilot`

## Wenn Bücher erscheinen
Ein `<div class="cover soon">…</div>` in `<a class="cover" href="AMAZON-LINK" target="_blank" rel="noopener">…</a>`
umwandeln und `<em>BALD</em>` durch `<em>AMAZON ›</em>` ersetzen.

## Bilder
`assets/img/` – aus den Projektordnern verkleinert (WebP). Neue Cover einfach als WebP (Breite ca. 600 px) ablegen.

## Hosting
GitHub Pages: Repository `alikiratli/alikiratli.github.io`, Adresse https://alikiratli.github.io
Änderungen veröffentlichen: `git add -A && git commit -m "..." && git push` – nach 1–2 Minuten online.

## Blick ins Buch (Leseprobe)
- Je 6 ausgewählte Seiten pro Ole-Buch liegen als WebP unter `assets/img/preview/<buch>/1.webp … 6.webp` (820 px breit, Wasserzeichen „LESEPROBE“).
- Der Button `<button class="peek" data-book="rs-5" …>` unter jedem Cover öffnet die Ansicht (Code am Ende von `assets/js/main.js`). Kein Download-Button, Druckansicht blendet sie aus, Rechtsklick gesperrt.
- Neues Buch: 6 Seiten rendern (gleiche Benennung) und den Button im Cover-Block in allen 3 Sprachen ergänzen.

## Logo „AK Books“
- Verlagskarte oben im Abschnitt „Lernbücher“ (Klasse `publisher-card`), verlinkt auf die Amazon-Autorenseite.
- Datei: `assets/img/books/ak-books-logo.webp` (320 px, aus `Zarif AK Kitap Yayıncılık Logosu.png` verkleinert).

## Roman-Kaufbuttons (3 Sprachen)
Jede Romankarte kann eine Leiste `<div class="buy-links">` mit je einem Button pro Sprache haben (in allen drei Seiten: `index.html`, `en/`, `tr/`).
Noch nicht erschienen: `<span class="btn btn-disabled" aria-disabled="true">Deutsch · bald</span>`
Erschienen: `<a class="btn btn-primary" href="AMAZON-LINK" target="_blank" rel="noopener">Deutsch ›</a>`
Aktuell aktiv: „Das Wildherz-Rudel“ (DE) → https://amzn.eu/d/0eJ7m1HS · „The Wildheart Pack“ (EN) → https://amzn.eu/d/09nKU98o · „The Last Lesson“ (EN) → https://amzn.eu/d/0iDlxr0o · „Die letzte Stunde“ (DE) → https://amzn.eu/d/0h6Zt6lA (jeweils Taschenbuch + Kindle).
Türkisch („Son Ders“): Amazon unterstützt kein Türkisch → E-Book bei Google Play Bücher eingereicht (Prüfung ca. 1 Monat). Danach Button mit Google-Play-Link aktivieren.

## Romane auf der Website
Klutert schweigt · Galaxienkriege · Die letzte Stunde · Das Wildherz-Rudel · Gold des Rheins · Der Teufelsbund (3 Bände) · Unter dem Rauschen · Perchtennacht.
Galaxienkriege hat Cover je Sprache: `galaxie-<band>-<de|en|tr>.webp` (300-dpi-Fassung aus `Kitaplar/Romanlar/Galaxie wars/Cover`, `English/Cover`, `Deutsch/Cover`) Werbeplakate liegen als `<buch>-poster-<de|en|tr>.webp` (1200 px breit) in `assets/img/books/` und öffnen über den Button `<button class="btn btn-poster" data-lightbox="…">` in der Lightbox. Quellen: Galaxienkriege `Kitaplar/Romanlar/Tanitim afisleri/Galaxy_Wars_Poster_*_30x45cm_300dpi.png`, Die letzte Stunde `Liebe in Gallipoli/afis/`, Gold des Rheins / Teufelsbund / Unter dem Rauschen `_Diger_Kitaplar/afisler/` (ren_, seytan_, gurultu_), Perchtennacht nur DE (`Tanitim afisleri/Perchten Gecesi_ Alplerin Karanlık Sırrı_bald.png` – Kopie mit „Bald bei Amazon und in allen Buchhandlungen“; das Original sagt „Jetzt erhältlich“ und bleibt als Sicherung), Das Wildherz-Rudel nur DE (`Tanitim afisleri/Das Wildherz-Rudel_ Geheimnis des Grünen Kerns.png`), Klutert schweigt nur DE (`Klutert schweigt/Cover/Poster/Fuenf_Geheimnisse_v2.png` – die EN/TR-Plakate sagen „jetzt erhältlich“, das Buch ist aber noch im Lektorat).
Cover liegen als `gold-des-rheins.webp`, `teufelsbund-1..3.webp`, `unter-dem-rauschen.webp`, `perchtennacht.webp` in `assets/img/books/`.
Beim Erscheinen: Badge auf `badge-live` setzen und eine `buy-links`-Leiste ergänzen (siehe oben).
