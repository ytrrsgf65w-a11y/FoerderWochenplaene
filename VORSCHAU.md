# HTML-Vorschau testen

Die eigenständige Testversion liegt in [`preview.html`](preview.html). Lade die Datei herunter und öffne sie in einem aktuellen Browser.

## Funktionen

- Klassen, Schüler:innen und Wochenaufgaben verwalten
- Aufgabenstatus **Offen**, **Teilweise** oder **Erledigt**; Teilstatus zählt als halber Fortschritt
- Aufgaben bearbeiten oder über **Löschen** entfernen (mit Rückfrage)
- Wochenkommentar für Rückmeldungen, Schwierigkeiten und Abwesenheiten
- Bewertungen ein- und ausblenden, Farben anpassen und Woche abschließen
- Beameransicht mit einstellbarer Anzahl von **2 bis 6 Kacheln pro Zeile** und Kachelgröße **Klein / Mittel / Groß**
- Optional abgeschlossene Aufgaben ausblenden, damit offene und teilweise bearbeitete Aufgaben im Fokus stehen
- Spaltenzahl, Kachelgröße und Filtereinstellung werden im Browser gespeichert
- CSV-Export für Excel

## Speicherung und Datenschutz

Die Vorschau speichert Daten einschließlich Kommentaren und Bewertungen im `localStorage` dieses Browsers. Es gibt keine geräteübergreifende Synchronisierung; Browserdaten können verloren gehen. Verwende ausschließlich erfundene Beispieldaten. Das Repository ist öffentlich – echte Namen, Bewertungen, Abwesenheiten oder andere personenbezogene Schülerdaten dürfen nicht eingetragen werden.

Der Export ist eine UTF-8-CSV-Datei mit Semikolon als Trennzeichen. Ein echter `.xlsx`-Export und eine gemeinsame Datenbank gehören zu einem späteren Entwicklungsschritt.
