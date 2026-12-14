# ADR-001: Build und Deployment mit GitHub Actions

- Status: Akzeptiert
- Datum: 2026-12-10

## Kontext

Das Repository liegt auf GitHub (RB-006). Die Plattform läuft auf einem VPS oder Cloud-Server in der Schweiz (RB-003, ADR-002). (geändert am 2026-12-14, vorher gewöhnliches Webhosting bei Cyon)

## Entscheid

Build und Deployment laufen über GitHub Actions.

## Alternativen

- Manuelles Hochladen auf den Server: fehleranfällig und nicht nachvollziehbar.
- Separater CI-Dienst: zusätzliches Werkzeug ohne Vorteil, da GitHub ohnehin gesetzt ist.

## Konsequenzen

- Build und Deployment sind im Repository versioniert und nachvollziehbar.
- Die Zugangsdaten zum Server werden als Secrets in GitHub hinterlegt.
- GitHub Actions rollt per SSH auf den Server aus (ADR-002).
