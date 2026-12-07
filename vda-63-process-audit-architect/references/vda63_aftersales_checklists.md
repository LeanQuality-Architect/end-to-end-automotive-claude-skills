# VDA 6.3 AFTERSALES-CHECKLISTEN & VORLAGEN
**Gehört zu:** `vda-63-process-audit-architect` (Baustein 6)  
**Standard:** VDA 6.3 Prozessaudit, 4. Auflage 2023  
**Stand:** 2026-12-03

**Hinweise zur Nutzung:**
* Die Prüffokus-Leitfragen (Kennung `PF-...`) sind **eigene, aftersales-spezifische Ergänzungen**. Sie ersetzen **nicht** den Fragenkatalog des VDA-Originalbandes. Wortlaut, Nummerierung und `[*]`-Markierung werden ausschließlich dem lizenzierten Originalband entnommen.
* Alle Vorlagen sind anonymisiert: Personenfelder als `[Rolle / Kürzel]`, FIN nur als Hash, Lieferanten als „Lieferant X“, Standorte als „Standort A“.
* Es gelten die Status-Tags `[FAKT]`, `[AUDIT-BEFUND]`, `[CAD-VORBEHALT]`, `[OFFENER PRÜFPUNKT]` (Suite-Erbe: `[HYPOTHESE]`). Keine Schätz- oder Fantasiezahlen.

---

## 1. NORM-ABGLEICH-REGISTER (ZENTRALE OFFENE PUNKTE)

Vor dem ersten produktiven Audit sind alle Punkte gegen das Originalband (4. Auflage 2023) abzugleichen und der Status zu setzen. Änderungen werden **nur hier** und im Parameter-Verweis der `SKILL.md` nachgeführt.

| ID | Parameter | Stand im Skill | Status |
| :--- | :--- | :--- | :--- |
| NP-01 | Wortlaut der Punktestufen 10/8/6/4/0/n.b. | Sinngemäße Definition (SKILL.md §5.A) | `[OFFENER PRÜFPUNKT]` |
| NP-02 | Einstufungsschwellen A/B/C | A ≥ 90 %, B 80 bis < 90 %, C < 80 % | `[OFFENER PRÜFPUNKT]` |
| NP-03 | Aggregation: Unterstruktur P6, Gesamt-EG, Gewichtung | Ungewichteter Mittelwert (SKILL.md §5.B) | `[OFFENER PRÜFPUNKT]` |
| NP-04 | Behandlung P1 (Ergebnisausweis, Einstufungslogik) | Separate Potenzial-Einstufung, nicht im Gesamt-EG | `[OFFENER PRÜFPUNKT]` |
| NP-05 | Abstufungsregeln: Schwellen 80 %/70 %, Wirkung von `[*]` mit 4 bzw. 0 Punkten | Projektvorgabe D1 bis D4 (SKILL.md §5.D) | Projektvorgabe, `[OFFENER PRÜFPUNKT]` bis Abgleich |
| NP-06 | Struktur und Nummerierung der Unterelemente von P6 und P7 | Cluster-Kennungen AS/OES/RMF/FE/LS sind eigene Ordnung | `[OFFENER PRÜFPUNKT]` |
| NP-07 | Ausgabestand, Kapitelverweise, Begriffe der 4. Auflage 2023 | Nicht belegt | `[OFFENER PRÜFPUNKT]` |
| NP-08 | Vorgaben zu Stichprobenumfang, Auditdauer, Auditorenqualifikation | Nicht belegt | `[OFFENER PRÜFPUNKT]` |
| NP-09 | Kundenspezifische Anforderungen (CSR) und QSV-Bezug | Nicht belegt | `[OFFENER PRÜFPUNKT: QSV]` |
| NP-10 | Vertrags-, Haftungs- und Fristenfragen | Keine Aussage | `[OFFENER PRÜFPUNKT: Legal]` |

---

## 2. AUDITPLAN-VORLAGE

