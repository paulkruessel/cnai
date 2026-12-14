# Abgabe Übungsblatt 4

## Projektstart
### Namespace anlegen und Modell herunterladen
```bash
kubectl config use-context kind-cnai
kubectl apply -f k8s/00-namespace.yaml
kubectl config set-context --current --namespace campus
kubectl apply -f k8s/10-modelle.yaml
kubectl logs -f job/modell-download
```
### API-Key als Secret anlegen
```bash
python -c "import secrets; print(secrets.token_hex(16))"
kubectl create secret generic llm-key --from-literal=LLM_API_KEY=<dein-api-key>
```
### 3. Eigene Images bauen und in den kind-Cluster laden (nach Teil 3.3: cnai-app:4.2)
```bash
docker build -t cnai-app:4.1 app
docker build -t cnai-campus-mcp:4.1 campus_mcp
kind load docker-image cnai-app:4.1 cnai-campus-mcp:4.1 --name cnai
```

### Alle Dienste im Cluster starten
```bash
kubectl apply -f k8s/20-modell.yaml
kubectl apply -f k8s/30-zustand.yaml
kubectl apply -f k8s/40-campus-config.yaml -f k8s/50-campus-mcp.yaml -f k8s/60-campus-api.yaml
kubectl get pods -w
```

Sobald alle Pods im Status `1/1 Running` sind, in einem **zweiten Terminal** den lokalen Zugriff öffnen:
```bash
kubectl port-forward service/campus-api 8001:8001
python app/frag.py --health
```


# Teil 1
## Teil 1.1
```bash
python app/frag.py --sitzung kim --verlauf
  user      Ist O-108 am Freitag um 14 Uhr frei?
  assistant → raum_frei({"raum": "O-108", "datum": "2023-04-14"})
  tool      O-108 am 2023-04-14 (freitag): frei um 08:00, 09:45, 11:30, 14:00, 15:45, 17:30. Belegt: nichts.
  assistant Ja, O-108 am Freitag um 14 Uhr ist frei.
  user      Dann buch ihn mir für 14 Uhr, für die Lerngruppe Kim.
  assistant → raum_buchen({"raum": "O-108", "datum": "2023-04-14", "uhrzeit": "14:00", "name": "Lerngruppe Kim"})
  tool      Gebucht: O-108 am 2023-04-14 (freitag) um 14:00 für Lerngruppe Kim.
  assistant Gebucht: O-108 am Freitag um 14 Uhr für die Lerngruppe Kim.
  Status fertig · gelesen von Pod campus-api-7df7c5ffd6-2gdfx
```
## Aufgabe 1

| Bestandteil in Übung 3 (`compose.yaml`) | Umsetzung in Übung 4 (Kubernetes) | Kubernetes-Ressourcen | Bemerkung / Änderung |
| :--- | :--- | :--- | :--- |
| `ollama` (LLM-Laufzeitumgebung) | `modell` (`llama-server` aus `llama.cpp`) | `Deployment` (`modell`), `Service` (`modell`), `Secret` (`llm-key`) | Ollama fällt weg und wird durch einen eigenen Model Server (`llama-server`) mit OpenAI-API und API-Key-Schutz ersetzt. |
| `ollama-pull` / `modell-pull` (Einmal-Service zum Laden des Modells) & Docker-Volume | `modell-download` & `modelle` | `Job` (`modell-download`), `PersistentVolumeClaim` (`modelle`) | Lädt `Qwen2.5-3B-Instruct` (Q4_K_M) einmalig herunter und speichert die GGUF-Datei dauerhaft auf dem PVC. |
| `campus-mcp` (MCP-Werkzeugserver) | `campus-mcp` | `Deployment` (`campus-mcp`), `Service` (`campus-mcp`) | Läuft als eigener Pod mit fester Image-Version (`cnai-campus-mcp:4.0`) und ist clusterintern unter `campus-mcp:8000` erreichbar. |
| `app` (Orchestrator als CLI-Befehl `docker compose run --rm app ...`) | `campus-api` (`app/api.py`) | `Deployment` (`campus-api`), `Service` (`campus-api`) | Statt einzelner Terminal-Prozesse läuft der Orchestrator jetzt dauerhaft als HTTP-Webservice auf Port `8001`. |
| `.env`-Datei (Konfiguration & Secrets) | `campus-config`& `llm-key` | `ConfigMap` (`campus-config`), `Secret` (`llm-key`) | Unkritische Einstellungen (`LLM_BASE_URL`, `LLM_MODEL`, `MCP_URL`, `HEUTE`, `PROMPT`) liegen in der ConfigMap, der `LLM_API_KEY` getrennt im Secret. |
| Lokale Bind-Mounts (`./app/sitzungen`, `./app/memory.json`) & In-Memory-Buchungen | Zustandsspeicher Valkey *(folgt in Teil 2)* | `Deployment` (`zustand`), `Service` (`zustand`) | Lokale Dateien und RAM-Dicts funktionieren mit mehreren Replikas nicht mehr und werden ab Teil 2 durch Valkey ersetzt. |

