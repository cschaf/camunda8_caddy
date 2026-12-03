# Document Handling (Dokumente in Prozessen)

Dieses Dokument beschreibt, wie der Stack Dokumente (Excel, PDF, Word, …) speichert, die über
Formulare oder die Document-API nach Camunda gelangen, und was bei Installation und Betrieb zu
beachten ist.

## Was eingerichtet ist

| Baustein | Ort | Inhalt |
|---|---|---|
| Document Store | `docker-compose.yaml` → `DOCUMENT_*`-Variablen am Dienst `orchestration` | Store-ID `local`, Typ Local Storage, Pfad `/usr/local/camunda/documents` |
| Volume | `docker-compose.yaml` → Volume `documents` am Dienst `orchestration` | Persistente Ablage der Dateien |
| Upload-Limits | `.env` → `UPLOAD_MAX_FILE_SIZE`, `UPLOAD_MAX_REQUEST_SIZE` (wirken über `spring.servlet.multipart` in `.orchestration/application.yaml`) | Standard 25MB je Datei, 100MB je Request |
| Backup/Restore | `scripts/backup.*`, `scripts/restore.*` | Artefakt `documents.tar.gz`, Teil der Komponente `orchestration` |

Ohne diese Variablen nutzt Camunda einen In-Memory-Store: Dokumente wären nach jedem Neustart von
`orchestration` verloren.

```yaml
DOCUMENT_DEFAULT_STORE_ID: local
DOCUMENT_STORE_LOCAL_CLASS: io.camunda.document.store.localstorage.LocalStorageDocumentStoreProvider
DOCUMENT_STORE_LOCAL_PATH: /usr/local/camunda/documents
```

Camunda 8.9 liest Document Stores nur aus Umgebungsvariablen nach dem Muster
`DOCUMENT_STORE_<ID>_<EIGENSCHAFT>`. Die Store-ID ist der kleingeschriebene `<ID>`-Teil. Den
YAML-Block `camunda.document` gibt es erst ab 8.10; in 8.9 bleibt er wirkungslos.

Der Store wird nur am Dienst `orchestration` konfiguriert. Connectors und eigene Worker greifen
über die REST-API des Orchestration Clusters auf Dokumente zu und brauchen keinen eigenen Zugriff
auf das Volume.

## Einschränkungen von Local Storage

- Camunda stuft Local Storage als nicht produktionstauglich ein. Die Dateien liegen auf genau
  einem Docker-Host; fällt dessen Datenträger aus, hilft nur das Backup.
- Es gibt keine automatische Ablaufzeit (TTL). Dateien bleiben liegen, bis sie über die API
  gelöscht werden (`DELETE /v2/documents/{documentId}`). Das Volume wächst also dauerhaft und
  gehört in die Plattenplatz-Überwachung. Die 90-Tage-Retention der Prozessdaten räumt Dokumente
  nicht mit ab.
- Dokumente werden über Store-ID und Dokument-ID referenziert. Die Store-ID `local` darf nicht
  umbenannt werden, solange laufende Prozessinstanzen Referenzen darauf halten. Ein späterer
  Wechsel auf einen anderen Store (z. B. AWS S3 über `DOCUMENT_STORE_<ID>_CLASS` und
  `DOCUMENT_STORE_<ID>_BUCKET`) ist möglich, bestehende Referenzen zeigen dann aber weiter auf
  `local`.
- Beim Upgrade auf 8.10 bleiben Volume, Pfad und Store-ID gleich. Der 8.10-Stand konfiguriert
  denselben Store über `camunda.document` in `.orchestration/application.yaml`.

## Installation

### Neuinstallation aus diesem Branch

Es ist kein zusätzlicher Schritt nötig. `bash scripts/start.sh` (bzw. `pwsh -File scripts/start.ps1`)
legt das Volume `documents` beim ersten Start an.

Optional vor dem ersten Start in `.env` anpassen:

