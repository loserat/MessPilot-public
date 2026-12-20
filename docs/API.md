# MessPilot API

## Wiederherstellung ab Beta 5

Beide Aktionen setzen eine lokale Systemadministratorsitzung, denselben Ursprung, JSON mit `confirm: true`, einen konfigurierten [Lizenzdienst](LICENSE_API_DRAFT.md) und eine ungebundene Installation voraus.

- `POST /api/licenses/recovery/request` liefert `recoveryId`, `installationId` und `expiresAt`. Bei erneutem Aufruf wird ein noch gültiger Vorgang fortgesetzt.
- `POST /api/licenses/recovery/complete` erwartet zusätzlich `recoveryId` und `code`. Erst die geprüfte Antwort des Dienstes aktiviert die neue Installation. Der Freigabecode gehört weder in URLs noch in Protokolle.

## Ergänzung für den Installationsumzug ab Beta 4

Nur Systemadministratoren können per `GET /api/licenses/move` die Vorprüfung abrufen. `POST /api/licenses/move/release` verlangt denselben Ursprung, JSON, `confirm: true` und die aktuelle `installationId`. Es gibt keinen HTTP-Endpunkt für Paketdownload oder Import. Der [Umzug](INSTALLATIONSUMZUG.md) läuft bei gestoppter App über das Werkzeug auf dem Rechner.

## Bisherige Schnittstellen

Stand: 2026-09-06. Die installierbare App nutzt Express und PostgreSQL über Prisma.
Dies ist eine Dokumentation des aktuellen Beta-Stands, keine allgemeine Produktionsfreigabe.
Die externe Website und ihr Shop-/Lizenzserver werden in einem anderen Projekt entwickelt.

Basis lokal: `http://localhost:3100/api`. Bestehende Adressen bleiben erhalten.
Die Anwendung ist derzeit für einen Betrieb je Installation ausgelegt, nicht für
mehrere voneinander unabhängige Firmen auf derselben Installation.

## Antwortformat und Fehler

Erfolg: `{ "success": true, "data": ..., "message": "..." }`.

Fehler, beispielsweise ein ungültiger Kundenname:

```json
{
  "success": false,
  "error": {
    "message": "Bitte die markierten Pflichtfelder prüfen.",
    "code": "VALIDATION_ERROR",
    "details": {
      "fields": { "name": "Bitte einen nicht leeren Text angeben." }
    }
  }
}
```

`error.details` ist optional und additiv. Aktuell werden freigegebene Feldfehler
(`body`, `name`, `customerId`) und Zähler von Löschabhängigkeiten ausgegeben.
Interne Datenbankdetails werden nicht in dieses Feld übernommen; unerwartete
Serverfehler haben eine allgemeine Fehlermeldung.

| HTTP | Bedeutung |
| --- | --- |
| 400 | Ungültige Eingaben |
| 401 | Keine gültige Anmeldung |
| 403 | Keine Berechtigung für Aktion oder Kundendaten |
| 404 | Datensatz nicht gefunden |
| 409 | Abhängigkeit, Eindeutigkeits- oder Protokollversionskonflikt |
| 500 / 503 | Server- oder Verfügbarkeitsfehler; kein bestätigter Erfolg |

## Anmeldung und Sitzungen

- `GET /api/auth/me`: aktuellen Benutzer oder `data.user: null` abfragen.
- `POST /api/auth/login`: eigenes Konto mit `email` und `password` anmelden.
- `POST /api/auth/logout`: Sitzung serverseitig widerrufen.

Es gibt keine dokumentierten Standardzugangsdaten. Das erste Systemkonto wird
explizit über `npm run setup:admin` eingerichtet; keine automatische Kontoanlage
beim Lesen oder Starten der App.

Sitzungs- und Browserbindung werden über Cookies verwaltet. Nicht-Browser-Clients
müssen sämtliche erhaltenen Cookies übernehmen, nicht nur den ersten Cookie.
Fachendpunkte verlangen Anmeldung und zusätzliche rollenabhängige Freigaben.
Kundengebundene Lesekonten sehen nur ihren zugeordneten Bereich.

## MessPilot MCP

