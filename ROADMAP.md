# MessPilot-Roadmap

Stand 20. Dezember 2026 · [0.8.0-beta.5](docs/daily/2026-12-20.md) · Nächstes Ziel 0.8

Wir testen in einer lokalen MessPilot-App unter [localhost:3100](http://localhost:3100/login). Erst nach der lokalen Abnahme folgt der Betrieb auf dem VPS. Die Website ist ein eigenständiges Projekt. Die Versionsziele enthalten keine Terminzusagen.

## 0.8 · Firmenkonto, Mitarbeiter und Lizenzen

**Eine Lizenz pro Firma** umfasst mehrere Mitarbeiter und optionale Module. Ein MessPilot-Konto verbindet den verantwortlichen Administrator über Clerk mit der Firma. Mitarbeiter behalten eigene lokale Zugänge. Die Lizenz einer Firma und die Rechte einer Person werden getrennt verwaltet.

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
- [ ] Vor Produktivbetrieb den externen Vertrag, Schlüsselwechsel und Wiederherstellung bei verlorener Installation abnehmen sowie verbindliche Preise, Laufzeiten und Grenzen entscheiden. [Offene Punkte](docs/TODO.md)

**Ziel der Abnahme** Ein Administrator verwaltet das Team seiner Firma. Prüfer arbeiten mit ihren eigenen Zugängen. Kunden sehen ausschließlich ihre freigegebenen Daten. Jede Lizenzentscheidung lässt sich auch bei Verbindungsproblemen nachvollziehen.

## 0.9 · Fachliche Fertigstellung

- [ ] Den gesamten Weg vom Hutschieneneditor bis zur Messung abnehmen. LS auf einen anderen FI ziehen, Zuordnung und Nummerierung prüfen, speichern, neu laden und Stromkreise in eine Prüfung übernehmen.
- [ ] VDE-Prüfabläufe, Bewertungsregeln, Prüfspannungen und Ausnahmen fachlich prüfen. Keine automatische Normfreigabe aus der Verteilerdarstellung ableiten.
- [ ] Geführte Inbetriebnahmen für Sicherheitsbeleuchtung, Brandmeldeanlagen und Rauch- und Wärmeabzugsanlagen fertigstellen. Entwurf, Fortsetzen und Abschluss prüfen.
- [ ] Folgeprüfungen mit Vorwerten, Mängeln und Nachprüfungen verbinden. Frühere Protokollstände erhalten.
- [ ] PDF-Köpfe, Tabellen, Seitenumbrüche, Logos, Unterschriften und Status vereinheitlichen und an realistischen Beispielen abnehmen.
- [ ] BSV-Vorlagen anhand belastbarer Produktdaten ergänzen. Den bisherigen Datenbestand beim Ausbau des Editors erhalten.

## 1.0 · Produktivbetrieb

- [ ] Clerk für den Produktivbetrieb einrichten, Rollen und Zugriffstrennung abschließend prüfen.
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
