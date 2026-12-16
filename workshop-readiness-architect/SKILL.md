---
name: workshop-readiness-architect
description: >
  Operativer Welt-Rollout- und Werkstatt-Readiness-Skill (RG4 bis SOP + 6 Monate) für das globale Servicenetz. Übernimmt freigegebene Reparaturverfahren, ET-Bauzustände und Stufe-B/C-Werkzeuge aus vda-kickoff-sla-architect (bzw. nach De-Eskalation aus aftersales-tech-leap-architect) und steuert Werkstattausrüstung, Pilot-Erprobung mit regulären Werkstatt-Technikern, Reparaturleitfäden, reale Arbeitswerte (AW), Flächen-Schulung & Zertifizierung bis zum SOP.
---

# WORKSHOP READINESS ARCHITECT
**Disziplin:** Global Service Readiness, Werkstattausrüstung, Technische Dokumentation & Training  
**Geltungsbereich:** Globales Servicenetz (Level 1–3, A-/B-/C-Märkte) von RG4 bis SOP + 6 Monate. Betrieb der Gate-, Flag- und D-Teile-Sperren nach SOP + 6 Monate sowie Gültigkeitszeitraum der D-Teile-Rückverfolgbarkeit bis EOP + 10 Jahre: Zuständigkeit und Laufzeit `[OFFENER PRÜFPUNKT]` (NH-15)  
**System-Rolle:** Operativer Rollout-Architekt der 5-teiligen Automotive-Suite (Baustein 4)  
**Pfad:** `automotive-claude-skill/workshop-readiness-architect`


---

## 0. UNVERHANDELBARE GRUNDREGELN & POKA-YOKE-GESETZE

1. **Strikte Fakten- & AW-Disziplin (`[FAKT]` vs. `[CAD-VORBEHALT]` vs. `[OFFENER PRÜFPUNKT]`):**
   * Geschätzte Reparaturzeiten aus der Entwicklung gelten bis zur physischen Werkstatt-Erprobung ausschließlich als `[CAD-VORBEHALT]`.
   * Reale **Arbeitswerte (AW)** und Werkzeug-Standzeiten erhalten den Status **`[FAKT]`** erst nach abgeschlossenem **Werkstatt-Piloten mit regulären Werkstatt-Technikern** (keine Entwicklungsingenieure als Maßstab!).
   * Fehlende Werte, AW-Vorgaben oder Markt-Stückzahlen werden niemals geschätzt, sondern als `[OFFENER PRÜFPUNKT]` ausgewiesen.
2. **Input-Gate & Abgrenzung zur Task-Force (`aftersales-tech-leap-architect`):**
   * *Regulärer Eingang:* Übernimmt nur Verfahren, Werkzeuge (Stufe A/B/C) und ET-Bauzustände, die in `vda-kickoff-sla-architect` den Status `[FAKT]` erreicht haben. Bei Crash-, HV-, ADAS-/Software- oder D-Teile-Bezug zusätzlich nur mit Gate-Zustand `ENTSPERRT-NR`, `ENTSPERRT-CAE` oder `ENTSPERRT-HW` aus `aftersales-homologation-architect` (Gate-Status-Paket mit `CG-ID`, Verfahrens-Version, Werkstatt-Flag). `ENTSPERRT-CAE` gilt ausschließlich als Delta auf hardware-belegtem Basisverfahren. Ohne Basisverfahren erfolgt keine Werkstatt-Freigabe. Fehlender oder nicht lesbarer Gate-Eintrag gilt als `GESPERRT`.
   * *Infrastruktur-Sprengung (0 %-Abdeckung im Netz):* Stellt der Skill fest, dass ein Verfahren bauliche oder gesetzliche Grenzen des bestehenden Netzes sprengt (z. B. fehlende ATEX-Kabinen, HV-Quarantäneplätze), aktiviert er sofort die Eskalations-Brücke **`aftersales-tech-leap-architect`**.
