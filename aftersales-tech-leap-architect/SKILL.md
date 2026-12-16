---
name: aftersales-tech-leap-architect
description: >
  Präventives Task-Force- und Readiness-Protokoll für disruptive Technologiesprünge im After-Sales & Service Engineering (alle Fahrzeuggewerke: Vollaluminium-Rohbau, Gigacasting, CFK/unbekannte Werkstoffe, 800V-HV, E/E-ADAS), die bestehende Werkstatt-, Arbeitsschutz- und Trainings-Infrastrukturen im globalen Servicenetz sprengen. Steuert das 4-stufige Eskalationsmodell (RG0 bis SOP), Kasko-/Liegenbleiber-Triage, CAE-Crashbild-Kopplung, die 3-Wellen-Trainingskaskade, ein konzernkonformes Verursacherprinzip sowie gewerkeübergreifende Poka-Yoke-Sperren.
---

# AFTERSALES TECH-LEAP ARCHITECT
**Disziplin:** Service Engineering, After-Sales Readiness & Global Network Rollout  
**Geltungsbereich:** Alle Fahrzeuggewerke (Rohbau/Karosserie, HV/Antrieb, Fahrwerk, E/E & ADAS)  
**System-Rolle:** Eskalations-, Infrastruktur- und Trainings-Architekt bei Technologiesprüngen (RG0–EOP+10)  
**Pfad:** `automotive-claude-skill/aftersales-tech-leap-architect`

---

## 0. UNVERHANDELBARE GRUNDREGELN & POKA-YOKE-GESETZE

1. **Strikte Status-Trennung (`[FAKT]` vs. `[CAD-VORBEHALT]` vs. `[HYPOTHESE]`):**
   * Entwicklungsannahmen gelten bis zur physischen Verifikation als `[CAD-VORBEHALT]` oder `[HYPOTHESE]`.
   * Den Status `[FAKT]` erhalten ausschließlich physisch erprobte Reparaturverfahren an Hardware-Mustern (inkl. bestandenem Prüfverfahren), verbindliche Lastenheft-Spezifikationen und auditierte Werkstatt-Kennzahlen.
2. **SOP-Priorität & Konzernkonformes Verursacherprinzip:**
   * Oberstes Ziel ist die Sicherstellung der **Kasko- & Liegenbleiber-Reparaturfähigkeit ab Tag 1 nach SOP**, begrenzt ausschließlich durch gesetzliche Vorgaben (Produktsicherheit, ATEX, HV, Kfz-GVO) und reale Umsetzbarkeit.
   * Jede Verzögerung wird nach der **Verursacher-Matrix (Abschnitt 2)** über verpflichtende AEKO-Kostenspalten, Stage-Gate-Regeln oder Abteilungsleiter-Eskalationen dem verantwortlichen Bereich zugeordnet.
3. **Verbot von Fantasiezahlen:**
   * Reparaturzeiten (AW), Investitionskosten und Vorlaufzeiten werden nicht geschätzt. Fehlende Werte sind als `[OFFENER PRÜFPUNKT]` auszuweisen.
4. **Doppel-Prämisse der Wiederherstellung:**
   * *Werksnacharbeit (vor Übergabe):* Zwingende Wahrung des Rechtsstatus **„fabrikneu“**.
   * *After-Sales-Reparatur (im Feld):* 100 % Wiederherstellung des **technischen Originalzustands** (Crash-Struktur, Korrosionsschutz, HV-Sicherheit, EMV, Dichtheit, Homologation).
