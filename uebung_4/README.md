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
### Eigene Images bauen und in den kind-Cluster laden
```bash
docker build -t cnai-app:4.2 app
docker build -t cnai-campus-mcp:4.1 campus_mcp
kind load docker-image cnai-app:4.2 cnai-campus-mcp:4.1 --name cnai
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

## Teil 2.3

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

# Teil 3
## Teil 3.1
### Experiment 1: Pods löschen
API Starten:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl port-forward service/campus-api 8001:8001
Forwarding from 127.0.0.1:8001 -> 8001
Forwarding from [::1]:8001 -> 8001
Handling connection for 8001
```
Beobachter starten:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl run beobachten --restart=Never --image=cnai-app:4.1 -- beobachten.py --sekunden 240
pod/beobachten created
```
Pod in Bestätigungszustand bringen:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp1b "Buch mir bitte O-108 am Freitag um 15:45 für die Lerngruppe Paul."
[200] Pod campus-api-6c75b4fff7-dnzhl · Version 1.0 · 5.7 s · 1 Modellaufrufe gesamt
  ⏸ wartet auf Bestätigung: raum_buchen({"raum": "O-108", "datum": "2026-11-05", "uhrzeit": "15:45", "name": "Lerngruppe Paul"})
    weiter mit --bestaetigen oder --ablehnen
  Sitzung exp1b · wartet_auf_bestaetigung
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4>
```
Pods löschen:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl delete pod -l app=campus-api
pod "campus-api-6c75b4fff7-dnzhl" deleted from campus namespace
pod "campus-api-6c75b4fff7-tmzdf" deleted from campus namespace
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4>
```
Beobachter mitlesen (eigenes Terminal, direkt nach dem Start):
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl logs -f beobachten
   0.0 s  neuer Pod antwortet: campus-api-6c75b4fff7-dnzhl (Version 1.0)
   0.0 s  [200] Version 1.0
   0.5 s  neuer Pod antwortet: campus-api-6c75b4fff7-tmzdf (Version 1.0)
  43.7 s  FEHLER URLError: <urlopen error [Errno 111] Connection refused>
  47.2 s  FEHLER URLError: <urlopen error timed out>
  47.7 s  neuer Pod antwortet: campus-api-6c75b4fff7-nwnrr (Version 1.0)
  47.7 s  [200] Version 1.0
  52.2 s  neuer Pod antwortet: campus-api-6c75b4fff7-vmd9n (Version 1.0)
```
Auf neue Pods warten:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl get pods -l app=campus-api -w
NAME                          READY   STATUS    RESTARTS   AGE
campus-api-6c75b4fff7-nwnrr   0/1     Running   0          4s
campus-api-6c75b4fff7-vmd9n   0/1     Running   0          4s
campus-api-6c75b4fff7-nwnrr   1/1     Running   0          4s
campus-api-6c75b4fff7-vmd9n   1/1     Running   0          8s
```
Port-Forward neu starten (bricht ab, weil sein Pod gelöscht wurde):
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl port-forward service/campus-api 8001:8001
```
Sitzung lesen und bestätigen:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp1b --verlauf
  user      Buch mir bitte O-108 am Freitag um 15:45 für die Lerngruppe Paul.
  assistant → raum_buchen({"raum": "O-108", "datum": "2026-11-05", "uhrzeit": "15:45", "name": "Lerngruppe Paul"})
  Status wartet_auf_bestaetigung · gelesen von Pod campus-api-6c75b4fff7-nwnrr
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp1b --bestaetigen
[200] Pod campus-api-6c75b4fff7-nwnrr · Version 1.0 · 4.6 s · 2 Modellaufrufe gesamt
  → raum_buchen({'raum': 'O-108', 'datum': '2026-11-05', 'uhrzeit': '15:45', 'name': 'Lerngruppe Paul'})
  ← Gebucht: O-108 am 2026-11-05 (donnerstag) um 15:45 für Lerngruppe Paul.

Der Raum O-108 ist für die Lerngruppe Paul am Freitag um 15:45 gebucht.

  Sitzung exp1b · fertig
