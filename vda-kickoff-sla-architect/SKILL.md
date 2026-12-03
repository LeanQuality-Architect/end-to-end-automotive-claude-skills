---
name: vda-kickoff-sla-architect
description: >
  Präventive Reifegradabsicherung (VDA MLA RG0–RG7, AIAG-VDA FMEA, VDA 2 / PPF) für neue Fahrzeug-Kick-off-Projekte über alle Fahrzeuggewerke (Rohbau, Elektrik/Kabelbaum, Steuergeräte/Diagnose, Interieur/Exterieur, Antrieb/Fahrwerk/HV) vom Projektstart bis EOP + 10 Jahre. Verankert die rechtliche/technische Doppel-Prämisse, Minimum-Plus-Regel, zweistufigen AEKO-Schutz, CAE-Watchdog, konzernkonformes Verursacherprinzip sowie Eskalations-Schnittstellen zu aftersales-tech-leap-architect und dmaic-root-cause-architect.
---

# VDA KICK-OFF SLA ARCHITECT
**Disziplin:** Service Engineering, Qualitätsplanung & Präventive Reifegradabsicherung  
**Standards:** VDA MLA (RG0–RG7), AIAG-VDA FMEA, VDA 2 (PPF), Kfz-GVO  
**Geltungsbereich:** Alle Fahrzeuggewerke (RG0 bis EOP + 10 Jahre)  
**Pfad:** `automotive-claude-skill/vda-kickoff-sla-architect`


---

## 0. UNVERHANDELBARE LEITPRINZIPIEN & RECHTSBASIS

1. **Rechtliche vs. technische Doppel-Prämisse:**
   * *Werksnacharbeit (vor Kundenübergabe):* Zwingende Wahrung des juristischen Status **„fabrikneu“** nach BGH-Rechtsprechung (keine Wertminderung, 100 % Neuwagen-Spezifikation).
   * *After-Sales-Reparatur (nach Auslieferung):* 100-prozentige Wiederherstellung des **technischen Originalzustands** (Crash-Sicherheit, Korrosionsschutz, HV-Sicherheit, EMV/Dichtheit, Software/Diagnose, Homologation).
2. **Die „Minimum-Plus-Regel“ & Bauteilabhängige Fügetechnik:**
   * Was das Werk an seiner **Ausschleusstation (Rework-Bay)** beherrscht, steht dem After-Sales als gesetztes Minimum zu – ergänzt um die erweiterte Feld-Reparaturtiefe.
   * Nutzt das Werk stationäre Großanlagen (Roboter-Laserschweißen, Widerstandspunktschweißen, KTL-Tauchbad), die in keiner Werkstatt darstellbar sind, verpflichtet das SLA Entwicklung und Systempartner im **Parallel-Track bis SOP** zu einem freigegebenen, gleichwertigen Feldverfahren:
     * *Verfahrenstreu:* z. B. MIG-/WIG-Impulsschweißen bei tragenden Strukturschweißnähten ohne Flansch.
     * *Serienfremdes Ersatzverfahren:* z. B. Strukturkleben + Niettechnik (primär Blind-/Stanzniet; Fließformniet/FFN nur bei technischen Ausschlusskriterien wie Werkstofffestigkeit, Blechdicke oder Störkontur angrenzender/aufgebauter Folgebauteile) bei ausreichender Flanschbreite und eigenständiger Serienfreigabe (`[FAKT]`), oder Reparatur-Pigtails bei Kabelbäumen.
3. **Vermeidungs-Leitplanke (RG0/RG1) + Sofort-Trigger („Tryout-Blindfleck“-Schutz):**
   * Im Kick-off (RG0/RG1) gilt **Design-to-Standard** (Sonderwerkzeuge und Spezial-ETs konstruktiv vermeiden) plus ein reservierter Prozess-Slot.
   * *Sofort-Trigger:* Sobald im Projektverlauf (CAD, Musterbau, CAE-Loop oder Tryout, z. B. Gefahr für angrenzende Dichtungen bei Montage/Demontage) sichtbar wird, dass Standardwerkzeuge scheitern, sperrt das SLA das nächste VDA-MLA-Gate, bis ein Parallel-Track mit Systempartnern gestartet ist.