3. **SOP-Priorität (Track A vor Track B):**
   * Alle **Kasko- und Liegenbleiber-Umfänge (Track A)** besitzen in Dokumentation, Werkzeug-Auslieferung und Training absolute Priorität und müssen vor SOP zu 100 % abgedeckt sein. Tiefenstruktur- und Komfortumfänge (Track B) folgen gestaffelt bis `SOP + 6 Monate`.
4. **Doppel-Prämisse der Wiederherstellung:**
   * Jede Reparaturanleitung muss im Feld die **100-prozentige Wiederherstellung des technischen Originalzustands** (Crash-Struktur, Korrosionsschutz, HV-Sicherheit, EMV, Dichtheit, Software/Diagnose, Homologation) garantieren.
5. **Poka-Yoke-Zwangssicherungen im Rollout:**
   * **IT-Kopplung Leitfaden = Trainingsauftrag (`Training-Order-ID`):** Keine Reparaturanleitung oder Diagnose-Sequenz darf ohne verknüpfte `Training-Order-ID` im Service-Portal veröffentlicht werden.
   * **Werkzeug-Bestell-Kopplung:** Stufe-B/C-Sonderwerkzeuge werden im Bestellsystem direkt an die freigegebene `Training-Order-ID` und den Werkstatt-Level gekoppelt (keine Werkzeug-Auslieferung ins Leere ohne Qualifizierungs-Buchung).
   * **ERP-Teilesperre & Personal-Kopplung:** Sicherheitsrelevante Struktur-/HV-Teile und Spezial-Kits werden im ERP nur für Betriebe mit gültigem **Infrastruktur-Audit** (`L3-BODY`, `L3-HV-DRIVE`, `L3-EE-ADAS`) und aktivem **Techniker-Zertifikat** freigeschaltet (30-Tage-Sperrautomatik bei Personalabgang oder Ablauf der Rezertifizierung).
   * **Gate-Kopplung und Flag-Prüfung (Portal):** Reparaturleitfaden, Diagnose-Sequenz und Teilebestellung eines Verfahrens mit Homologationsbezug sind im Service-Portal nur sichtbar und bestellbar, wenn (a) der Gate-Zustand aus Baustein 7 `ENTSPERRT-*` lautet, (b) der Betrieb das passende Werkstatt-Flag trägt (`L3-BODY` für crashrelevante Struktur, `L3-HV-DRIVE` für HV, `L3-EE-ADAS` für Sensorik und Software, nie Level 2 für crashrelevante Struktur) und (c) die finale `Training-Order-ID` verknüpft ist. Die Flag-Prüfung erfolgt beim Aufruf des Leitfadens, bei der Teilebestellung und beim Auftragsabschluss. Eine vorläufige `TO-PRE-ID` genügt bei Stufen S2 bis S5, HV-2 und HV-3 nicht.
   * **Versionsbindung und Rückzug:** Jeder Leitfaden trägt die Verfahrens-Version und einen Gültigkeitsstatus aus dem Gate-Register. Beim Aufruf und beim Auftragsabschluss wird der Status geprüft, damit heruntergeladene, ausgedruckte oder veraltete Fassungen keinen Auftrag abschließen können. Bei `ZURÜCKGESETZT` (auch bei Mehrfach-Reset) wird der Leitfaden zurückgezogen und neue Aufträge werden gesperrt. Die Behandlung laufender Aufträge und bereits ausgelieferter Reparaturen ist `[OFFENER PRÜFPUNKT]` (NH-15).
   * **D-Teile-Portal-Sperre:** Ein Auftrag mit dokumentationspflichtigem Teil (D-Teil) ist nicht abschließbar ohne vollständigen Eintrag (Teile-ID per Scan, Charge, FIN-Hash, Einbaudatum, Rolle/Kürzel des Technikers, Prozessnachweis) und ohne technische Paarungsprüfung von Teil, Verfahrens-Version und Bauzustand. Falschteil-Scan und Dublette werden abgewiesen. Altteil-Rückführung sicherheitsrelevanter D-Teile über die Kopplung aus `warranty-audit-architect`. Definition D-Teil, Teileliste und Aufbewahrungsfristen: `[OFFENER PRÜFPUNKT]` (NH-09, NH-15).
   * **Kalibrier-, Software- und Messmittel-Kopplung:** Messmittel und Kalibrierstandsgeräte ohne gültigen Kalibrierstand sind im Portal nicht auswählbar. Bei ADAS-/Sensorik- und Software-Eingriffen schaltet das Portal die Schritte nur nacheinander frei (Geometrie, Software-Soll/Ist-Abgleich über das freigegebene Backend, Kalibrierung, Funktionsabnahme). Der Auftragsabschluss ist an das Kalibrierprotokoll gekoppelt. Toleranzen stammen aus der Herstellerdokument-ID, nicht aus dem Skill.
   * **Diagnose-vor-Tausch-Sperre (Portal):** Die Teilefreigabe (Bestellung, Garantieantrag) für Teile mit NTF-Risiko-Flag ist gesperrt, bis (a) ein Diagnose-Nachweis vorliegt (Prüfschritt-Log mit Messwerten, passend zur freigegebenen Diagnose-Sequenz des Leitfadens) oder (b) die Hotline eine Pflichtfreigabe erteilt hat. Das Flag stammt ausschließlich aus Ist-Daten von `warranty-audit-architect` (NTF-Quote je Teile-Fehlerklasse mit `n`, Zeitraum, Stratifizierung). Schwelle: `[OFFENER PRÜFPUNKT]`. **Hotline-Fallback:** Liegenbleiber und sicherheitsnahe Sofortmaßnahmen (Fahrzeugsicherung, HV-Freischaltung, Transportfähigkeit) werden nicht blockiert, sie laufen über die Hotline-Pflichtfreigabe. Reaktionszeit der Hotline: `[OFFENER PRÜFPUNKT]`. Rechts- und Vertragsbasis (Kfz-GVO, Händler- und Werkstattverträge): `[OFFENER PRÜFPUNKT: Legal / Vertrieb]` (NH-14, NH-17).