```

#### Auswertung
Was ist noch da: Die komplette Sitzung inklusive offener Aktion. Die Frage
wurde von Pod dnzhl bearbeitet, gelesen und bestätigt hat aber Pod nwnrr,
den es beim Stellen der Frage noch gar nicht gab. Der Checkpoint liegt seit
Teil 2 nicht mehr lokal im Pod sondern im Valkey unter sitzung:exp1b -> die
API Pods sind zustandslos und ein gelöschter Pod nimmt nichts mit. Eine
Sperre war beim Löschen nicht gesetzt, da gerade keine Anfrage lief.

Beobachter: Zwischen 43,7 s und 47,7 s war der Service ca. 4 Sekunden nicht
erreichbar (erst Connection refused, dann timed out). Die alten Pods waren
weg, die neuen noch nicht ready. maxUnavailable: 0 hilft hier nicht, da das
nur bei einem Rollout durch das Deployment greift, ein manuelles
kubectl delete pod auf beide Pods umgeht das. Es werden zwar sofort neue
Pods erstellt, die brauchen aber bis die Readiness-Probe besteht
(initialDelaySeconds: 3, periodSeconds: 5) ein paar Sekunden.

Was hätte eine Person bemerkt: Wer genau in diesen 4 Sekunden eine Anfrage
schickt bekommt einen Verbindungsfehler, ein erneuter Versuch kurz danach
funktioniert wieder. Die offene Buchung geht nicht verloren, die Bestätigung
danach läuft ganz normal durch. (Die Antwort sagt Freitag, gebucht wird aber
der 05.11., ein Donnerstag -> bekannter Datumsfehler von Qwen2.5-3B, hat mit
dem Ausfall nichts zu tun.)

### Experiment 1b: Valkey-Pod löschen
Beobachter starten:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl run beobachten --restart=Never --image=cnai-app:4.1 -- beobachten.py --sekunden 240
pod/beobachten created
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl logs -f beobachten
   0.0 s  neuer Pod antwortet: campus-api-6c75b4fff7-nwnrr (Version 1.0)
   0.0 s  [200] Version 1.0
   1.5 s  neuer Pod antwortet: campus-api-6c75b4fff7-vmd9n (Version 1.0)
```
Sitzung in Bestätigungszustand bringen:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp1c "Buch mir bitte O-108 am Freitag um 17:30 für die Lerngruppe Paul."
[200] Pod campus-api-6c75b4fff7-nwnrr · Version 1.0 · 5.85 s · 1 Modellaufrufe gesamt
  ⏸ wartet auf Bestätigung: raum_buchen({"raum": "O-108", "datum": "2026-11-05", "uhrzeit": "17:30", "name": "Lerngruppe Paul"})
    weiter mit --bestaetigen oder --ablehnen
  Sitzung exp1c · wartet_auf_bestaetigung
```
Inhalt von Valkey vor dem Löschen:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl exec deployment/zustand -- valkey-cli keys '*'
sitzung:exp1b
buchung:O-108:2026-11-05:15:45
sitzung:exp1c
sitzung:ausfall-api
buchung:O-108:2026-11-06:14:00
sitzung:exp1
buchung:O-108:2026-11-05:11:30
```
Valkey-Pod löschen:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl delete pod -l app=zustand
pod "zustand-575b88b89d-7hf5v" deleted from campus namespace
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl get pods -w
NAME                          READY   STATUS      RESTARTS      AGE
beobachten                    1/1     Running     0             38s
campus-api-6c75b4fff7-nwnrr   1/1     Running     0             7m35s
campus-api-6c75b4fff7-vmd9n   1/1     Running     0             7m35s
campus-mcp-55fc7b477f-vwg7c   1/1     Running     2 (20m ago)   5h45m
campus-mcp-55fc7b477f-zqvzt   1/1     Running     2 (20m ago)   5h45m
modell-84889d474c-2lp6c       1/1     Running     1 (21m ago)   5h45m
modell-download-w4gqx         0/1     Completed   0             5h47m
zustand-575b88b89d-rw4rf      1/1     Running     0             3s
```
Inhalt von Valkey nach dem Neustart:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl exec deployment/zustand -- valkey-cli keys '*'
sitzung:exp1c
sitzung:ausfall-api
buchung:O-108:2026-11-06:14:00
sitzung:exp1
buchung:O-108:2026-11-05:11:30
sitzung:exp1b
buchung:O-108:2026-11-05:15:45
```
Sitzung lesen und bestätigen:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp1c --verlauf
  user      Buch mir bitte O-108 am Freitag um 17:30 für die Lerngruppe Paul.
  assistant → raum_buchen({"raum": "O-108", "datum": "2026-11-05", "uhrzeit": "17:30", "name": "Lerngruppe Paul"})
  Status wartet_auf_bestaetigung · gelesen von Pod campus-api-6c75b4fff7-nwnrr
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp1c --bestaetigen
[200] Pod campus-api-6c75b4fff7-nwnrr · Version 1.0 · 3.86 s · 2 Modellaufrufe gesamt
  → raum_buchen({'raum': 'O-108', 'datum': '2026-11-05', 'uhrzeit': '17:30', 'name': 'Lerngruppe Paul'})
  ← Gebucht: O-108 am 2026-11-05 (donnerstag) um 17:30 für Lerngruppe Paul.

Der Raum O-108 ist für die Lerngruppe Paul am Freitag um 17:30 gebucht.

  Sitzung exp1c · fertig