| Feld | Eintrag |
| :--- | :--- |
| Audit-ID | `[Audit-ID]` |
| Modus | ☐ 1 Potenzialanalyse (P1) ☐ 2 Aftersales/Service (P7) ☐ 3 Anlassbezogen (P6 + P7) ☐ 4 Vollständig (P2 bis P7) |
| Fokusfelder | ☐ A Aftersales-Service ☐ B OES ☐ C Remanufacturing ☐ D Feld-Eskalation ☐ E Lieferanten-Absicherung |
| Organisation / Standort | `[Standort A]` (anonymisiert) |
| Produktfamilie / Baureihe | `[Kürzel]` |
| Prozesselemente im Scope | `[P1 / P2 ... P7]`, Erweiterungen mit Begründung |
| Auslöser (nur Modus 3) | Referenz: `[Befund-/Fall-ID aus B5]` / `[Feldmeldung-ID]` / `[Regress-Muster-ID]` |
| Auditteam (Rollen) | `[Auditor 1]`, `[Fachexperte]`, `[Beobachter]` |
| Auditierte (Rollen) | `[Prozesseigner P7]`, `[Leitung Remanufacturing]` ... |
| Zeitraum Stichprobe | `[von bis]`, nur Ist-Daten |
| Stichprobenplan | Je Frage: Grundgesamtheit, `n`, Auswahlkriterium, Begründung |
| Fragenkatalog | Originalband 4. Auflage 2023 liegt vor ☐ ja ☐ nein, Ausgabestand `[OFFENER PRÜFPUNKT]` |
| Bezugsdokumente | `[Dokument-ID]` je Prozess |
| Privacy-Gate | ☐ Alle Eingaben anonymisiert, ☐ FIN nur als Hash |
| Freigabe Auditplan | `[Rolle / Kürzel]`, Datum |

---

## 3. TURTLE-PROFIL: VORLAGE & AFTERSALES-PROZESSLISTE

### A. Vorlage (je Prozess)

| Feld | Eintrag |
| :--- | :--- |
| Prozess / Prozesseigner | `[Prozessname]` / `[Rolle]` |
| Input (woher, was) | |
| Output (wohin, was) | |
| Mit was (Ressourcen, IT, Prüfmittel + MSA-Status) | |
| Mit wem (Rollen, Qualifikation, `Training-Order-ID`) | |
| Wie (Verfahren, Standards, Prüfpläne, Freigaben, Riegel) | |
| Kennzahlen (Definition, Quelle, Zeitraum, `n`) | |
| Schnittstelle Suite | ☐ B1 ☐ B2 ☐ B3 ☐ B4 ☐ B5 |

### B. Prozessliste Aftersales (Turtle-Kandidaten je Fokusfeld)

| Fokusfeld | Prozesse (Beispiele für den Auditplan) |
| :--- | :--- |
| **A Aftersales-Service** | Reparaturverfahren-Freigabe, Technische Dokumentation und Leitfäden, Servicenetz-Schulung und Zertifizierung, Hotline und Diagnoseunterstützung, Kulanz- und Garantieabwicklung |
| **B OES** | Teilebedarfsplanung bis EOP + 10 Jahre, Ersatzteil-Freigabe und ET-Bauzustandspflege, Lagerhaltung und Versorgungsgrad, Verpackung und Transport, Obsoleszenz- und Letztbedarfs-Management |
| **C Remanufacturing** | Kernrücknahme (Altteil-Rückführung), Eingangsprüfung und Sortierung, Demontage und Reinigung, Aufarbeitung und Teileersatz, Endprüfung und Freigabe, Kennzeichnung und Rückverfolgbarkeit, Gewährleistungsabwicklung |
| **D Feld-Eskalation** | Feldbeobachtung und Datenerfassung, Reklamationsannahme, Cluster-Erkennung und Trigger-Logik, Eskalationsstufen und Entscheidungsgremium, Sperr- und Rückruf-Vorbereitung `[OFFENER PRÜFPUNKT: Legal]`, Rückmeldung an Entwicklung und Werk |
| **E Lieferanten-Absicherung** | Lieferantenfreigabe für Ersatzteile, Lieferanten-SLA und Parallel-Track-Klauseln, Änderungsmanagement (AEKO) beim Lieferanten, Altteil-Rücklauf und Lieferanten-Gegenanalyse, Chargenrückverfolgbarkeit |

---

## 4. PRÜFFOKUS-CHECKLISTEN (EIGENE ERGÄNZUNG ZUM ORIGINALKATALOG)

Verwendung: Modus 1 nutzt 4.1, Modus 2 nutzt 4.5 bis 4.9 (nach Fokusfeld), Modus 3 nutzt 4.4 und 4.5 bis 4.9 plus 4.3 bei Lieferantenverdacht, Modus 4 nutzt 4.2 bis 4.9. Die Spalte „Soll-Riegel“ benennt den harten technischen Riegel, den der Auditor als Idealzustand sucht. Ein Riegel ersetzt nicht den Nachweis im Ist-Zustand.

### 4.1 Potenzial (P1), Aftersales-Lesart

