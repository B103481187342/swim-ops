# Swim Ops

**Vertretungsmanagement für Schwimmkurse, automatisiert mit n8n**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Version](https://img.shields.io/badge/Version-0.1-lightgrey?style=flat-square)

### Problem

Fällt eine Übungsleitung aus, sind oft mehrere Kursgruppen gleichzeitig betroffen. Die Vertretung wird per WhatsApp gesucht. Dabei verliert man schnell den Überblick, welche Gruppe schon vergeben ist. Besonders schwierig wird es, wenn eine Vertretung nur einen Teil der Gruppen übernehmen kann.

### Lösung

Zwei Formulare und eine zentrale Tabelle. Jede betroffene Kursgruppe bekommt einen eigenen Eintrag mit Status. Vertretungen können **alle oder nur einzelne Gruppen** übernehmen, und es ist jederzeit sichtbar, was noch offen ist.

### 1 · Ausfall melden

Die ausfallende Person füllt ein Formular aus: Name, Datum, Ort, Rolle und alle betroffenen Kursgruppen. Der Workflow teilt die Meldung auf und speichert **jede Kursgruppe als eigenen Eintrag** mit dem Status `OFFEN`. Alle Einträge einer Meldung bekommen dieselbe `MeldungsID`. So bleibt erkennbar, dass sie zusammengehören.

![Ausfall melden](docs/screenshots/absence-workflow.png)

### 2 · Vertretung übernehmen

Die Vertretung gibt ihren Namen und die `MeldungsID` ein und entscheidet sich: **alle offenen Gruppen** oder **nur bestimmte**. Der Workflow lädt die offenen Einträge dieser Meldung und prüft je nach Auswahl, welche Gruppen übernommen werden. Diese wechseln auf `BESETZT`, und der Name der Vertretung wird eingetragen. Alle anderen Gruppen bleiben `OFFEN` und können von jemand anderem übernommen werden.

![Vertretung übernehmen](docs/screenshots/substitution-workflow.png)

### Bekannte Fehler in Version 0.1

Diese Punkte habe ich bei einem KI-gestützten Review der Workflows gefunden. Sie werden in Version 0.2 behoben.

1. **Eine Kursgruppe ist falsch geschrieben.** „Kraulschwimmen“ ist in den beiden Formularen unterschiedlich geschrieben. Deshalb kann diese Gruppe nicht einzeln übernommen werden.
2. **Die MeldungsID wird nicht angezeigt.** Nach dem Absenden sieht niemand die ID. Die Vertretung braucht sie aber, um die Meldung zu finden.
3. **Felder können leer bleiben.** Wird zum Beispiel keine Kursgruppe angekreuzt, wird nichts gespeichert, und niemand bekommt einen Hinweis.
4. **Keine Bestätigung für die Vertretung.** Nach dem Absenden erfährt sie nicht, ob die Übernahme geklappt hat.
5. **Doppelte Übernahmen sind möglich.** Übernehmen zwei Personen fast gleichzeitig dieselbe Gruppe, kann die zweite die erste überschreiben.

Dazu kommen ein paar kleine Aufräumarbeiten, etwa einheitliche Namen und Beschriftungen.

### Geplant für Version 0.2

Behebung der Fehler oben · Bestätigungsseiten mit MeldungsID · Benachrichtigungen · Auswahlliste offener Meldungen

### Selbst ausprobieren

```bash
docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

1. Data Table `Ausfallgruppen` anlegen, mit den Spalten `MeldungsID` · `Name` · `Datum` · `Ort` · `Kursgruppe` · `Rolle` · `Status` · `Vertretung`
2. Die beiden Dateien aus `workflows/` importieren und mit der Tabelle verknüpfen
3. Erst einen Ausfall melden, dann eine Vertretung übernehmen