```

#### Auswertung
Was ist noch da: Alles, vorher und nachher sind die gleichen 7 Schlüssel
in Valkey (nur andere Reihenfolge), auch die offene Sitzung exp1c ließ sich
ganz normal bestätigen. Valkey hält die Daten zwar im Arbeitsspeicher, läuft
aber mit --appendonly yes und schreibt jede Änderung in eine Datei unter
/data, die auf dem PVC zustand-daten liegt. Der neue Pod hängt das gleiche
PVC ein und liest die Datei beim Start wieder ein. Durch die Strategie
Recreate läuft dabei nie ein zweiter Pod auf derselben Datei. Verloren gehen
könnte höchstens was in der letzten Sekunde vor dem Löschen geschrieben wurde
(Valkey schreibt die Datei standardmäßig nur einmal pro Sekunde auf die Platte).

Beobachter: Keine Fehler. Der fragt aber nur /health ab und das prüft Valkey
gar nicht. Die API Pods sind auch nicht unready geworden, die Readiness-Probe
(/bereit) pingt Valkey zwar, muss aber erst 3 mal hintereinander fehlschlagen
(failureThreshold Standard 3, alle 5 s), der neue Valkey Pod war aber schon
nach ca. 3 s wieder da.

Was hätte eine Person bemerkt: Praktisch nichts. Nur wer genau in den paar
Sekunden ohne Valkey eine Anfrage schickt, hätte einen Fehler bekommen
(api.py gibt dann 502 zurück, weil Sitzung bzw. Sperre nicht gelesen werden
können). Danach funktioniert alles wieder und es ist nichts verloren.

### Experiment 2: Pod während der Arbeit hart löschen
Den Pod, der die Frage bearbeitet, kennt man schon vorher: frag.py läuft über
das Port-Forward und das hängt an genau einem Pod (python app/frag.py --health).
Damit der Pod wirklich mitten in der Arbeit stirbt, wird das Löschen mit
Verzögerung gestartet und direkt danach die Frage gestellt. Gemacht in zwei
Varianten: einmal früh (5 s, während des ersten Modellaufrufs) und einmal spät
(11 s, nach den Werkzeugaufrufen, während des zweiten Modellaufrufs).

#### Variante A: früher Kill (exp2b)
```bash
PS C:\Users\krues> Start-Sleep 5; kubectl delete pod campus-api-6c75b4fff7-nwnrr --grace-period=0 --force
Warning: Immediate deletion does not wait for confirmation that the running resource has been terminated. The resource may continue to run on the cluster indefinitely.
pod "campus-api-6c75b4fff7-nwnrr" force deleted from campus namespace
```
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp2b "Was gibt es heute in der Mensa, ist O-108 heute um 14 Uhr frei, und wie melde ich mich zur Prüfung an?"
Verbindung abgebrochen (RemoteDisconnected: Remote end closed connection without response). Ist der Pod neu gestartet?
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp2b --verlauf
{
 "fehler": "Diese Sitzung gibt es nicht.",
 "pod": "campus-api-6c75b4fff7-vmd9n",
 "version": "1.0"
}
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl exec deployment/zustand -- valkey-cli ttl sperre:exp2b
165
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp2b "Und morgen?"
[409] Pod campus-api-6c75b4fff7-vmd9n · Version 1.0
  Fehler: Die Sitzung wird gerade bearbeitet (Sperre). Später noch einmal versuchen.
```
Sperre läuft ab (ttl mehrfach abgefragt: 82, 49, 47, 35, 17, 3, -2), danach:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp2b --fortsetzen
[409] Pod campus-api-6c75b4fff7-vmd9n · Version 1.0
  Fehler: Nichts fortzusetzen (Status fertig).
  Sitzung exp2b · fertig
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp2b --verlauf
{
 "fehler": "Diese Sitzung gibt es nicht.",
 "pod": "campus-api-6c75b4fff7-vmd9n",
 "version": "1.0"
}
```
Beobachter:
```bash
   0.0 s  neuer Pod antwortet: campus-api-6c75b4fff7-nwnrr (Version 1.0)
   0.0 s  [200] Version 1.0
   1.5 s  neuer Pod antwortet: campus-api-6c75b4fff7-vmd9n (Version 1.0)
  20.1 s  neuer Pod antwortet: campus-api-6c75b4fff7-d8l8t (Version 1.0)
```

#### Variante B: später Kill (exp2e)
```bash
PS C:\Users\krues> Start-Sleep 11; kubectl delete pod campus-api-6c75b4fff7-d8l8t --grace-period=0 --force
Warning: Immediate deletion does not wait for confirmation that the running resource has been terminated. The resource may continue to run on the cluster indefinitely.
pod "campus-api-6c75b4fff7-d8l8t" force deleted from campus namespace
```
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp2e "Was gibt es heute in der Mensa, und ist O-108 heute um 14 Uhr frei?"
Verbindung abgebrochen (RemoteDisconnected: Remote end closed connection without response). Ist der Pod neu gestartet?
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp2e --verlauf
  user      Was gibt es heute in der Mensa, und ist O-108 heute um 14 Uhr frei?
  assistant → mensa_speiseplan({"datum": "2023-03-15"}), raum_frei({"raum": "O-108", "datum": "2023-03-15"})
  tool      Mensa am mittwoch, 2023-03-15: - Falafel mit Hummus (vegan), 3,40 Euro - Hähnchen mit Reis, 3,40 Euro - Käsespätzle, 3,40 Euro
  tool      O-108 am 2023-03-15 (mittwoch): frei um 08:00, 09:45, 11:30, 15:45, 17:30. Belegt: 14:00 (Datenbanken).
  Status laeuft · gelesen von Pod campus-api-6c75b4fff7-v56kf
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl exec deployment/zustand -- valkey-cli ttl sperre:exp2e
160
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp2e "Und morgen?"
[409] Pod campus-api-6c75b4fff7-v56kf · Version 1.0
  Fehler: Die Sitzung wird gerade bearbeitet (Sperre). Später noch einmal versuchen.
```
Sperre läuft ab (ttl: 123, -2), danach:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python app/frag.py --sitzung exp2e --fortsetzen
[200] Pod campus-api-6c75b4fff7-v56kf · Version 1.0 · 6.5 s · 2 Modellaufrufe gesamt

