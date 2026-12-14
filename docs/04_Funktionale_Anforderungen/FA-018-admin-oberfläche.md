# FA-018: Admin-Oberfläche

- Funktionsbereich: Administration
- Priorität: Muss
- Version: v1.0.0
- Bezug: FA-001, FA-002, FA-005, FA-007, FA-017, FA-019, QZ-004, ADR-002

Der Admin kann über eine Admin-Oberfläche Inserate, Konten und die übrigen Daten der Plattform administrieren, z. B. Konten sperren (FA-017) oder Inserate deaktivieren. Admins sind bestimmte Personen des Vereins zalp. Für Admins ist 2FA Standard (FA-007).

Dazu gehören auch die Laufzeit einzelner Inserate (FA-001), die Listen der Branchen bzw. Tätigkeiten und der Regionen mit ihren Postleitzahlen (FA-002), die Prüfung von Inseraten mit Links auf externe Bewerbungsportale (FA-005) sowie die Prüfung von Meldungen verdächtiger Inserate (FA-019).

Der Admin sieht, ob eine E-Mail der Plattform zugestellt und geöffnet wurde. Die Informationen liefert der Mail-Dienst per Webhooks (ADR-002). (ergänzt am 2026-12-14 nach dem Kickoff)

(ergänzt am 2026-12-09)

## Offene Fragen

- Was genau muss administriert werden können (z. B. Stellengesuche, Nachrichten, Spam-Verdachtsfälle aus FA-015)?
- Braucht es verschiedene Admin-Rollen?