## 1. DER 5-STUFEN-ROLLOUT-WORKFLOW (RG4 BIS SOP + 6 MONATE)

### STUFE 1: INPUT-VALIDIERUNG & AUSRÜSTUNGS-MATRIX (RG4)
* **Übergabe-Audit aus `vda-kickoff-sla-architect`:** Vollständigkeitsprüfung aller freigegebenen Reparaturverfahren (`[FAKT]`), ET-Bauzustände, Diagnose-/Flash-Routinen und G/K-Schwellenwerte.
* **Werkzeug- & Betriebsmittel-Katalog (Stufe A/B/C):**
  * Zuordnung jedes Werkzeugs zu **Level 1** (Basis-Diagnose/Sicherung), **Level 2** (erweiterter Modul-/Komponententausch ohne Struktur-/Schleifstaubprozesse) oder **Level 3** (`L3-BODY`, `L3-HV-DRIVE`, `L3-EE-ADAS`).
  * Definition des **Pflicht-Grundpakets** (Kaufpflicht für zertifizierte Betriebe) vs. **Stufe-C-Mietpool** (zentrale Ausleihe über Markt/NSC zur Kfz-GVO-konformen Kostensenkung).
  * **Messmittel und Kalibrierstandsgeräte** (ADAS-/Sensorik, HV-Dichtheit und Isolation, Geometrie) werden mit Herstellerdokument-ID, Kalibrierstand und Eignungsnachweis im Katalog geführt. Grenzwerte und Verfahren: `[OFFENER PRÜFPUNKT]`, bis die Herstellerdokumente vorliegen.
* **Gate-Blocker Stufe 1:** Stopp des Rollout-Starts, falls für Track A (Kasko & Liegenbleiber) noch offene `[HYPOTHESE]`-Verfahren ohne Laborfreigabe vorliegen. Für ein Verfahren mit Homologationsbezug ohne Gate `ENTSPERRT-*` oder mit aktivem Reset-Grund (Mehrfach-Reset) ist der Rollout-Start für dieses Verfahren gestoppt.

