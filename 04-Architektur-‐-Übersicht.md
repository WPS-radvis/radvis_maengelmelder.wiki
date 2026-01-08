Diese Seite bietet einen Überblick über die grundlegende Systemarchitektur von RadVIS.
Detaillierte technische Beschreibungen befinden sich in der Projekt­dokumentation unter
[/doc/architektur](https://github.com/WPS-radvis/radvis_maengelmelder/tree/main/doc/architektur).

## Gesamtüberblick

**RadVIS** ist als Webanwendung aufgebaut und besteht aus zwei Hauptkomponenten:

- **Frontend** (Benutzeroberfläche für Bürger:innen und Mitarbeitende)
- **Backend** (Verarbeitung, Speicherung und Bereitstellung der Daten)

Beide Komponenten kommunizieren über eine klar definierte Schnittstelle.


### Frontend

Das **Frontend** stellt die Benutzeroberfläche für den öffentlichen und den internen Bereich bereit.

Aufgaben des Frontends:

- Erfassung von Mängelmeldungen
- Darstellung von Formularen, Karten und Upload-Funktionen
- Weiterleitung der Nutzereingaben an das Backend

Details siehe:
[/doc/architektur/frontend-architektur.md
](https://github.com/WPS-radvis/radvis_maengelmelder/blob/main/doc/architektur/frontend-architektur.md)

### Backend

Das **Backend** verarbeitet die eingehenden Meldungen und stellt die Daten für den internen Bereich bereit.

Aufgaben des Backends:

- Validierung von Eingaben
- Speicherung der Meldungen
- Bereitstellung von Daten für das Frontend

Details siehe:
[/doc/architektur/backend-architektur.md](https://github.com/WPS-radvis/radvis_maengelmelder/blob/main/doc/architektur/backend-architektur.md)


### Architekturprinzipien

Die Architektur von RadVIS folgt diesen Grundprinzipien:

- Klare Trennung von Verantwortlichkeiten
- Trennung zwischen fachlicher Logik und technischer Umsetzung
- Erweiterbarkeit und Wartbarkeit