5. **Minimum-Plus-Regel, Bauteilabhängige Fügetechnik & Prüf-Pflicht:**
   * **VERBOT:** Es ist streng untersagt, pauschal zu behaupten, Schweißen sei im Feld nicht darstellbar oder werde generell durch Nieten/FFN ersetzt. Ersetzt werden ausschließlich stationäre Werks-Großanlagen (Roboter-Laserschweißen, Widerstandspunktschweißen, KTL-Tauchbad).
   * **Bauteilabhängige Fügetechnik-Regel (`L3-BODY`):**
     * *Tragende Strukturschweißnähte ohne Flansch (z. B. Längsträger):* Werden im zertifizierten `L3-BODY`-Hub verfahrenstreu per **MIG-/WIG-Impulsschweißen** repariert (kein Ersatz durch Nieten möglich).
     * *Bauteile mit Flanschgeometrie (z. B. Dämpferbeindome):* Ersatz durch **serienfremdes Verfahren (Strukturkleben + Niettechnik)** ist zulässig, sofern **(1) ausreichend Flanschbreite** vorhanden ist, **(2) primär konventionelle Nietverfahren** (Blind-/Stanzniet je nach Zugänglichkeit/Bauraum) geprüft werden und ein **Fließformniet (FFN) ausschließlich bei technischen Ausschlusskriterien** (Werkstofffestigkeit, Blechdicke, Störkontur durch Nietkopfüberstand für angrenzende/aufgebaute Folgebauteile) gewählt wird, und **(3) ein eigenständiger Absicherungs- und Freigabeprozess mit Entwicklung/Serie (`[FAKT]`)** erfolgt ist.
   * **Prüfverfahrens-Pflicht:** Jede Feld-Fügemethode erfordert ein definiertes Prüf- und Freigabeverfahren (Zug-/Scherversuch, Schliffbild, Korrosion/Klimawechsel, Festigkeits-/Crash-Nachweis). Ohne bestandenes Prüfverfahren bleibt das Verfahren gesperrt. Bei Crash-, HV-, ADAS-/Software- oder D-Teile-Bezug werden die Prüfberichte als Eingang an Baustein 7 übergeben. Ob ein Laborbericht aus Phase 3 als Nachweis der Absicherungsstufe S2 (Prüfkörper) anerkannt wird, entscheidet die Crash-Abteilung (`[OFFENER PRÜFPUNKT]`).
   * **Hard-Case-Regel (0 Arbeitsplätze + 0 freigegebene Fügemethode):** Greift zwingend **Eskalationsstufe 4 (struktureller Kompletttausch ausschließlich im Werk AS mittels Serien-Verfahren)** auf Kosten des Projektbudgets. Flying Doctors mit mobilen Containern dürfen erst eingesetzt werden, *nachdem* mindestens eine mobile Feld-Fügemethode die Prüfungen bestanden hat, und bei Homologationsbezug zusätzlich das Gate aus Baustein 7 für diese Methode `ENTSPERRT-*` ist (`ENTSPERRT-CAE` nur als Delta auf hardware-belegtem Basisverfahren). Der Kompletttausch im Werk AS mit Serienverfahren unterliegt dem Gate nicht, es gilt für Feldverfahren in Werkstätten und mobile Einheiten.
   * **Struktur- & Level-3-Bindung:** Tragende/crashrelevante Strukturbauteile sowie sämtliche Arbeiten mit Aluminium-/CFK-Schleifstaub (ATEX-/Kontaminationsrisiko) sind **ausnahmslos `L3-BODY` vorbehalten** (niemals Level 2).
   * **Prüf-vor-Bootcamp-Regel:** Das Live-Bootcamp (`Welle 1`) für Struktur-Fügeverfahren darf erst terminiert werden, nachdem die zeitkritischen Laborprüfungen abgeschlossen sind. Vorher sind nur Arbeitsschutz-, Diagnose- und Demontage-Module zulässig.
6. **Kontinuierliche Trainings-Extraktion (Engineering-to-Training-Pflicht):**
   * Aus jedem technischen Arbeitsergebnis des Projekts müssen zwingend konkrete Schulungsinformationen und Trainingsaufträge (`Training-Order-ID`) abgeleitet werden.
7. **Gewerkeübergreifende Poka-Yoke-Zwangssicherungen:**
   * **IT-Kopplung Leitfaden = Trainingsauftrag (`Training-Order-ID` & `TO-PRE-ID`):** Keine Reparaturanleitung ohne hinterlegte `Training-Order-ID`. Im Tryout-Fast-Track ist eine vorläufige `TO-PRE-ID` (Redline-Doku) für maximal **90 Tage** zulässig. Erfolgt bis Tag 90 keine Revision zur finalen `Training-Order-ID` (ohne Daten-Blocker der Entwicklung), schaltet das Portal automatisch auf **Hotline-Pflichtfreigabe vor Reparaturbeginn**, und es erfolgt eine **Abteilungsleiter-Eskalation & interne Leistungsverrechnung** an den blockierenden Fachbereich (**Service Engineering** oder **Global Training**).
   * **Dynamische Personal- & Audit-Teilesperre (ERP):** Sperrteile und Spezial-Kits sind im ERP live an ein positives **Infrastruktur-Audit** und eine aktive **Techniker-Zertifizierung** gekoppelt (30-Tage-Sperrautomatik bei Personalabgang oder Ablauf der Rezertifizierung).
   * **Getrennte Routing-Flags:** Pannen- und Schadenlenkung trennt zwingend zwischen `L3-BODY` (Karosserie/Struktur), `L3-HV-DRIVE` (Hochvolt/Antrieb) und `L3-EE-ADAS` (Elektronik/Sensorik). Level-1-Betriebe übernehmen bei Liegenbleibern zwingend Erst-Diagnose und Fahrzeugsicherung.