| ID | Prüffokus-Leitfrage | Erwarteter Nachweis | Soll-Riegel |
| :--- | :--- | :--- | :--- |
| PF-P1-01 | Ist die Ersatzteil-Verpflichtung bis EOP + 10 Jahre organisatorisch, personell und technisch hinterlegt? | Kapazitäts- und Kompetenzplan, Vertragsbezug `[OFFENER PRÜFPUNKT: Legal]` | Versorgungs-Trigger im ERP |
| PF-P1-02 | Ist Rückverfolgbarkeit bis Charge und Altteil technisch möglich? | Systemnachweis, Stichprobe `n` | Scan-Zwang in Wareneingang und Rücklauf |
| PF-P1-03 | Sind Prüfmittel und Messsysteme für Aftersales-Prüfungen geeignet (MSA)? | MSA-Nachweise je Prüfmittel | Prüfmittel-Sperre bei Ablauf |
| PF-P1-04 | Existiert ein belegtes Verfahren zur Eskalation von Feldsignalen? | Eskalationsprozess, Auswertungen | Automatischer Cluster-Trigger |
| PF-P1-05 | Bestehen Referenzen oder Pilotnachweise für vergleichbare Aufgaben (Remanufacturing, OES)? | Belegte Projektdaten | – |
| PF-P1-06 | Sind Datenschutz, Vertraulichkeit und Anonymisierung im Datenaustausch geregelt? | Verfahren, Zugriffsnachweis | Rollenbasierter Zugriff |

### 4.2 P2 bis P4, Aftersales-Lesart (nur Modus 4)

| ID | Prüffokus-Leitfrage | Erwarteter Nachweis | Soll-Riegel |
| :--- | :--- | :--- | :--- |
| PF-P2-01 | Sind Aftersales-Anforderungen (Reparierbarkeit, Ersatzteil- und Reman-Konzept) im Projektplan verankert und an Gates gekoppelt? | Projektplan, Gate-Kriterien (B2) | Gate-Blocker bei fehlendem Service-Nachweis |
| PF-P3-01 | Sind Reparaturkonzepte und Werkstattzugänglichkeit vor Serienfreigabe belegt? | Reparaturverfahren-Freigabe `[FAKT]`/`[CAD-VORBEHALT]` | Freigabe-Sperre ohne Pilotnachweis (B4) |
| PF-P3-02 | Fließen Feld- und Regress-Erkenntnisse in FMEA und Lastenheft zurück? | FMEA-Änderungshistorie (S/O/D) | Pflicht-Rückkopplung im Änderungsprozess |
| PF-P4-01 | Sind Änderungen (AEKO) mit Aftersales-Auswirkung (Teilenummer, ET-Bauzustand, Verfahren) systemisch gekoppelt? | Änderungsprotokoll, ET-Pflege | AEKO-Gate bis Aftersales-Freigabe |
| PF-P4-02 | Werden Werkstattwerkzeuge und Diagnoseinhalte vor SOP bereitgestellt? | Readiness-Status (B4) | Rollout-Gate |

### 4.3 P5 Lieferantenmanagement, Aftersales-Lesart (Modus 3 bei Verdacht, Modus 4)

| ID | Prüffokus-Leitfrage | Erwarteter Nachweis | Soll-Riegel |
| :--- | :--- | :--- | :--- |
| PF-P5-01 | Gelten Ersatzteil-Lieferverpflichtung und Parallel-Track-Absicherung vertraglich und systemisch? | SLA-/QSV-Dokument `[OFFENER PRÜFPUNKT: Legal]` | Vertrags-/Freigabe-Sperre im Einkauf |
| PF-P5-02 | Ist Chargenrückverfolgung beim Lieferanten bis Teil/Charge belegt? | Rückverfolgungsstichprobe `n` | Scan-Zwang, Chargen-Sperre |
| PF-P5-03 | Werden Lieferantenänderungen (Werkzeug, Material, Standort) vor Auslieferung freigegeben? | Änderungsmeldungen, Freigabeprotokoll | Liefersperre ohne Freigabe |
| PF-P5-04 | Wird Lieferanten-Gegenanalyse mit gleichem Prüfplan, gleichen Prüfmitteln und Einsatzbedingungen geführt? | Vergleichsprotokoll | Widerspruchs-Gate (B5) |
| PF-P5-05 | Fließen Regress-Muster in Lieferantenbewertung und SLA-Schärfung zurück? | Auswertung je Lieferant, Rückkopplung B2 | Automatische Bewertungsabwertung |