Die MCP-Einstellungen liegen unter `Einstellungen > MCP` und sind Benutzern mit
Verwaltungsrechten vorbehalten. `GET/PUT /api/mcp` liest bzw. ändert Serverstatus
und erlaubte Browser-Origins; `POST /api/mcp/tokens` erzeugt einen einmalig
angezeigten Bearer-Token, `DELETE /api/mcp/tokens/:id` widerruft ihn.
Tokenwerte werden nur gehasht gespeichert, sind an das Benutzerkonto gebunden,
laufen nach höchstens 365 Tagen ab und unterliegen dessen MessPilot-Rolle.

Der Streamable-HTTP-MCP-Endpunkt ist `/mcp`. Er stellt abhängig von Token-Scopes
Werkzeuge für Status-/Schemaprüfung, Protokollsuche und -lesen, Entwurfsänderungen,
PDF-Vorschau und MCP-Aktivität bereit. Er verwendet die vorhandenen MessPilot-
Autorisierungs-, Versions- und Auditpfade. Die Aktivitätsliste enthält Werkzeugname, Dauer, Ergebnis und Fehlercode,
keine Messwerte. Die Laufzeitliste ist ein begrenzter Arbeitsspeicherpuffer und
wird beim Neustart geleert.

Mit **Systemzugriff freigeben** kann ein Master oder Systemadministrator einem
eigenen aktiven Token den Umfang `system:operate` geben. Derselbe Token lässt
sich an dieser Stelle wieder einschränken. Der Client erhält den aktuellen
Werkzeugkatalog über `tools/list`. Die Einstellungen verwenden dafür
`PUT /api/mcp/tokens/:id/system-access` mit `{"enabled":true}` oder `false`.

Systemzugriff umfasst die bisherigen Werkzeuge sowie die Verwaltung von Kunden,
Liegenschaften, Gebäuden, Räumen, Anlagen, Verteilern, Stromkreisen, Prüfungen,
Messprotokollen, Mängeln, Dokumentmetadaten, Prüfern, Messgeräten und Benutzern.
Hinzu kommen PDF-/ZIP-Ausgabe und Archivierung, QR-Codes, Baustromvorlagen,
Firmen- und MCP-Einstellungen, Lizenzverwaltung, Systemprotokolle und Updates.
Der SQL-Reset erfordert die Rolle Systemadministrator. Browseransicht und separate
Preview-Website-Verwaltung haben ihren eigenen Bedien- bzw. Anmeldekontext.
Tokenausgabe, Freigabe des Systemzugriffs und Hinterlegung der Zugangsdaten für
Updates erfolgen in den Einstellungen.

Die Fachwerkzeuge nehmen je nach Aktion `id`, `body` und `query` entgegen.
Protokolle lassen sich über `messpilot_create_measurement` anlegen und über
`messpilot_update_measurement` befüllen oder abschließen. Für Änderungen die
aktuelle `storageVersion` aus dem Leseergebnis mitsenden. Bei Änderungen an
`measurementValues` das vollständige gelesene Objekt mit den geänderten Werten
übergeben. Die Fachprüfung kontrolliert die Angaben beim Abschluss.
Wiederöffnen, Löschaktionen, Tokenwiderruf, Änderungen der MCP-Konfiguration,
Deployment und Lizenzdeaktivierung verlangen zusätzlich `confirmed: true`.

Die Authentifizierung erfolgt über `Authorization: Bearer <token>`. Der MCP-Endpunkt
ist standardmäßig deaktiviert. CORS-/Browser-Origins werden explizit in der MCP-
Einstellungsansicht freigegeben; HTTPS ist für externe Origins erforderlich.
Das Datenbankschema muss die MCP-Migration enthalten.

Der Browser zeigt eine Abmeldung erst nach Bestätigung oder HTTP 401 als beendet.
Bei einem Server-/Netzfehler bleibt der Zustand ehrlich erkennbar und die Aktion
kann über „Abmelden“ erneut ausgelöst werden.

### Geführte Prüfung per Sprachchat