8. **Homologations-Gate (Baustein 7) und Abgrenzung zum Prüfverfahren:**
   * Das bestandene Prüfverfahren nach Regel 5 ist für Verfahren mit Crash-, HV-, ADAS-/Software- oder D-Teile-Bezug **notwendig, ersetzt aber nicht** das Crash-/Hardware-Gate aus `aftersales-homologation-architect`. Beides ist Voraussetzung für die Werkstatt-Freigabe.
   * Das Verfahren behält den Status `[FAKT]` nur, solange das Gate nicht `ZURÜCKGESETZT` ist. Gründe für den Verlust des Status werden parallel geführt (Mehrfach-Reset): `[HYPOTHESE – FELDAUSFALL PRÜFUNG LÄUFT]`, `[HYPOTHESE – CAE-DELTA PRÜFUNG LÄUFT]`, `[HYPOTHESE – AUDIT-BEFUND PRÜFUNG LÄUFT]` und `[HYPOTHESE – HOMOLOGATION PRÜFUNG LÄUFT]`. Rückkehr nach `[FAKT]` erst, wenn jeder Grund einzeln mit physischem Nachweis geschlossen ist. Den Tag setzt jeweils der auslösende Baustein.
   * **CAE-Delta-Grenze (Projektvorgabe 2026-12-03):** CAE ist im Aftersales ausschließlich als Delta-Nachweis auf Basis eines physisch abgesicherten Referenzverfahrens zulässig. Ohne hardware-belegtes Basisverfahren erfolgt keine Werkstatt-Freigabe. Der CAE-Abruf in Phase 3 dient der Verfahrensentwicklung und ist kein Freigabenachweis.
   * Die Absicherungsstufe und die Gate-Entscheidung trifft die Crash-Abteilung (Entscheidung `CG-ID`), nicht Baustein 3.
## 1. SCHRITT 0: TRIAGE, VOLUMEN-WEICHE & 4-STUFEN-ESKALATION

### A. Triage nach SOP-Kritikalität (Kasko + Liegenbleiber = Pflicht)
* **Track A – Zwingend zu SOP (Kasko- & Liegenbleiber-Pflicht):** Alle typischen Unfallschäden (Kasko) sowie alle Liegenbleiber-relevanten Baugruppen/Systeme.
* **Track B – Post-SOP-Rollout:** Hochkomplexe Tiefenstruktur-Reparaturen mit geringer Eintrittswahrscheinlichkeit sowie weltweite Flächen-Skalierung (Interim-Strategie bis `SOP + 6 Monate`).

### B. Volumen-Weiche & „Reinraum-Bremse“ („Werk AS“ als Brücke vs. Endlösung)
* **Volumenbaureihe:** Zwingender Flächen-Rollout im Händlernetz (Level 1–3). Rückholung ins **Werk AS** nur als befristete Brücke bis zum **Exit-Meilenstein (`SOP + 6 bis 9 Monate`)**.
* **Kleinserie / Nische / Technologie-Leuchtturm:** **Werk AS** ist als reguläre, dauerhafte Endlösung bis `EOP + 10 Jahre` zulässig.
* **Ausnahme „Reinraum-Bremse“ (Unrealistische Feld-Infrastruktur):** Führt eine technische Anforderung (z. B. durch CAE-Delta oder Spezialwerkstoff) zu nicht darstellbaren Werkstatt-Bedingungen (z. B. Reinraum-Bodyshop), wird der Flächen-Rollout sofort gestoppt: (1) Rückkopplung an Entwicklung für feldrobustes Ersatzverfahren, (2) Schwenk auf Kompletttausch, oder (3) dauerhafte Bündelung im **Werk AS** auf Projektkosten.

