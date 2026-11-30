\# GEWERKEÜBERGREIFENDE REVERSIBILITÄTS- \& SLA-CHECKLISTE (RG0–SOP)

\*\*Projekt / Baureihe:\*\* `\[Name / Code]` | \*\*VDA-MLA-Gate:\*\* `\[RG0–RG7]` | \*\*Datum:\*\* `\[TT.MM.JJJJ]`  

\*\*Volumen-Strategie:\*\* `\[ ] Volumenbaureihe (Flächen-Rollout Pflicht)` | `\[ ] Kleinserie / Nische (Werk AS Endlösung zulässig)`



\---



\## 1. BASIS- \& GOVERNANCE-CHECK (RG0–RG1 PFLICHT)

\* \[ ] \*\*Doppel-Prämisse verankert:\*\* Werksnacharbeit wahrt Rechtsstatus „fabrikneu“; After-Sales-Reparatur stellt 100 % technischen Originalzustand wieder her.

\* \[ ] \*\*Design-to-Standard geprüft:\*\* Sonderwerkzeuge (Stufe B/C) und Spezial-ETs konstruktiv vermieden; Prozess-Slot für Störkontur-Check reserviert.

\* \[ ] \*\*Verursacherprinzip / AEKO-Kostenspalte:\*\* Lenkungskreis-Beschluss verabschiedet (späte Änderungen nach RG2 erfordern verpflichtende After-Sales-Kostenspalte im AEKO).

\* \[ ] \*\*Kfz-GVO- \& Zoll-Basis:\*\* Qualitative Selektionskriterien (`L3-BODY`, `L3-HV-DRIVE`, `L3-EE-ADAS`) objektiv definiert; Zollverfahren (`Carnet ATA` / aktive Veredelung) für C-Märkte beauftragt.



\---



\## 2. GEWERKE-CHECK: ZUGÄNGLICHKEIT, FÜGETECHNIK \& PRÜFMETHODIK



\### A. Rohbau \& Karosseriestruktur (`L3-BODY`)

\* \[ ] \*\*Minimum-Plus-Regel erfüllt:\*\* Jedes Werks-Rework-Verfahren ist im Feld abgebildet oder durch ein freigegebenes Ersatzverfahren abgesichert.

\* \[ ] \*\*Bauteilabhängige Fügetechnik definiert:\*\*

&#x20; \* Tragende Strukturschweißnähte ohne Flansch -> MIG-/WIG-Impulsschweißen verifiziert.

&#x20; \* Flansch-Bauteile (z. B. Dämpferbeindome) -> Strukturkleben + Niettechnik (primär Blind-/Stanzniet; FFN nur bei Ausschlusskriterium \& Störkontur-Check Folgebauteile) inkl. eigenständiger Serienfreigabe (`\[FAKT]`).

\* \[ ] \*\*CAE-Watchdog aktiv:\*\* Serien-CAE-Loops für primäre Crash-Bauteile abonniert; Trennstellen liegen in CAE-Ruhezonen; NDT-Prüfmethodik (Ultraschall / Thermografie gegen Mikrorisse) definiert.

\* \[ ] \*\*Nachbarbauteil- \& COP-Check:\*\* Demontage/Montage beschädigt keine angrenzenden Dichtungen, Leitungen oder Übernahmeteile (Carry-Over-Parts).



\### B. Elektrik, Kabelbaum \& Hochvolt (`L3-HV-DRIVE`)

\* \[ ] \*\*Reparatur-Pigtails / Baukasten-Kits:\*\* Bei hohem G/K-Schwellenwert (> 1.500 € Kompletttausch-Kosten Hauptkabelsatz) sind freigegebene Reparatur-Pigtails und Auspin-/Crimp-Werkzeuge (Stufe B/C) definiert.

\* \[ ] \*\*HV-Sicherheit \& Trennbarkeit:\*\* Spannungsfreischaltung, Modul-Tauschbarkeit und Quarantäne-Vorgaben sind vor RG3 verifiziert (`\[FAKT]`).



\### C. Steuergeräte, Sensorik \& ADAS (`L3-EE-ADAS`)

\* \[ ] \*\*Diagnose-, Flash- \& Kalibrier-Freigabe:\*\* Für jedes mechatronische ET liegt eine erprobte Werkstatt-Routine zum Einbinden, Flashen und Kalibrieren vor (Hard Blocker für VDA 2 / PPF).



\---



\## 3. BAUZUSTÄNDE, KONSERVIERUNG \& 10-JAHRES-EOP-LOGIK

\* \[ ] \*\*3 Bauzustände sauber getrennt:\*\* Serien-Linienteil vs. Ausschleus-/Rework-Teil (Werk) vs. fertiges ET-Teil (After-Sales).

\* \[ ] \*\*Korrosionsschutz zertifiziert:\*\* KTL/Primer, Konservierungsöl oder VCI-/Vakuumverpackung für alle ET-Teile freigegeben (ohne Konservierung kein PDM-Status „Freigegeben“).

\* \[ ] \*\*ET-Vorveredelung (Stufe 2):\*\* Bolzen, Einnietmuttern und Clipse ab Systempartner angebracht, sofern in der Werkstatt nicht prozesssicher darstellbar.

\* \[ ] \*\*Controlling-Kurve \& EOP + 10 Jahre:\*\* SOP-Erstbevorratung (Kasko, Crash, Liegenbleiber, Rework-Top) vom Nachlauf-Bedarf getrennt; Gate `EOP - 12 Monate` (All-Time-Buy vs. Lifetime-Chargen \& Werkzeug-Einlagerungsstopp ohne AS-Freigabe) vertraglich fixiert.



\---



\## 4. ESKALATIONS-CHECK (SUITE-TRIGGER)

\* \[ ] \*\*Infrastruktur-Abdeckung geprüft:\*\* Besteht im Servicenetz eine 0 %-Abdeckung für die neue Technologie (z. B. ATEX-Kabine, HV-Quarantäne)? -> \*Falls JA: Sofort-Trigger \*\*`aftersales-tech-leap-architect`\*\* auslösen.\*

\* \[ ] \*\*Gate-Verzug / Ursachenunklarheit:\*\* Droht ein Verzug bei RG3/VDA 2 ohne klare physikalische Ursache? -> \*Falls JA: Sofort-Trigger \*\*`dmaic-root-cause-architect`\*\* auslösen.\*