Heute in der Mensa gibt es:
- Falafel mit Hummus (vegan), 3,40 Euro
- Hähnchen mit Reis, 3,40 Euro
- Käsespätzle, 3,40 Euro

O-108 ist heute um 14 Uhr belegt.

  Sitzung exp2e · fertig
```
Beobachter (lief über exp2d und exp2e, also zwei gelöschte Pods):
```bash
   0.0 s  neuer Pod antwortet: campus-api-6c75b4fff7-vmd9n (Version 1.0)
   0.0 s  [200] Version 1.0
   0.5 s  neuer Pod antwortet: campus-api-6c75b4fff7-d8l8t (Version 1.0)
  67.4 s  neuer Pod antwortet: campus-api-6c75b4fff7-v56kf (Version 1.0)
 146.8 s  neuer Pod antwortet: campus-api-6c75b4fff7-pxjdm (Version 1.0)

Abfragen: {'ok': 598} · Pods gesehen: 4
```

#### Auswertung
Was bekommt der Client: Keine HTTP-Antwort, die Verbindung wird einfach
geschlossen (RemoteDisconnected), das Port-Forward bricht auch ab.

Sperre: api.py setzt die Sperre ganz am Anfang mit SET sperre:<id> ... NX EX 180,
freigegeben wird sie im finally von sperre(). Mit --grace-period=0 --force wird
der Prozess aber sofort gekillt, das finally läuft nie. Die Sperre bleibt also
stehen obwohl keiner mehr an der Sitzung arbeitet -> jede weitere Anfrage
(auch "Und morgen?") bekommt 409. Erst nach Ablauf der TTL ist die Sitzung
wieder frei. Ohne TTL wäre die Sitzung für immer gesperrt.

Checkpoint: frage_stellen() hängt die Frage nur im Speicher an, den ersten
Checkpoint schreibt ausfuehren() erst nach dem ersten Übergang (Modellaufruf
oder Werkzeug). Deshalb hängt es davon ab wann der Pod stirbt:
- Variante A: Kill während des ersten Modellaufrufs -> es wurde noch gar nichts
  gespeichert, die Sitzung existiert nicht. --fortsetzen legt dann eine leere
  Sitzung an, die hat Status fertig -> 409 "Nichts fortzusetzen". Die Frage ist
  verloren und muss neu gestellt werden.
- Variante B: Kill nach den Werkzeugaufrufen -> Checkpoint mit Status laeuft,
  beide Werkzeugergebnisse sind drin. --fortsetzen macht genau dort weiter:
  nur ein weiterer Modellaufruf für die Antwort (2 gesamt, 1 vorher + 1 jetzt),
  die Werkzeuge werden nicht nochmal ausgeführt.

Sofort weitermachen geht in beiden Fällen nicht (409 durch die Sperre), erst
nach max. 180 s. Fortgesetzt wird auch nicht automatisch, das muss jemand mit
--fortsetzen anstoßen.

Beobachter: Keine Fehler (598 mal ok), weil immer nur ein Pod gelöscht wurde
und der zweite die ganze Zeit weiter geantwortet hat. Die Ersatz-Pods tauchen
kurz danach auf.

Was hätte eine Person bemerkt: Die laufende Frage bricht mit einem
Verbindungsfehler ab und die Sitzung ist danach bis zu 3 Minuten blockiert
("wird gerade bearbeitet"). Je nachdem wann der Pod stirbt ist die Frage ganz
weg oder kann fortgesetzt werden. Andere Nutzer mit anderen Sitzungen merken
nichts, die landen einfach auf der zweiten Replika.

## Teil 3.2 OOMKilled
Pods im eigenen Terminal beobachtet mit `kubectl get pods -l app=modell -w`.
Speicher im Ausgangszustand (Limit 4Gi):
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl exec deployment/modell -- grep -E "^(anon|file) " /sys/fs/cgroup/memory.stat
anon 2112974848
file 2137657344
```