```
UPLOAD_MAX_FILE_SIZE=25MB
UPLOAD_MAX_REQUEST_SIZE=100MB
```

`UPLOAD_MAX_FILE_SIZE` begrenzt eine einzelne Datei, `UPLOAD_MAX_REQUEST_SIZE` einen ganzen
Request. Ein Formular mit mehreren Dateien wird als ein Request gesendet. Die Limits gelten für
die gesamte REST-API von `orchestration`, also auch für Deployments.

### Bestehende Installation aktualisieren

1. **Backup erstellen:** `bash scripts/backup.sh`. Das Backup läuft noch mit dem alten
   `backup.sh`: Es enthält kein `documents.tar.gz` und meldet dazu auch nichts.
2. **Branch-Stand einspielen** (`git pull` oder Dateien per ZIP, siehe unten). Betroffene Dateien:
   `docker-compose.yaml`, `.orchestration/application.yaml`, `.env.example`, `scripts/backup.*`,
   `scripts/restore.*`.
3. **`.env` ergänzen (optional):** Wird die `.env` der Umgebung lokal gepflegt und nicht aus dem
   Branch übernommen, die beiden `UPLOAD_MAX_*`-Zeilen aus `.env.example` eintragen. Fehlen sie,
   gelten 25MB / 100MB. In `.env-credentials` ist nichts zu ändern.
4. **Stack neu starten:** `bash scripts/start.sh`. Compose erstellt wegen des neuen Volumes und
   der neuen Variablen den
   Container `orchestration` neu; Operate, Tasklist und Zeebe sind dabei kurz nicht erreichbar.
5. **Prüfen** (siehe nächster Abschnitt), danach ein zweites Backup. Erst dieses enthält
   `documents.tar.gz`.

Dokumente, die vor der Umstellung hochgeladen wurden, lagen im In-Memory-Store und sind nach dem
Neustart nicht mehr vorhanden. Laufende Prozessinstanzen mit solchen Referenzen müssen die Dateien
erneut erhalten.

#### Installation ohne git (per ZIP eingespielt)

Wurde die Umgebung aus einem Deployment-Paket installiert, kommen die Dateien als ZIP auf den
Server. Bewährt hat sich (Kundenumgebung, 2026-11-18):

- Zwei ZIPs erzeugen: die geänderten Dateien des Commits (`git archive <commit> -- <dateien>`, ohne
  `.env`) und dieselben Dateien im Stand davor als Referenz.
- Auf dem Server vor dem Überschreiben vergleichen, Zeilenenden ignorieren. Vor allem
  `docker-compose.yaml` und `.orchestration/application.yaml` müssen identisch sein, sonst von
  Hand zusammenführen:

  ```bash
  mkdir -p /tmp/ref && unzip -oq /tmp/<referenz>.zip -d /tmp/ref
  (cd /tmp/ref && find . -type f | sort | while read -r f; do
    diff -q --strip-trailing-cr "$f" "/opt/camunda/$f" >/dev/null && echo "OK   $f" || echo "DIFF $f"
  done)
  ```

- Die Serverdateien vorher sichern (`cp -a --parents … ~/pre-update/`).
- Als Betriebsbenutzer entpacken, nicht per `sudo`, und `CLAUDE.md` sowie
  `scripts/build_deployment_package.ps1` ausnehmen (das Paketskript lässt beide ebenfalls weg):
  `unzip -o <update>.zip -d /opt/camunda -x CLAUDE.md scripts/build_deployment_package.ps1`.
- Kein pauschales `chmod` über das Installationsverzeichnis: Es macht `.env-credentials`,
  `connector-secrets.txt` und private Schlüssel lesbar. Nur die Skripte ausführbar setzen.

## Prüfen nach dem Start