#### Was ganz weggefallen ist
- Ollama: Wurde komplett entfernt und durch `llama-server` ersetzt, um Modellparameter (`--ctx-size`, `--parallel`, `--cache-ram`) und Metriken direkt steuern zu können.
- Interaktive CLI-Aufrufe (`orchestrator.py` mit `input()`): Im Cluster gibt es kein Terminal pro Nutzeranfrage; Bestätigungen und Ablehnungen laufen stattdessen als eigene HTTP-Endpunkte (`POST /sitzungen/<id>/bestaetigen` bzw. `/ablehnen`).
- Supervisor (TODO 4d aus Übung 3): Wird in Übung 4 nicht mehr benötigt, da `campus-api` den Ablauf direkt über HTTP-Endpunkte und Checkpoints steuert.


## Aufgabe 2
In 20-modell.yaml werden 2 CPUs minimum requested, das maximum sind 4. Wir brauchen 4, da wir mit --threads 4 maximal 4 parallele
Threads festlegen die sonst nicht tatsächlich gleichzeitig laufen könnten, aus dem selben Grund wären mehr als 4 unnötig und hätten 
keinen weiteren Vorteil.

Die Memory wird mit mindestens 3Gi und maximal 4 Gi requested. Der benötigte Speicher setzt sich aus Größe der Gewichte und des
KV-Caches zusammen. Die Gewichte Datei qwen2.5-3b-instruct-q4_k_m.gguf ist 2104932768 Bytes groß (kubectl exec deployment/modell -- ls -la /models/), der KV-Chache kann folgendermaßen berechnet werden: Qwen2.5-3B-Instruct hat 36 Schichten mit 2 KV-Köpfen mit je 128 werten.
Wir wollen 4096 Tokens pro Slot bei 4 slots, also "--ctx-size" - "16384".
Daher ist die benötigte größe 2 (K und V) × 36 × 2 × 128 × 2 Byte = 36.864 Byte = 36 KiB pro Token, 16384 Token plätze × 36 KiB = 576 MiB

Durch --cache-ram 512 kommen noch maximal 512 MiB für den Prompt-Cache hinzu, so kommt man auf mind. ca. 3 GiB Bedarf. Ein GiB als Puffer 
nach oben gibt uns die Grenze die in Limits gesetzt wird.

### tatsächlicher Verbrauch:
nach dem Start: 
```bash
kubectl exec deployment/modell -- cat /sys/fs/cgroup/memory/memory.stat | Select-String -Pattern "^(rss|cache) "

cache 2106085376 # ~1,96 GiB (entspricht den Modellgewichten von 2,10 GB)
rss 2016227328 # ~1,88 GiB (KV-Cache 576 MiB + Prompt-Cache/Rechenpuffer)
```

## Aufgabe 3
Wenn der Model Server neu startet (nach einem Absturz oder Update), benötigt er eine Weile, um die Modellgewichte 
zu laden. Würde GET /bereit den Model Server prüfen, würden in dieser Zeit alle Replikas von campus-api als unready 
markiert und von Kubernetes komplett aus dem Routing genommen.

# Teil 2