Unter **Einstellungen → MCP → Token erstellen → Rechte für Prüfassistenz auswählen** die Rechte für Stammdatensuche, Protokolle, Entwürfe und PDF-Vorschau auswählen. Bestehende Tokens erhalten keine zusätzlichen Einzelrechte. Zum Speichern bestätigter Mängel ist zusätzlich `defects:write` nötig. Für einen Abschluss über den Agenten ist zusätzlich `protocols:finish` nötig. Ein Token mit Systemzugriff schließt diese Rechte bereits ein. Für den Prüfablauf genügt ein eingeschränkter Token.

**Prüfauftrag für Sprachchat kopieren** liefert den Auftrag für einen MCP-Client. Audioaufnahme und Spracherkennung übernimmt der Client. MessPilot führt durch die Dokumentation der Prüfung. Die prüfende Person führt die Messungen durch, bewertet das Ergebnis und bestätigt den Abschluss.

### Agenten-API und MCP-Werkzeuge

Die REST-Schnittstelle unter `/api/agent/v1` verwendet dieselben Bearer-Tokens, Kontorechte, Origin-Prüfungen und denselben Aktivierungsschalter wie `/mcp`. Eine Browsersitzung reicht nicht aus. `GET /api/agent/v1` liefert unter `data.operations` die verfügbaren Methoden, relativen Pfade, Beschreibungen und Eingabeschemata. Die Agenten-API stellt ausschließlich die folgenden Prüfabläufe bereit. Für MCP wird dem Werkzeugnamen in der Tabelle jeweils `messpilot_` vorangestellt.

| Relativer REST-Aufruf | MCP-Werkzeug ohne Präfix | Tokenrecht | Zweck |
| --- | --- | --- | --- |
| `GET /targets` | `find_inspection_targets` | `references:read` | Zugängliche Stammdaten suchen |
| `GET /protocols` | `list_protocols` | `protocols:read` | Protokolle nach Suchbegriff und Status filtern |
| `POST /protocols` | `start_inspection` | `protocols:write` | Leeren Entwurf anlegen und erste offene Frage abrufen |
| `GET /protocols/:id` | `get_protocol` | `protocols:read` | Gespeichertes Protokoll lesen |
| `GET /protocols/:id/next` | `next_inspection_step` | `protocols:read` | Nächsten offenen Prüfpunkt mit Feld, Frage und Einheit ermitteln |
| `POST /protocols/:id/answer` | `record_inspection_answer` | `protocols:write` | Eine Antwort zum aktuellen Prüfpunkt speichern |
| `POST /protocols/:id/answers/preview` | `preview_inspection_answers` | `protocols:write` | Bis zu 32 Antworten auf einem temporären Entwurf prüfen |
| `POST /protocols/:id/answers` | `record_inspection_answers` | `protocols:write` | Ganze Messreihe gemeinsam speichern |
| `POST /protocols/:id/correction` | `correct_inspection_answer` | `protocols:write` | Einen bereits erfassten Messwert oder Befund berichtigen |
| `GET /protocols/:id/review` | `review_inspection` | `protocols:read` | Zuordnung, erfasste Befunde und Prüfstand für die Übergabe lesen |
| `GET /protocols/:id/defects` | `list_inspection_defects` | `protocols:read` | Vorschläge und gespeicherte Mängel zu diesem Protokoll abrufen |
| `POST /protocols/:id/defects` | `confirm_inspection_defect` | `defects:write` | Einen geprüften Vorschlag als offenen Mangel speichern |
| `GET /protocols/:id/pdf` | `preview_protocol_pdf` | `pdf:preview` | PDF-Vorschau als Base64 in `data.content[].resource.blob` abrufen |
| `POST /protocols/:id/finish` | `finish_inspection` | `protocols:finish` | Bestätigtes Ergebnis nach Fachprüfung übernehmen |

Bei REST stehen GET-Parameter in der URL und POST-Eingaben im JSON-Body. Die ID steht ausschließlich im Pfad. MCP erwartet sie als `protocolId`. Die REST-Antwort enthält bei Erfolg `success: true` und `data`, bei Fehlern `success: false` und `error.code` sowie `error.message`. HTTP 401 weist auf fehlende oder ungültige Authentifizierung hin, 403 auf fehlende Freigabe und 409 auf einen Konflikt mit dem gespeicherten Stand.

