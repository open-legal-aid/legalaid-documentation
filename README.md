# LegalAId – Open-Source-Werkzeuge für die Migrationsrechtsberatung

> **Status Dezember 2026 – Neuausrichtung.** LegalAId wird als Stufenmodell weiterentwickelt: **Stufe 0** (läuft: statischer Checklisten-Editor mit Fristenrechner und Quellenkorpus, kein LLM, DSGVO-arm by design), **Stufe 1** (RAG-Recherche auf eigenem Rechtskorpus, gehostet beim späteren Trägerverein), **Stufe 2** (serverseitige Spracherkennung mit Human-in-the-Loop). Details: [`docs/ROADMAP-2026.md`](docs/ROADMAP-2026.md). Frühere Planungen (Browser-Whisper, 6-Monats-MVP) sind überholt und wurden ehrlich korrigiert – siehe Abschnitt „Korrekturen 2026".

## Projektmission

LegalAId ist ein **offenes, kostenloses Softwareprojekt** für die Terminvorbereitung im Migrationsrecht. Wir ermöglichen **Berater:innen von NGOs, Refugee Law Clinics und Flüchtlingsberatungsstellen**, Geflüchtete systematisch auf Behördentermine vorzubereiten – mit **nachvollziehbaren Quellen, ohne Klientendaten-Verarbeitung, ohne Cloud-Zwang**.

### Was uns wichtig ist
- **Open Source & kostenlos** – keine Lizenzgebühren, selbst-hostbar
- **Quellengebunden** – jede Checklistenposition trägt ihre Rechtsgrundlage; kein „KI behauptet etwas"
- **Datenschutz by design** – Stufe 0 verarbeitet keinerlei personenbezogene Daten (nur Fall-Pseudonyme im lokalen Browser-Speicher); keine Cloud-Abhängigkeit
- **Ehrlich statt Hype** – Leistungsgrenzen werden dokumentiert, nicht versprochen
- **Praxisnah** – ein konkreter Use Case (Verlängerung/Aufenthaltstitel) statt Universal-Lösung

---

## Die Herausforderung (Stand: Dezember 2026)

