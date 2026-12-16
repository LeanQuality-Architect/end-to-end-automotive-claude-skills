# End-to-End Automotive Quality & Service Engineering Suite (Claude Skills)

**Author:** Vincenzo Grimaldi (`LeanQuality-Architect`)  
**Domain:** Automotive Quality Management, Service Engineering, VDA MLA / FMEA / DMAIC, VDA 6.3 Prozessaudit, Aftersales-Homologation & Global After-Sales Readiness  
**Release:** v2.3.0 (7 Bausteine)

![End-to-End Automotive Quality & After-Sales Suite (v2.3.0)](./End-to-End_Automotive_Suite_v2.3.png)

---

## Überblick

Diese Open-Source-Skill-Suite bildet den gesamten Lebenszyklus der präventiven Reifegradabsicherung, technischen Problemlösung, globalen Werkstatt-Readiness, des Gewährleistungsaudits, des Prozessaudits und der Homologationsabsicherung von Reparaturverfahren in der Automobilindustrie ab – vom Projekt-Kick-off (`RG0`) über den Serienanlauf (`SOP`) bis zum Ende der Ersatzteilversorgung (`EOP + 10 Jahre`).

Alle sieben Bausteine arbeiten nach strengen Engineering-Regeln:
* **Fakten-Disziplin:** Strikte Trennung zwischen empirisch nachgewiesenen Ergebnissen (`[FAKT]`), im Audit festgestellten und belegten Abweichungen (`[AUDIT-BEFUND]`), Simulationsannahmen (`[CAD-VORBEHALT]`) und unbestätigten Hypothesen (`[HYPOTHESE]`).
* **Verbot von Fantasiezahlen:** Arbeitswerte (AW), Taktzeiten, Kosten, Fristen, Schwellen und Vorlaufzeiten werden nicht geschätzt, sondern als `[OFFENER PRÜFPUNKT]` ausgewiesen.
* **Poka-Yoke-Systemriegel:** Technische Gate-Blocker, IT-Kopplungen (`Training-Order-ID`) und ERP-Teilesperren verhindern ungesicherte Freigaben. Organisatorische Anweisungen („Schulung“, „Sensibilisierung“) gelten nicht als Fehlervermeidung.
* **Deshalb-Probe:** Jede Ursache-Wirkungs-Kette wird rückwärts geprüft und falsifiziert, bevor eine Ursache als gesichert gilt.
* **Privacy-Gate:** Keine Klarnamen, FIN nur als Hash, Lieferanten, Kunden und Betriebe nur anonymisiert.

---

## Neu in Release v2.3.0

* **Baustein 7 `aftersales-homologation-architect`:** Crash-/Hardware-Gate für Reparaturverfahren (fail-closed, Standardstatus `GESPERRT`), Absicherungsstufen S0 bis S5, Domänen-Gates für HV/BEV, ADAS/Software und D-Teile.
* **CAE nur als Delta:** CAE gilt ausschließlich als Delta-Nachweis auf einem physisch abgesicherten, hardware-belegten Referenzverfahren. Ohne hardware-belegtes Basisverfahren erfolgt keine Werkstatt-Freigabe.
* **Neuer Status-Tag:** `[HYPOTHESE – HOMOLOGATION PRÜFUNG LÄUFT]` mit Mehrfach-Reset-Regel (mehrere Reset-Gründe parallel, Rückkehr nach `[FAKT]` erst, wenn jeder Grund einzeln mit physischem Nachweis geschlossen ist).
* **Diagnose-AW-Fehlanreiz-Check:** Diagnose-Arbeitswert als eigener Posten, unabhängig vom Ausgang. Fehlanreiz-Test bewertet das Vergütungssystem, nicht einzelne Werkstätten. Diagnose-vor-Tausch-Sperre im Service-Portal bei NTF-Risiko-Flag (Hotline-Pflichtfreigabe als Fallback). Die NTF-Quote ist keine Zielgröße.
* **Baustein 5, Fall-Weiche mit vier Achsen:** Neue Achse „Sicherheits- und Verfahrensbezug“ (`KEINER` / `VERDACHT` / `BELEGT`), Handover-Paket Sicherheit an Baustein 7, Eskalationshinweis an die Produktsicherheit bei unbelegtem Verdacht.
* **Anbindung in den Bausteinen 1 bis 6:** Neue Schnittstellen zu Baustein 7 in allen anderen Bausteinen. Funktionstrennung: Nur Baustein 7 entscheidet Gate und Reset, alle anderen Bausteine liefern Befund, Nachweis und Übergabe.