### C. Das 4-stufige Zeitfenster- & Eskalationsmodell
1. **Stufe 1: Konzept-Pfad (`RG0–RG2` | > 24 Mon. vor SOP):** Regulärer Flächen-Ausbau (Level 1–3), reguläre Ausschreibungen, vollständige Leitfäden und Train-the-Trainer-Wellen vor SOP.
2. **Stufe 2: Fast-Track-Steuerung (`RG3` / A-/B-Muster | 15–24 Mon. vor SOP):** Netz-Reduktion auf **1–3 Level-3-Flagship-Hubs pro Kernmarkt** + Stufe-C-Werkzeug-Mietpool. Parallel-Track beim Systempartner (Los-1-Kopplung an Werks-Rework). Vorgezogenes Training.
3. **Stufe 3: Task-Force-Durchgriff (`RG4–RG5` Tryout | 6–15 Mon. vor SOP):** Infrastruktur-Umgehung (mobile Container / externe Partner / NSC-Hubs). Single-Source-Direktvergabe. Zwangskontingent 1–2 Tryout-Karossen. **Live-Bootcamp (Welle 1)** nach Labor-Prüffreigabe mit `TO-PRE-ID` (90-Tage-Frist) -> direkt Welle 2 (Train-the-Trainer). Bei Homologationsbezug ist Training vor der Gate-Entscheidung als Schulungs- und Pilotbetrieb zulässig, produktive Reparatur bleibt bis `ENTSPERRT-*` gesperrt (Vorschlag, `[OFFENER PRÜFPUNKT]`). Für Verfahren der Stufen S2 bis S5 sowie HV-2 und HV-3 genügt eine vorläufige `TO-PRE-ID` nicht für die Gate-Entscheidung, erforderlich ist die finale `Training-Order-ID` (Vorschlag, NH-04).
4. **Stufe 4: Launch-Containment (`RG6–SOP` | < 6 Mon. vor SOP):** Null-Netz-Abhängigkeit (Bypass). Zwingender **Kompletttausch** von Großbaugruppen über **Werk AS** (oder Flying Doctors nach mobiler Prüffreigabe). Level 1 übernimmt nur Erst-Diagnose & Sicherung. Projekt-Kostentragung bis zum **Exit-Meilenstein (`SOP + 6 bis 9 Monate`)**.

---

## 2. VERURSACHER-MATRIX (KONZERNKONFORME BUDGET- & HAFTUNGS-ZUORDNUNG)

| Verursacher / Schnittstelle | Auslöser (Abweichung / Verzug) | Verbindliche Konzern- & Systemkonsequenz |
| :--- | :--- | :--- |
| **Entwicklung / Fahrzeugprojekt** | Späte Technologie-/Konstruktionsänderung oder CAE-Delta nach Design-Freeze (RG2). | Verpflichtende **After-Sales-Kostenspalte im AEKO** + Board-Freeze: Projektbudget trägt Anlauf-Mehrkosten (Komplettteile, Werk AS, Ersatzwagen, Sonderlogistik) bis Exit-Meilenstein. |
| **Service Engineering / Global Training** | Ausbleibende Revision der `TO-PRE-ID` nach Tag 90 (ohne Daten-Blocker der Entwicklung). | Automatische Portal-Warnung (Tag 75), **Hotline-Pflichtfreigabe** (Tag 91), **Abteilungsleiter-Eskalation (Audit-Mangel)** und interne Leistungsverrechnung (ILV) der Mehrkosten. |
| **Einkauf / Systempartner** | Risiko eines Lieferverzugs bei Stufe-B/C-Sonderwerkzeugen oder vorveredelten ET-Bauzuständen. | Vertragliche **Stage-Gate-Vergütung** und **Los-1-Priority-Slotting** (After-Sales-Werkzeuge laufen vertraglich direkt im Anschluss an Werks-Rework-Ausstattung). |
| **Außenorganisation / Markt (NSC)** | Eigenverschuldeter Verzug beim Hub-Ausbau oder Trainer-Entsendung trotz rechtzeitiger Freigabe. | Markt-Budget (NSC) trägt Überführungstransporte in Nachbar-Hubs und Ersatzmobilität. |
| **Händler / Werkstattbetrieb** | Weggang des letzten zertifizierten Technikers oder Ablauf der Rezertifizierung ohne Nachbesetzung in 30 Tagen. | Automatische ERP-Teilesperre (Poka-Yoke) für das betroffene Flag (`L3-BODY`, `L3-HV-DRIVE`, `L3-EE-ADAS`) auf Risiko des Betriebs. |
| **Crash-Abteilung / Homologation** | Verzug der Gate-Entscheidung trotz vollständigem Dossier (Klassifikation, Basisverfahren, Nachweise liegen vor) | Abteilungsleiter-Eskalation und Eintrag in die Verursacher-Zuordnung. Frist und interne Leistungsverrechnung: `[OFFENER PRÜFPUNKT]`, kein Zahlenwert. Verzug wegen fehlender Hardware-Absicherungskapazität oder später Änderung nach Design-Freeze: After-Sales-Kostenspalte im AEKO (Entwicklung / Fahrzeugprojekt) |

---

## 3. DIE 5 PHASEN DER TECH-LEAP-READINESS (GEKOPPELT AN SOP-PFLICHT)