### 4.4 P6 Prozessanalyse/Produktion (Modus 3 und 4)

Gilt für den Prozess, in dem der Befund entstand bzw. nicht erkannt wurde (Modus 3), und für Aufarbeitung/Fertigung (Modus 4).

| ID | Prüffokus-Leitfrage | Erwarteter Nachweis | Soll-Riegel |
| :--- | :--- | :--- | :--- |
| PF-P6-01 | Sind prozessrelevante Parameter definiert, überwacht und gegen Spezifikation gesperrt? | Parameterlisten, Prozessdaten, Stichprobe `n` | Maschinensperre bei Parameterverletzung |
| PF-P6-02 | Ist die Fehlerabsicherung (Poka-Yoke) im Prozess technisch umgesetzt oder nur dokumentiert? | Beobachtung am Prozess, Sperrprotokoll | Zwangssperre statt Anweisung |
| PF-P6-03 | Sind Prüfpläne, Prüfmittel und MSA für die kritische Eigenschaft geeignet? | Prüfplan, MSA-Nachweis | Prüfmittel-Gate |
| PF-P6-04 | Wurde der Fehler am vorgesehenen Prüfpunkt prinzipiell erkennbar gestaltet (Prüfumfang, Prüfhäufigkeit, Erkennungsgrad)? | FMEA-Detektion (D), Prüfhistorie | Automatische Prüfung mit Folgeschritt-Sperre |
| PF-P6-05 | Ist die Ausflusssicherung (Endkontrolle, Freigabe, Versand) technisch an den Prüfstatus gekoppelt? | Freigabeprotokoll, ERP-Kopplung | Versandsperre ohne Prüfstatus |
| PF-P6-06 | Sind Änderungen am Prozess (Werkzeug, Material, Parameter) mit Aftersales-Wirkung erfasst? | Änderungsprotokoll | Änderungs-Gate |
| PF-P6-07 | Wird Rückverfolgbarkeit je Teil/Charge im Prozess lückenlos geführt? | Rückverfolgungsstichprobe `n` | Scan-Zwang je Prozessschritt |
| PF-P6-08 | Sind Reaktionspläne bei Abweichung definiert, ausgelöst und wirksam? | Reaktionsprotokolle | Automatische Sperre und Eskalation |

### 4.5 P7 Cluster AS: Aftersales-Service-Organisation

| ID | Prüffokus-Leitfrage | Erwarteter Nachweis | Soll-Riegel |
| :--- | :--- | :--- | :--- |
| PF-AS-01 | Sind freigegebene Reparaturverfahren versioniert, dem Netz zugänglich und an ET-Bauzustände gekoppelt? | Verfahrensstand, Versionshistorie | Verfahrensfreigabe-Sperre im Diagnosesystem |
| PF-AS-02 | Wird ein Reparaturverfahren nach Feldausfall automatisch auf `[HYPOTHESE – FELDAUSFALL PRÜFUNG LÄUFT]` zurückgesetzt? | Statushistorie (B3/B5-Rückmeldung) | Status-Reset im System |
| PF-AS-03 | Sind Werkstatt-Qualifikationen an `Training-Order-ID` gekoppelt und gesperrt, wenn nicht erfüllt? | Zertifizierungsdaten, IT-Kopplung | Auftragssperre ohne Zertifikat |
| PF-AS-04 | Basieren Arbeitswerte auf realen Pilotdaten statt auf Schätzung? | AW-Herkunft (B4, `[FAKT]`) | AW-Freigabe nur mit Pilotnachweis |
| PF-AS-05 | Ist die Diagnosesequenz pro Fehlerbild im System dokumentiert und mit dem Garantieantrag gekoppelt? | Prüfschritt-Log | Diagnose-Nachweis-Gate |
| PF-AS-06 | Sind Kulanz-/Garantieentscheidungen an definierte Kriterien und Belege gebunden? | Entscheidungsprotokolle, Stichprobe `n` | Pflichtfeld-Gate |
| PF-AS-07 | Wird Kundenzufriedenheit datenbasiert erfasst und mit Eskalationslogik verknüpft? | Kennzahlen, Zeitreihen | Automatischer Trigger bei Auffälligkeit |
| PF-AS-08 | Sind Datenschutz und Anonymisierung in Hotline-, Diagnose- und Garantiedaten technisch durchgesetzt? | Zugriffskonzept, Stichprobe | Rollenbasierte Maskierung |

### 4.6 P7 Cluster OES: Ersatzteil-Versorgung