### Limit 1Gi
Requests und Limits in 20-modell.yaml auf 1Gi gesetzt:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl apply -f k8s/20-modell.yaml
deployment.apps/modell configured
service/modell unchanged
```
Beobachter (Auszug):
```bash
modell-84889d474c-2lp6c   1/1     Running            1 (42m ago)   6h5m
modell-5495978fbd-8nk95   0/1     ContainerCreating  0             0s
modell-5495978fbd-8nk95   0/1     Running            0             2s
modell-5495978fbd-8nk95   0/1     OOMKilled          0             8s
modell-5495978fbd-8nk95   0/1     CrashLoopBackOff   1 (2s ago)    11s
modell-5495978fbd-8nk95   0/1     OOMKilled          2 (18s ago)   27s
modell-5495978fbd-8nk95   0/1     CrashLoopBackOff   3 (3s ago)    64s
modell-5495978fbd-8nk95   0/1     CrashLoopBackOff   4 (2s ago)    114s
modell-5495978fbd-8nk95   0/1     CrashLoopBackOff   5 (1s ago)    3m20s
modell-5495978fbd-8nk95   0/1     CrashLoopBackOff   6 (3s ago)    6m6s
```
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl describe pod modell-5495978fbd-8nk95
...
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      Mon, 14 Dec 2026 19:56:57 +0100
      Finished:     Mon, 14 Dec 2026 19:56:59 +0100
    Ready:          False
    Restart Count:  5
    Limits:
      cpu:     4
      memory:  1Gi
...
Events:
  Warning  Unhealthy  3m (x2 over 3m52s)    kubelet  Startup probe failed: Get "http://10.244.0.25:8080/health": dial tcp 10.244.0.25:8080: connect: connection refused
  Warning  Unhealthy  2m9s (x3 over 3m58s)  kubelet  Startup probe failed: HTTP probe failed with statuscode: 503
  Warning  BackOff    95s (x20 over 3m51s)  kubelet  Back-off restarting failed container llama-server in pod modell-5495978fbd-8nk95_campus(...)
```
Der neue Pod startet, fängt an das Modell zu laden (Startup-Probe bekommt
schon 503 = lädt noch) und wird nach ca. 2 s vom Kernel gekillt (OOMKilled,
Exit Code 137 = SIGKILL). Kubernetes startet ihn immer wieder neu, mit immer
längeren Pausen dazwischen (CrashLoopBackOff). Der alte Pod 2lp6c läuft
dabei einfach weiter: beim Rolling Update wird der alte Pod erst beendet wenn
der neue ready ist, und das passiert nie.

### Limit 2304Mi
Requests und Limits auf 2304Mi, apply -> configured, neuer Pod t86mg nach 7 s
1/1, alter Pod und der 1Gi-Pod werden beendet.
Last erzeugt, Speicher alle 3 s mitgeschrieben (Auszug):
```bash
20:01:45  anon 1990029312  file 98795520     <- nach dem Start
20:02:17  anon 2104815616  file 98795520     <- --anfrage anfrage.json -n 4 --ohne-cache -r 2, Runde 1
20:03:43  anon 2107326464  file 98795520
20:04:11  anon 2115244032  file 98795520
20:04:15  anon 2301911040  file 98795520     <- Runde 2
20:05:31  anon 2301915136  file 98795520
20:07:28  anon 2301915136  file 98795520     <- -n 8 -r 1 --max-tokens 256 läuft
20:07:31  anon 1307566080  file 98791424     <- OOMKilled, Container startet neu
20:07:34  anon 1989730304  file 98795520
```
Messung mit 4 parallelen echten Anfragen ohne Cache bei 2304Mi:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python messen/messen.py --anfrage anfrage.json -n 4 --ohne-cache -r 2
Server: http://localhost:8080   Modell: (nicht angegeben)
4 parallel x 2 Runden, max_tokens 128, Temperatur 0.0, Anfrage aus anfrage.json, ohne Prompt-Cache
Warmlauf (nicht gezählt): TTFT 27.734 s, 33 Token in 29.19 s
  Runde 1: 4 Anfrage(n), 132 Token in 114.31 s
  Runde 2: 4 Anfrage(n), 132 Token in 114.08 s

Kennzahl                   p50       p90    Mittel       Max
TTFT [s]               111.030   111.300   111.030   111.416
TPOT [ms/Token]           86.2      88.1      86.5      88.2
Gesamtzeit [s]          114.05    114.26    114.06    114.31
Output-Token                33        33        33        33
Token/s je Anfrage         0.3       0.3       0.3       0.3

Anfragen: 8   Output-Token: 264   Messzeit: 228.39 s
Gesamtdurchsatz: 1.2 Token/s
Token gezählt über: usage vom Server
Prompt-Token je Anfrage: 1641 bis 1641, davon aus dem Cache: 0 bis 0
Prefill auf dem Server (timings.prompt_ms) p50: 54.298 s
```
Die anschließende Messung mit 8 parallelen Anfragen ist abgebrochen:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> python messen/messen.py -n 8 -r 1 --max-tokens 256
Server: http://localhost:8080   Modell: (nicht angegeben)
8 parallel x 1 Runden, max_tokens 256, Temperatur 0.0
...
http.client.RemoteDisconnected: Remote end closed connection without response
```
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl describe pod modell-77798df44b-t86mg
...
    State:          Running
      Started:      Mon, 14 Dec 2026 20:07:29 +0100
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      Mon, 14 Dec 2026 20:01:13 +0100
      Finished:     Mon, 14 Dec 2026 20:07:29 +0100
    Ready:          True
    Restart Count:  1
    Limits:
      cpu:     4
      memory:  2304Mi
