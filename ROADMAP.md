# MessPilot-Roadmap

Stand 20. Dezember 2026 · **0.8.0** · Nächstes Ziel **0.9.0**

Die lokale App und die Online-Demo sind Testinstallationen mit demselben Programmstand und getrennten Daten. Ab 0.8.0 verwenden wir Versionsnummern ohne Vorabzusatz. Die Website ist ein eigenständiges Projekt. Die Versionsziele enthalten keine Terminzusagen.

## 0.8 · Firmenkonto, Mitarbeiter und Lizenzen

**Der Umfang für die App ist abgeschlossen.** Der lokale Master verwaltet Firmen und ordnet bestehende Clerk-Konten zu. Firmenadmins verwalten das eigene Team. Die Firmenlizenz bestimmt die verfügbaren Module, die persönliche Rolle die erlaubten Aktionen.

- [x] Clerk-Organisationen, Einladungen und direkte Zuordnung vorhandener Konten mit Rolle und Prüferprofil integrieren. Den unabhängigen lokalen Masterzugang erhalten.
- [x] Prüferansicht an die Bearbeitungsrechte anpassen und den Speicherweg eines Prüfentwurfs auf der Demo erproben.
- [x] Zwei Firmen in parallelen Sitzungen testen. Abfragen, Fremdzuordnungen und PDF-Zugriffe prüfen.
- [x] Lizenzen und automatische Prüfung pro Firma mit einem Testdienst trennen. Alle Firmen zusammen umziehen und für jede eine neue Installationskennung vergeben.
- [x] Lokalen Bestand sichern, Wiederherstellung prüfen und App mit bestehender Datenbank aktualisieren.
- [x] Clerk Development mit bestätigter Kontoverknüpfung, lokalem Login und Trennung der Konten integrieren.
- [x] Lizenzstatus, Restlaufzeit und kostenlose Verlängerungssimulation von echten Freischaltungen trennen.
- [x] Firmenlizenz als Modell festlegen.
- [x] Team und Prüferzuordnungen anzeigen und optionale Module in der Firmensimulation auswählen.
- [x] Zwei Kunden, Rollenwechsel, PDF-Zugriff, Mängel, Sperre und Wiederfreigabe mit parallelen Sitzungen in Chrome und PostgreSQL prüfen.
- [x] Wechsel des Firmenkontos mit simulierten Clerk-Identitäten und echter Testdatenbank prüfen.
- [x] Wechsel mit zwei echten Clerk-Entwicklungskonten in der isolierten Testdatenbank prüfen. Parallele Verknüpfung abweisen und alte Sitzung beim Trennen beenden.
- [x] Rollenwechsel und Sperre in offenen Fenstern sowie Kundentrennung für Gebäude, Räume, Anlagen, Verteiler, Stromkreise, Prüfungen und Dokumente prüfen.
- [x] Sieben Tage Offline-Frist ab erfolgreicher Prüfung, höchstens bis zum bezahlten Ablauf. Frist, Ausfall, erneute Prüfung und Widerruf mit Testantworten prüfen.
- [x] [Schnittstelle entwerfen](docs/LICENSE_API_DRAFT.md) und Modulrechte für Vorlagen, Preislisten und PDF-Optionen im Backend prüfen.
- [x] Basis und Pro mit allen fünf Modulen sowie freien Testpreisen pro Firma und 30 Tagen in der Vorschau anbieten.
- [x] Statistik serverseitig schützen und automatische Prüfung, Modulrechte, Widerruf und PDF-Export mit einem lokalen Lizenzdienst testen.
- [x] [Installationsumzug](docs/INSTALLATIONSUMZUG.md) mit verschlüsseltem Paket, Freigabe am alten Rechner, leeren Zieltabellen, neuer Kennung und Wiederaktivierung per Testdienst lokal geprüft.
- [x] Notfallsicherung ohne Lizenzfreigabe und Wiederherstellung mit gesperrter Quelle lokal geprüft. Lizenzwechsel mit Testdienst einschließlich Verbindungsabbruch und Widerruf geprüft.

Die Freigabe für echte Kundendaten und Abrechnung ist Teil von 1.0.

## 0.9 · Fachliche Fertigstellung

- [ ] Den gesamten Weg vom Hutschieneneditor bis zur Messung abnehmen. LS auf einen anderen FI ziehen, Zuordnung und Nummerierung prüfen, speichern, neu laden und Stromkreise in eine Prüfung übernehmen.
- [ ] VDE-Prüfabläufe, Bewertungsregeln, Prüfspannungen und Ausnahmen fachlich prüfen. Keine automatische Normfreigabe aus der Verteilerdarstellung ableiten.
- [ ] Geführte Inbetriebnahmen für Sicherheitsbeleuchtung, Brandmeldeanlagen und Rauch- und Wärmeabzugsanlagen fertigstellen. Entwurf, Fortsetzen und Abschluss prüfen.
- [ ] Folgeprüfungen mit Vorwerten, Mängeln und Nachprüfungen verbinden. Frühere Protokollstände erhalten.
- [ ] PDF-Köpfe, Tabellen, Seitenumbrüche, Logos, Unterschriften und Status vereinheitlichen und an realistischen Beispielen abnehmen.
- [ ] BSV-Vorlagen anhand belastbarer Produktdaten ergänzen. Den bisherigen Datenbestand beim Ausbau des Editors erhalten.

## 1.0 · Produktivbetrieb

- [ ] Rollen und Zugriffstrennung einschließlich aller Exportwege vor dem Kundenbetrieb unabhängig abnehmen. Clerk-Konfiguration für den Kundenbetrieb prüfen.
- [ ] Vertrag mit dem externen Lizenzdienst, Schlüsselwechsel, Inhaberprüfung nach Geräteverlust, Preise, Laufzeiten und Aktivierungsgrenzen festlegen und abnehmen.
- [ ] Echte Firmenlizenzen aktivieren, verlängern und widerrufen. Neue Rechte erst nach bestätigter Prüfung übernehmen.
- [ ] Die geprüfte Version auf dem VPS mit Docker oder Coolify bereitstellen. HTTPS, Sitzungsschutz und dauerhafte Dateiablage prüfen.
- [ ] Automatische Sicherungen, Aufbewahrung, Wiederherstellung und Rückkehr zur vorherigen Version testen. PostgreSQL, PDFs, Logos und Signaturen einbeziehen.
- [ ] Updateablauf, Bedienungsanleitungen und vollständige Praxisabnahme abschließen.

## Nach 1.0

- QR- und Barcode-Erfassung, Messgeräteanbindung, Import und Export
- Wartungsplanung, Prüffristen und erweiterte Statistik
- Tablet-Bedienung und Offline-Arbeit ohne erreichbaren MessPilot-Server
- Externe Integrationen und Webhooks

## Arbeitsstand

[Priorisierte Aufgaben](docs/TODO.md) · [Lizenzmodell](docs/LICENSING.md) · [Lokale Anmeldung](docs/CLERK_DEVELOPMENT.md) · [Freigabeprüfung](docs/RELEASE_READINESS.md) · [Community-Repository](https://github.com/loserat/MessPilot-public)