## Teil 2.1
```batch
 kubectl logs -f job/replika-test
✓ Pods hinter campus-api: {'campus-api-7df7c5ffd6-wcskq': 16, 'campus-api-7df7c5ffd6-2gdfx': 14}
✓ Frage von Pod campus-api-7df7c5ffd6-wcskq: Status wartet_auf_bestaetigung {'werkzeug': 'raum_buchen', 'argumente': '{"raum": "O-108", "datum": "2026-11-06", "uhrzeit": "08:00", "name": "Testgruppe 3181"}'}
✗ Sitzung lesen 10-mal: NICHT gefunden auf campus-api-7df7c5ffd6-2gdfx: 5, gefunden auf campus-api-7df7c5ffd6-wcskq: 5
    Bestätigung [409] von Pod campus-api-7df7c5ffd6-2gdfx: Die Sitzung wartet auf keine Bestätigung (Status fertig).
    Bestätigung [200] von Pod campus-api-7df7c5ffd6-wcskq: Der Raum O-108 ist für die Testgruppe 3181 am 06. November 2026 um 08:00 Uhr gebucht.
✗ Zwei gleichzeitige Bestätigungen: Statuscodes [200, 409] (erwartet [200, 409]), aber Pod campus-api-7df7c5ffd6-2gdfx kannte die Sitzung gar nicht
✗ Werkzeugergebnisse im Checkpoint, 6-mal gelesen: [None, None, None, 1, None, None] (erwartet jedes Mal 1, None = nicht gefunden)
✓ Buchung in raum_frei sichtbar: 6 von 6 Abfragen
✗ raum_buchen zweimal mit denselben Argumenten: Fehler: O-108 ist am 2026-11-06 (freitag) um 08:00 belegt. Frei sind noch: 09:45, 11:30, 1
✓ raum_buchen mit anderem Namen: Fehler: O-108 ist am 2026-11-06 (freitag) um 08:00 belegt. Frei sind noch: 09:45, 11:30, 1

4 von 8 Prüfungen bestanden.
```

### Aufgabe 1
Sitzung lesen 10-mal: schlägt 5 mal fehl weil die Abfrage auf den zweiten Pod geleitet wird der Zustand liegt aber nur im ersten Pod.
Zwei gleichzeitige Bestätigungen: Einmal wird auf den richtigen Pod bestätigt -> 200, einmal auf dem falschen, dessen Zustand erwartet
aber keine Bestätigung -> 409
Werkzeugergebnisse im Checkpoint, 6-mal gelesen: Ähnlich wie Sitzung lesen 10-mal, werkzeigergebnis liegt nur lokal im ersten Pod, wenn
die Abfrage auf den falschen geleitet wird gibt es kein Ergebnis zu lesen.
raum_buchen zweimal mit denselben Argumenten: Der raum wird gebucht und im campus mcp pod wird das gespeichert, eine zweite identische
Anfrage schlägt fehl da keine Idempotenz implementiert ist.

### Aufgabe 2
kubectl exec deployment/campus-api -- python mcp_werkzeuge.py -> Session termination failed: 404, 
kubectl logs -l app=campus-mcp --tail=20 -> 404 Fehler, z.B. INFO: 10.244.0.7:45502 - "GET /mcp HTTP/1.1" 404 Not Found
Werden die Anfragen an den falschen MCP Pod geleitet findet er die Session nicht (unterschiedliche Session IDs) -> Not Found Fehler
(Zustand liegt wieder im speicher des Pods)

## Teil 2.2