---

## Die 7 Bausteine der Suite

### 1. `dmaic-root-cause-architect` (Reaktive Problemlösung)
* **Fokus:** Datenbasierte Ursachenanalyse und Fehlerabstellung bei akuten Qualitätsabweichungen und Gate-Verzügen.
* **Methodik:** MSA / %GRR, 6M-Ishikawa, 5-Why mit Deshalb-Probe, Falsifikations-Check, Morphologischer Kasten, Poka-Yoke, Control Plan, FMEA-Rückkopplung und A3-Report.
* **Rolle in der Suite:** Dient als automatische Eskalations-Subroutine für alle anderen Bausteine bei unklaren physikalischen Fehlerursachen. Das freigegebene A3-Protokoll entsperrt das jeweilige Gate bzw. geht ins Nachaudit von Baustein 6. Crash-/Hardware-Gates aus Baustein 7 entsperrt es nicht: Das A3-Protokoll löst dort die Neubewertung aus.

### 2. `vda-kickoff-sla-architect` (Präventive Reifegradabsicherung RG0–RG7)
* **Fokus:** Gewerkeübergreifendes Service Level Agreement (Rohbau, HV/Elektrik, E/E & ADAS, Interieur/Exterieur) vom Projektstart bis `EOP + 10 Jahre`.
* **Kernmechanismen:** Rechtlich-technische Doppel-Prämisse („fabrikneu“ vs. 100 % Originalzustand), Minimum-Plus-Regel, zweistufiger AEKO-Schutz nach RG3, CAE-Watchdog für Crash-Lastpfade, Volumen-Weiche („Werk AS“ vs. Flächen-Rollout) und konzernkonforme AEKO-Kostenspalte.
* **Neu in v2.3.0:** Homologationsnachweis in den Gates RG3, RG4 und RG6, Anbindung an Baustein 7.

### 3. `aftersales-tech-leap-architect` (Task-Force-Protokoll bei Technologiesprüngen)
* **Fokus:** Sofort-Intervention bei disruptiven Technologiesprüngen (z. B. Vollaluminium-Rohbau, Megacasting, CFK/unbekannte Werkstoffe, 800V-HV, ADAS-Zentralrechner), die bestehende Werkstatt- und Trainings-Infrastrukturen im globalen Servicenetz sprengen (`0 % Abdeckung`).
* **Kernmechanismen:**
  * 4-stufiges Eskalationsmodell (`RG0–RG2`, `RG3`, `RG4–RG5 Tryout`, `RG6–SOP`) inklusive Hard-Case-Regel (Null-Netz-Bypass über **Werk AS**).
  * Bauteilabhängige Fügetechnik (verfahrenstreues Impulsschweißen vs. Kleben + Niettechnik mit eigener Serienfreigabe), Unknown-Material-Protokoll mit CAE-Kopplung und zerstörungsfreier Prüfmethodik (NDT) sowie „Reinraum-Bremse“.
  * 3-Wellen-Trainingskaskade (Flagship-Bootcamp nach Labor-Prüffreigabe → Train-the-Trainer → Flächen-Rollout) mit `TO-PRE-ID`-90-Tage-Frist und dynamischer ERP-Teilesperre nach Flags (`L3-BODY`, `L3-HV-DRIVE`, `L3-EE-ADAS`).
* **Neu in v2.3.0:** CAE-Delta-Grenze (CAE nur als Delta auf hardware-belegtem Basisverfahren), Prüfverfahren als notwendige, nicht hinreichende Bedingung, Mehrfach-Reset, Anbindung an das Gate von Baustein 7.