| ID | Prüffokus-Leitfrage | Erwarteter Nachweis | Soll-Riegel |
| :--- | :--- | :--- | :--- |
| PF-OES-01 | Ist die Bedarfsplanung bis EOP + 10 Jahre datengetrieben, mit Ist-Verbrauch und Änderungsstand? | Planungsdaten, Abweichungsanalyse | Automatischer Nachbestell-Trigger |
| PF-OES-02 | Sind ET-Bauzustände und Teilenummern-Ablösungen konsistent geführt (alt/neu, Austauschbarkeit)? | ET-Stammdaten, Stichprobe `n` | Ablöse-Gate im Teilestamm |
| PF-OES-03 | Wird Austauschbarkeit und Gleichwertigkeit gegenüber dem Erstausrüstungsteil nachweisbar abgesichert? | Freigabeprotokoll `[OFFENER PRÜFPUNKT: Freigabebasis]` | Freigabesperre |
| PF-OES-04 | Sind Verpackung, Transport und Lagerung gegen Beschädigung abgesichert (Eingangsdokumentation, Siegel)? | Eingangsprotokolle, Schadensquote als Ist-Wert | Wareneingangs-Scan |
| PF-OES-05 | Gibt es eine gesicherte Behandlung von Sperr-, Rückhalte- und Rückrufteilen im Lager? | Sperrlager-Protokoll | Chargensperre im ERP |
| PF-OES-06 | Ist der Versorgungsgrad als Ist-Kennzahl definiert und wird bei Unterschreitung eskaliert? | Kennzahlenhistorie (Ist), Schwelle `[OFFENER PRÜFPUNKT]` | Eskalations-Trigger |
| PF-OES-07 | Werden Obsoleszenz und Letztbedarf mit Lieferantenabsicherung geführt? | Letztbedarfsplan, SLA-Bezug | Vertragsgebundener Meldezwang |

### 4.7 P7 Cluster RMF: Remanufacturing

| ID | Prüffokus-Leitfrage | Erwarteter Nachweis | Soll-Riegel |
| :--- | :--- | :--- | :--- |
| PF-RMF-01 | Ist die Kernrücknahme (Altteil-Rückführung) mit ID-Scan und Vergütungs-/Gutschrift-Kopplung abgesichert? | Rücklaufdaten, Stichprobe `n` | Vergütungssperre ohne Scan |
| PF-RMF-02 | Wird die Kernqualifikation (aufarbeitbar ja/nein) nach definierten, messbaren Kriterien entschieden? | Eingangsprüfprotokoll, Prüfmittel-MSA | Prüfstatus-Sperre |
| PF-RMF-03 | Sind Demontage, Reinigung und Aufarbeitung mit definierten Parametern und Prozesssperren abgesichert? | Prozessdaten, Beobachtung | Maschinensperre bei Parameterverletzung |
| PF-RMF-04 | Ist der Ersatz verschleißkritischer Teile verbindlich und systemgesteuert geregelt? | Stückliste Reman, Pflichtteileliste | Fertigungsauftrag nur mit Pflichtteilen |
| PF-RMF-05 | Wird die Endprüfung dem Neuteil-Standard gleichwertig bzw. nach definierter Basis geführt? | Prüfplan, Freigabebasis `[OFFENER PRÜFPUNKT: Freigabe-/Vertragsbasis]` | Freigabe-Gate |
| PF-RMF-06 | Ist Kennzeichnung und Rückverfolgbarkeit (Reman-Status, Charge, Kernherkunft) eindeutig? | Kennzeichnungsstichprobe `n` | Etikettier-Zwang, Scan-Zwang |
| PF-RMF-07 | Werden Feld-/Gewährleistungsfälle aus Reman-Teilen auf Reman-Prozess zurückgeführt? | Fallauswertung (B5-Rückmeldung) | Automatische Rückmeldung an Prozess |
| PF-RMF-08 | Ist die Trennung von Neuteil, Reman-Teil und Altteil im Lager gegen Verwechslung abgesichert? | Lagerbeobachtung | Lagerplatz-/Scan-Sperre |

### 4.8 P7 Cluster FE: Feld-Eskalation