```bash
# Volume vorhanden
docker volume ls | grep documents

# Store wurde beim Start erkannt
docker logs orchestration 2>&1 | grep LocalStorageDocumentStore
# erwartet: Successfully accessed storage path '/usr/local/camunda/documents'

# Verzeichnis gehört camunda (UID 1001), Gruppe root
docker exec orchestration ls -ld /usr/local/camunda/documents

# Upload-Limits und Store-Variablen im Container
docker exec orchestration printenv | grep -E '^(UPLOAD_|DOCUMENT_)'

# Abgelegte Dateien (je Dokument eine Datei mit der ID als Namen plus <id>-metadata)
docker exec orchestration ls -la /usr/local/camunda/documents
```

Fachlicher Test:

1. Im Web Modeler ein Formular mit einer **Filepicker**-Komponente an eine User Task hängen und
   den Prozess deployen.
2. In Tasklist eine Datei hochladen und die Task abschließen.
3. In Operate prüfen, dass die Variable eine Dokumentreferenz enthält (`storeId: local`).
4. `docker compose restart orchestration` ausführen und das Dokument erneut abrufen, z. B. über
   eine Folge-Task mit Dokumentvorschau.
5. `bash scripts/backup.sh` ausführen und prüfen, dass `documents.tar.gz` im Backup liegt
   (`tar tzvf backups/<ordner>/documents.tar.gz`: Dateien mit Besitzer `1001/root`).