### 4. `workshop-readiness-architect` (Operativer Welt-Rollout bis SOP)
* **Fokus:** Standardisierter Rollout freigegebener Reparaturverfahren (`[FAKT]`), Sonderwerkzeuge (Stufe A/B/C) und ET-Bauzustände im globalen Servicenetz (`RG4` bis `SOP + 6 Monate`).
* **Kernmechanismen:** Werkstatt-Pilot mit regulären Werkstatt-Technikern, reale Arbeitswert-Ermittlung (AW), Markt-Cluster-Steuerung (`A/B/C` nach Kfz-GVO & Zoll `Carnet ATA`), IT-Kopplung (`Leitfaden = Training-Order-ID`) und SOP-Go-Live-Freigabe.
* **Neu in v2.3.0:** Gate-Kopplung mit Werkstatt-Flag-Prüfung, Versionsbindung und Rückzug, D-Teile-Portal-Sperre, Kalibrier-/Software-/Messmittel-Kopplung, Diagnose-AW als eigener Posten mit Fehlanreiz-Test und Diagnose-vor-Tausch-Sperre (Hotline-Fallback für Liegenbleiber).

### 5. `warranty-audit-architect` (Gewährleistungsaudit & Schadteilanalyse)
* **Fokus:** Schadteilanalyse (0-km / Feld / NTF) nach der Standard-Logik des VDA-Bands „Schadteilanalyse Feld“, Ursachenabsicherung sowie Lieferanten-Regress und Kostenzuordnung von `SOP` bis `EOP + 10 Jahre`.
* **Kernmechanismen:**
  * Evidenzkette Symptom → Befund → Ursache, strikt getrennt, mit Deshalb-Probe bei jeder Ursache-Wirkungs-Kette.
  * Strukturierter NTF-Prozess (`NTF-OFFEN` / `NTF-REPRODUZIERT` / `NTF-GESICHERT`) mit Eskalationsleiter und Ursachenklassen.
  * Poka-Yoke-Sperren: Chain-of-Custody-Gate, Pflichtfeld-Gate Garantieantrag, Altteil-Rückführ-Kopplung, Regress-Sperre, Frist-Wächter, Sicherheits-Meldegate.
  * Übergabe an Baustein 1 als DMAIC-Phase-0-Paket (Y = f(X), 8D-D1–D3-Spiegelfeld).
* **Neu in v2.3.0:** Fall-Weiche mit vier Achsen (Achse 4: Sicherheits- und Verfahrensbezug), Fehlanreiz-Check in der NTF-Ursachenklasse „Prozess / Abrechnung“, Sequenz-Passung im Diagnose-Nachweis-Gate, Datenlieferung NTF-Risiko-Flag an Baustein 4, Handover-Paket Sicherheit an Baustein 7.
* **Rolle in der Suite:** Nimmt Feld-Input aus Baustein 3 auf, liefert Diagnose-Rückkopplung an Baustein 4 und Regress-Muster zur Schärfung der Lieferanten-SLAs an Baustein 2. Löst bei Prozessverdacht ein anlassbezogenes Audit in Baustein 6 aus und übergibt belegte sicherheitsrelevante Verfahrensbefunde an Baustein 7.

### 6. `vda-63-process-audit-architect` (Prozessaudit nach VDA 6.3)
* **Fokus:** Prozessaudit nach VDA 6.3 (4. Auflage 2023) für Aftersales, OES (Original Equipment Service), Remanufacturing, Feld-Eskalation und Lieferanten-Absicherung. Baustein 5 analysiert den Einzelfall am Teil, Baustein 6 auditiert die Prozesse, die den Fall entstehen, durchrutschen oder unbehandelt eskalieren ließen.
* **Die vier Praxis-Modi:**

| Modus | Name | Prozesselemente |
| :--- | :--- | :--- |
| 1 | Potenzialanalyse (vor Vergabe/Nominierung) | P1 |
| 2 | Aftersales- & Service-Audit | P7 |
| 3 | Anlassbezogenes Audit nach 0-km-/Feld-/Regress-Befund | P6 + P7 |
| 4 | Vollständiges Prozessaudit | P2 bis P7 |