```
Danach Limit wieder auf 4Gi und Requests auf 3Gi gesetzt.

### Auswertung
Warum reichen 1Gi nicht mal zum Start: Die Gewichte (2,1 GB) werden zwar per
mmap eingeblendet und landen als file im Seitencache, den der Kernel bei
Bedarf wieder freigeben kann. Der Server legt aber direkt beim Start
zusätzlich ca. 2 GB anonymen Speicher an (anon 1990029312 direkt nach dem
Start): den KV-Cache für alle 4 Slots (576 MiB, siehe Teil 1, wird beim Start
komplett reserviert), Rechenpuffer und vermutlich eine für die CPU
umgepackte Kopie der Gewichte (llama.cpp packt Q4_K für AVX2 um, die Kopie
liegt nicht im mmap). anon kann der Kernel nicht auslagern (kein Swap im
Container) -> schon beim Laden über 1Gi -> OOMKilled.

Warum kam der Fehler bei 2304Mi erst nach Minuten: Nach dem Start passt anon
(1,99 GB) noch unter das Limit. Damit das klappt verdrängt der Kernel die
Gewichte aus dem Seitencache (file nur noch 98 MB statt 2,1 GB), die müssen
dann ständig neu von der Platte gelesen werden -> extrem langsam (TTFT 111 s,
Prefill 54 s, mit genug Speicher ca. 25 s). Unter Last wächst anon weiter:
mehr gleichzeitige Anfragen brauchen größere Rechenpuffer und der
Prompt-Cache (--cache-ram 512) füllt sich erst im Betrieb. Schon bei 4
parallelen echten Anfragen springt anon auf 2,30 GB und bleibt da. Bei der
anschließenden Messung mit 8 parallelen Anfragen reicht der Platz dann nicht
mehr -> nach gut 6 Minuten OOMKilled. Der Container wird im selben Pod neu
gestartet und ist nach ein paar Sekunden wieder ready, der Prompt-Cache ist
dabei weg.

Was hat die Person am Campus-Assistenten gemerkt:
- 1Gi: gar nichts, der alte Pod hat die ganze Zeit weiter geantwortet. Nur
  die Änderung kam nie an.
- 2304Mi: Erst wurden die Antworten extrem langsam (Minuten statt Sekunden),
  dann sind alle laufenden Anfragen abgebrochen. campus-api hätte einen
  Fehler zurückgegeben (502, so fängt api.py Fehler beim Modellaufruf ab) und
  bis der Container wieder lief war der Assistent nicht nutzbar. Da es nur
  eine Replika vom Model Server gibt, springt auch niemand ein. Danach sind
  die ersten Antworten wieder langsam, weil der Prompt-Cache leer ist.

## Teil 3.3 Ein neues Image ausrollen
In app/api.py VERSION = "1.1" gesetzt, neues Image gebaut und geladen:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> docker build -t cnai-app:4.2 app
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kind load docker-image cnai-app:4.2 --name cnai
Image: "cnai-app:4.2" with ID "sha256:b48d13e6154a3da1d1eff1ead30de1b3675e2160cedf841f1b8efb60789e7516" not yet present on node "cnai-control-plane", loading...
```
Beobachter mit echter Frage gestartet, direkt danach ausgerollt:
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl run beobachten --restart=Never --image=cnai-app:4.1 -- beobachten.py --sekunden 180 --frage "Was gibt es heute in der Mensa?"
pod/beobachten created
```
```bash
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl set image deployment/campus-api api=cnai-app:4.2
deployment.apps/campus-api image updated
PS C:\Users\krues\OneDrive\HTWG\semester6\cnai\uebung_4> kubectl rollout status deployment/campus-api
Waiting for deployment "campus-api" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "campus-api" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "campus-api" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "campus-api" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "campus-api" rollout to finish: 1 old replicas are pending termination...
deployment "campus-api" successfully rolled out
```
Beobachter:
```bash
   0.0 s  Frage gestartet (Sitzung beobachten-1797275653)
   0.0 s  neuer Pod antwortet: campus-api-6c75b4fff7-v56kf (Version 1.0)
   0.0 s  [200] Version 1.0
   0.5 s  neuer Pod antwortet: campus-api-6c75b4fff7-pxjdm (Version 1.0)
  18.6 s  neuer Pod antwortet: campus-api-b55c77dc4-qfqgz (Version 1.1)
  18.6 s  [200] Version 1.1
  19.6 s  [200] Version 1.0
  20.1 s  [200] Version 1.1
  20.6 s  [200] Version 1.0
  21.1 s  [200] Version 1.1
  21.6 s  [200] Version 1.0
  22.6 s  [200] Version 1.1
  23.1 s  [200] Version 1.0
  23.6 s  [200] Version 1.1
  24.1 s  neuer Pod antwortet: campus-api-b55c77dc4-s54lx (Version 1.1)
  31.0 s  Frage fertig: [200] Pod campus-api-6c75b4fff7-v56kf Version 1.0 · fertig Heute in der Mensa gibt es Falafel mit Hummus, Hähnchen mit Reis und Käsespätzle.
