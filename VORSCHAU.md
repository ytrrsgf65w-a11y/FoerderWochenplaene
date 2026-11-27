# HTML-Vorschau testen

Die interaktive, eigenständige Testversion liegt in [`preview.html`](preview.html). Du kannst die Datei herunterladen und direkt in einem aktuellen Browser öffnen – Node.js oder eine Installation sind für diese Vorschau nicht erforderlich.

## Was du ausprobieren kannst

- Klassen und Schüler:innen anlegen und nach Klasse filtern
- Aufgaben für die ausgewählte Kalenderwoche und ein Fach eintragen und bearbeiten
- Aufgaben abhaken und den Fortschritt pro Schüler:in beobachten
- Bewertungen ein- und ausblenden
- Eine Woche abschließen und bei Bedarf wieder öffnen
- Eine CSV-Datei exportieren, die Excel öffnen kann
- Die Beameransicht aktivieren (größere Darstellung, Verwaltungsschaltflächen ausgeblendet)

## Wichtig zu Speicherung und Datenschutz

Die Vorschau speichert ihre Testdaten im `localStorage` des gerade verwendeten Browsers. Es gibt keinen Server und die HTML-Datei überträgt diese Daten nicht an das Repository. Sie sind dadurch aber auch nicht automatisch auf anderen Geräten verfügbar und können beim Löschen der Browserdaten verloren gehen. Verwende zunächst ausschließlich erfundene Beispieldaten. Das Repository ist öffentlich; trage keine echten Schülernamen, Bewertungen oder sonstigen personenbezogenen Daten ein.

Der Export ist in dieser Vorschau eine CSV-Datei (UTF-8 mit BOM und Semikolon), die sich in Excel öffnen lässt. Ein echter `.xlsx`-Export und eine gemeinsame, dauerhaft gesicherte Datenbank gehören zu einem späteren Entwicklungsschritt.
