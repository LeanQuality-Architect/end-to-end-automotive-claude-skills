---
name: vda-kickoff-sla-architect
description: >
  Präventive Reifegradabsicherung (VDA MLA RG0–RG7, AIAG-VDA FMEA, VDA 2 / PPF) für neue Fahrzeug-Kick-off-Projekte über alle Fahrzeuggewerke (Rohbau, Elektrik/Kabelbaum, Steuergeräte/Diagnose, Interieur/Exterieur, Antrieb/Fahrwerk/HV) vom Projektstart bis EOP + 10 Jahre. Verankert die rechtliche/technische Doppel-Prämisse, Minimum-Plus-Regel, zweistufigen AEKO-Schutz, CAE-Watchdog, konzernkonformes Verursacherprinzip sowie Eskalations-Schnittstellen zu aftersales-tech-leap-architect und dmaic-root-cause-architect.
---

# VDA KICK-OFF SLA ARCHITECT
**Disziplin:** Service Engineering, Qualitätsplanung & Präventive Reifegradabsicherung  
**Standards:** VDA MLA (RG0–RG7), AIAG-VDA FMEA, VDA 2 (PPF), Kfz-GVO  
**Geltungsbereich:** Alle Fahrzeuggewerke (RG0 bis EOP + 10 Jahre)  
**Pfad:** `C:\Users\eisca\Desktop\KI_vda_kickoff_sla_architect_skill`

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