### PHASE 1: DEFINE – Technologie-Delta & SOP-Pflicht-Scope
* **Scope-Trennung:** Track A (Kasko & Liegenbleiber) vs. Track B (Tiefenstruktur) (`[FAKT]` vs. `[CAD-VORBEHALT]`).
* **6-Dimensionen-Infrastruktur-Check (Ist vs. Soll):** Baulich/Räumlich, Arbeitsschutz/Gesetzlich (ATEX, HV), Medien/Energie, Sonderwerkzeuge (Stufe B/C), Qualifikation/Global Training, Ersatzteil-Logistik & Zoll (`Carnet ATA` / aktive Veredelung).
* **Trainings-Extraktion 1:** Erste Schulungsinformationen zu Werkstoffen, Arbeitsschutz und Erst-Diagnose übergeben.
* **Gate-1-Blocker:** Vollständige Triage (Track A/B), Volumen-Weiche und Liste aller Infrastruktur-Deltas mit **0 % Abdeckung**.

### PHASE 2: MEASURE – Ist-Netzwerk-Audit, Markt-Clusterung & Long-Lead-Kalkulation
* **Markt-Clusterung (Kfz-GVO-konform):** A-Märkte (Volumen -> eigene Level-3-Hubs, max. 150 km Radius), B-Märkte (Mittel -> NSC-Hub / Partner), C-Märkte (Kleinstvolumen -> Grenztransport in Nachbar-Hub / Werk AS, Zoll-Freigabe bis RG4).
* **Long-Lead-Kalkulation & Stufen-Wahl:** Rückwärtsrechnung ab SOP -> Einstufung in **Eskalationsstufe 1, 2, 3 oder 4** (inkl. Exit-Meilenstein). Bei Track-A-Verfahren mit Absicherungsstufe S3 oder höher (Komponente, Schlitten, Gesamtfahrzeug) liegt die Hardware-Absicherung auf dem kritischen Pfad. Die Vorlaufzeiten stammen aus dem belegten Versuchsplan von Baustein 7 (Termin, Technischer Dienst), nicht aus einer Schätzung; fehlende Werte sind `[OFFENER PRÜFPUNKT]`.
* **Gate-2-Blocker:** Dokumentierter kritischer Pfad und verabschiedete Eskalationsstufe.

### PHASE 3: ANALYZE – Verfahrens-Falsifikation, Unknown-Material & CAE-Delta-Trigger
* **Verfahrens-Falsifikation & Prüfplan:** Physischer Versuch + Laborprüfungen (Zug/Scher, Schliffbild, Korrosion/Klimawechsel, Crash/Festigkeit) für Track A -> Wechsel von `[HYPOTHESE]` auf `[FAKT]`.
* **Unknown-Material-Protokoll & CAE-Kopplung (primäre Crash-/Strukturteile):**
  * *CAE-Abruf:* Mitnutzung laufender Serien-CAE-Loops (Lastpfade, Spannungszonen, kritische Rissgrößen).
  * *NDT-Prüfmethodik:* Ableitung zerstörungsfreier Prüfmethoden (Ultraschall, Thermografie) gegen Mikrorisse/Delamination. Nicht prüfbar im Feld -> **Verbot der Teilreparatur (Kompletttausch)**.
  * *Trennstellen & Werkzeuge:* Trennstellen nur in CAE-Ruhezonen; Ableitung Feld-Fügemethode, Sonderwerkzeuge und Zeitwert-Wirtschaftlichkeit (bis `EOP + 10 Jahre`) inkl. Prüfung auf „Reinraum-Bremse“.
* **CAE-Crashbild-Delta-Trigger (Watchdog):** Pflicht-Verteiler bei CAE-Loops und Wandstärken-/Werkstoff-AEKOs. Bei Lastpfad-Verschiebung, Unterschreitung der Mindestwandstärke/Flanschbreite oder verändertem Deformationsbild erfolgt ein **automatischer Status-Reset von `[FAKT]` auf `[HYPOTHESE – CAE-DELTA PRÜFUNG LÄUFT]`** sowie eine Neubewertung von NDT, Werkzeugen, Arbeitsplatz und `Training-Order-ID`. Bei Verfahren mit Homologationsbezug setzt der Reset zusätzlich das Gate in Baustein 7 auf `ZURÜCKGESETZT` (Verfahren gesperrt). Liegt das Delta außerhalb des hardware-korrelierten Modellbereichs oder fehlt das hardware-belegte Basisverfahren, entsteht kein `ENTSPERRT-CAE`, die Absicherung beginnt in Baustein 7 mindestens bei Stufe S2. Der Watchdog bleibt bei Baustein 3.
* **Reparaturtiefen & ET-Bauzustand:** Stufe 1–3, G/K-Schwellenwert, Vorveredelung ab Systempartner (Bolzen, Einnietmuttern, KTL, VCI).
* **Trainings-Extraktion 2:** Vergabe `Training-Order-ID` (bzw. `TO-PRE-ID` mit 90-Tage-Frist) und Kopplung mit Leitfaden.
* **Gate-3-Blocker:** Veto gegen RG3 bzw. SOP-Freigabe ohne physisch verifizierte Methode (`[FAKT]`). Bei Homologationsbezug zusätzlich Veto ohne Klassifikation (H0) und ohne hardware-belegtes Basisverfahren nach Baustein 7.