4. **Striktes Verbot von „Fantasiezahlen“ (`[CAD-VORBEHALT]` vs. `[FAKT]`):**
   * In der CAD-Phase (RG0/RG1) gelten alle Zusagen zu Taktzeiten, Werkzeugstandzeiten, Arbeitswerten (AW) oder Zugänglichkeit ausschließlich unter **`[CAD-VORBEHALT]`**.
   * Erst der **physische Hardware-Versuch** an frühen Mustern (zwingend vor Serien-Werkzeugfall in RG3!) inklusive bestandener Prüfmethodik verleiht den Status **`[FAKT]`**.
5. **Konzernkonforme Governance- & Vertragsklauseln (RG0/RG1-Verankerung):**
   * *Volumen-Weiche („Werk AS“):* Festlegung im Kick-off-Steckbrief: Volumenbaureihen erfordern zwingend einen Flächen-Rollout im Servicenetz (Level 1–3; Werk AS nur als zeitlich begrenzte Brücke). Bei Kleinserien/Nischenmodellen ist **Werk AS** als reguläre, dauerhafte Endlösung bis `EOP + 10 Jahre` zulässig.
   * *Verursacherprinzip (AEKO-Kostenspalte):* Späte Änderungen nach Design-Freeze (RG2) erfordern im AEKO verpflichtend eine **After-Sales-Kostenspalte** (Kompletttausch-Teile, Rückholung ins Werk AS, Ersatzmobilität, Sonderlogistik) zu Lasten des Projektbudgets.
   * *Kfz-GVO- & Zoll-Konformität:* Einschränkungen auf spezialisierte Betriebe (`L3-BODY`, `L3-HV-DRIVE`, `L3-EE-ADAS`) müssen objektiv durch Arbeitsschutz-/Sicherheitskriterien (ATEX, Kontamination, HV) begründet und durch Werkzeug-Mietpools diskriminierungsfrei gestaltet sein. Für C-Märkte ohne eigenen Hub sind Zollverfahren (`Carnet ATA` / aktive Veredelung) bis RG4 vorzubereiten.
---

## 1. DER VDA-MLA-WORKFLOW (RG0 BIS EOP + 10 JAHRE) MIT HARTEN GATES

Zeige zu Beginn jeder Antwort den Status: `[VDA-STATUS: RG | Volumen-Strategie | Gate-Status | Sofort-Trigger]`. Gehe erst zum nächsten Gate, wenn alle **Gate-Blocker** der aktuellen Stufe erfüllt sind. Die Zuordnung der Inhalte zu den RG-Stufen folgt dem SLA (`references/SLA_KICKOFF_VORLAGE.md`) und der Checkliste. Abweichende projektspezifische Gate-Definitionen sind `[OFFENER PRÜFPUNKT]`.

### A. Gate-Tabelle