* **Kernmechanismen:**
  * Bewertungslogik mit Punkteskala 0/4/6/8/10/n.b., Erfüllungsgrad je Prozesselement, Einstufung A/B/C und automatischen Abstufungsregeln (Prozesselement unter 80 % bzw. unter 70 %, `[*]`-Frage mit 4 oder 0 Punkten). Jede Einstufung ist nur mit ausgeschriebenem Rechenweg gültig.
  * Turtle-Profil je Prozess, Prüffokus-Checklisten für die Cluster Aftersales-Service, OES, Remanufacturing, Feld-Eskalation und Lieferanten-Absicherung.
  * Lückenlose Deshalb-Probe bei jeder Abweichung und Poka-Yoke-Maßnahmenhierarchie (organisatorische Maßnahmen werden nicht anerkannt), Wirksamkeitsnachweis im Nachaudit.
  * Striktes Privacy-Gate und Status-Tags `[FAKT]`, `[AUDIT-BEFUND]`, `[CAD-VORBEHALT]`, `[OFFENER PRÜFPUNKT]`.
* **Norm-Hinweis:** Der Originalfragenkatalog des VDA-Bandes ist nicht Bestandteil dieser Suite. Wortlaut, Nummerierung und `[*]`-Markierung sind dem lizenzierten Originalband zu entnehmen. Die Norm-Parameter stehen im Norm-Abgleich-Register (`NP-01` bis `NP-10`) und sind vor dem ersten produktiven Audit abzugleichen.
* **Rolle in der Suite:** Liefert Prozessbefund, Einstufung und Rückkopplung an die Bausteine 1 bis 5 und nimmt optionale Auslöser von Baustein 7 (Prozessbefund bei Gate-Umgehung) auf. Ersetzt weder Gate-Blocker noch Freigaben der Partner-Bausteine. Ein Audit-Befund dient als Evidenz und löst keinen automatischen Gate-Reset in Baustein 7 aus.

### 7. `aftersales-homologation-architect` (Aftersales-Homologation & Crash-/Hardware-Gate)
* **Fokus:** Absicherung von Reparaturverfahren mit Crash-, Hochvolt-, ADAS-/Software- oder D-Teile-Bezug, bevor sie in die Werkstatt dürfen (`SOP` bis `EOP + 10 Jahre`).
* **Workflow:** H0 Scope und Klassifikation, H1 Verfahrensdossier, H2 Absicherungsstufe, H3 Crash-/Hardware-Gate, H4 Domänen-Gates, H5 Übergabe an Baustein 4, H6 Feldüberwachung und Reset.
* **Kernmechanismen:**
  * Absicherungsstufen S0 bis S5 (von „nicht crashrelevant“ über CAE-Delta, Prüfkörper, Komponente/Teilstruktur und Schlitten bis Gesamtfahrzeug-Crash) mit Entscheidungsmatrix (K1–K11, R0–R11, Auffangregel fail-closed) und Aufwärtsregel. Die Matrix gilt als Entwurf bis zur Freigabe-ID der Crash-Abteilung.
  * Gate-Status `GESPERRT` (Standard), `FREIGABE-ANGEFORDERT`, `ENTSPERRT-NR`, `ENTSPERRT-CAE` (nur Delta), `ENTSPERRT-HW`, `ZURÜCKGESETZT`, gebunden an Verfahrens-Version, Modell, Variante, Bauzustand und Werkstatt-Flag.
  * Funktionstrennung: Baustein 7 setzt `ENTSPERRT-*` nie selbst, sondern nur auf Basis einer `CG-ID`-Entscheidung der Crash-Abteilung.
  * Gate-Register HG-1 bis HG-10, darunter D-Teile-Portal-Sperre und Diagnose-vor-Tausch-Gate.
  * Domänen: Trennschnitt und Fügeverfahren, HV/BEV-Batteriegehäuse, ADAS/Sensorik/Software, D-Teile und Rückverfolgbarkeit.
  * Reset nur auf belegter Basis (Tag `[HYPOTHESE – HOMOLOGATION PRÜFUNG LÄUFT]`). Unbelegter Sicherheitsverdacht geht an die Produktsicherheit, nicht in den automatischen Reset.
