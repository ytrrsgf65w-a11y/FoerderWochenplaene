# Förderwochenpläne

Ein digitales Dashboard für übersichtliche Wochenarbeitspläne einzelner Schüler:innen.

## Ziel

- Schüler:innen und Klassen verwalten
- Klassen als Filter auswählen
- Wochenarbeitspläne pro Schüler:in erfassen
- Aufgaben je Fach, Woche und Schüler:in verwalten
- Erledigungsstatus und Bewertungen erfassen
- Fortschritt der Schüler:innen sichtbar machen
- Bewertungen bei Bedarf ein- oder ausblenden
- Daten dauerhaft speichern und als Excel-Tabelle exportieren

## Niedrigschwellige Umsetzung

Die erste Version wird als einfache Webanwendung umgesetzt:

- **Next.js** für die Bedienoberfläche
- **SQLite** für lokale, automatische Speicherung
- **Prisma** als einfache Datenbankanbindung
- **Excel-Export** als herunterladbare `.xlsx`-Datei
- **Beameransicht** mit großen Karten und hoher Kontrastwirkung

## Hauptbereiche

1. **Klassenverwaltung** – Klassen anlegen und auswählen
2. **Schülerverwaltung** – Namen zu Klassen zuordnen
3. **Wochenansicht** – ausgewählte Woche öffnen oder neue Woche anlegen
4. **Schülerkarten** – Fortschritt und Aufgaben pro Schüler:in anzeigen
5. **Aufgabenverwaltung** – Aufgabe erstellen, bearbeiten, abhaken und bewerten
6. **Beameransicht** – Bewertungen optional ausblenden
7. **Export** – Daten als Excel-Tabelle herunterladen

## Datenmodell

```text
Klasse
├── id
├── name
└── Schüler:innen

Schüler:in
├── id
├── name
└── classId

Woche
├── id
├── startDatum
├── endDatum
└── abgeschlossen

Aufgabe
├── id
├── studentId
├── weekId
├── fach
├── beschreibung
├── erledigt
├── bewertung
└── aktualisiertAm
```

## Geplanter Ablauf

1. Projektgrundgerüst einrichten
2. Datenbank und Datenmodell ergänzen
3. Klassen- und Schülerverwaltung erstellen
4. Dashboard mit Schülerkarten umsetzen
5. Aufgabenanlage und Bearbeitung ergänzen
6. Bewertungseinblendung und Beameransicht ergänzen
7. Excel-Export und Startanleitung ergänzen

## Entwicklung

Voraussetzungen: Node.js ab Version 20.

```bash
npm install
npm run dev
```

Die Anwendung wird anschließend unter `http://localhost:3000` erreichbar sein.

> Hinweis: Die Anwendung befindet sich noch in der Projektgrundlage. Die Oberfläche und Funktionen werden schrittweise ergänzt.