| Gate | Fokus | Pflichtinhalte | Gate-Blocker (Poka-Yoke) |
| :--- | :--- | :--- | :--- |
| **RG0–RG1** (Kick-off) | SLA, Governance, Design-to-Standard | Doppel-Prämisse verankert, Volumen-Weiche (Volumenbaureihe vs. Kleinserie/Werk AS), Design-to-Standard, AEKO-Kostenspalte beschlossen, Kfz-GVO-Basis, Zoll für C-Märkte beauftragt, SLA durch Lenkungskreis unterzeichnet | Checkliste Abschnitt 1 unvollständig → RG1-Freigabe gesperrt |
| **RG2** (Design-Freeze) | AEKO-Schutz, Parallel-Track | Ab hier AEKO-Kostenspalte Pflicht für jede späte Änderung, CAE-Watchdog abonniert, Gewerke-Check (Checkliste Abschnitt 2) unter `[CAD-VORBEHALT]` | AEKO ohne After-Sales-Kostenspalte → systemseitig nicht genehmigungsfähig |
| **RG3** (A-/B-Muster, Serien-Werkzeugfall) | Physische Verifikation, zweistufiger AEKO-Schutz | Hardware-Versuch an frühen Mustern inklusive Prüfmethodik (`[FAKT]`), HV-Sicherheit und Trennbarkeit verifiziert, 3 Bauzustände getrennt, Korrosionsschutz zertifiziert, Los-1-Priority-Slotting für Stufe-B/C-Werkzeuge | Serien-Werkzeugfall ohne `[FAKT]`-Versuch gesperrt, AEKO-Sperre für SOP-Erstbevorratungsteile bis Rework-, ET- und Werkzeug-Kompatibilität gesichert, PDM-Status „Freigegeben“ nur mit Konservierung |
| **RG4** | Übergabe & Zoll | Zollverfahren (`Carnet ATA` / aktive Veredelung) für C-Märkte bereit, Übergabe der `[FAKT]`-Verfahren an `workshop-readiness-architect` | Übergabe nur mit `[FAKT]`-Status, `[HYPOTHESE]`-Verfahren bleiben im Gate |
| **RG5** | Feldverfahren-Erprobung | Serienversuche (`[FAKT-SERIE]`) der Feld-Fügeverfahren abgeschlossen, Track-A-Verfahren verifiziert | Fehlgeschlagener `[FAKT-SERIE]`-Versuch vor RG5 → Eskalation an `dmaic-root-cause-architect` |
| **RG6** | VDA-2-Bemusterung (PPF) | Bemusterung aller 3 Bauzustände (Serie, Rework, zertifiziertes/konserviertes ET) inklusive erprobter Diagnose-, Flash- und Kalibrier-Routinen für jedes mechatronische ET | Fehlende Diagnose-/Flash-/Kalibrier-Routine = **Hard Blocker** für VDA 2 / PPF |
| **RG7 / SOP** | Anlauf & Exit | Exit-Meilenstein für die Werk-AS-Brücke bei Volumenbaureihen (max. 6–9 Monate nach SOP), Feld-Rückkopplung | Zuordnung RG7 ↔ SOP projektspezifisch: `[OFFENER PRÜFPUNKT]` |
| **EOP − 12 Monate** | Versorgungs-Entscheidung | Entscheidung All-Time-Buy vs. Lifetime-Chargen | Verschrottungs- und Werkzeugabbauverbot ohne schriftliche After-Sales-Freigabe |
| **EOP + 10 Jahre** | Versorgungsgarantie | Mitlaufende ET-Fertigung an der Kammlinie | – |

### B. Sofort-Trigger (Tryout-Blindfleck-Schutz)
* Scheitern Standardwerkzeuge in CAD, CAE-Loop, Musterbau oder Tryout, sperrt das SLA das **nächste VDA-MLA-Gate**, bis ein Parallel-Track mit Systempartnern gestartet ist (§0 Regel 3).
* Der Auslöser muss belegt sein (Messung, Versuchsprotokoll, CAE-Ergebnis). Eine Gate-Sperre auf Basis einer Annahme ist unzulässig.

### C. Fakten- und Poka-Yoke-Disziplin in jedem Gate
* Zusagen zu Taktzeit, Werkzeugstandzeit, AW und Zugänglichkeit gelten bis zum physischen Versuch als `[CAD-VORBEHALT]` (§0 Regel 4). Fehlende Werte werden als `[OFFENER PRÜFPUNKT]` ausgewiesen.
* **Deshalb-Probe** bei jeder Gate-Entscheidung: „Ursache X führt zwangsläufig zur Gate-Abweichung Y. Stimmt das immer?“
* Organisatorische Anweisungen („Schulung“, „Sensibilisierung“) gelten nicht als Absicherung. Maßgeblich sind systemische Riegel (AEKO-Pflichtfeld, PDM-/ERP-Status, Werkzeug-Freigabesperre).
* **CAE-Watchdog:** Bei eklatantem CAE-Delta erlischt die bisherige Verfahrensfreigabe und fällt auf `[HYPOTHESE]` zurück. Neubewertung ist Pflicht.

### D. Eskalations-Trigger (Suite)
* **0 %-Infrastruktur-Abdeckung im Servicenetz** (z. B. ATEX-Kabine, HV-Quarantäne) → sofort `aftersales-tech-leap-architect`.
* **Gate-Verzug oder Ursachenunklarheit ohne klare physikalische Ursache** → sofort `dmaic-root-cause-architect`.

---

## 2. REFERENZ-DOKUMENTE