* **Norm-Hinweis:** Der Skill enthält keine Norm-, Regelungs- oder Gesetzesangaben. Rechtsgrundlagen und offene Punkte stehen im Norm-Abgleich-Register (`NH-01` bis `NH-17`) und sind projektspezifisch mit Crash-Abteilung, Produktsicherheit und Legal abzugleichen.
* **Rolle in der Suite:** Entscheidet Gate, Absicherungsstufe und Reset. Nimmt Verfahrenskandidaten aus den Bausteinen 2 und 3 und Feldbefunde aus Baustein 5 auf, übergibt Gate-Status an Baustein 4 und eskaliert an Baustein 1.

---

## Regelkreis & Schnittstellenlogik B1–B7

Die sieben Bausteine bilden einen geschlossenen Regelkreis. Jede Übergabe trägt Status-Tags, Hypothesen werden nie als Fakt übergeben, und alle Übergaben sind anonymisiert.

| Von → Nach | Auslöser | Übergabe |
| :--- | :--- | :--- |
| 2 → 1 | Gate-Verzug kritischer A-Teile, RCAR-Kostendeckel überschritten, fehlgeschlagener `[FAKT-SERIE]`-Versuch vor RG5 | Abweichungsbild (Y), Start in Phase 0 DEFINE |
| 2 → 3 | 0 %-Infrastruktur-Abdeckung im Servicenetz | Sofort-Trigger |
| 2 → 4 | Gate RG4 | Freigegebene Verfahren (`[FAKT]`), ET-Bauzustände, Stufe-B/C-Werkzeuge |
| 3 → 1 | Verfahrens-Falsifikation fehlgeschlagen, wiederholter CAE-Delta-Reset, Gate-Blocker ohne geklärte Ursache | Abweichungsbild (Y), Phase 0 DEFINE |
| 3 → 4 | De-Eskalation nach Phase 5 | Verifizierte Verfahren, `Training-Order-ID` |
| 3 → 5 | Altteile und Feldmeldungen aus der Task-Force-Phase | Hand-over-Paket (anonymisiert) |
| 4 → 1 | Stop-Gate im Rollout, wiederkehrende Reklamationen nach SOP | Abweichungsbild (Y), Phase 0 DEFINE |
| 4 → 2 / 3 / 5 | Pilot-Abweichungen / Infrastruktur-Sprengung / Gewährleistungsfall | Gate-Neubewertung / Eskalations-Brücke / reale AW (`[FAKT]`) |
| 5 → 1 | Cluster, Befundklasse B, Deshalb-Probe nicht bestanden, `NTF-OFFEN` nach Eskalationsstufe 3 | Handover-Paket (DMAIC-Phase 0, 8D D1–D3) |
| 5 → 2 / 3 / 4 | Regress-Muster je Lieferant / Feldausfall eines Verfahrens / NTF-Klasse „Diagnose/Werkstatt“ | SLA-Schärfung / Status-Reset `[HYPOTHESE – FELDAUSFALL PRÜFUNG LÄUFT]` / Diagnose-Rückkopplung, NTF-Risiko-Flag-Daten, Fehlanreiz-Befund |
| **5 → 6** | Cluster, Befundklasse B, `NTF-OFFEN` nach Stufe 3, Regress-Muster, Brüche in Chain-of-Custody | Auslöser für das anlassbezogene Audit (Modus 3, P6 + P7) |
| **6 → 5** | Prozessbefunde zur Fallkette | Ergänzende Evidenz für Verursacher-Zuordnung und Regress-Dossier, Härtung der Sperren. Befunde aus Baustein 5 bleiben unverändert |
| **6 → 1** | Deshalb-Probe nicht abschließbar bei messbarem Y, Rückfall im Nachaudit, Prozesselement unter 70 % | Handover-Paket, Start in Phase 0 DEFINE |
| **1 → 6** | Poka-Yoke-Maßnahme aus A3 umgesetzt | Anlassbezogenes Nachaudit zur Wirksamkeitsprüfung |
| **6 ↔ 2** | Potenzialanalyse (Modus 1), Befunde P2–P5, Reifegrad-Nachweis für RG-Gates | Gate-Neubewertung, SLA-Schärfung, FMEA-Rückkopplung (S/O/D). Rück: RG-Status, FMEA, PPF, SLAs als Auditevidenz |
| **6 ↔ 3** | 0-km-/Feld-Eskalation Stufe 3/4, Infrastruktur- und Eskalationsdefizite | Trigger Modus 3 und Task-Force-Kopplung. Rück: Fertigungs-/Prüf-/Infrastruktur-Befunde zu Track-A/B-Verfahren (`[HYPOTHESE – AUDIT-BEFUND PRÜFUNG LÄUFT]`) |
| **6 ↔ 4** | Service-Audit P7, Befunde zu Ersatzteil-Chargen, Diagnose-Leitfäden, Level-Zertifizierung, Arbeitswerten | Chargen-Sperre-Antrag (Entscheidung im ERP durch Baustein 4), Leitfaden-Redline, Zertifikats-Kopplung, AW-Nachmessung. Rück: Pilot-Ergebnisse, reale AW, Zertifizierungsstatus |
| **2 → 7** | Verfahrenskandidat mit Crash-, HV-, ADAS-/Software- oder D-Teile-Bezug, Gate RG3 | Verfahrenskandidat, RG-Stand, Variantenumfang, Lieferanten-SLAs |
| **7 → 2** | Belegter Terminkonflikt der Hardware-Absicherung, fehlender Homologationsnachweis vor RG6 | Gate-Neubewertung, Anforderung an den RG-Plan |
| **3 → 7** | Verfahrenskandidat Track A/B mit bestandenem Prüfverfahren, CAE-Ergebnis, CAE-Delta-Reset | Verfahrensdossier (`[FAKT]` oder `[CAD-VORBEHALT]`). Das B3-Prüfverfahren ist notwendig, ersetzt das B7-Gate nicht |
| **7 → 3** | Gate verweigert, Stufe erhöht, CAE nicht korreliert, Werkstatt-Flag nicht ausreichend | Nachweisanforderung, Stufe, Flag |
| **7 → 4** | Gate `ENTSPERRT-*` oder Reset | Gate-Status-Paket (`CG-ID`, Verfahrens-Version, Flag). Baustein 4 setzt Freigabe bzw. Sperre technisch um |
| **4 → 7** | Pilot-Abweichung mit Homologationsbezug | Rückkopplung, Gate-Neubewertung |
| **5 → 7** | Fall-Weiche Achse 4 `BELEGT`: belegter Befund mit Verfahrensbezug und Sicherheitsrelevanz | Handover-Paket Sicherheit (anonymisiert), parallel zur Übergabe an Baustein 1 |
| **7 → 5** | Verfahrensbezug eines Feldfalls ist zu klären | Prüfumfang-Hinweis (Fehlermodus, Verfahrens-Version, Prozessdaten, `CG-ID`). Den Prüfplan legt Baustein 5 selbst fest |
| **5 → Produktsicherheit** | Fall-Weiche Achse 4 `VERDACHT` (unbelegter Sicherheitsverdacht) | Eskalationshinweis, Hotline-Pflichtfreigabe als Containment-Option. Kein automatischer Reset |
| **7 ↔ 1** | Deshalb-Probe nicht abschließbar, wiederholter Gate-Reset ohne geklärte Ursache / abgeschlossenes A3-Protokoll | Handover-Paket, Phase 0 DEFINE / Neubewertung des Verfahrens. Das A3-Protokoll entsperrt kein Gate |
| **7 → 6** | Optional: Prozessbefund bei Gate-Umgehung mit Fall-/Befund-Referenz | Auslöser für Modus 3. Der Audit-Befund ist Evidenz und löst keinen automatischen Gate-Reset aus |