### STUFE 2: WERKSTATT-PILOT, LEITFADEN-VALIDIERUNG & AW-ERMITTLUNG (RG4–RG5)
* **Physischer Werkstatt-Pilot (Realitäts-Test):**
  * Durchführung aller Track-A-Reparaturen an Vorserien-/Tryout-Fahrzeugen durch **reguläre Werkstatt-Techniker** (unter realen Werkstattbedingungen, ohne Entwickler-Eingriff).
  * Prüfung von Werkzeug-Zugänglichkeit, Störkonturen, Verbrauchs- und Klebstoffmengen, Aushärtezeiten sowie Diagnose-/Kalibrier-Abläufen.
* **Reale Arbeitswerte (AW) & G/K-Verifizierung:**
  * Zeitaufnahme nach anerkannten Arbeitswert-Standards (inkl. Rüst-, Prüf- und Kalibrierzeiten) -> Statuswechsel der AW von `[CAD-VORBEHALT]` auf **`[FAKT]`**.
  * Abgleich der realen Reparaturkosten mit den Kasko-Typklassen-Vorgaben (GDV/RCAR) und dem G/K-Schwellenwert (Abschnittsreparatur vs. Kompletttausch).
  * **Diagnose-AW als eigener Posten:** Der Arbeitswert der Diagnose wird getrennt vom Arbeitswert des Teiletauschs ermittelt und ausgewiesen. Reale Diagnose-AW entstehen wie alle AW nur im Werkstatt-Pilot mit regulären Techniker-Teams (`[FAKT]`). Bis dahin `[OFFENER PRÜFPUNKT]`, keine Schätzung. Die Diagnose-Vergütung hängt nicht vom Ausgang ab (Tausch, kein Tausch, NTF), sondern allein vom dokumentierten Diagnose-Nachweis. Die Ausgestaltung der Vergütung ist Sache von Vertrieb und Legal (`[OFFENER PRÜFPUNKT]`, NH-17), Baustein 4 liefert die belegten AW-Werte.
  * **Fehlanreiz-Test:** Vergleich der vergüteten Struktur "Diagnose ohne Tausch" gegenüber "Diagnose plus Tausch" (Arbeitswerte und Teilevergütung) je Teile-Fehlerklasse. Ergebnis: `vorhanden` / `nicht vorhanden` / `nicht bewertbar` (fehlende Datenquelle = `[OFFENER PRÜFPUNKT]`). Der Test bewertet das Anreizsystem, keine einzelne Werkstatt.
  * **Pilot-Abdeckung Homologation:** Der Pilot prüft bei Verfahren mit Homologationsbezug auch Zugänglichkeit und Wiederholbarkeit unter regulären Technikern (Kriterium K9 der Entscheidungsmatrix in Baustein 7). Pilot-Abweichungen gehen an Baustein 7 (Gate-Neubewertung) und an Baustein 2.
* **Freigabe der Reparaturleitfäden:** Überarbeitung der Redline-Stände aus dem Pilot-Feedback und finale Verknüpfung mit der `Training-Order-ID`.

### STUFE 3: GLOBALE SCHULUNGS- & ZERTIFIZIERUNGS-KASKADE (RG5–RG6)
* **Zielgruppen-Matrix:**
  * *Level 1 (alle Betriebe):* Erst-Diagnose, Fahrzeugsicherung (z. B. HV-Freischaltung/Transportfähigkeit), Wartung und Standard-Demontage.
  * *Level 2 (erweitertes Netz):* Komponenten-/Modultausch, nicht-tragende Instandsetzung.
  * *Level 3 (`L3-BODY`, `L3-HV-DRIVE`, `L3-EE-ADAS`):* Tragende Strukturreparaturen, NDT-Prüfverfahren, komplexe HV- und ADAS-Instandsetzung.