#### Vom Prüfhinweis zum Mangel

Bei Verteilerprüfungen verwendet MessPilot die Vorbewertung aus dem PDF-Bericht für negative Prüfpunkte, PE-Durchgängigkeit, Isolation, RLO, Überstromschutz und RCD. Bei SiBe, BMA und RWA werden mit „Nicht in Ordnung“ bewertete Prüfpunkte vorgeschlagen. Fehlende Werte, unklare Isolationsgrenzen und ausgelassene Prüfpunkte erzeugen keine Mängelvorschläge. Für Beleuchtung und ESD werden vorhandene Mängel angezeigt. Die Automatik nimmt keine abschließende fachliche Bewertung vor.

1. `messpilot_list_inspection_defects` mit der Protokoll-ID aufrufen. `proposals` und `existing` enthalten jeweils bis zu 25 Einträge. Weitere Seiten mit `offset` aus `nextOffset` laden. Nach Änderungen ab der ersten Seite neu lesen.
2. Bei jedem Vorschlag Bezug, Befund, Messwert mit Einheit und Text prüfen. Bei Stromkreisen stehen Kennzeichnung, Ziel und Kabelnummer unter `circuit`. Die prüfende Person legt die Priorität fest und bestätigt den konkreten Mangel.
3. `messpilot_confirm_inspection_defect` mit `protocolId`, `expectedStorageVersion`, `proposalId`, `priority` („Niedrig“, „Mittel“ oder „Hoch“) und `confirmed: true` senden. Optional kann `description` den vorgeschlagenen Text durch eine freigegebene Beschreibung mit bis zu 500 Zeichen ersetzen. In REST steht die Protokoll-ID im Pfad. Die Zuordnung stammt aus dem gespeicherten Befund.
4. Eine neue Erfassung liefert HTTP 201. Bei Wiederholung desselben Befunds kommt der bestehende Eintrag mit `created: false` zurück. Die Protokollversion und das Prüfergebnis bleiben unverändert. Bei einem Konflikt die Vorschläge neu abrufen. Bereits abgeschlossene Protokolle lassen sich nur einsehen.

`sourceChanged: true` kennzeichnet einen Mangel, dessen Befund sich inzwischen geändert hat oder entfallen ist. Den Mangel fachlich nachprüfen. Die Änderung schließt ihn nicht automatisch. In der Abschlussansicht zeigt „Erfasste Mängel zum Protokoll“ die gespeicherten Einträge über `GET /api/measurements/:id/defects` mit der bestehenden Browsersitzung an.

#### Beispiel für ein Messreihendiktat

1. Passenden Entwurf suchen. Für eine neue Prüfung Stammdaten über `GET /targets?kind=customer&search=Beispiel` ermitteln. Bei `kind=location` ist `parentId` die Kunden-ID, bei `building` die Liegenschafts-ID und bei `room`, `distributor` oder `system` die Gebäude-ID. Bei mehreren Treffern nachfragen. Die Liste enthält höchstens 25 Einträge. Bei `truncated` die Suche eingrenzen.
2. Nur auf ausdrücklichen Wunsch über `POST /protocols` einen Entwurf mit `measurementType`, `date` (JJJJ-MM-TT), `objectLabel` und `customerId` anlegen. Weitere Zuordnungen und `tester` sind optional. Die 13 unterstützten Prüfarten stehen im Eingabeschema. Bei verloren gegangener Antwort vor einem erneuten Anlegen nach dem Entwurf suchen.
3. Bei `awaiting_answer` den nächsten Punkt erfragen. Für eine einzelne Antwort `field`, `answer` und `expectedStorageVersion` senden. Bei mehreren Werten die Vorschau verwenden. Das folgende fiktive Beispiel setzt zwei aufeinanderfolgende Messpunkte in Lux voraus.

```json
{
  "expectedStorageVersion": "2026-12-17T09:00:00.000Z",
  "answers": [
    { "answer": "310,5", "unit": "lx" },
    { "answer": 325, "unit": "lx" }
  ]
}
```

