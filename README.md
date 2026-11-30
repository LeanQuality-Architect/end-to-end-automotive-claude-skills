# End-to-End Automotive Quality & Service Engineering Suite (Claude Skills)
![End-to-End Automotive Suite](End-to-End%20Automotive%20Suite_2.png)

**Author:** Vincenzo Grimaldi (`LeanQuality-Architect`)  
**Domain:** Automotive Quality Management, Service Engineering, VDA MLA / FMEA / DMAIC & Global After-Sales Readiness

---

## Überblick

Diese Open-Source-Skill-Suite bildet den gesamten Lebenszyklus der präventiven Reifegradabsicherung, technischen Problemlösung und globalen Werkstatt-Readiness in der Automobilindustrie ab – vom Projekt-Kick-off (`RG0`) über den Serienanlauf (`SOP`) bis zum Ende der Ersatzteilversorgung (`EOP + 10 Jahre`).

Alle vier Bausteine arbeiten nach strengen Engineering-Regeln:
* **Fakten-Disziplin:** Strikte Trennung zwischen empirisch nachgewiesenen Ergebnissen (`[FAKT]`), Simulationsannahmen (`[CAD-VORBEHALT]`) und unbestätigten Hypothesen (`[HYPOTHESE]`).
* **Verbot von Fantasiezahlen:** Arbeitswerte (AW), Taktzeiten, Kosten und Vorlaufzeiten werden nicht geschätzt, sondern als `[OFFENER PRÜFPUNKT]` ausgewiesen.
* **Poka-Yoke-Systemriegel:** Technische Gate-Blocker, IT-Kopplungen (`Training-Order-ID`) und ERP-Teilesperren verhindern ungesicherte Freigaben.

---

## Die 4 Bausteine der Suite

### 1. `dmaic-root-cause-architect` (Reaktive Problemlösung)
* **Fokus:** Datenbasierte Ursachenanalyse und Fehlerabstellung bei akuten Qualitätsabweichungen und Gate-Verzügen.
* **Methodik:** MSA / %GRR, 6M-Ishikawa, 5-Why mit Deshalb-Probe, Falsifikations-Check, Morphologischer Kasten, Poka-Yoke, Control Plan, FMEA-Rückkopplung und A3-Report.
* **Rolle in der Suite:** Dient als automatische Eskalations-Subroutine für alle anderen Bausteine bei unklaren physikalischen Fehlerursachen.

### 2. `vda-kickoff-sla-architect` (Präventive Reifegradabsicherung RG0–RG7)
* **Fokus:** Gewerkeübergreifendes Service Level Agreement (Rohbau, HV/Elektrik, E/E & ADAS, Interieur/Exterieur) vom Projektstart bis `EOP + 10 Jahre`.
* **Kernmechanismen:** Rechtlich-technische Doppel-Prämisse („fabrikneu“ vs. 100 % Originalzustand), Minimum-Plus-Regel, zweistufiger AEKO-Schutz nach RG3, CAE-Watchdog für Crash-Lastpfade, Volumen-Weiche („Werk AS“ vs. Flächen-Rollout) und konzernkonforme AEKO-Kostenspalte.
### 3. `aftersales-tech-leap-architect` (Task-Force-Protokoll bei Technologiesprüngen)
* **Fokus:** Sofort-Intervention bei disruptiven Technologiesprüngen (z. B. Vollaluminium-Rohbau, Megacasting, CFK/unbekannte Werkstoffe, 800V-HV, ADAS-Zentralrechner), die bestehende Werkstatt- und Trainings-Infrastrukturen im globalen Servicenetz sprengen (`0 % Abdeckung`).
* **Kernmechanismen:**
  * 4-stufiges Eskalationsmodell (`RG0–RG2`, `RG3`, `RG4–RG5 Tryout`, `RG6–SOP`) inklusive Hard-Case-Regel (Null-Netz-Bypass über **Werk AS**).
  * Bauteilabhängige Fügetechnik (verfahrenstreues Impulsschweißen vs. Kleben + Niettechnik mit eigener Serienfreigabe), Unknown-Material-Protokoll mit CAE-Kopplung und zerstörungsfreier Prüfmethodik (NDT) sowie „Reinraum-Bremse“.
  * 3-Wellen-Trainingskaskade (Flagship-Bootcamp nach Labor-Prüffreigabe → Train-the-Trainer → Flächen-Rollout) mit `TO-PRE-ID`-90-Tage-Frist und dynamischer ERP-Teilesperre nach Flags (`L3-BODY`, `L3-HV-DRIVE`, `L3-EE-ADAS`).

### 4. `workshop-readiness-architect` (Operativer Welt-Rollout bis SOP)
* **Fokus:** Standardisierter Rollout freigegebener Reparaturverfahren (`[FAKT]`), Sonderwerkzeuge (Stufe A/B/C) und ET-Bauzustände im globalen Servicenetz (`RG4` bis `SOP + 6 Monate`).
* **Kernmechanismen:** Werkstatt-Pilot mit regulären Werkstatt-Technikern, reale Arbeitswert-Ermittlung (AW), Markt-Cluster-Steuerung (`A/B/C` nach Kfz-GVO & Zoll `Carnet ATA`), IT-Kopplung (`Leitfaden = Training-Order-ID`) und SOP-Go-Live-Freigabe.

---

## Repository-Struktur

```text
automotive-claude-skills/
├── LICENSE
├── README.md
├── dmaic-root-cause-architect/
│   ├── SKILL.md
│   └── references/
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
└── workshop-readiness-architect/
    ├── SKILL.md
    └── references/
        ├── GLOBAL_ROLLOUT_MATRIX.md
        └── PILOT_AW_VALIDIERUNG.md
```

---

## Nutzung in Claude (Plugins / Projects)

1. Den gewünschten Skill-Unterordner (z. B. `vda-kickoff-sla-architect/`) inklusive `SKILL.md` und `references/` als `.zip`-Archiv komprimieren.
2. In Claude unter **Plugins** (bzw. *Projects / Skills*) das `.zip`-Archiv hochladen.
3. Den Skill im Chat per Namen aufrufen oder ein konkretes Fahrzeug-/Qualitätsszenario vorgeben.