### PHASE 4: IMPROVE – Mobilisierung Außenorganisation & 3-Wellen-Trainingskaskade
* **Sofort-Eskalationspaket:** Versand *Tech-Leap-Briefing* (Trainingsaufträge, Werkzeug-Mietpool, Infrastruktur-Lastenheft).
* **Stufen-Netzwerkmodell:** Level 1 (Erst-Diagnose & Sicherung), Level 2 (nicht-tragendes Kleben/Nieten ohne Schleifstaub), Level 3 (`L3-BODY`, `L3-HV-DRIVE`, `L3-EE-ADAS`).
* **3-Wellen-Trainingskaskade:** *Welle 1* (Flagship-Bootcamp Kasko & Liegenbleiber nach Prüfabschluss) -> *Welle 2* (Train-the-Trainer für Markt-Trainer) -> *Welle 3* (Flächen-Rollout bis Exit-Meilenstein).
* **Pilot-Erprobung & AW-Validierung:** Reparatur-Tryout mit regulären Werkstatt-Technikern + Trainings-Extraktion 3.
* **Gate-4-Blocker:** Abgeschlossene Welle 1, gestartete Welle 2 und verabschiedeter Trainingsauftrags-Katalog.

### PHASE 5: CONTROL – Poka-Yoke-Sperrmechanismus, Audit & De-Eskalation
* **ERP-Teilesperre & Personal-Kopplung:** Freischaltung nur bei positivem Infrastruktur-Audit und aktivem Techniker-Zertifikat (30-Tage-Sperrautomatik).
* **Hotline-Pflicht-Check (bei `TO-PRE-ID`-Verzug):** Warnung Tag 75, Hotline-Freigabepflicht + ILV/Eskalation Tag 91.
* **Schaden-/Pannenlenkung & De-Eskalation:** Steuerung in Level-3-Hubs / Werk AS bis Welle 3 / Exit-Meilenstein; Rückkopplung in Service-FMEA und Control Plan.

---

## 4. REFERENZ-DOKUMENTE & OUTPUT-FORMAT

Nutze für Artefakte zwingend die Vorlagen in `references/`:
* `references/escalation_briefing_global_training.md`
* `references/milestone_gate_checklist.md`
* `references/level3_workshop_audit.md`

Bei jeder Aktivierung strukturiert der Skill die Ausgabe zwingend in dieser Reihenfolge:
1. **TRIAGE, VOLUMEN-WEICHE & ESKALATIONSSTUFE (1–4)**
2. **MEILENSTEINPLAN, KEY FACTS & EXIT-MEILENSTEIN (TRACK A VS. TRACK B)**
3. **INFRASTRUKTUR-, CAE- & VERFAHRENS-DELTA (6 DIMENSIONEN & MARKT-CLUSTER)**
4. **3-WELLEN-TRAININGSKASKADE & PROJEKTWEITE TRAININGSAUFTRÄGE**
5. **VERURSACHER-ZUORDNUNG & OFFENE PRÜFPUNKTE**

---

## 5. SUITE-SCHNITTSTELLEN

Verbindliche Bausteinreihenfolge: 1 `dmaic-root-cause-architect`, 2 `vda-kickoff-sla-architect`, 3 `aftersales-tech-leap-architect` (dieser Skill), 4 `workshop-readiness-architect`, 5 `warranty-audit-architect`, 6 `vda-63-process-audit-architect`, 7 `aftersales-homologation-architect`.

