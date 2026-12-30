---
title: Datenerfassung per API
slug: i14y-api
weight: 70
type: docs
translationKey: i14y-api-partner
keywords: [I14Y, Interoperabilitätsplattform I14Y, I14Y, Interoperabilität, API, elektronische Schnittstelle, automatisiert, Endpunkte, Swagger, Schweiz]
---

Die Interoperabilitätsplattform I14Y bietet zwei elektronische Schnittstellen (APIs) an. Über diese lassen sich zahlreiche Funktionen der Weboberfläche programmatisch ausführen -- bei Bedarf vollständig automatisiert. Eine API ist insbesondere dann sinnvoll, wenn Metadaten regelmässig in grösseren Mengen abgerufen oder publiziert, Prozesse in bestehende Systeme integriert oder wiederkehrende Aufgaben ohne manuelle Schritte umgesetzt werden sollen.

I14Y bietet zwei APIs an: 

- **Public API**: Mit der öffentlichen API rufen Sie öffentlich publizierte Metadaten auf I14Y ab, ohne dass ein Authentifizierungstoken erforderlich ist.
- **Partner API**: Die Partner-Schnittstelle kann von Organisationen genutzt werden, die I14Y aktiv zur Publikation von Metadaten nutzen. Via diese Schnittstelle können -- zusätzlich zu den öffentlichen -- auch organisationsinterne Metadaten abgerufen, bearbeitet und publiziert werden. Dazu ist ein Authentifizierungstoken erforderlich (siehe unten).

## API-Dokumentation