Ein fertiger Testprozess (User Task mit Filepicker, Service Task, User Task mit Dokumentvorschau)
und ein Test-Worker als Shell-Skript sind im Abschnitt [Testprozess](#testprozess) beschrieben.

### Berechtigungen

Der Stack läuft mit `camunda.security.authorizations.enabled: true`. Die Document-API verlangt
Rechte auf dem Ressourcentyp `DOCUMENT`:

| Recht | Wofür |
|---|---|
| `CREATE` | Hochladen (`POST /v2/documents`, Filepicker im Formular) |
| `READ` | Abrufen (`GET /v2/documents/{documentId}`, Dokumentvorschau) |
| `DELETE` | Löschen (`DELETE /v2/documents/{documentId}`) |

Stand der Prüfung: gemessen im vollständigen Stack mit 8.10.9 (2026-11-18). Mit 8.9 ist die Tabelle
nicht nachgemessen; die Rechte je Umgebung mit den Schritten unten prüfen.

| Wer | Ergebnis |
|---|---|
| Benutzer `demo`, Clients der Rolle `admin` (`orchestration`) | alle Rechte. Für `orchestration` gemessen: Dokument löschen und Instanzen abbrechen (204) |
| Client `connectors` | `CREATE`, `READ`, `DELETE` vorhanden (201, 200, 204). Darf außerdem Jobs abholen und abschließen |
| Benutzer mit der Rolle `NormalUser` aus `add-camunda-user.*` (Camunda-Rolle `readonly-admin`) | darf nur lesen: Prozessstart in Tasklist scheitert mit „Sie verfügen nicht über die erforderlichen Berechtigungen“ |
| Fachanwender mit einer eigenen Rolle (unten) und ohne `readonly-admin` | Prozess starten, Datei hochladen, Aufgabe abschließen, Dokumentvorschau: alles erfolgreich |
| Eigene Worker-Clients | je Umgebung prüfen |

#### Rolle für Fachanwender

`readonly-admin` reicht für Fachanwender nicht. In der Admin-UI eine Rolle anlegen (z. B.
`fachanwender`), ihr diese Autorisierungen geben, die Benutzer zuordnen und ihnen
`readonly-admin` entziehen:

| Ressourcentyp | Ressourcen-ID | Rechte |
|---|---|---|
| Component | `tasklist` | `ACCESS` |
| Process Definition | `*` oder BPMN-ID | `READ_PROCESS_DEFINITION`, `CREATE_PROCESS_INSTANCE`, `READ_USER_TASK`, `CLAIM_USER_TASK`, `COMPLETE_USER_TASK` |
| Document | `*` | `CREATE`, `READ` (`DELETE` nur bei Bedarf) |

Mit `READ_USER_TASK` auf `*` sehen die Anwender alle Aufgaben, auch die anderer Benutzer. Wer das
nicht möchte, begrenzt die Ressourcen-ID auf einzelne Prozesse oder steuert die Aufgaben über
Kandidatengruppen.

Die Rolle wird in der Admin-UI von Hand angelegt und ist nicht Teil der Konfiguration in
`.orchestration/application.yaml`. Sie liegt im Zeebe-Zustand und ist über das Backup gesichert.

#### Prüfen mit einem M2M-Client (z. B. Job Worker)

Auf dem Docker-Host als Betriebsbenutzer im Projektverzeichnis (nur er darf `.env-credentials`
lesen). Beispiel mit dem Client `connectors`; für einen eigenen Worker Client-ID und Secret
ersetzen. Nur die Befehle kopieren, nie die Eingabeaufforderung oder alte Ausgaben mit einfügen.

```bash
cd /opt/camunda
HOST=$(grep '^HOST=' .env | cut -d= -f2-)
API=http://127.0.0.1:8088
CLIENT_ID=$(grep '^CONNECTORS_CLIENT_ID=' .env-credentials | cut -d= -f2-)
CLIENT_SECRET=$(grep '^CONNECTORS_CLIENT_SECRET=' .env-credentials | cut -d= -f2-)

# 1. Token holen (erwartet: mehrere hundert Zeichen; 0 oder 4 = Anmeldung gescheitert)
TOKEN=$(curl -sk "https://keycloak.$HOST/auth/realms/camunda-platform/protocol/openid-connect/token" \
  -d grant_type=client_credentials -d client_id=$CLIENT_ID -d client_secret=$CLIENT_SECRET \
  -d audience=orchestration-api | jq -r .access_token)
echo "Token-Länge: ${#TOKEN}"

# 2. Hochladen (prüft CREATE), Referenz merken
echo test > test.txt
REF=$(curl -s -H "Authorization: Bearer $TOKEN" -F "file=@test.txt" $API/v2/documents)
echo "$REF"
ID=$(echo "$REF" | jq -r .documentId)
HASH=$(echo "$REF" | jq -r .contentHash)

# 3. Abrufen (prüft READ)
curl -s -w '\nHTTP %{http_code}\n' -H "Authorization: Bearer $TOKEN" "$API/v2/documents/$ID?contentHash=$HASH"

# 4. Löschen (prüft DELETE), danach muss der Abruf 404 liefern
curl -s -w 'HTTP %{http_code}\n' -X DELETE -H "Authorization: Bearer $TOKEN" "$API/v2/documents/$ID"
rm test.txt
```

| Antwort | Bedeutung |
|---|---|
| 201 / 200 / 204 | Recht vorhanden |
| 403 | Client ist bekannt, das Recht fehlt |
| 401 | Token wird nicht akzeptiert (Secret oder Audience falsch, oder `.env-credentials` nicht lesbar und das Secret leer), kein Berechtigungsproblem |
| 400 `Bad Request` (HTML) | URL ungültig, z. B. Platzhalter wie `<documentId>` wörtlich übernommen |
| 400 `INVALID_ARGUMENT` „No document hash provided“ | Beim Abruf fehlt der Parameter `contentHash` |
| 404 `NOT_FOUND` | Dokument existiert nicht (mehr) |

#### Prüfen für Fachanwender

Mit einem Anwender der Fachanwender-Rolle (nicht `demo`, kein Admin) in Tasklist anmelden, den
Prozess starten und in einem Formular mit Filepicker eine Datei hochladen. Erscheint der Prozess
nicht oder scheitert der Start, fehlen Rechte auf Process Definition. Schlägt der Upload fehl,
fehlt `CREATE`. Zeigt die Dokumentvorschau in einer Folge-Task nichts an, fehlt `READ`. Neue
Rechte wirken nach einer neuen Anmeldung.

#### Nachsehen und vergeben

In der Admin-UI (`https://orchestration.{HOST}/admin`) im Bereich **Authorizations** zuerst den
Ressourcentyp in der Liste wählen (z. B. **Document**), danach **Create authorization**. Im Dialog
selbst ist der Ressourcentyp ausgegraut und übernimmt diese Auswahl. Owner ist der Client oder
besser eine Rolle. Ein Client kann seine Rechte auch über eine Rolle erhalten.

## Dokumente im Prozess verwenden

Die Datei liegt immer im Document Store. Im Prozess wird nur mit der Referenz gearbeitet.

### Wo die Referenz gespeichert ist

Die Filepicker-Komponente schreibt unter ihrem Key (im Beispiel `kundenDokumente`) eine Liste von
Referenzen als normale Prozessvariable an die Prozessinstanz. Es ist immer eine Liste, auch bei
nur einer Datei:

```json
[{
  "camunda.document.type": "camunda",
  "storeId": "local",
  "documentId": "123c3b2e-…",
  "contentHash": "94f57797…",
  "metadata": {
    "contentType": "application/pdf",
    "fileName": "angebot.pdf",
    "expiresAt": null,
    "size": 1707,
    "processDefinitionId": null,
    "processInstanceKey": null,
    "customProperties": { "pickerKey": "files::…" }
  }
}]
```

Die Variable enthält alles, was zum Abrufen nötig ist. Sie ist die einzige Stelle, an der die
Zuordnung von Dokument zu Prozessinstanz verlässlich steht: Bei Uploads über den Filepicker sind
`processDefinitionId` und `processInstanceKey` in den Metadaten leer.

Beobachtet im vollständigen Stack mit 8.10.9 (2026-11-18):

- `contentHash` ist der SHA-256 des Dateiinhalts. Ein Worker kann die geladene Datei damit prüfen.
- `contentType` stammt vom Browser und kann leer sein (beobachtet bei einer `.log`-Datei). Worker,
  die nach dem Typ entscheiden, brauchen einen Rückfall, z. B. über die Endung in `fileName`.
- `expiresAt` ist `null`: Local Storage kennt keine Ablaufzeit.
- `customProperties.pickerKey` setzt der Filepicker. Metadaten nach dem Upload nicht ändern, sonst
  kann die Dokumentvorschau scheitern.

| Aspekt | Verhalten |
|---|---|
| Gültigkeitsbereich | Nach Abschluss der User Task liegt die Variable im Prozess-Scope und steht allen folgenden Tasks, Gateways und Connectors zur Verfügung. Sind an der Task Output-Mappings definiert, muss die Variable dort ausdrücklich übernommen werden, sonst bleibt sie lokal an der Task. |
| Sichtbarkeit | Operate zeigt die Referenz im Variablen-Tab der Instanz (Name, Typ, Größe) und bietet den Download an. |
| Weitergabe | Die Referenz lässt sich wie jede Variable an Call Activities, Subprozesse oder per Message an andere Prozesse übergeben. Der Empfänger ruft das Dokument damit genauso ab. |
| Lebensdauer der Variable | Sie lebt mit der Prozessinstanz und wird nach deren Ende mit der 90-Tage-Retention gelöscht. |
| Lebensdauer der Datei | Die Datei bleibt im Store, weil Local Storage keine Ablaufzeit hat. Nach Ablauf der Retention gibt es Dateien ohne Referenz. Wer sie länger braucht, legt die Referenz selbst ab (z. B. im Fachsystem); wer sie loswerden will, löscht sie per API. |
| Datei gelöscht | Die Variable bleibt am Prozess stehen, der Abruf schlägt fehl. |

### Zugriff per FEEL

Der Index beginnt bei 1.

| Ausdruck | Ergebnis |
|---|---|
| `kundenDokumente[1]` | erstes Dokument |
| `kundenDokumente[item.metadata.contentType = "application/pdf"]` | nur die PDFs |
| `kundenDokumente[1].metadata.fileName` | Dateiname, z. B. für ein Gateway |
| `count(kundenDokumente)` | Anzahl der Dokumente |

### Anzeigen und Herunterladen für Anwender

- **Tasklist:** In einem späteren Formular die Komponente *Document preview* einfügen und als
  Dokumentreferenz die Variable angeben (`=kundenDokumente`; im Formular-JSON `"type":
  "documentPreview"` mit `"dataSource": "=kundenDokumente"`). PDFs und Bilder erscheinen als
  Vorschau, andere Typen (Excel, Word, Text) mit Dateiname und Download. Für PDF und Text im
  vollständigen Stack mit 8.10.9 geprüft.
- **Operate:** Variablen-Tab der Prozessinstanz, dort auch der Filter *Documents*.

### Connectors

Die Connectors aus dem Container `connectors` lösen Referenzen selbst auf. Im jeweiligen Feld
wird die Referenz übergeben:

- **E-Mail:** Anhänge `=kundenDokumente`
- **REST:** Dokument im Body, z. B. `={ "datei": kundenDokumente[1] }`; gesendet wird der
  Dateiinhalt
- **AI Agent / IDP:** Dokumente als Eingabe für Extraktion oder Analyse

Feldnamen und unterstützte Formate unterscheiden sich je Connector-Template und sind beim
Modellieren am Template zu prüfen.

### Eigene Job Worker

Der Worker erhält die Referenz als Variable und holt den Inhalt über die Document-API. Ablauf über
REST (im vollständigen Stack mit 8.10.9 und dem Client `connectors` geprüft):

| Schritt | Aufruf |
|---|---|
| Job abholen | `POST /v2/jobs/activation` mit `{"type":"dokument-verarbeiten","worker":"…","timeout":300000,"maxJobsToActivate":1}`, Antwort `jobs[0].jobKey` und `jobs[0].variables.kundenDokumente` |
| Datei laden | `GET /v2/documents/{documentId}?contentHash={contentHash}` je Eintrag der Liste |
| Job abschließen | `POST /v2/jobs/{jobKey}/completion` mit `{"variables":{…}}`, Antwort 204 |
| Fehler melden | `POST /v2/jobs/{jobKey}/failure` mit `{"retries":0,"errorMessage":"…"}` |

Skizze mit dem Camunda Java Client (nicht geprüft, Methodennamen gegen die eingesetzte
Client-Version prüfen):

```java
@JobWorker(type = "dokument-verarbeiten")
public Map<String, Object> handle(@Variable List<DocumentReferenceResponse> kundenDokumente) {
    try (InputStream in = client.newDocumentContentGetRequest(kundenDokumente.get(0)).send().join()) {
        // Inhalt verarbeiten, z. B. Excel parsen
    }
    // neues Dokument erzeugen und als Variable zurückgeben
    var neu = client.newCreateDocumentCommand()
        .content(ergebnisBytes).fileName("auswertung.xlsx").send().join();
    return Map.of("auswertung", List.of(neu));
}
```

### REST-API

| Zweck | Aufruf |
|---|---|
| Hochladen | `POST /v2/documents` (multipart, Feld `file`), liefert die Referenz |
| Abrufen | `GET /v2/documents/{documentId}?contentHash={contentHash}` |
| Löschen | `DELETE /v2/documents/{documentId}` |

Basis-URL aus Containern: `http://orchestration:8080`, von außen: `https://orchestration.{HOST}`.
Nötig ist ein Bearer-Token aus Keycloak für einen M2M-Client mit Berechtigung auf den
Ressourcentyp `DOCUMENT`. Hochladen, Abrufen und Löschen sind gegen den Local Store getestet
(siehe [Verifiziert](#verifiziert)). Eine Liste aller Dokumente bietet die API nicht; die IDs
stehen in den Prozessvariablen.

### Nicht empfohlen

- **Direkter Zugriff auf das Volume:** Die Dateien liegen dort unter ihrer Dokument-ID ohne
  Dateiendung, und ohne die API entfällt die Berechtigungsprüfung.
- **Dateiinhalt als Prozessvariable (z. B. Base64):** Das bläht den Zeebe-Zustand auf. Immer die
  Referenz weiterreichen.

## Backup und Restore

- `backup.*` sichert das Volume als `documents.tar.gz`, im selben Stillstandsfenster wie den
  Zeebe-Zustand. Damit passen Referenzen und Dateien zusammen.
- `restore.*` spielt `documents.tar.gz` mit der Komponente `orchestration` (und bei `all`) zurück
  und ersetzt dabei das Volume vollständig.
- Enthält ein älteres Backup kein `documents.tar.gz`, bleibt das vorhandene Volume unverändert und
  das Skript protokolliert eine Warnung.
- Existiert das Volume beim Backup noch nicht, überspringt `backup.*` es mit einer Warnung.
  Backups mit einem `backup.*` von vor der Umstellung kennen das Volume gar nicht und melden nichts.
- Backups enthalten die Dokumente im Klartext. Der Backup-Ordner gehört entsprechend geschützt.
- Ein `DELETE` über die API entfernt die Datei nur aus dem Volume, nicht aus vorhandenen Backups.

Details: [`backup-restore.md`](backup-restore.md).

## Testprozess

Für die Abnahme einer Umgebung hat sich dieser Ablauf bewährt (Prozess `dokument-test`):

```
Start -> [Dokumente hochladen] -> [Dokument verarbeiten] -> [Ergebnis prüfen] -> Ende
          User Task, Filepicker    Service Task              User Task, Document preview
          Key kundenDokumente      Job-Typ dokument-verarbeiten
```

Als Worker genügt für den Test ein Shell-Skript auf dem Docker-Host (curl und jq), das in einer
Schleife Jobs abholt, alle Dokumente der Liste lädt, den SHA-256 mit `contentHash` vergleicht und
den Job mit einer Variable `ergebnis` abschließt. Kann ein Dokument nicht geladen werden, meldet es
den Job als fehlgeschlagen (Incident mit HTTP-Code). Das prüft Rechte und Weg der Referenz, nicht
den Java-Client. Ausgabe je Job, z. B.:

```
Job 2251799814208327 übernommen, 1 Dokument(e) in 'kundenDokumente'.
  1. testdokument-angebot.pdf (application/pdf, 1707 Bytes, Hash stimmt)
Job 2251799814208327 abgeschlossen (HTTP 204).
```

Prozess, Formulare und Skript sind nicht Teil des Repositorys.

## Verifiziert

Lokal mit `camunda/camunda:8.9.26` und `8.9.31` als Einzelcontainer (H2, ohne Authentifizierung), denselben
`DOCUMENT_*`-Variablen und derselben Multipart-Konfiguration geprüft (2026-12-03):

- Store wird erkannt (Logzeile `LocalStorageDocumentStore - Successfully accessed storage path`),
  Referenzen tragen `storeId: local`.
- Upload einer 15-MB-Datei liefert 201, eine 30-MB-Datei wird mit HTTP 413 abgelehnt.
- Das Dokument ist nach einem Container-Neustart abrufbar, der Inhalt ist identisch und
  `contentHash` entspricht dem SHA-256 der Datei.
- Löschen liefert 204, der Abruf danach 404.
- Das Image legt `/usr/local/camunda/documents` als `1001:0` an; ein tar-Backup/-Restore des
  Volumes in ein neues Volume erhält die Besitzrechte.

Nicht mit 8.9 geprüft: der vollständige Stack (Keycloak-Anmeldung, Berechtigungen, Filepicker und
Dokumentvorschau in Tasklist, Connectors, `backup.*` / `restore.*` mit Dokumenten). Die Angaben
dazu in den Abschnitten oben stammen aus dem Stack mit 8.10.9 (2026-11-18) und sind nach dem
ersten Start mit 8.9 gemäß [Prüfen nach dem Start](#prüfen-nach-dem-start) nachzuweisen.