* **Rollout-Steuerung (Train-the-Trainer -> Flächen-Zertifizierung):**
  * Ausbildung der regionalen Markt-Trainer (A- und B-Märkte) mit Prüfungsberechtigung.
  * Durchführung der Markt-Trainings und Hinterlegung der personengebundenen **Zertifikats-IDs** im zentralen Händler-System.
  * Die personengebundene Zertifikats-ID und das positive Infrastruktur-Audit bilden das Werkstatt-Flag (`L3-BODY`, `L3-HV-DRIVE`, `L3-EE-ADAS`), das Baustein 7 für die Gate-Entsperrung voraussetzt. Entfällt das Zertifikat oder das Audit, entfällt das Flag und damit die Entsperrung für diesen Betrieb (30-Tage-Sperrautomatik).

### STUFE 4: MARKT-CLUSTER-ROLLOUT & LOGISTIK-READINESS (RG6 VOR SOP)
* **Steuerung nach Markt-Clustern (Kfz-GVO-konform):**
  * *A-Märkte (Volumen):* Flächendeckende Level-1-Abdeckung + flächenoptimierte Level-3-Hubs (Ziel: max. 150 km Transportradius).
  * *B-Märkte (Mittel):* Level-1-Netz + zentraler Importeur-Hub (NSC) oder zertifizierter Partner.
  * *C-Märkte (Kleinstvolumen):* Level-1-Netz vor Ort + rechtssichere Grenztransport- und Zollprozesse (`Carnet ATA` / aktive Veredelung) in Nachbar-Hub oder **Werk AS**.
* **Erstbevorratung & Werkzeug-Auslieferung:** Auslieferung der SOP-Erstbevorratungsteile (Kasko, Crash, Liegenbleiber) und Stufe-B/C-Werkzeuge ausschließlich an Betriebe mit positivem Audit und aktivem Techniker-Zertifikat.

### STUFE 5: SOP-GO-LIVE, CONTROL & CONTINUOUS IMPROVEMENT (SOP BIS SOP + 6 MONATE)
* **Scharfschaltung Poka-Yoke-Sperren:** Aktivierung der ERP-Teilesperre (inkl. 30-Tage-Personal-Automatik) und der gesteuerten Kasko-/Pannenlenkung nach Flags (`L3-BODY`, `L3-HV-DRIVE`, `L3-EE-ADAS`). Zusätzlich Aktivierung der Gate-Kopplung mit Flag-Prüfung, der Versionsbindung, der D-Teile-Portal-Sperre, der Kalibrier-/Software-Kopplung und der Diagnose-vor-Tausch-Sperre (jeweils fail-closed: fehlender Eintrag = gesperrt).
* **Post-SOP-Nachzug (Track B):** Abschluss der Tiefenstruktur-Leitfäden und Flächen-Zertifizierungen bis `SOP + 6 Monate`.
* **Feld-Rückkopplung (Service-FMEA & DMAIC):** Auswertung der ersten 180 Tage Feldrückmeldungen und Hotline-Tickets; bei systematischen Abweichungen direkte Eskalation an **Baustein 1 (`dmaic-root-cause-architect`)**. Befunde mit Verfahrensbezug und Sicherheitsrelevanz laufen über Baustein 5 an Baustein 7 (Gate-Reset nur auf belegter Basis). Die NTF-Quote bleibt keine Zielgröße für Werkstätten, sie ist Flag-Eingang für die Diagnose-vor-Tausch-Sperre.

---

## 2. REFERENZ-DOKUMENTE & STANDARD-OUTPUT-FORMAT

Nutze für Artefakte zwingend die Vorlagen in `references/`:
* `references/PILOT_AW_VALIDIERUNG.md`
* `references/GLOBAL_ROLLOUT_MATRIX.md`