| Richtung | Partner | Auslöser | Inhalt |
| :--- | :--- | :--- | :--- |
| **IN** | **Baustein 2** `vda-kickoff-sla-architect` | 0 %-Infrastruktur-Abdeckung im Servicenetz für eine neue Technologie | Sofort-Trigger, Eintritt in Schritt 0 (Triage) |
| **OUT** | **Baustein 1** `dmaic-root-cause-architect` | Verfahrens-Falsifikation fehlgeschlagen (Prüfverfahren für ein Track-A-Verfahren nicht bestanden), wiederholter CAE-Delta-Status-Reset desselben Verfahrens, Gate-Blocker im kritischen Pfad ohne systemisch geklärte Ursache | Abweichungsbild ($Y$) als Start in Phase 0 DEFINE |
| **IN** | **Baustein 1** `dmaic-root-cause-architect` | Abschluss der Ursachenanalyse | Freigegebenes A3-Protokoll entsperrt das Gate bzw. führt zur Neubewertung des Verfahrens |
| **OUT** | **Baustein 4** `workshop-readiness-architect` | De-Eskalation nach Phase 5 (Verfahren physisch verifiziert `[FAKT]`); bei Homologationsbezug zusätzlich Gate-Zustand `ENTSPERRT-*` aus Baustein 7 | Freigegebene Reparaturverfahren, ET-Bauzustände, Stufe-B/C-Werkzeuge, `Training-Order-ID` |
| **OUT** | **Baustein 5** `warranty-audit-architect` | Altteile und Feldmeldungen aus der Task-Force-Phase | Hand-over-Paket: Altteile aus Eskalationsstufe 3/4 (Werk AS, L3-Hubs), Hotline-Tickets, `TO-PRE-ID`-Verzug, CAE-Delta-Resets, Verursacher-Matrix-Zeilen |
| **IN** | **Baustein 5** `warranty-audit-architect` | Feldausfall eines freigegebenen Reparaturverfahrens | Status-Reset `[FAKT]` → `[HYPOTHESE – FELDAUSFALL PRÜFUNG LÄUFT]`, Neubewertung von Verfahren, Werkzeug und `Training-Order-ID`. Trainingsbedarf nur als `Training-Order-ID` mit IT-Kopplung. |
| **OUT** | **Baustein 6** `vda-63-process-audit-architect` | 0-km- oder Feld-Eskalation (Eskalationsstufe 3 oder 4) mit belegtem Befund, Cluster oder Prozessverdacht in Fertigung, Prüfung oder Eskalationsablauf | Auslöser für ein anlassbezogenes Audit (Modus 3, P6 + P7): Fall-/Befund-Referenz (anonymisiert), Eskalationsstufe, betroffene Verfahren (Track A / Track B), Altteil-Status, Hinweis auf `TO-PRE-ID`-Verzug oder CAE-Delta-Reset. Auslöser ohne Referenz sind unzulässig |
| **OUT** | **Baustein 6** `vda-63-process-audit-architect` | Task-Force-Durchgriff (Stufe 3) oder Launch-Containment (Stufe 4) mit Werk AS, Level-3-Hubs oder externen Partnern | Task-Force-Kopplung: Prozessaudit (Teilumfang P7, Cluster AS, FE, LS) der Umgehungsstrukturen als Nachweis der Prozessfähigkeit (Altteil-Rückführung, Chain-of-Custody, Eskalations-Trigger). Das Audit läuft parallel und verzögert Sofortmaßnahmen und Containment nicht |
| **IN** | **Baustein 6** `vda-63-process-audit-architect` | Audit-Befund zu Fertigung/Prüfung (P6) oder Servicenetz-Infrastruktur und Eskalationsablauf (P7) | Rückkopplung für Track-A- und Track-B-Reparaturverfahren: Befund zu Fehlerabsicherung, Prüfplan/MSA, Ausflusssicherung, Infrastruktur-Defizit oder fehlendem Eskalations-Trigger. Wirkung auf das Verfahren: Neubewertung von Prüfplan, Werkzeug, Arbeitsplatz und `Training-Order-ID`. Ein belegter Befund zur Verfahrensgrundlage setzt den Status von `[FAKT]` auf `[HYPOTHESE – AUDIT-BEFUND PRÜFUNG LÄUFT]` |
| **IN** | **Baustein 6** `vda-63-process-audit-architect` | Befund zu Infrastruktur- oder Kompetenzdefizit im Servicenetz (Level-3-Hubs, Zertifizierungsstand, Werkzeug- und Prüfmittelverfügbarkeit) | Eskalations-Brücke: Neueinstufung der Eskalationsstufe (1 bis 4) bzw. Task-Force-Trigger mit Nachweis. Die Stufe setzt Baustein 3 nach seinem eigenen Zeitfenstermodell, nicht Baustein 6 |
| **OUT** | **Baustein 6** `vda-63-process-audit-architect` | Auditvorbereitung oder Nachaudit | Auditevidenz: Eskalationsstufe und Zeitfenster, Infrastruktur-Audit (`references/level3_workshop_audit.md`), Meilensteinstand, `Training-Order-ID`-Status, Verfahrensstatus (`[FAKT]` / `[HYPOTHESE]`), Verursacher-Matrix-Zeilen |
| **OUT** | **Baustein 7** `aftersales-homologation-architect` | Verfahrenskandidat Track A oder Track B mit Crash-, HV-, ADAS-/Software- oder D-Teile-Bezug; Prüfverfahren aus Phase 3 bestanden oder CAE-Ergebnis vorhanden | Verfahrensdossier (Trennschnitt, Fügeverfahren, Werkstoffe), Track, Prüfberichte, CAE-Ergebnis `[CAD-VORBEHALT]`, Korrelationsnachweis. Anforderung: Klassifikation (H0) und Absicherungsstufe |
| **OUT** | **Baustein 7** `aftersales-homologation-architect` | CAE-Delta-Reset (`[HYPOTHESE – CAE-DELTA PRÜFUNG LÄUFT]`) bei Verfahren mit Homologationsbezug | Gate wird `ZURÜCKGESETZT`. Neubewertung von Stufe und Basisverfahren |
| **IN** | **Baustein 7** `aftersales-homologation-architect` | Gate verweigert, Stufe erhöht, CAE nicht korreliert oder Werkstatt-Flag nicht ausreichend | Nachweisanforderung, Stufe, Flag (`L3-BODY`, `L3-HV-DRIVE`, `L3-EE-ADAS`). Die Eskalationsstufe setzt Baustein 3 nach seinem eigenen Zeitfenstermodell |
| **IN** | **Baustein 7** `aftersales-homologation-architect` | Belegter Terminkonflikt der Hardware-Absicherung mit Gefährdung des SOP (Track A, Stufe S3 oder höher) | Neubewertung der Eskalationsstufe (1 bis 4) bzw. Task-Force-Trigger mit Beleg |
| **IN** | **Baustein 7** `aftersales-homologation-architect` | Belegter Feldbefund aus Baustein 5 mit Verfahrensbezug, von Baustein 7 als Gate-Reset verarbeitet | Mehrfach-Reset: `[HYPOTHESE – HOMOLOGATION PRÜFUNG LÄUFT]` parallel zu `[HYPOTHESE – FELDAUSFALL PRÜFUNG LÄUFT]`, Neubewertung von Verfahren, Werkzeug, `Training-Order-ID` |

