# Architektur

## Kontextabgrenzung

![Fachlicher Kontext](diagramme/kontext.svg)

Quelle: [diagramme/kontext.puml](diagramme/kontext.puml) (PlantUML)

- **Betriebe / Arbeitgeber** schreiben Stellen aus (FA-001).
- **Stellensuchende** suchen Stellen (FA-002), schreiben sich selbst aus (FA-003) und bewerben sich (FA-004).
- **Admins** des Vereins zalp administrieren Inserate, Konten und übrige Daten über die Admin-Oberfläche (FA-018).
- **Mailprovider:** Opt-in (FA-008) und Suchabos (FA-014).
- **Externes Bewerbungsportal:** allenfalls Weiterleitung aus einem Inserat (FA-005).
- **zalp.ch:** vermittelt Sommerstellen, ist eigenständig und nicht Teil dieses Projekts (RB-002).

## Datenmodell

Noch offen.

## Deployment

Die Plattform läuft unter einer eigenen Subdomain, derzeit `winterstellen.zalp.ch` (RB-002), auf einem selbst betreuten VPS oder Cloud-Server in der Schweiz (RB-003). Der Anbieter wird bis Ende 2026 festgelegt (ADR-002). Die Domain zalp.ch bleibt bei Cyon, die Subdomain zeigt per DNS-Eintrag auf den Server.

Der Quellcode liegt auf GitHub (RB-006). Build und Deployment laufen über GitHub Actions (ADR-001).

## Offene Fragen

- Werden Stellenportal und Admin-Oberfläche tatsächlich getrennt, und läuft die Admin-Oberfläche unter einer eigenen Adresse?
- Wie bereiten wir die längerfristige Zusammenführung mit der Alpstellenbörse von zalp.ch vor (Zielsetzung, RB-002)? (geändert am 2026-12-14 nach dem Kickoff)