**Gemeinsame Schnittstellenregeln:**
* Ein Audit-Ergebnis aus Baustein 6 ist ein Nachweis, kein Ersatz für Gate-Blocker, Freigaben oder Entscheidungen der Partner-Bausteine.
* Als Absicherung zählen nur harte technische oder systemische Riegel. Training nur als `Training-Order-ID` mit IT-Kopplung und nie als alleinige Maßnahme.
* Reale Arbeitswerte entstehen ausschließlich im Werkstatt-Pilot (Baustein 4), nie im Audit.
* Gate, Reset und Absicherungsstufe von Reparaturverfahren mit Crash-, HV-, ADAS-/Software- oder D-Teile-Bezug entscheidet ausschließlich Baustein 7. Ein automatischer Reset erfolgt nur auf belegter Basis, nie auf Annahme.

---

## Repository-Struktur

```text
end-to-end-automotive-claude-skills/
├── LICENSE
├── README.md
├── End-to-End_Automotive_Suite_v2.3.png
├── dmaic-root-cause-architect/
│   ├── LICENSE
│   ├── README.md
│   ├── SKILL.md
│   ├── 6M_KATALOG.md
│   └── A3_PROTOKOLL_VORLAGE.md
├── vda-kickoff-sla-architect/
│   ├── SKILL.md
│   └── references/
│       ├── REVERSIBILITAETS_CHECKLISTE.md
│       └── SLA_KICKOFF_VORLAGE.md
├── aftersales-tech-leap-architect/
│   ├── SKILL.md
│   └── references/
│       ├── escalation_briefing_global_training.md
│       ├── level3_workshop_audit.md
│       └── milestone_gate_checklist.md
├── workshop-readiness-architect/
│   ├── SKILL.md
│   └── references/
│       ├── GLOBAL_ROLLOUT_MATRIX.md
│       └── PILOT_AW_VALIDIERUNG.md
├── warranty-audit-architect/
│   ├── SKILL.md
│   └── references/
│       ├── SCHADTEIL_BEFUNDBERICHT.md
│       ├── NTF_AUDIT_PROTOKOLL.md
│       ├── LIEFERANTEN_REGRESS_DOSSIER.md
│       ├── VERURSACHER_KOSTEN_MATRIX.md
│       ├── HANDOVER_DMAIC.md
│       └── HANDOVER_HOMOLOGATION.md
├── vda-63-process-audit-architect/
│   ├── SKILL.md
│   └── references/
│       └── vda63_aftersales_checklists.md
└── aftersales-homologation-architect/
    ├── SKILL.md
    └── references/
        ├── CRASH_HARDWARE_ENTSCHEIDUNGSMATRIX.md
        ├── TRENNSCHNITT_FUEGEVERFAHREN_CHECKLISTE.md
        ├── HV_BEV_REPARATUR_HOMOLOGATION_CHECKLISTE.md
        ├── ADAS_SENSORIK_SOFTWARE_CHECKLISTE.md
        ├── D_TEILE_RUECKVERFOLGBARKEIT_CHECKLISTE.md
        └── HOMOLOGATION_REGISTER_UND_HANDOVER.md
```

---

## Nutzung in Claude (Plugins / Projects)

1. Den gewünschten Skill-Unterordner (z. B. `aftersales-homologation-architect/`) inklusive `SKILL.md` und `references/` als `.zip`-Archiv komprimieren.
2. In Claude unter **Plugins** (bzw. *Projects / Skills*) das `.zip`-Archiv hochladen.
3. Den Skill im Chat per Namen aufrufen oder ein konkretes Fahrzeug-/Qualitäts-, Audit- oder Homologations-Szenario vorgeben.
4. Für Baustein 6 liegt der lizenzierte VDA-6.3-Originalband (4. Auflage 2023) bereit. Ohne ihn arbeitet der Skill nur mit den eigenen Prüffokus-Leitfragen und liefert kein normkonformes Audit.
5. Für Baustein 7 sind die Freigabe der Entscheidungsmatrix durch die Crash-Abteilung und die Klärung der Punkte `NH-01` bis `NH-17` Voraussetzung für den produktiven Einsatz. Bis dahin gilt die Matrix als Entwurf, Gates bleiben `GESPERRT`.