4. Die Vorschau liefert `questions` und gleich geordnete `proposal`-Einträge mit Feldpfaden. Der angezeigte Folgeschritt ist simuliert. Zuordnung, Werte und Einheiten vorlesen. Nach Bestätigung die Liste `proposal` als `answers` mit derselben `expectedStorageVersion` an `/answers` senden. Kein Teil der Reihe wird bei einem Fehler gespeichert. Die Zuordnung zu den Stammdaten wird beim Speichern abschließend geprüft.
5. Für eine Korrektur im Entwurf das Protokoll lesen. Den genauen Feldpfad als `field`, gespeicherten Wert als `expectedAnswer`, neuen Wert als `answer`, bei Messwerten die `unit`, dazu `expectedStorageVersion` und nach Rückfrage `confirmed: true` senden. Das Feld muss zum aktiven Prüfablauf gehören. Bei Versionskonflikten den aktuellen Stand neu lesen und die Eingabe erneut zuordnen.
6. Bei einer Pause mit derselben Protokoll-ID über `/next` fortsetzen. Auch bei `reload` den Stand erneut lesen. Bei `blocked` die Ursache in Protokoll oder Stammdaten klären. Bei `unsupported` bleibt die Prüfung ein Entwurf.
7. Bei `awaiting_confirmation` die Durchsicht und bei Bedarf das vollständige Protokoll oder die PDF-Vorschau gemeinsam prüfen. Die Durchsicht listet höchstens 50 Hinweise und meldet weitere mit `truncated`. Die prüfende Person wählt das Ergebnis aus `outcomes`. Für den Abschluss sind `expectedStorageVersion`, `outcome` und `confirmed: true` erforderlich. Bei Anlagenprüfungen lautet der Abschluss „Vollständig dokumentiert“. Das Bestätigungsfeld übermittelt die Entscheidung des Clients und ersetzt keine Unterschrift.

## Kunden

| Methode | Adresse | Zweck |
| --- | --- | --- |
| GET | `/api/customers` | Zugängliche Kunden |
| GET | `/api/customers/:id` | Kundendetails |
| POST | `/api/customers` | Kunde anlegen |
| PUT | `/api/customers/:id` | Kunde bearbeiten |
| DELETE | `/api/customers/:id` | Kunde ohne Abhängigkeiten löschen |
| DELETE | `/api/customers/:id?force=true` | Kunde samt verknüpfter Daten löschen |

Schreibaktionen verlangen die bestehende Kundenverwaltungsberechtigung.
Der Request muss ein JSON-Objekt sein; `name` muss bei Anlage und im resultierenden
Änderungsstand ein nicht leerer String sein. PUT darf weiterhin einzelne Felder ändern.
Die Kundenart wird aus `taxId` abgeleitet.

Kundennummern vergibt ausschließlich der Server: `KD-0001`, nach `KD-9999`
entsprechend `KD-10000`. Clientseitige Nummern werden bei POST/PUT ignoriert.
Betriebszuordnung und Identität können über Kunden-POST/PUT nicht umgeschrieben werden.

Zählererhöhung und Anlage erfolgen atomar. Die Datenbank verhindert doppelte Nummern
je Betrieb. Löschen reduziert den persistenten Zähler nicht. Lücken sind zulässig.
Die Garantie für nicht wiederverwendete Nummern gilt ab der neuen Zählerführung;
früher gelöschte Nummern ohne Verlauf können nicht rückwirkend rekonstruiert werden.

Bei vorhandenen Abhängigkeiten liefert normales DELETE
`409 CUSTOMER_DELETE_BLOCKED` mit `error.details.linkedData`.
Die ausdrücklich bestätigte vollständige Löschung umfasst die zugeordneten Standorte,
Gebäude, Räume, Anlagen, Verteiler, Stromkreise, Schutzgeräte, Prüfungen,
Protokolle, Mängel und Dokumentmetadaten. Sie läuft in einer gemeinsamen Transaktion.
Scheitert ein Teil, werden die vorherigen Datenbankänderungen zurückgerollt.
Physische PDF-Dateien werden dabei nicht zusätzlich gelöscht.

## Standorte / Liegenschaften