| ID | Prüffokus-Leitfrage | Erwarteter Nachweis | Soll-Riegel |
| :--- | :--- | :--- | :--- |
| PF-FE-01 | Werden Feldsignale (Hotline, Garantie, Telematik, Rücklauf) systematisch zusammengeführt? | Datenfluss, Stichprobe `n` | Automatische Datenzusammenführung |
| PF-FE-02 | Existiert eine belegte Cluster-Erkennungslogik mit Schwellen aus Ist-Daten? | Auswertung, Schwellendefinition `[OFFENER PRÜFPUNKT]` | Automatischer Cluster-Trigger |
| PF-FE-03 | Sind Eskalationsstufen mit Entscheidungsrechten, Sperr- und Containment-Optionen definiert? | Eskalationsprozess (B3-Stufenmodell) | Stufen-Gate mit Pflichtentscheidung |
| PF-FE-04 | Ist die Zeitspanne von erstem Signal bis Eskalation als Ist-Wert erfasst? | Zeitstempel-Auswertung | Automatische Zeitmessung |
| PF-FE-05 | Ist die Übergabe an Analyse (B5-Schadteil, B1-Ursachenanalyse) formal, vollständig und anonymisiert? | Übergabepakete, Stichprobe | Pflichtfeld-Gate, Handover-Gate |
| PF-FE-06 | Wird die Wirksamkeit von Sofortmaßnahmen (Sperrlager, Teilesperre) belegt? | Wirksamkeitsdaten | Wirksamkeits-Gate |
| PF-FE-07 | Werden Feldergebnisse an Entwicklung, Werk und Lieferant zurückgeführt (FMEA, Lastenheft, SLA)? | Rückkopplungsnachweise | Pflicht-Rückkopplung |
| PF-FE-08 | Sind Fristen und rechtliche Meldeaspekte erkannt und an Legal gekoppelt? | Eskalationsprotokoll `[OFFENER PRÜFPUNKT: Legal]` | Frist-Wächter |

### 4.9 P7 Cluster LS: Lieferanten-Absicherung im Aftersales

| ID | Prüffokus-Leitfrage | Erwarteter Nachweis | Soll-Riegel |
| :--- | :--- | :--- | :--- |
| PF-LS-01 | Ist jeder Aftersales-Lieferant für Ersatzteile freigegeben und im System gekoppelt? | Freigabeliste, Stichprobe | Bestellsperre ohne Freigabe |
| PF-LS-02 | Ist die Altteil-Rückführung an den Lieferanten mit Chain-of-Custody abgesichert? | Siegel-/ID-Kette, Stichprobe `n` | Chain-of-Custody-Gate |
| PF-LS-03 | Sind Regress-Voraussetzungen (Befund `[FAKT]`, Deshalb-Probe, Belege) systemisch geprüft? | Regress-Checkliste (B5) | Regress-Sperre |
| PF-LS-04 | Wird die Lieferanten-Gegenanalyse unter gleichen Bedingungen vergleichbar geführt? | Vergleichsprotokoll | Widerspruchs-Gate |
| PF-LS-05 | Fließen Regress-Muster je Lieferant/Teilefamilie in die Lieferantenbewertung und SLA-Schärfung? | Auswertungen, B2-Rückmeldung | Bewertungs-Trigger |
| PF-LS-06 | Sind Notfall- und Parallel-Track-Lieferwege qualifiziert und freigegeben? | Qualifikationsnachweis | Freigabe-Gate |

---

## 5. BEWERTUNGSBLATT & RECHENBLATT

### A. Bewertungsblatt (je Frage)

| Frage-ID (Original/PF) | Prozesselement | `[*]` laut Original | Punkte (10/8/6/4/0/n.b.) | Tag | Nachweisreferenz (Dokument, `n`, Zeitstempel, Rolle) | n.b.-Begründung |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `[ID]` | `[P..]` | ☐ ja ☐ nein | `[ ]` | `[AUDIT-BEFUND]` / `[FAKT]` | `[ ]` | `[ ]` |

* `[*]`-Markierung ausschließlich aus dem Originalband (NP-05).
* Punkte unter 10 erzeugen automatisch einen Eintrag im Deshalb-Probe-Protokoll (Abschnitt 6).

### B. Rechenblatt je Prozesselement

| Größe | Wert |
| :--- | :--- |
| Prozesselement | `[P..]` |
| Anzahl bewerteter Fragen `k` | `[ ]` |
| Anzahl `n.b.` (nicht in Rechnung) | `[ ]` |
| Punktesumme `S` | `[ ]` |
| `EG_n = S / (10 × k) × 100 %` | `[ ] %` (Formel mit Ist-Werten ausschreiben) |
| Kleinste Frage-Punktzahl bei `[*]`-Fragen | `[ ]` |

### C. Gesamtrechnung und Einstufung

