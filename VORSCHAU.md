# HTML-Vorschau testen

Die interaktive, eigenständige Testversion liegt in [`preview.html`](preview.html). Lade die Datei herunter und öffne sie in einem aktuellen Browser; Node.js ist dafür nicht nötig.

## Funktionen in der Vorschau

- Klassen und Schüler:innen anlegen und nach Klasse filtern
- Aufgaben pro Fach und Kalenderwoche anlegen und bearbeiten
- Bearbeitungsstand je Aufgabe auswählen: **Offen**, **Teilweise** oder **Erledigt**
- Fortschrittsbalken beobachten (teilweise erledigte Aufgaben zählen als halbe Aufgabe)
- Wochenkommentar je Schüler:in festhalten: Schwierigkeit, Rückmeldung, Abwesenheit und Absprachen
- Bewertungen ein- und ausblenden
- Kachel- und Hintergrundfarbe einstellen und auf Standard zurücksetzen
- Beameransicht nutzen; Notizen und Verwaltungsfunktionen werden dabei ausgeblendet
- Woche abschließen oder wieder öffnen
- CSV-Datei mit Aufgaben, Status, Bewertungen und Kommentaren für Excel exportieren

## Speicherung und Datenschutz

Die Vorschau speichert Daten einschließlich Kommentaren und Bewertungen im `localStorage` des verwendeten Browsers. Es gibt keine Synchronisierung zwischen Geräten; beim Löschen der Browserdaten können die Daten verloren gehen. Verwende ausschließlich erfundene Beispieldaten. Das Repository ist öffentlich – echte Namen, Bewertungen, Abwesenheiten oder andere personenbezogene Schülerdaten gehören nicht in die Vorschau.

Der Export ist eine UTF-8-CSV-Datei mit Semikolon als Trennzeichen, die Excel öffnen kann. Ein echter `.xlsx`-Export und eine gemeinsame, dauerhaft gesicherte Datenbank sind mögliche spätere Entwicklungsschritte.
