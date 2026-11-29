# Schleifstein-Protokoll – Hochzeits-Websites (onePage) & Kalender

## 2026-11-29 - mittel - Danke-Seite mit Kalender-Buttons
**Angriff:** Echte Test-Rückmeldung auf der Live-Seite Standesamt abgeschickt (Handy 390 px), Danke-Seite vermessen.
**Vorhersage:** Haken mittelgroß (~60 px), alles mittig.
**Realität:** Haken riesig und oben/unten abgeschnitten. onePage zieht Bilder auf volle Spaltenbreite, Höhe = resize_percent × Breite, object-fit: cover, dazu 1.1-Zoom. resize_percent ist also ein Seitenverhältnis, keine Größe.
**Diagnose:** Klasse – jedes Bild in onePage-Spalten verhält sich so.
**Härtung (1, ausschließen):** SVG im Format 4:1 (check-v4.svg), resize_percent 25 = gleiches Seitenverhältnis → kein Beschnitt. Spalte auf width_columns 8, damit der Haken am Desktop nicht 4× größer wird als am Handy. Ergebnis gemessen: 342×86 px am Handy, Haken voll sichtbar.
**Offen:** Desktop-Ansicht der Danke-Seite nur rechnerisch geprüft (~116 px hoch).

## 2026-11-29 - mittel - Formular nicht anklickbar
**Angriff:** Nach Löschen/Neuanlegen von Abschnitten Eingabe ins Live-Formular.
**Vorhersage:** Tippen geht.
**Realität:** Formular sichtbar, aber nicht klickbar (z-index -2, alte Positionsnummer).
**Diagnose:** Klasse – onePage behält nach create/delete die alte Position.
**Härtung (5, merken):** Nach jedem create_section/delete auf einer Seite: reorder_sections mit allen IDs in gleicher Reihenfolge, dann publish, dann Tipp-Test (Playwright: elementFromPoint muss INPUT sein).

## 2026-11-29 - mittel - Abschnitt neu anlegen verliert Attribute
**Angriff:** create_section mit Button-Farbe color_bg_key, form_name-Feldern.
**Realität:** color_bg_key und form_name-Einstellungen werden still verworfen (Formular crashte).
**Härtung (3, entdecken):** Nach jedem create_section zurücklesen. Funktionierend: color_bg="key2" color_bg_type="palette"; Namen als zwei form_input-Felder.

## 2026-11-29 - mittel - Datei-Upload falsche Version
**Angriff:** Stop-Hook meldete ungespeicherte Änderung.
**Realität:** `git mv` nach Bearbeiten hat die alte Fassung committet → pulsierender Haken wurde hochgeladen.
**Härtung (3):** Nach Upload Inhalt der CDN-Datei prüfen (grep auf Animation), bevor er als erledigt gilt.

## Nullrunden 2026-11-29
- ICS-Dateien (familie, feier, hochzeit-wochenende): live = lokal, text/calendar, Zeitzone Europe/Berlin, Zeiten korrekt.
- Kalender-Buttons auf der Danke-Seite: Links zeigen auf die richtigen ICS-Dateien.

## Offene Bruchstellen
- Keine E-Mail-Benachrichtigung bei neuen Rückmeldungen (kein Mail-Anbieter in onePage verbunden) – leise.
- Rückmeldefrist große Hochzeit steht auf 01.03.2027 (Hochzeit Juli 2028) – vom Paar zu bestätigen.
- Mehrere alte Formulare mit Test-Antworten in onePage → Antworten verteilt.
