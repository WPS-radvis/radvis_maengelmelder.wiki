## Zweck

Dieses Projekt ist im Rahmen der Projektarbeit im 5. Fachsemester an der HTW Berlin entstanden.
Die Zusammenarbeit mit externen Stakeholdern und realen Aufträgen dient der praxisnahen Anwendung der im Studium erlernten Kenntnisse sowie der Sammlung erster Erfahrungen in der Berufswelt als Entwickler:innen.

Ziel des Projekts ist die Entwicklung einer Webanwendung zur Meldung und Verwaltung von Mängeln an der Fahrradinfrastruktur.
Bürger:innen sollen auf einfache Weise Schäden melden können, während zuständige Stellen eine strukturierte und nachvollziehbare Grundlage für die weitere Bearbeitung erhalten.

## Inhalt
### Problemstellung

Schäden an der Fahrradinfrastruktur werden häufig unstrukturiert oder gar nicht erfasst.
Dies erschwert die Planung, Priorisierung und Nachverfolgung notwendiger Maßnahmen durch zuständige Stellen.

### Ziel des Projekts

Ziel von RadVIS ist es, einen zentralen digitalen Meldeprozess bereitzustellen,
der sowohl Bürger:innen als auch Mitarbeitende bei der Erfassung, Verwaltung und Auswertung von Mängeln unterstützt.

### Zielgruppen

- Bürger:innen
Meldung von Mängeln an der Fahrradinfrastruktur (z. B. Schlaglöcher, beschädigte Wege)

- Mitarbeitende (z. B. Straßenverkehrsbehörden)
Übersicht, Nachverfolgung und strukturierte Weiterverarbeitung der eingegangenen Meldungen

### Mock-Backend & Migration

Zu Beginn des Projekts stand das eigentliche Radvis-System, in das die Anwendung später integriert werden sollte, noch nicht zur Verfügung. Um dennoch mit der Entwicklung starten zu können, wurde zunächst ein Mock-Backend erstellt.

Dieses Mock-Backend stellte die benötigten REST-Endpunkte sowie Beispieldaten bereit und ermöglichte eine unabhängige Entwicklung und das Testen des Frontends, ohne auf das finale System angewiesen zu sein.

Sobald das Radvis-System verfügbar war, wurde das Mock-Backend in ein separates Repository migriert und an die neue Zielarchitektur angepasst.

Das migrierte Mock-Backend befindet sich hier:
[Mangel im Radvis_System](https://github.com/htw-ws25-wps-project/radvis/tree/main/backend/src/main/java/de/wps/radvis/backend/mangel)