| Schritt | Eintrag |
| :--- | :--- |
| 1 EG je Prozesselement | `[P2 .. P7]` oder `[P1]` / `[P7]` / `[P6, P7]` je Modus |
| 2 Gesamt-EG (Modus 4: Mittelwert P2 bis P7; Modus 3: Mittelwert P6, P7) | `[ ] %`, Formel ausgeschrieben |
| 3 Rechnerische Einstufung (A ≥ 90 %, B 80 bis < 90 %, C < 80 %, NP-02) | `[A/B/C]` |
| 4 Regel D1: Element < 80 % vorhanden? | ☐ ja (welches) ☐ nein |
| 5 Regel D2: Element < 70 % vorhanden? | ☐ ja (welches) ☐ nein |
| 6 Regel D3: `[*]`-Frage mit 4 Punkten? | ☐ ja (Frage-ID) ☐ nein |
| 7 Regel D4: `[*]`-Frage mit 0 Punkten? | ☐ ja (Frage-ID) ☐ nein |
| 8 Endgültige Einstufung (ungünstigste Stufe aus 3 bis 7) | `[A/B/C]`, bei Modus 3 als Teilaudit-Einstufung, bei Modus 1 als Potenzial-Einstufung |
| 9 Auslösende Regel(n) der Abstufung | `[D1/D2/D3/D4 mit Prozesselement und Frage-ID]` |

---

## 6. DESHALB-PROBE-PROTOKOLL (JE ABWEICHUNG)

| Feld | Eintrag |
| :--- | :--- |
| Abweichungs-ID / Frage-ID / Prozesselement | `[ ]` |
| Punkte und Tag | `[ ]` `[AUDIT-BEFUND]` |
| Nachweisreferenz | `[ ]` |
| Systemursache-Kette (Warum 1 bis n, ohne Lösungsbegriffe) | 1 `[ ]` 2 `[ ]` 3 `[ ]` 4 `[ ]` 5 `[ ]` |
| Probe 1: Rückwärtsprüfung (Ursache führt zwangsläufig zur Abweichung?) | ☐ bestanden ☐ nicht bestanden, Begründung `[ ]` |
| Probe 2: Falsifikation (Fälle mit X ohne Y? Y verschwindet bei Abstellen von X?) | ☐ bestanden ☐ nicht bestanden, Begründung `[ ]` |
| Probe 3: Physik/Logik und Datenbeleg | ☐ bestanden ☐ nicht bestanden, Beleg `[ ]` |
| Probe 4: Ausflusssicherung (warum nicht erkannt/eskaliert?) | `[ ]` |
| Probe 5: Gleichartigkeit (wo existiert dieselbe Systemursache noch?) | `[ ]` |
| Floskel-Check (Symptom statt Ursache?) | ☐ ok ☐ Rückfrage gestellt |
| Status Ursache | ☐ `[FAKT]` ☐ `[HYPOTHESE]` ☐ `[OFFENER PRÜFPUNKT]` |
| Übergabe an B1 erforderlich? | ☐ ja (Paket Abschnitt 8.1) ☐ nein, Begründung `[ ]` |

---

## 7. MASSNAHMENPLAN (POKA-YOKE)

| Maßnahmen-ID | Frage-ID | Systemursache + Status | Stufe (1 bis 5, SKILL.md §6.C) | Riegel (was wird technisch verhindert) | IT-/ERP-Kopplung (System, Sperrobjekt) | Rolle | Termin (vom Auditierten gesetzt) | Wirksamkeitsnachweis (Größe, Quelle, `n`) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `[M-01]` | `[ID]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[Rolle]` | `[ ]` | `[ ]` | ☐ offen ☐ umgesetzt ☐ wirksam (Nachaudit) |

* Stufe 5 (organisatorisch) wird nicht anerkannt und bleibt ohne Stufe 1 bis 3 als „Abweichung offen“.
* Statuswechsel auf „wirksam“ nur mit Nachaudit-Nachweis (Wirksamkeits-Gate).

---

## 8. RÜCKKOPPLUNGSPAKETE B1 BIS B5

**Gemeinsamer Kopf (alle Pakete):** Audit-ID | Modus | Prozesselement | Frage-ID | Tag | Punkte | Deshalb-Probe-Status | Poka-Yoke-Maßnahme | Empfänger-Baustein | Anonymisierung bestätigt ☐

### 8.1 An B1 `dmaic-root-cause-architect` (Start in Phase 0 DEFINE)
Auslöser: Deshalb-Probe nicht abschließbar bei messbarem Y, Rückfall im Nachaudit oder Prozesselement < 70 % mit messbarer Wirkgröße.

