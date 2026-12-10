# Pilot-Messdesign Stufe 0 – LegalAId Checklisten- & Fristenwerkzeug

> **Version**: 1.0 (Dezember 2026) · **Gegenstand**: Stufe-0-Prototyp (statisch, kein LLM, keine personenbezogenen Daten) · **Bezug**: [ROADMAP-2026.md](ROADMAP-2026.md)

## 1. Ziel und Fragestellungen

Die Pilotmessung soll beantworten, ob das Stufe-0-Werkzeug in der Beratungspraxis einen **messbaren Mehrwert** gegenüber der bisherigen Vorgehensweise (Erfahrung, Papier-Checklisten, Nachschlagen in Gesetzen) liefert.

**Primäre Fragestellungen**

1. Sinkt die **Vorbereitungszeit pro Fall** (Terminvorbereitung beim Berater/der Beraterin) messbar?
2. Steigt die **Vollständigkeit der mitgebrachten Unterlagen** beim Behördentermin?
3. Fühlen sich Berater:innen **sicherer** (subjektive Sicherheit, gemessen vor/nach)?

**Sekundäre Fragestellungen**

- Reduzieren sich abgebrochene oder verschobene Behördentermine (Fälle, in denen Dokumente fehlten)?
- Ist der Fristenrechner für § 81 Abs. 4 AufenthG verständlich und korrekt benutzbar?
- Wie groß ist der Schulungsaufwand (Selbsterklärendheit)?

## 2. Design

**Studiendesign**: kontrollierter Vorher-Nachher-Vergleich (Inner-Subjekt) mit Kontrollphase.

| Phase | Dauer | Bedingung |
|---|---|---|
| Baseline (Kontrollphase) | 4 Wochen | übliche Vorbereitung ohne LegalAId |
| Interventionsphase | 6 Wochen | Vorbereitung mit LegalAId Stufe 0 |
| Nachmessung | – | Fragebogen + Interview (30 Min.) |

**Teilnehmende**: 2–3 Beratungsstellen (z. B. AVB-finanzierte Stellen, Refugee Law Clinic, Ehrenamtsinitiative), je 2–4 Berater:innen; Ziel ≥ 40 vorbereitete Fälle gesamt (mind. 15 je Bedingung und Stelle).

**Fallmaterial**: **10 fiktive Fallbeispiele** (keine echten Klientendaten) für Schulung und Vergleichsmessung: Verlängerung § 25, § 26 Abs. 1/3, Niederlassungserlaubnis § 9, § 26 Abs. 3, Bleiberecht § 25b (inkl. Fristfall), je nach Sprachniveau/Erwerbsstatus variiert. Reale Fälle werden zusätzlich regelmäßig erfasst (anonymisiert, nur Fall-Pseudonym).

**Rechtlicher Rahmen**: Stufe 0 verarbeitet keine personenbezogenen Daten; es werden nur Fall-Pseudonyme und Zeitstempel erfasst. Für die Befragung der Berater:innen gilt informierte Einwilligung. Die Pilotteilnahme von AVB-Stellen ist mit der förderrechtlichen Zwecksetzung (§ 12a AsylG, effizientere Verfahrensberatung) vereinbar; die Messdaten selbst werden pseudonymisiert und nur aggregiert veröffentlicht.

## 3. Kennzahlen (KPIs)

| Nr. | KPI | Messinstrument | Zielwert |
|---|---|---|---|
| K1 | Vorbereitungszeit pro Fall (Min.) | Selbst-Zeiterfassung vor/nach (Formular, 2 Felder) | **−30 %** gegenüber Baseline |
| K2 | Vollständigkeit der Unterlagen beim Termin | Checkliste als Vergleichsmaßstab: Anteil vollständiger Fälle | **+20 Prozentpunkte** |
| K3 | Abgebrochene/verschobene Termine wegen fehlender Dokumente | Fallprotokoll (Zählung) | Reduktion (berichtenswert, kleine Fallzahlen) |
| K4 | Subjektive Sicherheit der Berater:innen | 7-stufige Likert-Skalen, vor/nach | +1,0 Skalenpunkt im Mittel |
| K5 | System Usability Scale (SUS) | Standard-SUS nach der Interventionsphase | **≥ 70** |
| K6 | Fristenrechner-Korrektheit (Nutzung) | Aufgabe mit fiktivem Fall + protokollierte Antwort | ≥ 95 % korrekt angewendet |
| K7 | Technische Belastbarkeit | Fehlerprotokoll, Support-Anfragen | keine blockierenden Fehler |

**Auswertung**: deskriptiv + gepaarter t-Test bzw. Wilcoxon (je nach Normalverteilung) für K1/K2/K4; Effektgrößen (Cohen's d) berichten; kleine Fallzahlen ehrlich als Pilot- nicht als Beweis-Evidenz kennzeichnen.

## 4. Ablauf

1. **Rekrutierung** (Dez 2026–Jan 2027): Ansprache von 2–3 Stellen aus dem Netzwerk (#LeaveNoOneBehind, RLC-Umfeld)
2. **Kick-off & Schulung** (je 60 Min.): Vorstellung, Datenschutz-Selbstverpflichtung (keine echten Namen ins Tool), Übungsfall
3. **Baseline-Phase** (4 Wochen): übliche Arbeit + minimale Zeit-/Vollständigkeitsprotokolle
4. **Interventionsphase** (6 Wochen): LegalAId Stufe 0 (lokal oder Demo-Instanz), gleiche Protokolle + SUS am Ende
5. **Auswertung & Bericht** (2 Wochen): Ergebnis-Brief (max. 5 Seiten) an Partner + Go/No-Go-Empfehlung für Stufe 1

## 5. Grenzen des Designs

- **Keine Verblindung** möglich (Werkzeug ist sichtbar) → Verzerrung durch Erwartungseffekte; abgesichert durch harte Kennzahlen (K1, K2) neben Selbsteinschätzung
- **Kleine Fallzahlen** → Pilotcharakter; Ziel ist Plausibilität + Richtung, nicht statistische Signanz für alle KPIs
- **Selektion**: teilnehmende Stellen sind wohlgesonnen (Early Adopter) → bei Veröffentlichung ausweisen
- **K3** (Terminverschiebungen) braucht längere Beobachtung; wird explorativ mitgeführt
- Stufe 0 misst **keinen** KI-Nutzen – das ist beabsichtigt: erst der Nutzen der einfachen Werkzeuge muss belegt sein, bevor Stufe 1 (RAG) investiert wird

## 6. Verantwortlichkeiten

| Aufgabe | Verantwortlich |
|---|---|
| Messdesign, Instrumente, Auswertung | Projektteam LegalAId |
| Rekrutierung, Kick-off | Projektteam + Netzwerk #LNOB |
| Durchführung/Protokolle | teilnehmende Beratungsstellen |
| Datenschutz-Prüfung der Befragung | Projektteam (externe Prüfung bei Bedarf) |

---

*Dieses Dokument beschreibt den Plan; die Durchführung setzt die personellen Ressourcen nach [ROADMAP-2026.md](ROADMAP-2026.md), Abschnitt 4, voraus.*