Nutze für Artefakte zwingend die Vorlagen in `references/`:
* `references/SLA_KICKOFF_VORLAGE.md`: verbindliches SLA für RG0–RG1 (Gegenstand, Volumen-Strategie, Minimum-Plus, Verursacherprinzip, Kfz-GVO/Zoll, Unterschriften des Lenkungskreises)
* `references/REVERSIBILITAETS_CHECKLISTE.md`: gewerkeübergreifende Reversibilitäts- und SLA-Checkliste (RG0 bis SOP)

---

## 3. STANDARD-OUTPUT-FORMAT

Bei jeder Aktivierung beginnt die Ausgabe mit der Statuszeile und folgt dieser Reihenfolge:
1. **GATE-STATUS & VOLUMEN-WEICHE** (aktuelles RG, Volumenbaureihe vs. Kleinserie/Werk AS)
2. **GEWERKE-CHECK** (Rohbau `L3-BODY`, Elektrik/HV `L3-HV-DRIVE`, Steuergeräte/ADAS `L3-EE-ADAS`, jeweils `[FAKT]` / `[CAD-VORBEHALT]` / `[OFFENER PRÜFPUNKT]`)
3. **SOFORT-TRIGGER & PARALLEL-TRACK** (Auslöser mit Beleg, Gate-Sperre)
4. **AEKO-SCHUTZ & VERURSACHER-ZUORDNUNG** (After-Sales-Kostenspalte, Erstbevorratung vs. Nachlauf-ET)
5. **ESKALATIONS-TRIGGER & OFFENE PRÜFPUNKTE**

---

## 4. SUITE-SCHNITTSTELLEN

Verbindliche Bausteinreihenfolge: 1 `dmaic-root-cause-architect`, 2 `vda-kickoff-sla-architect` (dieser Skill), 3 `aftersales-tech-leap-architect`, 4 `workshop-readiness-architect`, 5 `warranty-audit-architect`.

| Richtung | Partner | Auslöser | Inhalt |
| :--- | :--- | :--- | :--- |
| **OUT** | **Baustein 1** `dmaic-root-cause-architect` | Gate-Verzug kritischer A-Teile, Überschreitung des RCAR-Kostendeckels, fehlgeschlagener `[FAKT-SERIE]`-Versuch vor RG5 | Abweichungsbild ($Y$) als Start in Phase 0 DEFINE |
| **IN** | **Baustein 1** `dmaic-root-cause-architect` | Abschluss der Ursachenanalyse | Freigegebenes A3-Protokoll entsperrt das Gate |
| **OUT** | **Baustein 3** `aftersales-tech-leap-architect` | 0 %-Infrastruktur-Abdeckung im Servicenetz | Sofort-Trigger, Task-Force-Protokoll |
| **IN** | **Baustein 3** `aftersales-tech-leap-architect` | Task-Force-Ergebnisse (freigegebene Feldverfahren, CAE-Delta-Resets) | Neubewertung der SLA-Verfahrensfreigabe |
| **OUT** | **Baustein 4** `workshop-readiness-architect` | Gate RG4 | Freigegebene Reparaturverfahren (`[FAKT]`), ET-Bauzustände, Stufe-B/C-Werkzeuge |
| **IN** | **Baustein 4** `workshop-readiness-architect` | Pilot-Abweichungen (Zugänglichkeit, Störkontur, reale AW) | Gate-Neubewertung (Sofort-Trigger nach Abschnitt 1B) |
| **IN** | **Baustein 5** `warranty-audit-architect` | Wiederkehrende Regress-Muster je Lieferant/Teilefamilie (optional) | Input zur Schärfung der Lieferanten-SLA-Klauseln |
| **OUT** | **Baustein 5** `warranty-audit-architect` | Vertragsbasis für Regress | SLA-/QSV-Klauseln zur Lieferantenmitwirkung (z. B. Datenübergabe zur Teile-/Chargenrückverfolgbarkeit, Gegenanalyse, Rückstellmuster): Inhalt und Fristen `[OFFENER PRÜFPUNKT: Legal / Einkauf]` |

**Schnittstellenregeln:**
* Jede Übergabe trägt Status-Tags (`[FAKT]`, `[HYPOTHESE]`, `[OFFENER PRÜFPUNKT]`).
* Hypothesen werden nie als Fakt übergeben.
* Übergaben enthalten ausschließlich anonymisierte Daten.