### Das Problem in Deutschland
- Rund **3,2 Mio. Schutzsuchende** leben in Deutschland; der Bestand – nicht der Zugang – bestimmt den Beratungsbedarf ([Destatis, Mai 2026](https://www.destatis.de/DE/Presse/Pressemitteilungen/2026/05/PD26_162_125.html))
- **168.543 Asylanträge 2025**, Erstanträge −50,7 % gegenüber 2024 – aber Verlängerungs-, Bleiberechts- und Familiennachzugsfälle bleiben konstant hoch ([BAMF, Januar 2026](https://www.bamf.de/SharedDocs/Meldungen/DE/2026/260112-asylzahlen-dezember-und-gesamtjahr-2025.html))
- **GEAS-Umstellung**: Das neue Gemeinsame Europäische Asylsystem (VO (EU) 2024/1347 u. a.) gilt seit dem **12.06.2026**; das deutsche Anpassungsgesetz wurde am 28.04.2026 verkündet. Beratungsstellen arbeiten sich parallel in neues Recht ein ([Bundesregierung](https://www.bundesregierung.de/breg-de/aktuelles/migration-geas-2382758), [Diakonie RWL Toolbox GEAS](https://www.diakonie-rwl.de/toolbox-geas))
- **AVB-Kürzungen**: Die Förderung der Asylverfahrensberatung wurde ab 2027 drastisch reduziert (BAGFW: bis zu −73 % bei Ratsuchendenkapazität, final 6,5 Mio. € Nachtrag) – jede eingesparte Beratungsstunde zählt ([BAGFW-Factsheet, Sept. 2026](https://www.bagfw.de/fileadmin/user_upload/Veroeffentlichungen/Publikationen/Factsheet/Factsheet_AVB_der_BAGFW_Sept_2026.pdf), [bundestag.de](https://www.bundestag.de/presse/hib/kurzmeldungen-1233424))
- **Terminausfälle wegen fehlender Dokumente** kosten Monate – genau hier setzt Stufe 0 an

### Korrekturen 2026 (Transparenz)
Frühere Versionen dieses Repos enthielten Aussagen, die wir korrigieren müssen:
- ~~„350.000+ Asylanträge 2024"~~ → 2025 waren es 168.543 ([BAMF](https://www.bamf.de/SharedDocs/Meldungen/DE/2026/260112-asylzahlen-dezember-und-gesamtjahr-2025.html))
- ~~„Whisper.js Browser-Integration funktionsfähig / PoC erfolgreich"~~ → Der Browser-PoC erreichte **nicht** Produktionsqualität (Genauigkeit, Latenz, Modellgröße). Spracherkennung ist auf **Stufe 2** verschoben und serverseitig geplant (faster-whisper). **Whisper unterstützt kein Tigrinya** – die frühere Sprachliste war insoweit falsch
- ~~„10 Sprachen"~~ → Stufe 0 ist deutschsprachig; Mehrsprachigkeit kommt schrittweise und nur für tatsächlich unterstützte Sprachen
- ~~„RAG Query < 3s auf CPU"~~ → auf handelsüblicher CPU ohne GPU sind realistische Antwortzeiten deutlich höher; wir dokumentieren Benchmarks, statt Ziele zu behaupten (siehe [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md))

---

## Die LegalAId-Lösung: Stufenmodell

### Stufe 0 – läuft jetzt (statisch, kein LLM)

Eine reine HTML/CSS/JS-Anwendung ohne Backend, ohne Tracking, ohne externe Skripte:

1. **Kuratierte Checklisten** je Aufenthaltstitel (Verlängerung § 25/§ 26, Niederlassungserlaubnis § 9, Bleiberecht § 25b u. a.) – mit **Rechtsgrundlage pro Position**, Häkchen, Fall-Pseudonym, Druck-/Übergabeansicht und lokalem Editor für Behörden-spezifische Arbeitskopien
2. **Fristenrechner § 81 Abs. 4 AufenthG** – berechnet Antragsfrist + Kulanz-Fenster (8 Wochen Praxispuffer), Hardship-Fall § 81 Abs. 4 S. 3 und Erwerbstätigkeit § 81 Abs. 5a, mit Ampel-Status
3. **Quellkorpus** – 33 geprüfte Quellen (amtliche Werke nach § 5 UrhG, EUR-Lex, BAMF, asyl.net u. a.) mit Prüfstatus, Kuratierungsschema (JSON Schema) und Vier-Augen-Prinzip

**Rechtsstand der Daten: 10.12.2026** – inkl. GEAS-Anpassungen, Auslaufen des Chancenaufenthaltsrechts (§ 104c zum 31.12.2025) und der Übergangsfrist für §§ 25a/b bis 30.06.2027.

### Stufen 1 und 2 (geplant)
- **Stufe 1**: FastAPI + SQLite/sqlite-vec RAG-Recherche auf dem eigenen Quellkorpus, gehostet beim späteren Trägerverein / #LeaveNoOneBehind
- **Stufe 2**: serverseitige Spracherkennung (faster-whisper, int8, DE/AR/TR), Human-in-the-Loop-Dashboard

Details, Aufwandsschätzung (ca. 400–600 Personenstunden bis Stufe 1) und Entscheidungen: [`docs/ROADMAP-2026.md`](docs/ROADMAP-2026.md)

---

## Positionierung (Dezember 2026)

| Anbieter | Was es tut | Unser Unterschied |
|----------|-----------|-------------------|
| [Yakady gGmbH](https://www.yakady.de/de) | Case Management + Fragebögen (u. a. Asylfolgeantrag-Assistent, DE/EN/Dari) | Closed Source trotz Gemeinnützigkeit; wir: offener Code, selbst-hostbar, keine Klientendaten |
| [GEAS-Tool](https://www.geas-tool.de/) / [geas-gesetz.de](https://www.frnrw.de/top/zwei-neue-arbeitshilfen-zur-geas-reform-online.html) | Kostenlose GEAS-Rechtsrecherche (satzgenau, asyl.net-Fundstellen) | Recherche only; wir: Workflow (Checklisten, Fristen, Terminvorbereitung) + Recherche-Quellen |
| [KI-MBE / Minor Kontor](https://minor-kontor.de/ki-mbe/) | KI-Werkzeuge für Migrationsberatung | Unser Fokus: Nachvollziehbarkeit (Quelle pro Aussage), Open Source |
| [Law & Orga](https://www.prototypefund.de/projects/law-orga) | Verwaltung für Refugee Law Clinics | Fallakten-Verwaltung; wir: inhaltliche Terminvorbereitung, komplementär nutzbar |

Alleinstehend ist die Kombination: **offen + quellengebunden + Fristenrechner für § 81 Abs. 4 + kostenlos trotz AVB-Kürzungen**. Rechtliche Einordnung: LegalAId ist ein Beratungs-Werkzeug (Vorbereitung, Information, Quellen), keine Rechtsberatung im RDG-Sinne.

---

## Projektentwicklung – ehrlicher Stand

**Erledigt (Konzeptphase 2025)**
- Marktanalyse und Use-Case-Fokus „Verlängerung Aufenthaltserlaubnis" – bleibt valide
- Whisper-PoC im Browser: **abgeschlossen und verworfen** (nicht produktionsreif; Ergebnis dokumentiert). Spracherkennung serverseitig auf Stufe 2 verschoben
- Kuratierung der Rechtsgrundlagen (§§ 9, 25, 25b, 26, 81 AufenthG, GEAS-Verordnung) gegen gesetze-im-internet.de verifiziert

**Erledigt (Dezember 2026)**
- **Stufe-0-Prototyp** gebaut und als Demo deploybar: Checklisten-Editor, Fristenrechner, Quellenkorpus, JSON-Schemas, Kuratierungsprozess, Daten-Export/Import

**Als Nächstes**
- Pilotmessung vorbereiten ([`docs/PILOT-MESSDESIGN.md`](docs/PILOT-MESSDESIGN.md)): Vorbereitungszeit pro Fall, Vollständigkeitsquote der Unterlagen, SUS
- Stufe 1 (RAG) nach Pilot-Validierung

---

## Lizenz & Open Source

- **Code**: MIT (siehe [LICENSE](LICENSE)). Für Stufe 1 wird ein Wechsel auf AGPL-3.0 geprüft (Copyleft gegen unbeaufsichtigte Kommerzialisierung); Entscheidung im Trägerverein
- **Daten/Checklisten**: Kuratierung nur aus amtlichen Werken (§ 5 UrhG gemeinfrei) oder mit ausdrücklicher Erlaubnis; urheberrechtlich geschützte Datenbanken (z. B. asyl.net) werden ausschließlich verlinkt, nicht kopiert
- **Repository**: https://github.com/open-legal-aid

---

## Weiterführende Ressourcen

- **Roadmap & Stufenmodell 2026**: [`docs/ROADMAP-2026.md`](docs/ROADMAP-2026.md)
- **Pilot-Messdesign**: [`docs/PILOT-MESSDESIGN.md`](docs/PILOT-MESSDESIGN.md)
- **Architektur**: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- **Community & Beiträge**: [`docs/COMMUNITY.md`](docs/COMMUNITY.md)
- *Geplant, noch nicht vorhanden:* DEVELOPMENT.md, DEPLOYMENT.md (folgen mit Stufe 1)

---

## Kontakt & Support

- **Lead**: Dave Tjiok
- **GitHub**: https://github.com/open-legal-aid

---

**LegalAId – offene Werkzeuge für die Migrationsrechtsberatung. Keine Rechtsberatung; alle Angaben ohne Gewähr, Rechtsstand jeweils vermerkt.**