`/api/locations`: GET und POST; `/api/locations/:id`: GET, PUT und DELETE.

`name` und `customerId` müssen nicht leere Strings sein; dies gilt auch für den
zusammengeführten Änderungsstand. Kunden-IDs werden gegen bestehende SQL-/Legacy-IDs
aufgelöst. Ein unbekannter Kunde führt zu HTTP 400 statt zu einem Standort ohne Zuordnung.
Schreibberechtigung und kundengebundene Lesegrenzen bleiben erhalten.

## Firmeneinstellungen und Frontend-Transport

`GET /api/company-settings` und `PUT /api/company-settings` verlangen die vorhandene
Verwaltungsberechtigung. Das Formular hält ungespeicherte Eingaben sitzungslokal,
über Tabwechsel und Speicherfehler hinweg. Erst eine bestätigte Serverantwort
aktualisiert den gespeicherten Stand. Ein Seitenreload verwirft weiterhin ungespeicherte
Entwürfe; es gibt keine neue dauerhafte Browserablage.

JSON-Datenzugriffe in `app.data.js` nutzen den zentralen `requestJson`-Client:

- Standard-Zeitlimit 12 Sekunden, einschließlich vollständiger Antwortverarbeitung.
- Abbruch über AbortController; externe Abbruchsignale werden berücksichtigt.
- Ungültige JSON-Antworten erzeugen `INVALID_RESPONSE`; HTTP 204 wird ausdrücklich unterstützt.
- Serverstatus, Fehlercode und sichere Details bleiben für Aufrufer verfügbar.
- Ladeanzeige und Timer werden auch bei Fehlern freigegeben.
- Keine automatische Wiederholung von Schreibanfragen.

Ein Timeout oder Verbindungsabbruch beweist nicht, dass der Server nichts gespeichert hat.
Vor erneuter Anlage den Serverstand prüfen. Eine dauerhafte Idempotenzlösung
gegen doppelte Anlagen nach verlorener Antwort ist noch offen.

## Weitere bestehende API-Bereiche

Weiterhin registriert sind Gebäude, Räume, Anlagen, Verteiler, Stromkreise,
Prüfungen, Messprotokolle, Mängel, Dokumente, Benutzer, Prüfer, Messgeräte,
PDF-Export, QR, Baustromvorlagen und Systemfunktionen.
Die genauen Methoden und Berechtigungen stehen in `src/routes/`.
Diese Bereiche wurden nicht pauschal auf einen neuen Vertrag umgestellt.

`/api/measurements` und der bestehende Alias `/api/protocols` bleiben erhalten.
Protokollabschluss, bestätigtes Wiederöffnen und Versionskonflikte sind im
App-Repository in `docs/PROTOCOL_LOCK_2026-09-05.md` beschrieben. Dieser interne
Bericht wird nicht in die öffentliche Dokumentationsablage synchronisiert.
PDF-Vorschau: `GET /api/export/measurements/:id/pdf?preview=1`.
Eine PDF-Ausgabe ist keine automatische fachliche, rechtliche oder normative Freigabe.

`/api/licenses` existiert bereits. Der künftige Vertrag mit der externen
Lizenzplattform ist noch nicht finalisiert; interne Entscheidung im App-Repository:
`docs/LICENSING.md`.
Es werden hier keine erfundenen Limits, Preise oder Lizenzrechte festgelegt.

Alte `/api/preview/*`-Routen sind weiterhin vorhanden und separat stillzulegen;
sie gehören nicht zum neuen App-Vertrag. Auch die öffentliche Route
`/api/public/system` ist keine pauschale Freigabe aller ihrer Unterfunktionen.

## Prüfung und Installation

Die öffentliche [Deployment-Anleitung](DEPLOYMENT.md) beschreibt die kontrollierte
Umstellung. Der interne Bericht `docs/API_STABILIZATION_2026-09-06.md` im
App-Repository enthält die ausführlichen Testergebnisse und Grenzen.
Maschinenlesbare OpenAPI-Dokumentation, umfassende API-Schemata, Pagination,
vollständiges Berechtigungsaudit und Schutz vor verlorenen Schreibantworten
bleiben nachfolgende Arbeitspakete.