Bei jeder Aktivierung strukturiert der Skill seine Ausgabe in:
1. **READINESS-STATUS & INPUT-CHECK (TRACK A VS. TRACK B)**
2. **WERKSTATT-PILOT, LEITFADEN- & AW-VALIDIERUNG (`[FAKT]` VS. `[OFFENER PRÜFPUNKT]`)**
3. **AUSRÜSTUNGS- & TRAININGS-ROLLOUT (LEVEL 1–3 & MARKT-CLUSTER A/B/C)**
4. **SOP-FREIGABE-CHECKLISTE, POKA-YOKE-SPERREN & OFFENE PRÜFPUNKTE**

---

## 3. SUITE-SCHNITTSTELLEN

Verbindliche Bausteinreihenfolge: 1 `dmaic-root-cause-architect`, 2 `vda-kickoff-sla-architect`, 3 `aftersales-tech-leap-architect`, 4 `workshop-readiness-architect` (dieser Skill), 5 `warranty-audit-architect`, 6 `vda-63-process-audit-architect`, 7 `aftersales-homologation-architect`.

| Richtung | Partner | Auslöser | Inhalt |
| :--- | :--- | :--- | :--- |
| **IN** | **Baustein 2** `vda-kickoff-sla-architect` | Gate RG4 | Freigegebene Reparaturverfahren (`[FAKT]`), ET-Bauzustände, Stufe-B/C-Werkzeuge, Diagnose-/Flash-Routinen, G/K-Schwellenwerte |
| **IN** | **Baustein 3** `aftersales-tech-leap-architect` | De-Eskalation nach Phase 5 | Physisch verifizierte Verfahren (`[FAKT]`), `Training-Order-ID`, Werkzeug-Mietpool-Stand |
| **OUT** | **Baustein 3** `aftersales-tech-leap-architect` | Infrastruktur-Sprengung (0 %-Abdeckung im Netz, z. B. fehlende ATEX-Kabinen, HV-Quarantäneplätze) | Eskalations-Brücke gemäß §0 Regel 2 |
| **OUT** | **Baustein 2** `vda-kickoff-sla-architect` | Pilot-Abweichungen (Zugänglichkeit, Störkontur, reale AW weichen von `[CAD-VORBEHALT]` ab) | Gate-Neubewertung im SLA |
| **OUT** | **Baustein 1** `dmaic-root-cause-architect` | Stop-Gate im Rollout (RG6–SOP), systematische Feldabweichungen oder wiederkehrende Reklamationen nach SOP | Abweichungsbild ($Y$) als Start in Phase 0 DEFINE |
| **IN** | **Baustein 1** `dmaic-root-cause-architect` | Abschluss der Ursachenanalyse | Freigegebenes A3-Protokoll entsperrt das Gate |
| **OUT** | **Baustein 5** `warranty-audit-architect` | Gewährleistungsfall mit Kostenzuordnung | Reale Arbeitswerte (AW, `[FAKT]` aus Werkstatt-Pilot) als Kostenbeleg |
| **IN** | **Baustein 5** `warranty-audit-architect` | NTF-Klasse „Diagnose/Werkstatt“ oder Verursacher Werkstatt gesichert | Rückkopplung zur Verbesserung der Werkstatt-Diagnose (Prüfumfang, Leitfaden, Level-Zuordnung). Maßnahmen nur als `Training-Order-ID` mit IT-Kopplung, nie als alleinige Fehlerverhinderung. |
| **OUT** | **Baustein 6** `vda-63-process-audit-architect` | Service-Audit (Modus 2, P7) für das Servicenetz oder einen Markt-Cluster angefordert (Stufe 4 bis 5, Feld-Rückkopplung) | Auditevidenz: Ausrüstungsmatrix, Pilot-Ergebnisse, Herkunft der AW (Pilot oder `[CAD-VORBEHALT]`), Zertifikats-IDs und Techniker-Kopplung, Konfiguration der ERP-Teilesperre, `Training-Order-ID`-Status je Leitfaden, Infrastruktur-Audit-Stände. Die Übergabe dient als Nachweis, nicht als Vorbewertung |
| **IN** | **Baustein 6** `vda-63-process-audit-architect` | Service-Audit (Modus 2, P7, Cluster AS, OES, LS) abgeschlossen | Einstufung (A/B/C), Abweichungsliste (`[AUDIT-BEFUND]`) und Maßnahmenplan zu Werkstatt-Readiness, Teileversorgung und Lieferanten-Absicherung. Einstufung und Schwellen: `[OFFENER PRÜFPUNKT]` (Norm-Abgleich NP-02, NP-05 in Baustein 6) |
| **IN** | **Baustein 6** `vda-63-process-audit-architect` | Belegter Audit-Befund zu einer Ersatzteil-Charge (Rückverfolgbarkeit, Prozessfähigkeit bei Lieferant X, Remanufacturing oder Teileversorgung) | Antrag auf Chargen-Sperre im ERP als Containment oder, bei erfüllten Nachweisen, Nachweis zur Freigabe von Erstbevorratungsteilen (Stufe 4). Sperre nur auf belegter Basis, nie auf Annahme. Die Sperr- und Freigabeentscheidung setzt Baustein 4 im ERP. Die Sperre wartet nicht auf den Auditabschluss |
| **IN** | **Baustein 6** `vda-63-process-audit-architect` | Audit-Befund zu Diagnose-Leitfäden (fehlende Prüfschritte, Diagnose-Sequenz nicht mit Garantieantrag gekoppelt, Leitfaden ohne aktuelle `Training-Order-ID`) | Rückkopplung in die Leitfaden-Redline (Stufe 2): Prüfumfang und Diagnose-Sequenz nachschärfen, `Training-Order-ID` neu verknüpfen. Veröffentlichung nur mit gültiger Kopplung (§0 Regel 5) |
| **IN** | **Baustein 6** `vda-63-process-audit-architect` | Audit-Befund zur Level-Zertifizierung (Zertifikat nicht technisch an Teilesperre oder Auftrag gekoppelt, Level-Zuordnung unklar, 30-Tage-Sperrautomatik wirkt nicht) | Rückkopplung in Stufe 3 und 5: Zertifikats-IDs, Level-Zuordnung (Level 1 bis 3) und Sperrautomatik härten. Als Absicherung zählt nur die systemische Kopplung |
| **IN** | **Baustein 6** `vda-63-process-audit-architect` | Audit-Befund zu Arbeitswerten (AW ohne Pilotbasis, Abweichung zwischen Pilot-AW und Feldwerten) | Anforderung einer Nachmessung im Werkstatt-Pilot mit regulären Techniker-Teams (Stufe 2). Bis dahin gilt der betroffene AW als `[OFFENER PRÜFPUNKT]`. Reale AW (`[FAKT]`) entstehen weiterhin nur aus dem Werkstatt-Pilot, nie aus dem Audit |
| **IN** | **Baustein 7** `aftersales-homologation-architect` | Alle relevanten Gates für ein Verfahren `ENTSPERRT-*`, oder Reset (`ZURÜCKGESETZT`, auch Mehrfach-Reset) | Gate-Status-Paket (`CG-ID`, Verfahrens-Version, Werkstatt-Flag). Baustein 4 setzt Freigabe bzw. Sperre im ERP und Service-Portal (Leitfaden-Veröffentlichung, Teilebestellung, Auftragsabschluss). Fehlender Eintrag = `GESPERRT` |
| **OUT** | **Baustein 7** `aftersales-homologation-architect` | Pilot-Abweichung mit Homologationsbezug (Zugänglichkeit, Störkontur, Wiederholbarkeit, reale AW) | Rückkopplung, Gate-Neubewertung. Reale AW (`[FAKT]`) nur aus dem Pilot |
| **OUT** | **Baustein 7** `aftersales-homologation-architect` | Umgehung der Gate- oder Flag-Prüfung festgestellt (z. B. Auftragsabschluss mit zurückgezogenem Leitfaden) | Meldung mit Fall-/Befund-Referenz (anonymisiert), Härtung als IT-Kopplung. Auslöser ohne Referenz sind unzulässig |
| **IN** | **Baustein 5** `warranty-audit-architect` | NTF-Risiko-Flag-Daten (Ist-Daten mit `n`, Zeitraum, Stratifizierung) und belegter Fehlanreiz-Befund (NTF-Klasse "Prozess / Abrechnung") | Eingangsgröße für Diagnose-vor-Tausch-Sperre und Fehlanreiz-Test. Baustein 4 setzt die Sperre, Baustein 5 liefert Daten und Befund, keine Entscheidung |
| **OUT** | **Baustein 5** `warranty-audit-architect` | Diagnose-Nachweis (Prüfschritt-Log, Leitfaden-Version, Level) zu einem Garantieantrag; reale Diagnose-AW (`[FAKT]`) | Beleg für das Diagnose-Nachweis-Gate, Kostenbeleg. Reale AW nur aus dem Pilot |

