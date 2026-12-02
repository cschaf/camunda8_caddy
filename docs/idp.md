# Intelligent Document Processing (IDP)

Dieses Dokument beschreibt, was Camunda IDP ist, was man dafür braucht und wie es in diesem Stack
eingerichtet wird.

**Stand (2026-12-02):** IDP ist in diesem Stack noch nicht eingerichtet und nicht im laufenden
Betrieb getestet. Die Aussagen stammen aus der Camunda-Doku 8.10, dem Quellcode des IDP-Connectors
(`camunda/connectors`, Branch `stable/8.10`) und der Konfiguration in diesem Repository. Was davon
ungeprüft ist, steht unter [Offene Punkte](#offene-punkte).

## Was IDP ist

IDP liest Daten aus PDF-Dokumenten aus und stellt sie als Prozessvariablen bereit, z. B.
Rechnungsnummer, Betrag oder Kundendaten. Es gibt drei Funktionen:

| Funktion | Was sie tut | Typische Dokumente |
|---|---|---|
| Unstrukturierte Extraktion | Ein LLM liest Felder anhand von Prompts aus dem Dokumenttext | Briefe, Verträge, Rechnungen mit wechselndem Layout |
| Strukturierte Extraktion | Ein Analysedienst erkennt Key-Value-Paare und Tabellen | Formulare mit festem Layout |
| Klassifikation | Ein LLM ordnet ein Dokument einem Typ zu | Posteingang mit gemischten Dokumenten |

## Wie IDP arbeitet

1. In Camunda Hub wird ein IDP-Projekt angelegt. Dort lädt man Beispieldokumente hoch, definiert
   die Felder und testet die Extraktion gegen den verbundenen Cluster.
2. Hub veröffentlicht das Ergebnis als Element-Template. Im Prozess ist es ein Service Task.
3. Zur Laufzeit führt der Container `connectors` den Task aus. Er holt das Dokument über die
   Document-API von `orchestration`, extrahiert den Text und ruft das LLM auf.

Zwei Folgen daraus:

- Die Aufrufe zum Provider kommen aus dem Container `connectors`, nicht aus Hub und nicht vom
  Docker-Host. Netzwerkfreigaben und Zugangsdaten müssen dort wirken.
- Die Dokumente bleiben im Document Store des Clusters. Nach außen geht nur, was der gewählte
  Provider zur Verarbeitung braucht.

## Die zwei Bausteine einer Extraktion

Jede unstrukturierte Extraktion besteht aus einer Textextraktion und einem LLM. Beide werden im
IDP-Projekt getrennt gewählt.

### Textextraktion

| Engine | Läuft wo | Scans | Braucht |
|---|---|---|---|
| Fast Extract (Apache PDFBox) | im Container `connectors` | nein, nur digital erzeugte PDFs | nichts |
| Multimodal | beim LLM, das PDF geht direkt dorthin | ja, wenn das Modell Dokumente oder Bilder annimmt | ein passendes Modell |
| AWS Textract | AWS | ja | S3-Bucket als Zwischenablage |
| Azure Document Intelligence | Azure | ja | Azure-Ressource |
| GCP Document AI | Google Cloud | ja | Prozessor in Document AI |
| ABBYY Vantage | ABBYY | ja | ABBYY-Konto mit Skill im Ausgabeformat Text |

### LLM

| Provider | Dienst |
|---|---|
| AWS | Amazon Bedrock |
| Azure | Azure AI Foundry, optional Azure OpenAI |
| Google Cloud | Vertex AI |
| OpenAI-kompatibel | jeder Endpoint mit `/chat/completions`, z. B. ein API-Gateway oder ein selbst betriebenes Modell (Ollama) |

### Was je Provider möglich ist

| Provider | Unstrukturiert | Strukturiert |
|---|---|---|
| AWS | ja | ja, über Textract |
| Google Cloud | ja | ja, über Document AI |
| Azure | ja | nein |
| OpenAI-kompatibel | ja | nein |

Ein Betrieb ganz ohne Cloud-Anbieter ist für die unstrukturierte Extraktion denkbar: Fast Extract
oder Multimodal zusammen mit einem selbst betriebenen, OpenAI-kompatiblen Modell. Die Doku
beschreibt beide Teile, aber nicht ausdrücklich diese Kombination.

## Voraussetzungen

### Im Cluster

| Voraussetzung | Stand in diesem Stack |
|---|---|
| Camunda Hub mit verbundenem, gesundem Cluster. IDP-Projekte gibt es nur in Hub, nicht im Desktop Modeler. | vorhanden (`.hub/application.yaml`) |
| Cluster ab 8.7 mit Document Handling | vorhanden, persistenter Store `local`, siehe [`document-handling.md`](document-handling.md) |
| IDP-Connectors in der Connector-Runtime | im `connectors-bundle` enthalten: Extraction, Structured, Unstructured, Classification. Im Log eines `connectors-bundle:8.10.6` gesehen; dieses Repository pinnt 8.10.5. |
| Connector-Secrets für den gewählten Provider | fehlen, `connector-secrets.txt` enthält keinen IDP-Eintrag |

### Berechtigungen im Cluster

Der Stack läuft mit aktivierten Autorisierungen. Laut Doku braucht IDP:

| Wer | Ressourcentyp | Recht |
|---|---|---|
| Client der Connectors | Document | `READ` |
| Benutzer, der in Hub mit IDP arbeitet | Document | `CREATE` |
| Benutzer | Resource | `CREATE` |
| Benutzer | Process Definition | `CREATE_PROCESS_INSTANCE` |

Der Client `connectors` hat die `DOCUMENT`-Rechte, der Benutzer `demo` ist Admin (geprüft
2026-11-18). Für andere Benutzer die Rechte in der Admin-UI vergeben, siehe
[`document-handling.md`](document-handling.md#berechtigungen).

### Beim Provider

Ein Konto beim gewählten Anbieter mit freigeschaltetem Modell, Zugangsdaten für den Connector und
Netzwerkzugriff aus dem Container `connectors`. Was im Einzelnen nötig ist, steht in den
Abschnitten zu [Secrets](#secrets-einrichten) und [AWS](#aws-im-detail).

## Secrets einrichten

Die Camunda-Doku nennt die Secrets ohne Präfix. Dieser Stack verwendet das Präfix
`CONNECTORS_SECRET_` (`.connectors/application.yaml`). Jeder Name aus den Tabellen unten bekommt
es in `connector-secrets.txt` vorangestellt:

```
CONNECTORS_SECRET_IDP_AWS_REGION=eu-central-1
```

Nach dem Ändern der Datei den Container neu erstellen
(`docker compose … up -d --force-recreate connectors`); Compose erkennt geänderte `env_file`-Werte
nicht bei einem einfachen Neustart.

Die Namen lassen sich je Umgebung ändern. Dann müssen sie im Abschnitt *Authentication* der
veröffentlichten Templates angepasst werden.

### AWS

| Secret | Inhalt |
|---|---|
| `IDP_AWS_ACCESSKEY` | Access Key ID des IAM-Users |
| `IDP_AWS_SECRETKEY` | Secret Key dazu |
| `IDP_AWS_REGION` | Region für Bedrock, Textract und Bucket |
| `IDP_AWS_BUCKET_NAME` | S3-Bucket, den Textract als Zwischenablage nutzt |

### Google Cloud

| Secret | Inhalt | Nötig für |
|---|---|---|
| `IDP_GCP_SERVICE_ACCOUNT` | JSON-Schlüssel des Service Accounts | beides |
| `IDP_GCP_VERTEX_REGION`, `IDP_GCP_VERTEX_PROJECT_ID`, `IDP_GCP_VERTEX_BUCKET_NAME` | Vertex AI und Cloud-Storage-Bucket als Zwischenablage | unstrukturiert |
| `IDP_GCP_DOCUMENT_AI_REGION` (`eu` oder `us`), `IDP_GCP_DOCUMENT_AI_PROJECT_ID`, `IDP_GCP_DOCUMENT_AI_PROCESSOR_ID` | Document AI | strukturiert |

### Azure

| Secret | Inhalt |
|---|---|
| `IDP_AZURE_DOCUMENT_INTELLIGENCE_ENDPOINT`, `IDP_AZURE_DOCUMENT_INTELLIGENCE_KEY` | Azure AI Document Intelligence |
| `IDP_AZURE_AI_FOUNDRY_ENDPOINT`, `IDP_AZURE_AI_FOUNDRY_KEY` | Azure AI Foundry, Endpoint in der Form `https://<resource>.services.ai.azure.com/models` |
| `IDP_AZURE_OPEN_AI_ENDPOINT`, `IDP_AZURE_OPEN_AI_KEY` | optional, nur für Azure-OpenAI-Modelle |

### OpenAI-kompatibel

| Secret | Inhalt |
|---|---|
| `IDP_OPENAI_COMPATIBLE_ENDPOINT` | Basis-URL des Endpoints |
| `IDP_OPENAI_COMPATIBLE_HEADERS` | Auth-Header als JSON, z. B. `{"Authorization": "Bearer …"}`; `{}`, wenn keine Anmeldung nötig ist |

### ABBYY Vantage

`IDP_ABBYY_BASE_URL`, `IDP_ABBYY_CLIENT_ID`, `IDP_ABBYY_CLIENT_SECRET`, `IDP_ABBYY_SKILL_ID`.

## AWS im Detail

### Dienste

| Dienst | Wofür | Nötig für |
|---|---|---|
| Amazon Bedrock | LLM, das die Felder ausliest | unstrukturierte Extraktion, Klassifikation |
| Amazon Textract | OCR und Formularanalyse | gescannte PDFs, strukturierte Extraktion |
| S3-Bucket | Zwischenablage für Textract | alles, was Textract nutzt |

### Warum ein S3-Bucket

Textract liest Dokumente bei der asynchronen Analyse nur aus S3. Der Connector lädt das PDF aus
dem Camunda-Store in den Bucket, startet die Analyse, holt das Ergebnis ab und löscht die Datei
wieder. Der Bucket ist reine Zwischenablage. Der Document Store von `orchestration` (lokales
Volume) kann ihn nicht ersetzen, weil Textract darauf nicht zugreifen kann.

Ohne Bucket und Textract funktioniert die unstrukturierte Extraktion mit Bedrock weiterhin, über
Fast Extract oder Multimodal. Die strukturierte Extraktion fällt bei AWS dann weg.

Anforderungen an den Bucket:

- gleiche Region wie Textract; der Connector verwendet eine Region für beide,
- privat und nur für diesen Zweck,
- Lifecycle-Regel, die Objekte nach einem Tag löscht, als Sicherheitsnetz, falls das Löschen durch
  den Connector einmal scheitert,
- bei Verschlüsselung mit einem eigenen KMS-Key zusätzlich Rechte auf diesen Key.

### Berechtigungen

| Dienst | Aktionen |
|---|---|
| Bedrock | `bedrock:InvokeModel`, `bedrock:InvokeModelWithResponseStream` für das genutzte Modell |
| Textract | `StartDocumentTextDetection`, `GetDocumentTextDetection`, `StartDocumentAnalysis`, `GetDocumentAnalysis` |
| S3, nur der IDP-Bucket | `PutObject`, `GetObject`, `DeleteObject` |

Die Camunda-Doku nennt pauschal `AmazonBedrockFullAccess` und `AmazonTextractFullAccess`. Die
Liste oben ist die engere Fassung: Die Textract-Aktionen sind die, die der Connector aufruft.
`GetObject` braucht Textract, um das Dokument mit den Rechten des Aufrufers aus dem Bucket zu
lesen.

### Zugangsdaten

Der Connector kennt zwei Wege:

- **Access Key und Secret Key** eines technischen IAM-Users, als Secrets in
  `connector-secrets.txt`.
- **Default Credentials Chain:** Der Connector nutzt die IAM-Rolle der Maschine, auf der der Stack
  läuft. Access Keys sind dann nicht nötig. Läuft der Stack auf EC2, muss das IMDSv2-Hop-Limit der
  Instanz auf 2 stehen, sonst erreichen Container die Rollen-Credentials nicht.

### Modell und Region

- Das Modell muss in der Region freigeschaltet sein. Fehlt der Zugriff, antwortet Bedrock mit 403
  („You don't have access to the model with the specified model ID“).
- Manche Modelle laufen nur über ein Cross-Region-Inference-Profil. Dann müssen die
  Berechtigungen das Profil und die dahinterliegenden Modelle in allen Regionen des Profils
  abdecken, und Organisationsrichtlinien (SCPs) dürfen diese Regionen nicht sperren.

### Netzwerk

Der Container `connectors` braucht ausgehend HTTPS zu den Endpunkten von Bedrock Runtime, Textract
und S3 der Region: direkt, über einen Proxy oder über VPC-Endpoints.

### Checkliste für die AWS-Seite

1. Modell in Bedrock freigeschaltet, Region und Modell-ID bzw. Inference-Profil bekannt.
2. Textract in derselben Region erlaubt.
3. S3-Bucket in dieser Region angelegt, privat, mit Lifecycle-Regel.
4. Rolle oder IAM-User mit den Berechtigungen aus der Tabelle oben.
5. Bei Nutzung der Rolle: Zugriff aus Docker-Containern geprüft (IMDSv2-Hop-Limit 2).
6. Netzwerkzugriff auf Bedrock Runtime, Textract und S3.
7. Vorgaben zu Datenschutz geklärt: zulässige Regionen, Verschlüsselung, und ob das Bedrock Model
   Invocation Logging aktiv ist. Dann landen Dokumentinhalte in CloudWatch oder S3.

## Einschränkungen

- Nur PDF, maximal 4 MB je Dokument, nicht passwortgeschützt.
- Fast Extract kann keine gescannten oder bildbasierten PDFs.
- Textract: Handschrift nur auf Englisch, kein vertikaler Text, keine Spracherkennung, keine
  Erkennung von Tabellenüberschriften. Gedruckter Text auf Deutsch wird unterstützt.
- Strukturierte Extraktion gibt es nur mit AWS oder Google Cloud.
- Der Secret-Filter der Connectors steht auf `STRICT` (`.connectors/application.yaml`): Ein
  Connector löst nur Secrets auf, die sein Template deklariert.
- Dokumente gehen zur Verarbeitung an den gewählten Provider. Bei personenbezogenen Daten vorher
  klären, ob Region und Anbieter zulässig sind.

## Einrichten

1. Provider wählen und dort Modell, Zugangsdaten und Netzwerkzugriff bereitstellen.
2. Secrets mit Präfix in `connector-secrets.txt` eintragen und `connectors` neu erstellen.
3. In Hub ein IDP-Projekt anlegen und den Cluster verbinden.
4. Mit einem digital erzeugten Test-PDF die unstrukturierte Extraktion prüfen (Fast Extract und
   LLM). Das ist der kürzeste Weg, um Secrets, Netzwerk und Modellzugriff zu bestätigen.
5. Danach bei Bedarf OCR mit einem gescannten PDF und die strukturierte Extraktion mit einem
   Formular prüfen.
6. Das Template veröffentlichen und in einem Prozess als Service Task verwenden. Das Dokument
   kommt als Referenz aus einer Prozessvariable, siehe
   [`document-handling.md`](document-handling.md#dokumente-im-prozess-verwenden).

Bei Fehlern zuerst das Log von `connectors` und den Incident in Operate ansehen. Ob ein Secret
gefunden wird, zeigt `LOGGING_LEVEL_IO_CAMUNDA_CONNECTOR_RUNTIME_SECRET=DEBUG` am Container.

## Offene Punkte

Nicht geprüft, beim ersten Einrichten zu klären:

- Bietet Hub im IDP-Projekt die Option „Default Credentials Chain“ an, oder verlangt es Access
  Keys als Secrets? Der Connector selbst unterstützt beides.
- Verlangt Hub das Secret `IDP_AWS_BUCKET_NAME` auch dann, wenn Textract nicht genutzt wird?
- Welche Modelle bietet Hub zur Auswahl an, und lässt es eine freie Modell-ID zu?
- Deklarieren die von Hub erzeugten Templates ihre Secrets so, dass der Filter `STRICT` sie
  durchlässt?
- Sind die IDP-Connectors auch in `connectors-bundle:8.10.5` enthalten?
- Reicht Local Storage als Document Store für IDP? Die Doku sagt dazu nichts Ausdrückliches.
- Kommt der OpenAI-kompatible Weg ganz ohne Cloud-Speicher aus? Seine Secret-Liste enthält keinen
  Bucket.
- Braucht IDP in Self-Managed eine Enterprise-Lizenz? Die gelesenen Doku-Seiten sagen dazu nichts.

Ergebnisse hier nachtragen und den Stand am Anfang des Dokuments anpassen.

## Quellen

- Camunda-Doku 8.10, IDP: <https://docs.camunda.io/docs/components/hub/workspace/modeler/idp/>
  (Konfiguration unter `idp-configuration/`, Referenz unter `idp-reference/`)
- Quellcode des Connectors: <https://github.com/camunda/connectors>, Verzeichnis
  `connectors/idp-extraction`, Branch `stable/8.10`