```
Pods während des Rollouts (Auszug):
```bash
PS C:\Users\krues> kubectl get pods -l app=campus-api -w
NAME                          READY   STATUS        RESTARTS   AGE
campus-api-6c75b4fff7-v56kf   1/1     Running       0          32m
campus-api-b55c77dc4-qfqgz    1/1     Running       0          8s
campus-api-b55c77dc4-s54lx    0/1     Running       0          1s
campus-api-b55c77dc4-s54lx    1/1     Running       0          7s
campus-api-6c75b4fff7-v56kf   1/1     Terminating   0          32m
campus-api-6c75b4fff7-v56kf   0/1     Completed     0          32m
```

### Auswertung
Wann antworten welche Versionen: Bis 18,6 s nur 1.0. Dann ist der erste
neue Pod (qfqgz) ready und es antworten ca. 5 s lang abwechselnd 1.0 und 1.1,
beide Versionen laufen also kurz gleichzeitig. Ab 24,1 s ist auch der zweite
neue Pod (s54lx) da und die alten verschwinden, danach nur noch 1.1.

Gab es Fehler: Nein, keine einzige fehlgeschlagene Abfrage.

Wurde die laufende Frage beantwortet: Ja, nach 31 s mit 200, und zwar vom
alten Pod v56kf (Version 1.0), der zu dem Zeitpunkt schon im Status
Terminating war.

Welche Einstellungen haben dazu beigetragen:
- maxSurge: 1 und maxUnavailable: 0: Kubernetes startet erst einen neuen Pod
  zusätzlich und beendet einen alten erst, wenn der neue ready ist. Es sind
  also immer mindestens 2 Pods bereit, deshalb keine Lücke wie beim
  manuellen Löschen in 3.1.
- Readiness-Probe auf /bereit: Ein neuer Pod bekommt erst Traffic, wenn er
  wirklich antworten kann (Valkey erreichbar), nicht schon beim Start des
  Containers.
- terminationGracePeriodSeconds: 120: Ein alter Pod wird beim Beenden zuerst
  aus dem Service genommen (bekommt keine neuen Anfragen mehr) und bekommt
  SIGTERM. uvicorn nimmt dann nichts Neues mehr an, arbeitet laufende
  Anfragen aber noch fertig. Mit dem Standard von 30 s wäre die Frage
  (31 s) knapp gekillt worden, mit 120 s hat sie genug Zeit.

Was hätte eine Person bemerkt: Nichts, außer dass für ein paar Sekunden je
nach Pod die alte oder die neue Version antwortet. Bei einer Änderung, die
das Verhalten oder das Format der Antworten ändert, könnte das kurz
uneinheitlich wirken.

# Teil 4 Den eigenen Model Server messen
Messung über `kubectl port-forward service/modell 8080:8080`, Key als
Umgebungsvariable LLM_API_KEY. Model Server mit 3Gi Requests / 4Gi Limit,
4 Threads, 4 Slots à 4096 Token, --cache-ram 512.

Rechner: Ryzen 5 5600X, RX9070XT, 32GB DDR4 RAM, am Netzteil. Nebenbei liefen
Docker Desktop (8 GB zugewiesen), VS Code und 4 Terminals (u. a. eine
Schleife, die alle 3 s memory.stat ausliest).

anfrage.json erzeugt mit:
```bash
kubectl exec deployment/campus-api -- python erste_anfrage.py "Was gibt es heute in der Mensa?" | Out-File -Encoding utf8 anfrage.json
```

## Aufgabe 1
| # | Messung | TTFT p50 [s] | TTFT p90 [s] | TPOT p50 [ms] | TPOT p90 [ms] | Gesamtdurchsatz [Token/s] | Prompt-Token | davon aus Cache |
|---|---|---|---|---|---|---|---|---|
| 1 | kurze Frage, 1 parallel | 0,595 | 0,596 | 61,1 | 61,5 | 15,4 | 67 | 32 |
| 2 | kurze Frage, 4 parallel | 2,227 | 3,530 | 106,4 | 107,6 | 31,6 | 67–68 | 0–32 |
| 3 | echte Anfrage, 1 parallel | 1,272 | 1,286 | 40,3 | 44,4 | 12,0 | 1641 | 1625 |
| 4 | echte Anfrage, ohne Cache | 26,388 | 26,609 | 39,4 | 40,4 | 1,2 | 1641 | 0 |
| 5 | echte Anfrage, 4 parallel | 3,864 | 82,647 | 86,0 | 91,0 | 4,0 | 1641–1642 | 3–1625 |

Messung 5 im Detail (--details):
```bash
Runde   TTFT s  TPOT ms  Gesamt s  Token  Token/s  Prompt  Cache
    1   82.662     82.1     85.52     33      0.4    1641      3
    1   82.512     82.1     85.42     33      0.4    1641      3
    1   82.382     81.7     85.29     33      0.4    1641   1625
    1   82.802     81.8     85.60     33      0.4    1641      3
    2    3.507     86.0      6.56     33      5.0    1641   1625
    2    3.506     86.0      6.56     33      5.0    1641   1625
    2    3.506     86.0      6.56     33      5.0    1641   1625
    2    3.507     86.0      6.56     33      5.0    1641   1625
    3    3.864     91.0      7.11     33      4.6    1642   1625
    3    3.864     91.0      7.11     33      4.6    1642   1625
    3    3.864     90.9      7.11     33      4.6    1642   1625
    3    3.864     90.9      7.11     33      4.6    1642   1625