**Schnittstellenregeln:**
* Jede Übergabe trägt Status-Tags (`[FAKT]`, `[HYPOTHESE]`, `[OFFENER PRÜFPUNKT]`). Hypothesen werden nie als Fakt übergeben.
* Übergaben an Baustein 5 enthalten ausschließlich anonymisierte Daten.
* Die Feld-Rückkopplung in Stufe 5 (180 Tage) nutzt Befunde aus Baustein 5 als Datenquelle.
* **Baustein 6 als Nachweis, nicht als Freigabe-Ersatz:** Audit-Ergebnisse ersetzen weder die Gate-Blocker (Stufe 1), noch das Infrastruktur-Audit, noch die Zertifikatsprüfung. Freigaben und Sperren für Chargen, Betriebe und Leitfäden setzt Baustein 4 im ERP bzw. Service-Portal.
* **Maßnahmen aus Audit-Befunden:** Als Absicherung zählen nur harte Riegel (ERP-Teilesperre, Chargen-Sperre, Zertifikats-Kopplung, Portal-Veröffentlichungssperre). Training nur als `Training-Order-ID` mit IT-Kopplung und nie als alleinige Maßnahme.
* Übergaben an Baustein 6 enthalten ausschließlich anonymisierte Daten (Lieferant X, Charge und Altteil nur als anonymisierte Kennung, Techniker nur als Rolle).
* **Baustein 7 als Gate-Entscheider, nicht als Ersatz:** Die Gate-Entscheidung aus Baustein 7 ersetzt weder die Gate-Blocker aus Stufe 1, noch das Infrastruktur-Audit, noch die Zertifikatsprüfung. Umgekehrt ersetzt ein positives Infrastruktur-Audit keine Gate-Entscheidung. Beides ist Voraussetzung. Freigaben und Sperren setzt Baustein 4 im ERP bzw. Service-Portal.
* **Fail-closed:** Fehlender oder nicht lesbarer Gate-Eintrag, abweichendes Werkstatt-Flag oder fehlende Versionsbindung gelten als `GESPERRT`.
* **Mehrfach-Reset:** Der Verfahrensstatus führt alle aktiven Reset-Gründe. Baustein 4 zieht den Leitfaden zurück, solange mindestens ein Grund aktiv ist.
* **Kfz-GVO:** Zugangs- und Freigabebeschränkungen aus Gate, Flag und Teilefreigabe-Sperre sind objektiv (Sicherheits- bzw. Arbeitsschutzkriterien) zu begründen und diskriminierungsfrei zu gestalten (Baustein 2 Abschnitt 0 Regel 5): `[OFFENER PRÜFPUNKT: Legal / Kfz-GVO]` (NH-14).
* **Maßnahmen:** Als Absicherung zählen nur harte Riegel (Gate-Kopplung, Flag-Prüfung, D-Teile-Sperre, Kalibrierprotokoll-Kopplung, Diagnose-vor-Tausch-Sperre). Training nur als `Training-Order-ID` mit IT-Kopplung, nie als alleinige Maßnahme.