Alle Informationen zu den APIs sind unter [https://apiconsole.i14y.admin.ch](https://apiconsole.i14y.admin.ch) zu finden. Dort stehen auch technische Dokumentationen (Swagger UI) zur Verfügung, in denen die einzelnen Attribute im Detail beschrieben werden:

- [Public API - Swagger UI](https://apiconsole.i14y.admin.ch/public/v1/index.html)
- [Partner API - Swagger UI](https://apiconsole.i14y.admin.ch/partner/v1/index.html)

Weitere Informationen zu den einzelnen Feldern sind im Anhang unter [Eingabefelder](/de/anhang/eingabefelder) zu finden. Wie die Endpunkte praktisch genutzt werden können, wird in den Tutorials im [I14Y-Github-Repository](https://github.com/metadata-swiss/tutorials) gezeigt.

## Möglichkeiten der Partner API

Mit der Partner API können berechtigte Nutzende Metadaten zu Datensätzen, elektronischen Schnittstellen, Behördenleistungen, Konzepten und Mapping-Tabellen verwalten. Je nach Objekttyp und Berechtigung stehen insbesondere folgende Aktionen zur Verfügung:

- Metadaten suchen und abrufen, neue Einträge erstellen sowie bestehende Einträge bearbeiten oder löschen.
- Publikationsniveau und Registrierungsstatus vorschlagen oder setzen.
- Datensatzstrukturen, Codelisteneinträge und Zuordnungen von Mapping-Tabellen importieren oder exportieren.

Welche Aktionen im Einzelfall zulässig sind, hängt unter anderem von den Berechtigungen und dem Status des Eintrags ab. Die vollständige Übersicht über Endpunkte, Parameter und Datenmodelle finden Sie in der [Partner API - Swagger UI](https://apiconsole.i14y.admin.ch/partner/v1/index.html).

## Authentifizierung

Um die Partner-API nutzen zu können, benötigen Sie ein Authentifizierungstoken. Dieser kann der Anfrage entweder manuell mitgegeben werden. Alternativ steht auch ein Maschine-zu-Maschine-Token für vollautomatisierte Prozesse zur Verfügung. 

### User-Token

Bei einer manuellen API-Abfrage müssen Sie das eigene Token mitgeben, das nach dem Einloggen auf I14Y erstellt wird. Gehen Sie wie folgt vor: Loggen Sie sich im [internen Bereich](https://input.i14y.admin.ch) der Plattform ein. Klicken Sie oben rechts auf das Personensymbol. Kopieren Sie das technische Token. Geben Sie dieses Token bei Ihren Anfragen an die API mit.

### Maschine-zu-Maschine-Token (M2M-Token)

Ein Maschine-zu-Maschine-Token ist nötig, wenn Sie den Bezug oder die Publikation von Metadaten vollständig automatisieren möchten, Skripte oder Anwendungen betreiben, die regelmässig und automatisiert auf die API zugreifen, oder keine manuelle Eingabe des User-Tokens bei jedem API-Aufruf durchführen möchten.

**Vorgehen zur Beantragung eines M2M-Tokens:**

1. Senden Sie eine E-Mail an das [Kompetenzzentrum Datenbewirtschaftung](mailto:i14y@bfs.admin.ch) mit folgenden Informationen:
   - kurze Erklärung zu Ihrem Vorhaben
   - Name der Organisation
   - erwartetes Zugriffsvolumen (ungefähre Anzahl API-Aufrufe)

2. Das Kompetenzzentrum Datenbewirtschaftung liefert Ihnen anschliessend:
   - den Namen eines technischen Nutzers
   - ein Passwort
   - einige Zeilen Code

3. Mit diesen Informationen kann Ihr Skript automatisiert ein gültiges Token beziehen.

### Identifikation von automatisierten Clients (User-Agent)

Bei der Nutzung der API mit automatisierten Clients, insbesondere bei der Verwendung von _Machine to Machine Tokens_, sollte ein aussagekräftiger _User Agent Header_ übermittelt werden. Diese Angabe ermöglicht es dem Kompetenzzentrum Datenbewirtschaftung und der Gruppe Metadatenplattform, die Nutzung der API besser zu verstehen und technische Probleme effizienter zu analysieren. Zudem erleichtert sie die Kontaktaufnahme mit der betreibenden Organisation einer Anwendung, falls ungewöhnliche Nutzungsmuster, Fehlkonfigurationen oder technische Probleme festgestellt werden.

Der _User Agent_ sollte Informationen enthalten, die den verwendeten Client oder die Anwendung  identifizieren. Bewährt hat sich ein Format, das den Namen der Anwendung oder des Dienstes sowie den Namen der nutzenden Organisation enthält. Die Angabe einer Kontaktadresse ist freiwillig, wird jedoch empfohlen, damit bei technischen Problemen oder auffälligem Verhalten eine rasche Rückmeldung möglich ist. Die Kontaktinformation wird ausschliesslich zu diesem Zweck verwendet. 

```
User-Agent: <ApplicationName>/<Version> (<Organisation>; contact: <E-Mail>)
```

Das folgende Beispiel zeigt einen API-Aufruf mit einem User-Agent als CURL-Befehl sowie in Python. Einzufügen ist das Token, zu ersetzen sind die Angaben in _User-Agent_.  

**CURL:**

```bash
curl -X GET "https://api.i14y.admin.ch/api/partner/v1/datasets/BUILDING_DWELLING_MASTER_DATA" \
  -H "Authorization: <ACCESS_TOKEN>" \
  -H "User-Agent: DataPortalSync/1.2 (i14y; contact: i14y@bfs.admin.ch)" \
  -H "Accept: application/json"
```

**Python:** 

```python
import requests

url = "https://api.i14y.admin.ch/api/partner/v1/datasets/BUILDING_DWELLING_MASTER_DATA"

headers = {
    "Authorization": "<ACCESS_TOKEN>",
    "User-Agent": "DataPortalSync/1.2 (i14y; contact: i14y@bfs.admin.ch)",
    "Accept": "application/json"
}

response = requests.get(url, headers=headers)
```

## Beispiel: Datensatz erfassen und öffentlich publizieren

Das folgende Beispiel erstellt einen Datensatz in der Produktionsumgebung, setzt dessen Registrierungsstatus auf «Recorded» und anschliessend das Publikationsniveau auf «Public». Dazu benötigen Sie die entsprechenden Berechtigungen, also mindestens die Rolle _Local Data Steward_. Beachten Sie, dass der Eintrag dadurch öffentlich zugänglich wird.

Voraussetzungen sind die Python-Bibliothek [requests](https://requests.readthedocs.io/), ein für die gewählte Umgebung gültiges Token mit den nötigen Berechtigungen und eine Datei `dataset_data.json` in UTF-8-Kodierung mit den Metadaten im Eingabeformat der Partner API, einschliesslich des umschliessenden `data`-Objekts. Das Datenmodell und die erforderlichen Felder sind in Swagger unter `POST /datasets` dokumentiert. Zur Orientierung können Sie einen bestehenden Datensatz mit `GET /datasets/{id}` abrufen und dessen JSON-Antwort anhand des Eingabeformats anpassen. Hinterlegen Sie das Token inklusive des Präfix' `Bearer` in der Umgebungsvariable `I14Y_TOKEN` und passen Sie den User-Agent an.

```python
import json
import os

import requests

base_url = "https://api.i14y.admin.ch/api/partner/v1"
headers = {
   "Authorization": f"{os.environ['I14Y_TOKEN']}",
   "User-Agent": "DataPortalSync/1.0 (MeineOrganisation; contact: kontakt@example.org)",
   "Accept": "application/json",
}

with open("dataset_data.json", encoding="utf-8") as file:
   dataset_data = json.load(file)

# 1. Datensatz erfassen. Die Antwort enthält die ID des neuen Eintrags.
response = requests.post(
   f"{base_url}/datasets", headers=headers, json=dataset_data, timeout=30
)
response.raise_for_status()
dataset_id = response.json()
print(f"Datensatz erstellt: {dataset_id}", flush=True)

# 2. Registrierungsstatus auf Recorded setzen.
response = requests.put(
   f"{base_url}/datasets/{dataset_id}/registration-status",
   headers=headers,
   params={"status": "Recorded"},
   timeout=30,
)
response.raise_for_status()
print("Registrierungsstatus auf Recorded gesetzt.")

# 3. Publikationsniveau direkt auf Public setzen.
response = requests.put(
   f"{base_url}/datasets/{dataset_id}/publication-level",
   headers=headers,
   params={"level": "Public"},
   timeout=30,
)
response.raise_for_status()
print("Publikationsniveau auf Public gesetzt.")
```

Falls die Statusänderung oder die öffentliche Publikation fehlschlägt, bleibt der bereits erstellte Datensatz bestehen. Verwenden Sie die ausgegebene ID, um den Eintrag und seinen Status zu prüfen und den fehlgeschlagenen Schritt erneut auszuführen, statt das gesamte Skript erneut zu starten.