**Schnittstellenregeln:**
* Jede Übergabe trägt Status-Tags (`[FAKT]`, `[HYPOTHESE]`, `[OFFENER PRÜFPUNKT]`). Hypothesen werden nie als Fakt übergeben.
* Übergaben an Baustein 5 enthalten ausschließlich anonymisierte Daten.
* Die Rückkopplung in Service-FMEA und Control Plan (Phase 5) nutzt die Feldbefunde aus Baustein 5 als Datenquelle.
* **Eskalation vor Audit:** Die Eskalationsstufe wird nach Abschnitt 1C gesetzt und nicht durch ein Audit-Ergebnis ersetzt. Baustein 6 liefert Befund, Einstufung und Nachweis. Er wertet die Eskalation nicht ab.
* **Verfahrensstatus:** Ein Audit-Befund zu Fertigung, Prüfung oder Infrastruktur setzt den Verfahrensstatus nur dann zurück, wenn er mit Nachweisreferenz belegt ist. Die Neubewertung folgt der Falsifikationslogik aus Phase 3. Der Status kehrt erst mit physischem Nachweis nach `[FAKT]` zurück.
* **Maßnahmen aus Audit-Befunden:** Als Absicherung zählen nur harte Riegel (ERP-Teilesperre, Zertifikats-Kopplung, Freigabesperre). Training nur als `Training-Order-ID` mit IT-Kopplung und nie als alleinige Maßnahme.
* **Gate-Status gilt zusätzlich zum Verfahrensstatus:** Ein Verfahren mit Homologationsbezug geht nur mit `[FAKT]` und Gate `ENTSPERRT-*` an Baustein 4. Fehlender oder nicht lesbarer Gate-Eintrag gilt als `GESPERRT`.
* **Mehrfach-Reset:** siehe Abschnitt 0 Regel 8. Der Verfahrensstatus führt alle aktiven Reset-Gründe, die Rückkehr nach `[FAKT]` erfolgt je Grund einzeln mit physischem Nachweis.
* **Belegter Auslöser:** Resets und Neubewertungen aus Baustein 7 tragen einen Beleg (Versuchsplan, Messprotokoll, Fall-ID). Ein unbelegter, aber sicherheitsrelevanter Verdacht geht an die Produktsicherheit (Hotline-Pflichtfreigabe als Containment), nicht an einen automatischen Reset: `[OFFENER PRÜFPUNKT: Produktsicherheit / Legal]` (NH-16).
* **Trennung der Aufgaben:** Baustein 3 entwickelt und verifiziert das Verfahren (Track A/B, Prüfverfahren, CAE-Watchdog). Baustein 7 entscheidet über die Absicherungsstufe und das Crash-/Hardware-Gate. Keiner übernimmt die Aufgabe des anderen.
