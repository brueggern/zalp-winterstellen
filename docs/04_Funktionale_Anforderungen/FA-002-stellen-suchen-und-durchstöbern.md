# FA-002: Stellen suchen und durchstöbern

- Funktionsbereich: Suche
- Priorität: Muss
- Version: Alpha
- Bezug: QZ-002, QZ-003, RB-001, FA-001, FA-012, FA-014, FA-018, RB-003, [Recherche agrarjobs.ch](../recherche/agrarjobs.md)

Der Stellensuchende kann Inserate suchen, filtern und durchstöbern, auch ohne Login.

Der Stellensuchende kann nach Einsatzzeitraum filtern. Die Trefferliste zeigt pro Inserat den Zeitraum, den Arbeitsort, den Betrieb und das Pensum.

Sichtbar sind ein Suchfeld, die Region und der Einsatzzeitraum. Unter „Weitere Filter“ folgen Branche bzw. Tätigkeit und das Pensum. Hinter jedem Wert steht die Anzahl passender Inserate. Die Anstellungsart ist kein Filter, weil der Einsatzzeitraum sie weitgehend abdeckt.

Die Liste der Branchen bzw. Tätigkeiten wird von den Admins verwaltet (FA-018). Weil angestellte ÄlplerInnen aus allen Branchen kommen, deckt sie alle Branchen ab: Landwirtschaft, Gastgewerbe, Baugewerbe, Reinigung, Transport, Schule, Pflege, Büro, Informatik, Marketing, Sicherheit, Mechanik, Gartenbau, Hilfsarbeit und Andere. Die Filterlisten sind in [Figma](https://www.figma.com/design/2cqryLjEFFqszOikw87yvI/Winterstellenb%C3%B6rse?node-id=1-2) im Register „Gestaltung“ aufgeführt.

Auch die Regionen werden von den Admins verwaltet (FA-018). Jeder Region sind Postleitzahlen zugeordnet. So findet die Suche alle Inserate, deren Arbeitsort in der gewählten Region liegt (FA-001).

Auf dem Desktop ist die Suche zweigeteilt: links die Trefferliste, rechts das ausgewählte Inserat. Auf Mobilgeräten öffnet sich das Inserat als eigene Seite.

Auf der Inseratseite sieht der Stellensuchende ähnliche Inserate und kann alle Inserate desselben Betriebs aufrufen. Mit einem Teilen-Button kann er das Inserat weitergeben: Auf Mobilgeräten öffnet sich das Teilen-Menü des Geräts (z. B. WhatsApp), auf dem Desktop wird der Link kopiert.

(ergänzt am 2026-12-09 nach der Recherche agrarjobs.ch: Filter, Trefferliste, Regionen, Ansicht und Inseratseite)

(geändert am 2026-12-14 nach dem Kickoff: Liste der Branchen)

## Offene Fragen

- Wann gilt ein Inserat als ähnlich (z. B. gleiche Branche, Region oder überlappender Einsatzzeitraum)?
- Idee (2026-12-10): Eine KI bestimmt, welche Inserate ähnlich sind, z. B. ein Klassifizierungs- bzw. Entscheidungsmodell („System One“). Was technisch machbar ist, ist noch zu prüfen; mit dem eigenen Server (RB-003) ist auch ein Dienst auf dem Server denkbar.
