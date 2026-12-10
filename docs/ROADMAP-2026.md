# ROADMAP 2026 – Neuausrichtung von LegalAId

> **Dokumentstatus**: beschlossen (Dezember 2026) · **Verantwortlich**: Projektteam LegalAId / open-legal-aid

## 1. Warum eine Neuausrichtung?

Die Konzeptphase 2025 sah vor: Vue-PWA mit Browser-Whisper, Qwen 2.5 7B per ONNX auf CPU, Postgres, Hosting auf Railway/Render, MVP in 6 Monaten. Eine kritische Prüfung 2026 ergab:

1. **Physik statt Marketing**: Ein 7B-LLM auf reiner CPU antwortet nicht in unter 3 Sekunden, sondern in dünn gesäten Sekunden bis Minuten. Das Ziel „< 3 s RAG Query auf CPU" war nicht haltbar.
2. **Widerspruch Offline-Claim**: „100 % offline" und „im Browser" zusammen mit großen Modellen und Spracherkennung war auf Praxis-Hardware (alte NGO-Rechner, ggf. BYOD) nicht einlösbar.
3. **Whisper im Browser**: Der PoC erreichte keine Produktionsqualität (Genauigkeit, Latenz, Modellgröße im RAM). Zudem unterstützt Whisper kein Tigrinya – die frühere Sprachliste war falsch.
4. **Hosting**: Kostenlos-Tier-Cloud-Hosting (Railway/Render) ist für DSGVO-Verarbeitung sensibler Daten ungeeignet und langfristig nicht planbar.
5. **Markt 2026**: Der Bedarf verlagert sich vom Asylantrag (168.543 Anträge 2025, −50,7 % Erstanträge; [BAMF](https://www.bamf.de/SharedDocs/Meldungen/DE/2026/260112-asylzahlen-dezember-und-gesamtjahr-2025.html)) zum Bestand von ca. 3,2 Mio. Schutzsuchenden ([Destatis](https://www.destatis.de/DE/Presse/Pressemitteilungen/2026/05/PD26_162_125.html)): Verlängerungen, Niederlassungserlaubnis, Bleiberecht. Gleichzeitig gilt seit dem 12.06.2026 das GEAS-System (VO (EU) 2024/1347 u. a.; [Bundesregierung](https://www.bundesregierung.de/breg-de/aktuelles/migration-geas-2382758)) und die AVB-Förderung wird ab 2027 drastisch gekürzt ([BAGFW](https://www.bagfw.de/fileadmin/user_upload/Veroeffentlichungen/Publikationen/Factsheet/Factsheet_AVB_der_BAGFW_Sept_2026.pdf)) – Beratungsstellen brauchen dann effiziente, kostenlose Werkzeuge.

**Konsequenz**: weg vom „KI-gestützten Rechtsberatungs-Universum", hin zu einem **Stufenmodell mit beweisbarem Nutzen pro Stufe**.

## 2. Das Stufenmodell

### Stufe 0 – Terminvorbereitungs-Werkzeug (fertig, Dezember 2026)

**Prinzip: kein Backend, kein LLM, keine personenbezogenen Daten.**

| Modul | Inhalt | Status |
|---|---|---|
| Checklisten-Editor | 6 Profile / 63 Positionen: Verlängerung §§ 25, 26 Abs. 1, 26 Abs. 3 (Blaue Karte), Niederlassungserlaubnis § 9 Abs. 2 und § 26 Abs. 3, Bleiberecht § 25b (Übergangsfrist bis 30.06.2027); je Position Rechtsgrundlage, Häkchen, Fall-Pseudonym, Druck-/Übergabeansicht, lokaler Editor für Arbeitskopien | ✅ gebaut |
| Fristenrechner | § 81 Abs. 4 AufenthG: Antragsfrist nach Ablauf (3 Monate, mit 8-Wochen-Praxispuffer als Ampel), Härtefall § 81 Abs. 4 S. 3 (unverschuldete Fristversäumung), Fortgeltung der Erwerbstätigkeit § 81 Abs. 5a | ✅ gebaut |
| Quellenkorpus | 33 geprüfte Quellen: amtliche Werke (§ 5 UrhG gemeinfrei – gesetze-im-internet.de, EUR-Lex), BAMF, BAGFW, asyl.net (nur verlinkt, nicht kopiert); JSON-Schema, Prüfstatus, Kuratierungsprozess mit Vier-Augen-Prinzip | ✅ gebaut |

Rechtsstand der Daten: **10.12.2026** (GEAS-angepasst; § 104c Chancenaufenthalt zum 31.12.2025 ausgelaufen; §§ 25a/b Übergangsfrist bis 30.06.2027).

**Technik**: reine statische Dateien (HTML/CSS/Vanilla-JS), System-Schriften, keine externen Requests, keine Cookies, kein Tracking. Session-Daten (Häkchen, Fall-Pseudonym) nur im lokalen Browser-Speicher. Läuft damit auch offline/nach Download und auf jedem Billig-Hosting.

**Validierung**: Pilotmessung nach [`PILOT-MESSDESIGN.md`](PILOT-MESSDESIGN.md).

### Stufe 1 – RAG-Recherche auf eigenem Korpus (nach Pilot)

- FastAPI + **SQLite mit sqlite-vec** (eine Datei, Backup trivial – kein Postgres-Betrieb für einen kuratierten Korpus nötig)
- Hybrid-Suche (Vektor + BM25) auf dem kuratierten Quellkorpus; Antwortgenerierung mit Belegzitat je Absatz
- LLM-Ausführung: kleinere quantisierte Modelle (GGUF/llama.cpp) oder API des Trägervereins – **Auswahl erst nach publiziertem Benchmark**, keine Zielvorgabe „< 3 s"
- Vier-Augen-Kuratierung bleibt der Flaschenhals und damit bewusst klein und kontrolliert

### Stufe 2 – Spracherkennung (optional, nach Stufe 1)

- **Serverseitig** (faster-whisper, int8, GPU beim Trägerverein), Sprachen DE/AR/TR – **nicht** im Browser
- Human-in-the-Loop-Dashboard: Transkript prüfen, bevor irgendetwas gespeichert wird
- Kein Tigrinya (von Whisper nicht unterstützt); falls Bedarf, separate Evaluierung anderer ASR-Systeme

## 3. Dokumentierte Entscheidungen

### Entscheidung A – Betrieb durch den Trägerverein (Dezember 2026)

Der Produktivbetrieb ab Stufe 1 erfolgt beim **späteren Trägerverein / #LeaveNoOneBehind** auf gemieteter europäischer Infrastruktur – nicht auf PaaS-Kostenlos-Tiers (Railway/Render) und nicht auf Einzel-NGO-Servern.

**Gründe**: zentrale AVV/TOMs und ggf. DSFA beim Verein; ein Aufsetzpunkt für Sicherheitsupdates; keine Drittland-Risiken; SKalierung über eine Organisation; NGOs ohne IT-Personal können mitnutzen. Selbst-Hosting (Docker) bleibt für alle möglich, die es wollen.

### Entscheidung B – eigener, unabhängiger Vollkorpus (Dezember 2026)

Wir bauen einen **eigenen Quellkorpus auf Basis amtlicher Werke** (§ 5 UrhG: Gesetze, Verordnungen, Bundestags-Drucksachen gemeinfrei im Volltext-Verweis) und **verlinken** urheberrechtlich geschützte Datenbanken (z. B. asyl.net-Entscheidungsdatenbank), statt sie zu kopieren oder eine Kooperation vorauszusetzen.

**Gründe**: Kooperationsbereitschaft und Förderbindung anderer Organisationen sind unsicher; amtliche Werke sind gemeinfrei und verlässlich; die Unabhängigkeit des Projekts bleibt gewahrt; Kuratierungsqualität (Vier-Augen-Prinzip, Prüfstatus, quartalsweiser Prüfzyklus) ist kontrollierbar. Falls Kooperationen entstehen, ergänzen sie den Korpus, ersetzen ihn aber nicht.

## 4. Aufwandsschätzung bis Stufe 1

| Baustein | Schätzung (Personenstunden) |
|---|---|
| Stufe 0 (fertig): Daten, Schemas, App, QA | ~120 (investiert) |
| Pilot: Messdesign, Durchführung, Auswertung | 60–100 |
| Kuratierung Korpus-Ausbau (GEAS-Folgeänderungen, weitere Profile) | 80–120 |
| Stufe 1: FastAPI + SQLite/sqlite-vec + Hybrid-Suche + Beleg-Zitation | 150–250 |
| Hosting/Operations beim Verein (AVV, TOMs, Deployment) | 40–80 |
| Barrierefreiheit, Tests, Dokumentation | 40–80 |
| **Summe bis Stufe 1 produktiv** | **ca. 400–600** |

Vergleich: Der alte 6-Monats-MVP-Plan (Browser-Whisper, Vue-PWA, Postgres) war bei Weitem nicht kalkulierbar in diesem Umfang – die Stage-0-Strategie kauft mit wenig Aufwand Validierungsdaten und Nutzervertrauen ein.

## 5. Was bewusst gestrichen wurde

| Alt (2025) | Neu (2026) | Grund |
|---|---|---|
| Whisper.js im Browser, „10 Sprachen inkl. Tigrinya" | serverseitiges faster-whisper (Stufe 2), DE/AR/TR | PoC nicht produktionsreif; Tigrinya von Whisper nicht unterstützt |
| „RAG Query < 3 s auf CPU" | Benchmarks veröffentlichen, realistische Bereichsangaben | Physik |
| Qwen 2.5 7B via ONNX, CPU | kleinere quantisierte Modelle / API, Auswahl nach Benchmark | CPU-Latenz real |
| Postgres + pgvector ab Tag 1 | SQLite + sqlite-vec (Stufe 1), pgvector optional später | Betragsaufwand für kuratierten Korpus unverhältnismäßig |
| Railway/Render-Kostenlos-Hosting | Trägerverein-Hosting (Entscheidung A) | DSGVO, Nachhaltigkeit |
| „800+ NGOs, hunderttausende Geflüchtete" als Zielmarkt | Fokus: Bestandsfälle, Verlängerung/NE/Bleiberecht, AVB-finanzierte Stellen | Marktlage 2026 |
| PWA + IndexedDB-Session-Cloud-Architektur | statische App, lokale Session-Daten | Einfachheit, Datenschutz |

## 6. Nächste Schritte (Q1 2027)

1. Pilotmessung Stufe 0 nach [`PILOT-MESSDESIGN.md`](PILOT-MESSDESIGN.md) mit 2–3 Beratungsstellen
2. Auswertung → Entscheidung Stufe 1 (Go/No-Go anhand der KPI-Ziele)
3. Trägerverein-Gründung bzw. Hosting-Vereinbarung mit #LeaveNoOneBehind konkretisieren
4. Lizenz-Entscheidung für Stufe 1 (MIT beibehalten vs. AGPL-3.0)
5. Repo-Aufräumarbeiten: Code der Stufe 0 aus dem Demo-Projekt in ein eigenständiges Repository überführen

---

*Verweise: [BAMF Asylzahlen 2025](https://www.bamf.de/SharedDocs/Meldungen/DE/2026/260112-asylzahlen-dezember-und-gesamtjahr-2025.html) · [Destatis Schutzsuchende](https://www.destatis.de/DE/Presse/Pressemitteilungen/2026/05/PD26_162_125.html) · [Bundesregierung zum GEAS](https://www.bundesregierung.de/breg-de/aktuelles/migration-geas-2382758) · [Diakonie RWL Toolbox GEAS](https://www.diakonie-rwl.de/toolbox-geas) · [BAGFW-Factsheet AVB](https://www.bagfw.de/fileadmin/user_upload/Veroeffentlichungen/Publikationen/Factsheet/Factsheet_AVB_der_BAGFW_Sept_2026.pdf)*
