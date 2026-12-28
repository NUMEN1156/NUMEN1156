# Übergabe: NUMEN1156-Profil und Projekte

## Jetzt dran

**Priorität:** Alle drei Projekte – KETTE12, ARCHÉGOLD Command Center und abstract-background.

**Nächste Aufgabe:** Für jedes Projekt README, letzten Commit und vorhandene Tests/CI prüfen und einen belegten Status in dieser Übergabe festhalten. Bis dahin sind die Laufzeit- und Funktionsstände nicht verifiziert.

## Ziel

Das Profil-Repository `NUMEN1156/NUMEN1156` bündelt aktive Projekte, Prototypen und wiederverwendbare Konfigurationen rund um KI-gestützte Recherche, Schreiben, Analyse, Automatisierung und Modell-Routing. Das README bezeichnet den aktuellen Stand als „ARCHÉGOLD NEXUS NUMEN ORIGIN 0.1“.

## Bausteine und Repositories

| Baustein | Repository/Ort | Bekannter Zweck |
| --- | --- | --- |
| Profil und Projektübersicht | [NUMEN1156/NUMEN1156](https://github.com/NUMEN1156/NUMEN1156) | Einstiegspunkt und Sammlung aktiver Projekte und Experimente. |
| ARCHÉGOLD Command Center | [Live-Demo](https://kiworkdash-mmeulqdy.manus.space) | Dunkler, mobilfähiger KI-Arbeitsbereich für Chats, System-Prompts, Schnellaktionen, OpenRouter-Modellzugriff, Cloud-Sync und Wiederherstellung von Workspace-Snapshots. |
| [omega-nexus-kette12](https://github.com/NUMEN1156/omega-nexus-kette12) | NUMEN1156/omega-nexus-kette12 | Relay-Backbone der omega-nexus-Architektur; laut bisheriger Beschreibung mit Relay-Kern in Tokio und Foundry-Projekt für L1-Contracts. |
| [abstract-background](https://github.com/NUMEN1156/abstract-background) | NUMEN1156/abstract-background | Fragt mehrere KI-Modelle parallel ab und führt Antworten nachvollziehbar gewichtet zusammen. Die im README dokumentierte Konsens-Messung beruht auf simulierten Anbieter-Antworten. |

Die öffentlichen Projekte oben bilden nicht notwendigerweise den vollständigen Projektbestand ab. Die Beschreibungen ersetzen keine Prüfung des aktuellen Laufzeit- oder Entwicklungsstands.

## Stand

**Im README beschrieben:** Das ARCHÉGOLD Command Center wird als Live-Demo verlinkt. Als Funktionen werden Chat, Schnellaktionen, System-Prompt-Profile (Research Analyst, Code Forge, Security Sentinel), Archivierung und Wiederherstellung von Snapshots sowie OpenRouter-Routing genannt.

**Nicht verifiziert:** Ob alle genannten Funktionen aktuell erreichbar und getestet sind, ob Cloud-Sync zuverlässig funktioniert und ob die Projekte `omega-nexus-kette12` und `abstract-background` laufen oder aktiv gepflegt werden.

**abstract-background-Messdaten:** Das README weist aus, dass die Konsens-Messung mit vier Modellen und 41 Aussagen auf simulierten Anbieter-Antworten beruht. Sie ist daher kein Nachweis für Konsens-Verhalten mit echten Anbieter-Antworten.

**OpenRouter-Verzeichnis:** [PR #1](https://github.com/NUMEN1156/awesome-openrouter/pull/1) zielt auf `NUMEN1156/awesome-openrouter` (den eigenen Fork), nicht auf `OpenRouterTeam/awesome-openrouter`. Er reicht die App daher nicht im offiziellen Verzeichnis ein. GitHub zeigt den PR als geschlossen. Für eine offizielle Aufnahme wäre ein PR gegen `OpenRouterTeam/awesome-openrouter` nötig.

## Entscheidungen und Begründungen

- **OpenRouter für Modellzugriffe:** Das README beschreibt OpenRouter als Routing-Schicht für Modellanfragen. Eine weitergehende Begründung oder ein Vergleich mit Alternativen ist nicht dokumentiert.
- **Cloud-Sync und Snapshots:** Anmeldung ermöglicht laut README Cloud-Synchronisierung und Workspace-Snapshots; `/archive` dient zum Prüfen und Wiederherstellen. Details zu Datenhaltung und Wiederherstellungsverhalten sind nicht dokumentiert.
- **Eigene autorisierte Zugänge:** Tester sollen ihre eigenen Zugänge verwenden und API-Schlüssel nicht in Chats, Issues oder Screenshots teilen. Das README nennt dies ausdrücklich als Sicherheitshinweis.

Weitere Architekturentscheidungen, verworfene Ansätze und deren Begründungen sind aus dem README nicht ersichtlich und müssen gegebenenfalls aus den Gemini-Chats oder Projekt-Repositories ergänzt werden.

## Weitere offene Punkte (nicht priorisiert)

1. Die aktuelle Funktion der Command-Center-Live-Demo testen: Anmeldung, Chat/Schnellaktion, Profilwechsel sowie Archivieren und Wiederherstellen.
2. Die aktuellen README-/Projektstände von `omega-nexus-kette12` und `abstract-background` prüfen.
3. Falls das offizielle OpenRouter-Verzeichnis weiterhin gewünscht ist, einen PR gegen `OpenRouterTeam/awesome-openrouter` vorbereiten.
4. Aus dem Gemini-Export wichtige Entscheidungen, verworfene Wege und offene Ideen ergänzen.