| Paketteil | Inhalt |
| :--- | :--- |
| Team (Rollen) | `[Rolle / Kürzel]` |
| Y-Definition | Messbares Fehlermerkmal (Soll vs. Ist, Einheit, Prüfmittel) |
| IS / IS-NOT | Aus Audit-Stichprobe, stratifiziert nach Standort, Linie, Charge, Lieferant X, Schicht, Software-Stand |
| MSA-Status | Eignung der im Audit verwendeten Messungen |
| Evidenzkette | Frage-ID, Nachweis, Tag, offene `[HYPOTHESE]` markiert |
| Containment | Sofort-Sperren, Sperrlager, Teilesperre (keine Ursachenlösung) |

### 8.2 An B2 `vda-kickoff-sla-architect`
Inhalt: Befundlage P2 bis P5 und Potenzial-Einstufung (Modus 1) | betroffene Gewerke/Teilefamilien | Vorschlag zur Gate-Neubewertung (RG) | Input zur Schärfung von Lieferanten-SLAs und Parallel-Track-Klauseln | FMEA-Rückkopplung (S/O/D) mit Detektions-Befund aus PF-P6-04.

### 8.3 An B3 `aftersales-tech-leap-architect`
Inhalt: Befund Feld-Eskalation/Servicenetz-Infrastruktur (PF-FE, PF-AS) | Eskalations-Brücke mit Nachweis | Hinweis auf `TO-PRE-ID`-Verzug oder CAE-Delta-Reset-Muster | Eskalationsstufen-Empfehlung (Stufe nach B3-Modell, nicht eigenmächtig gesetzt).

### 8.4 An B4 `workshop-readiness-architect`
Inhalt: Befunde zu Leitfäden, Werkzeug, Zertifizierung, Diagnose (PF-AS) | Pilot-Auffälligkeiten | Training nur als `Training-Order-ID` mit IT-Kopplung | Anforderung realer AW (`[FAKT]`) statt Schätzwert.

### 8.5 An und von B5 `warranty-audit-architect`
* **Von B5 (Trigger Modus 3):** Befund-/Fall-ID, Befundklasse, NTF-Status, Cluster-Daten (`n`, Zeitraum), Regress-Muster, Chain-of-Custody-Status.
* **An B5 (Rückgabe):** Prozessbefunde zur Fallkette: Prüfplan/MSA im Labor (PF-P6-03), Pflichtfeld-Gate Garantieantrag (PF-AS-06), Altteil-Rückführ-Kopplung (PF-RMF-01, PF-LS-02), Frist-Wächter (PF-FE-08), Regress-Voraussetzungen (PF-LS-03). Befunde aus B5 bleiben unverändert.

---

## 9. AUDITBERICHT-GERÜST & PRIVACY-CHECKLISTE

### A. Berichtsgerüst
1. Audit-Kopf (Audit-ID, Modus, Scope, Zeitraum, Rollen, Auslöser-Referenz)
2. Turtle-Profile und Stichprobenplan
3. Bewertungsübersicht (Frage-ID, Punkte, Tag, Nachweis)
4. EG-Berechnung, Abstufung, endgültige Einstufung (Rechen-Gate vollständig)
5. Abweichungen mit Deshalb-Probe-Protokoll
6. Maßnahmenplan mit Poka-Yoke-Stufen und Wirksamkeitsnachweis
7. Rückkopplungspakete B1 bis B5
8. Offene Prüfpunkte: Norm-Abgleich (NP-01 bis NP-10), Legal, QSV
9. Freigabe (Rollen, Datum), Nachaudit-Plan

### B. Privacy-Checkliste (vor Freigabe jedes Dokuments)
* ☐ Keine Klarnamen (Mitarbeiter, Kunden, Lieferanten, Auditoren, Auditierte)
* ☐ FIN nur als Hash
* ☐ Lieferanten als „Lieferant X“, Standorte als „Standort A“, Personen als Rollen
* ☐ Keine Passwörter, Zugangsdaten oder vertraulichen Konstruktions- und Vertragsdaten
* ☐ Teile-/Chargen-/Altteil-IDs nur in anonymisierter Fallform
* ☐ Keine wörtliche Wiedergabe des VDA-Fragenkatalogs
* ☐ Keine Schätz- oder Fantasiezahlen (AW, Kosten, Fristen, Schwellen)
* ☐ Alle Aussagen mit Tag (`[FAKT]`, `[AUDIT-BEFUND]`, `[CAD-VORBEHALT]`, `[OFFENER PRÜFPUNKT]`)
