---
title: Dashboard
slug: dashboard
weight: 25
type: docs
translationKey: dashboard
keywords: [I14Y, Interoperabilitätsplattform I14Y, Dashboard, Kennzahlen, Nutzung, Statistik, Datenharmonisierung, Plattformstatus]
---

Das [I14Y-Dashboard](https://dashboard.i14y.admin.ch/) gibt einen Überblick über den Betrieb und die Nutzung der Interoperabilitätsplattform. Es fasst Kennzahlen zu den publizierten Metadaten, zur Verwendung der Plattform und zur Datenharmonisierung zusammen. Die angezeigten Einträge und Kennzahlen ändern sich mit den Aktualisierungen der zugrunde liegenden Quellen. 

Bei Fragen zum Dashboard wenden Sie sich an [i14y@bfs.admin.ch](mailto:i14y@bfs.admin.ch).

## Status der Plattform

Im oberen Bereich neben der Einleitung zeigt ein Feld den aktuellen Betriebsstatus der Plattform an, zusammen mit der Verfügbarkeit in den letzten 30 Tagen. Die Informationen stammen von [UptimeRobot](https://uptimerobot.com/). Dieser externe Dienst prüft automatisiert in regelmässigen Abständen, ob die öffentliche Seite und die beiden APIs erreichbar sind, und er protokolliert allfällige Ausfälle. Andere Probleme, etwa beim Login in den internen Bereich, werden nicht erkannt.

## Inhalt auf der Plattform

Dieser Bereich zeigt, welche Inhalte öffentlich auf I14Y beschrieben sind und wie sie sich über die Zeit entwickeln. Viele Organisationen verfügen auch über Einträge, die nicht oder noch nicht öffentlich sind. Diese werden hier nicht ausgewiesen.

- **Neueste Einträge:** Die neuesten auf I14Y publizierten Einträge, gruppiert nach Datensätzen, Behördenleistungen, APIs und Konzepten. Pro Objekttyp werden bis zu fünf Einträge angezeigt. Die Titel verlinken auf die jeweiligen Detailseiten auf I14Y. Ist für einen Objekttyp kein neuer Eintrag vorhanden, wird dieser nicht angezeigt. Die Liste wird einmal täglich aktualisiert; neue Einträge erscheinen somit am Folgetag.
- **Anzahl Datensatzbeschreibungen, API-Beschreibungen, Behördenleistungen und Datenkonzepte:** Zeitreihen zeigen die Entwicklung der öffentlich beschriebenen Objekte. Die Erfassung dieser Kennzahlen begann im Dezember 2023. Datenquelle ist die Statistik von I14Y.
- **Einträge nach Organisation:** Für Datensätze, APIs, Behördenleistungen und Konzepte wird jeweils angezeigt, welche Organisationen die meisten entsprechenden Einträge publiziert haben. Die Organisationsdiagramme zeigen die jeweils führenden Organisationen und nicht alle Organisationen auf der Plattform. Datenquelle ist die Statistik von I14Y.

Die Anzahl veröffentlichter Beschreibungen ist zwischen Organisationen nur bedingt vergleichbar. Organisationen unterscheiden sich in ihrer Grösse und verfügen über unterschiedlich viele Datenangebote. Zudem eignen sich nicht alle Angebote für eine öffentliche Publikation. Auch die Art, wie Daten auf der Plattform modelliert werden, wirkt sich auf die Anzahl der Einträge aus. Bei APIs beeinflusst die technische Architektur, wie viele Schnittstellen benötigt werden.

## Nutzung der Plattform

Dieser Bereich gibt Einblick in die Nutzung von I14Y und seiner Schnittstellen:

- **Organisationen im Zeitverlauf:** Entwicklung der Anzahl von Organisationen, die I14Y nutzen. Eine Organisation kann zum Beispiel ein Amt oder eine Organisationseinheit innerhalb eines Amtes sein. Die Erfassung dieser Kennzahl begann im Juli 2025.
- **Besuche im Zeitverlauf:** Anzahl der Besuche auf der Plattform pro Monat. Die Zahlen stammen aus der Webanalyse-Plattform Matomo. Erfasst werden auch automatisierte Zugriffe, etwa durch Bots.
- **Anfragen an die Public API und Partner API:** Anzahl der HTTP-Anfragen über einen gleitenden Zeitraum von 30 Tagen. Die beiden Schnittstellen werden separat ausgewiesen. Automatisierte Überwachungsanfragen und Anfragen von I14Y-eigenen Skripten sind ausgeschlossen.
- **Meistbesuchte Datensatzbeschreibungen und Datenkonzepte:** Ranglisten der Einträge mit den meisten Besuchen in den vergangenen drei Monaten. Die Einträge führen direkt zu den jeweiligen Detailseiten. Bei den Datenkonzepten werden Zugriffe über die Website gezählt, nicht aber Zugriffe über die API.

## Datenharmonisierung

Dieser Bereich zeigt die Anzahl und den prozentualen Anteil der Datensatzbeschreibungen, für die eine Datenstruktur hinterlegt ist. Datenstrukturen beschreiben die Felder und Datentypen eines Datensatzes und bilden eine Grundlage für die Datenharmonisierung. Eine nach Herausgeber und Titel sortierte Liste führt zu den jeweiligen Beschreibungen auf I14Y. 

## Datenstand und Quellen

Das Dashboard bezieht seine Daten hauptsächlich aus zwei Quellen: Die Statistik von I14Y liefert unter anderem die Kennzahlen zu den publizierten Einträgen und den API-Anfragen. Die freie Analyseplattform [Matomo](https://matomo.org/) misst die Website-Nutzung und liefert die monatlichen Besuchszahlen sowie die Ranglisten der meistbesuchten Einträge. Der Plattformstatus stammt von [UptimeRobot](https://uptimerobot.com/).

Die Aktualisierungszeitpunkte können je nach Datenquelle und Diagramm voneinander abweichen. Quelle und Datenstand sind bei den jeweiligen Elementen angegeben. Über das Info-Zeichen neben einem Element lassen sich weitere Kontextinformationen abrufen, zum Beispiel Erläuterungen zur Kennzahl und zu ihrer Datenquelle. Berücksichtigen Sie diese Angaben bei der Interpretation der Werte.