```

## Aufgabe 2
Kurze Frage, 1 gegen 4 parallel: TTFT steigt von 0,6 s auf 2,2 s (p90
3,5 s), weil die 4 Prefills sich die 4 CPU-Threads teilen. TPOT steigt von
61 auf 106 ms, jeder Decode-Schritt rechnet jetzt 4 Sequenzen gleichzeitig.
Pro Anfrage halbiert sich die Geschwindigkeit (15,4 -> ca. 8 Token/s), der
Gesamtdurchsatz verdoppelt sich aber (15,4 -> 31,6 Token/s). Beim Decode
müssen für jeden Schritt alle Gewichte einmal aus dem Speicher gelesen
werden, egal ob für 1 oder 4 Sequenzen -> mit Batching bekommt man mehr
Token pro gelesenem Byte.

Echte Anfrage, 1 gegen 4 parallel: Im eingeschwungenen Zustand (Runde 2
und 3) dasselbe Bild: TTFT 1,3 -> 3,5–3,9 s, TPOT 40 -> 86–91 ms,
Durchsatz pro Runde 132 Token in 6,6 s = ca. 20 Token/s statt 12. Über die
ganze Messung sind es nur 4,0 Token/s, wegen Runde 1.

Warum ist Runde 1 so viel langsamer (TTFT 82 s statt 3,5 s): Der Prompt-
Cache liegt pro Slot. Vor Messung 5 hatte nur ein Slot den Anfang der
Anfrage (1625 Token) im KV-Cache, das sieht man an der Spalte Cache: nur
eine der vier Anfragen in Runde 1 hat 1625, die anderen drei nur 3. Diese
drei Slots müssen den kompletten Prompt neu rechnen, 3 × ca. 1640 Token
= ca. 4900 Token Prefill bei ca. 64 Token/s -> ca. 77 s. Weil der Server
die Anfragen gemeinsam im Batch abarbeitet, wartet auch die vierte (mit
Cache) mit. Ab Runde 2 haben alle vier Slots den Anfang im Cache und
müssen nur noch die letzten 16 Token rechnen.

## Aufgabe 3
Prefill der echten Anfrage (timings.prompt_ms vom Server):
- ohne Prompt-Cache: 25,425 s für 1641 Token -> ca. 64,5 Token/s
- mit Prompt-Cache: 0,405 s für 16 Token (1641 - 1625 aus dem Cache)
  -> ca. 40 Token/s, kleine Batches nutzen die CPU schlechter aus, aber
  es sind eben nur 16 Token

Die TTFT geht dadurch von 26,4 s auf 1,3 s runter, ca. Faktor 20.

Was gewinnt der Agent: Er ruft das Modell pro Frage 2–4 mal auf, jedes Mal
mit demselben Anfang (System-Prompt, Memory, 10 Werkzeugbeschreibungen,
bisheriger Verlauf), hinten kommen nur das Werkzeugergebnis bzw. die neue
Frage dazu. Ohne Cache müsste jeder Aufruf ca. 25 s Prefill machen, mit
Cache nur für die neuen Token (Sekundenbruchteile bis wenige Sekunden).
Bei 3 Aufrufen spart das ca. 50 s pro Frage. Das sieht man auch im Log des
Model Servers: erster Aufruf 1581 Token in 24,6 s, Folgeaufrufe 17–58
Token in 0,5–1,6 s.

Was ändert sich, wenn sich der System-Prompt bei jeder Frage ändert (z. B.
neues Memory): Der Cache hilft nur für den identischen Anfang (gemeinsames
Präfix). frage_stellen() hängt das Memory an den System-Prompt an, und
danach kommen erst die Werkzeugbeschreibungen und der Verlauf. Ändert sich
das Memory, ist ab dieser Stelle alles anders -> der erste Modellaufruf der
Frage muss fast den kompletten Prompt neu rechnen (wieder ca. 25 s). Nur
die Folgeaufrufe innerhalb der Frage profitieren dann noch. Besser wäre,
alles was sich oft ändert möglichst weit nach hinten zu packen.

# Teil 5 Reflexion

### 1. Wo liegt welcher Zustand, was geht verloren wenn welcher Pod stirbt?
Checkpoints, Memory, Buchungen und Sperren liegen in Valkey (mit
--appendonly auf dem PVC zustand-daten), die Gewichte auf dem PVC modelle,
KV-Cache und Prompt-Cache nur im RAM vom Model Server. Stirbt ein API- oder
MCP-Pod, geht nur die laufende Anfrage verloren und die Sitzung bleibt bis
zu 180 s gesperrt. Bei Valkey geht höchstens die letzte Sekunde verloren,
beim Model Server laufende Anfragen und der Prompt-Cache.

### 2. Valkey läuft mit einer Replika, was heißt das?
Valkey ist ein Single Point of Failure: Ohne Valkey kann kein API-Pod eine
Sitzung lesen, egal wie viele Replikas laufen. In Produktion würden wir
Valkey repliziert mit automatischem Failover betreiben (Sentinel/Operator)
oder einen gemanagten Dienst nehmen.

### 3. Warum kann raum_buchen nicht garantiert genau einmal ausgeführt werden?
Zwischen Buchung und Checkpoint kann immer ein Pod sterben, der Aufrufer
weiß dann nicht ob gebucht wurde und muss sich zwischen doppelt oder gar
nicht entscheiden. Wir garantieren "mindestens einmal" plus ein
idempotentes raum_buchen (SET NX, gleicher Name = Erfolg), so wird ein Slot
trotzdem nur einmal vergeben.

### 4. Nach welchem Signal skalieren?
campus-api nach gleichzeitig laufenden Anfragen pro Pod, den Model Server
nach der Warteschlange (llamacpp:requests_deferred, belegte Slots) oder der
TTFT. Die CPU taugt nicht, weil llama-server schon bei einer Anfrage alle 4
Threads voll auslastet und man nicht sieht, ob noch Anfragen warten.