### Aufgabe 1
```batch
kubectl logs -f job/replika-test
✓ Pods hinter campus-api: {'campus-api-57b995f559-6ctpw': 13, 'campus-api-57b995f559-9nwgj': 17}
✓ Frage von Pod campus-api-57b995f559-9nwgj: Status wartet_auf_bestaetigung {'werkzeug': 'raum_buchen', 'argumente': '{"raum": "O-108", "datum": "2026-11-06", "uhrzeit": "09:45", "name": "Testgruppe 8353"}'}
✓ Sitzung lesen 10-mal: gefunden auf campus-api-57b995f559-6ctpw: 6, gefunden auf campus-api-57b995f559-9nwgj: 4
    Bestätigung [409] von Pod campus-api-57b995f559-9nwgj: Die Sitzung wird gerade bearbeitet (Sperre). Später noch einmal versuchen.
    Bestätigung [200] von Pod campus-api-57b995f559-9nwgj: Der Raum O-108 ist für den Tag 2026-11-06 (Freitag) um 09:45 Uhr gebucht für die Testgruppe 8353.
✓ Zwei gleichzeitige Bestätigungen: Statuscodes [200, 409] (erwartet [200, 409])
✓ Werkzeugergebnisse im Checkpoint, 6-mal gelesen: [1, 1, 1, 1, 1, 1] (erwartet jedes Mal 1, None = nicht gefunden)
✓ Buchung in raum_frei sichtbar: 6 von 6 Abfragen
✓ raum_buchen zweimal mit denselben Argumenten: Gebucht: O-108 am 2026-11-06 (freitag) um 09:45 für Testgruppe 8353.
✓ raum_buchen mit anderem Namen: Fehler: O-108 ist am 2026-11-06 (freitag) um 09:45 belegt. Frei sind noch: 08:00, 11:30, 1

8 von 8 Prüfungen bestanden.
```
Sitzung lesen 10-mal: Die Sitzung liegt nicht mehr lokal im Pod sondern bei Valkey -> egal welcher Pod die Anfrage bekommt, er kann
die Sitzung mit der ID finden

Zwei gleichzeitige Bestätigungen: Wir kriegen zwar die gleichen
Codes, es passiert aber etwas anderes: Beide Bestätigungen können
von beiden Pods verarbeitet werden, der Fehler tritt nicht auf,
weil Pod 2 die Sitzung nicht kennt und mit der Bestätigung nichts
anfangen kann, sondern weil er genau weiß worauf sich die Bestätigung
bezieht und das bereits eine eingegangen ist, da der Zustand im
Valkey liegt und er durch die Sperre erst nach der Bearbeitung der
Bestätigung durch Pod 1 in der Session weiter machen kann.

Werkzeugergebnisse im Checkpoint, 6-mal gelesen: Auch hier: Zustand nun im Valkey, ergebnisse sind für jeden Pod sichtbar

raum_buchen zweimal mit denselben Argumenten: Unser neue Idempotenz
sorgt dafür, dass auch beim zweiten mal die selbe antwort kommt.

### Aufgabe 2
Die Sperre verhindert, dass zwei Pods gleichzeitig and der selben
Session arbeiten. Gäbe es sie nicht, könnten z.B. zwei Bestätigungen
gleichzeitig geschickt und von zwei unterschiedlichen Pods
entgegengenommen werden, dann würden beide das Tool nutzen und der
jeweilige Werkzeugaufruf doppelt stattfinden. Sie muss nach einer gewissen Zeit verfallen, da es passieren könnte, dass ein Pod
während er sie hält abstürzt, dann wäre die Session sonst für
immer gesperrt.

### Aufgabe 3
Zunächst erscheint die Idempotenz so sinnvoll, die selbe Anfrage für
die selbe Lerngruppe sollte nicht als Fehler zurückkommen, wenn ja 
eine erfolgreiche Buchung existiert, da es die gleiche Anfrage ist.
Wenn aber jemand anderes zufällig den gleichen Namen wählt und den
gleichen Slot buchen will, haben wir ein Problem da nun zwei
unterschiedliche User beide glauben ihre Buchung sei erfolgreich
gewesen. Eine eindeutige ID würde dieses Problem lösen. Eine
identische Anfrage mit identischer ID kann als genau gleich behandelt
und von einer identischen Anfrage eines anderen Users mit anderer
ID unterschieden werden, der dann wieder einen Fehler erhält.

### Aufgabe 4
RWO(ReadWriteOnce) bedeutet genau ein Node darf gleichzeitig ein
Volume lesen und schreiben. Unser cluster läuft in einem Node,
bei mehreren Nodes würde das aber scheitern da der Zugriff auf das
PVC durch einen zweiten Node fehlschlagen würde.