# MEILENSTEINPLAN & KEY-FACT-GATE-CHECKLISTE (4 ESKALATIONSSTUFEN)
**Zweck:** Verbindliche Steuerung der 4 Zeitfenster (`RG0–RG2`, `RG3`, `RG4–RG5 Tryout`, `RG6–SOP`) inklusive Key-Fact-Prüfkriterien, CAE-Watchdog, Poka-Yoke-Blockern und Exit-Meilenstein.

---

## STUFE 1: KONZEPT-PFAD (`RG0–RG2` | > 24 MONATE VOR SOP)
*Betriebsart: Regulärer Flächen-Ausbau (Level 1–3) und sequenzielle Projektsteuerung.*

| Gate / Timing | Key Fact / Prüf-Ergebnis (Track A: Kasko & Liegenbleiber) | Key Fact / Prüf-Ergebnis (Track B: Post-SOP & Breite) | Hard Gate Blocker (Poka-Yoke) |
| :--- | :--- | :--- | :--- |
| **RG1**<br>*(Kick-off)* | Werkstoff-/Fügesteckbrief erstellt (`[CAD-VORBEHALT]`). Volumen-Weiche (`Fläche` vs. `Werk AS`) entschieden. | Grobe Struktur-Abgrenzung für Tiefenreparaturen dokumentiert. | **SLA-Unterschrift:** AEKO-Kostenspalte & Verursacher-Governance durch Lenkungskreis verabschiedet. |
| **RG2**<br>*(Konzept)* | 6-Dimensionen-Infrastruktur-Lastenheft fixiert. Markt-Clusterung (A/B/C) und Long-Lead-Zeitplan berechnet. CAE-Watchdog aktiv. | G/K-Schwellenwerte für Kompletttausch vs. Abschnittsreparatur definiert. | Keine Freigabe ohne benannte Long-Lead-Items und Start der Werkzeug-Konzepte. |
| **RG3**<br>*(Werkzeugfall)* | **Verfahrens-Falsifikation & Laborprüfungen bestanden (`[FAKT]`):** Physischer Nachweis an Prototypen (inkl. NDT-Prüfmethodik). | Reparaturkonzept für Tiefenstrukturen auf Machbarkeit geprüft. | **Veto Serien-Werkzeugfall:** Ohne physischen Hardware-Nachweis (`[FAKT]`) kein RG3-Release. |
| **RG4–RG5**<br>*(Pilot)* | Werkzeuge bestellt, `Training-Order-IDs` vergeben, Zoll-Vorlagen fertig. Werkstatt-Pilot & AW-Validierung absolviert. | Trainingsunterlagen für Flächen-Rollout (Welle 3) in Erstellung. | **IT-Sperre:** Keine Leitfaden-Erstellung ohne `Training-Order-ID`. |
| **RG6**<br>*(SOP-Readiness)* | Infrastruktur-Audits bestanden, Welle 1 & 2 abgeschlossen. ERP-Teilesperre & Schadenlenkung scharfgeschaltet. | Rollout-Plan für Welle 3 (`SOP + 6 Monate`) in den Märkten terminiert. | **ERP-Sperre aktiv:** Teilebezug nur für auditierte Betriebe mit aktivem Techniker. |

---

## STUFE 2: FAST-TRACK-STEUERUNG (`RG3` / A-/B-MUSTER | 15–24 MONATE VOR SOP)
*Betriebsart: Netz-Reduktion auf Flagship-Hubs + Werkzeug-Mietpool (Flächen-Umbau bis SOP zeitlich nicht mehr darstellbar).*

| Takt / Timing | Zwingende Maßnahme (Fokus Track A: Kasko & Liegenbleiber) | Verantwortlich |
| :--- | :--- | :--- |
| **RG3 + 2 Wochen** | Sofortiger Schwenk von Flächen-Rollout auf **1–3 Level-3-Flagship-Hubs pro Kernmarkt** (A-Märkte) und Importeur-Hubs (B-Märkte). Auslagerung Track B. | Service Engineering / NSC |
| **RG3 + 4 Wochen** | **Parallel-Track Systempartner:** Werkzeug-Entwicklung (Stufe B/C) mit **Los-1-Priority-Slotting** direkt nach Werks-Rework. Setup **Stufe-C-Werkzeug-Mietpool**. | Einkauf / Engineering |
| **RG4** | Physische Verfahrens-Falsifikation & Laborprüfungen an A-/B-Mustern (`[FAKT]`). Vorgezogener Start Global-Training-Curriculum. | Service Engineering / Training |
| **RG5–RG6** | Audit-Abnahme Flagship-Hubs, **Welle 1 (Flagship-Bootcamp)** + **Welle 2 (Train-the-Trainer)**. Aktivierung ERP-Sperre & Schadenlenkung. | Global Training / IT |

---

## STUFE 3: TASK-FORCE-DURCHGRIFF (`RG4–RG5` TRYOUT | 6–15 MONATE VOR SOP)
*Betriebsart: Infrastruktur-Umgehung, Single-Source-Vergabe und Live-Bootcamp (Händler-Neubau unmöglich).*

| Takt / Timing | Zwingende Sofort-Maßnahme (Taktung in Wochen) | Poka-Yoke- & Governance-Hebel |
| :--- | :--- | :--- |
| **Woche 1–2** | Eskalation Stufe Rot im Lenkungskreis. **Single-Source-Direktvergabe** an Tryout-Systempartner für erste After-Sales-Werkzeugsätze. | Verpflichtende AEKO-Kostenspalte (Projektbudget trägt Direktvergabe). |
| **Woche 3–6** | **Hardware-Abzweigung:** Werk gibt zwingend **1–2 Tryout-Karossen / Baugruppen** an Service Engineering / Global Training ab; Start Labor-Prüfplan. | Harter Blocker für SOP-Readiness-Freigabe. |
| **Woche 6–10** | **Infrastruktur-Umgehung:** Mobile Container-Lösungen, externe zertifizierte Partner oder **Werk AS** als Flagship-Hubs (bei Reinraum-Anforderung -> Stopp Fläche). | Kfz-GVO-konforme Qualitätsvorgabe (ATEX / Kontamination). |
| **Nach Prüffreigabe** | **Prüf-vor-Bootcamp-Regel:** **Welle 1 (Live-Bootcamp)** für Struktur-Fügeverfahren erst nach Labor-Prüfabschluss (vorher nur Arbeitsschutz/Diagnose/Demontage). Direkt Start **Welle 2**. | Vergabe **`TO-PRE-ID`** (90-Tage-Frist -> sonst Hotline-Pflicht, Abteilungsleiter-Eskalation & ILV an Fachbereich). |
| **Vor SOP** | ERP-Teilesperre & gesteuerte Kasko-/Pannenlenkung auf geschulte Hubs (bzw. Werk AS bei Hard Case) scharfschalten. | Exit-Meilenstein (`SOP + 6 bis 9 Monate`) fixieren. |

---

## STUFE 4: LAUNCH-CONTAINMENT & HARD CASE (`RG6–SOP` | < 6 MONATE VOR SOP)
*Betriebsart: Null-Netz-Abhängigkeit / Bypass (Überbrückung der ersten 6–9 Monate nach SOP).*

| Takt / Timing | Zwingende Sofort-Maßnahme (Schadensbegrenzung) | Finanz- & Exit-Regelung |
| :--- | :--- | :--- |
| **Sofort (Tag 1)** | **Hard-Case-Regel (0 Arbeitsplätze + 0 Feld-Fügemethode):** Verzicht auf Feld-Teilreparaturen -> zwingender **struktureller Kompletttausch ausschließlich im Werk AS** mittels Serien-Verfahren. | **Projekt-Kostentragung (AEKO-Board-Freeze):** Fahrzeugprojekt zahlt Mehrkosten (Komplettteile, Rückholung, Ersatzwagen). |
| **Bis SOP** | **Null-Umbau-Brücke:** Abwicklung aller Kasko-Strukturschäden und komplexen Liegenbleiber über **Werk AS**. Mobile **Flying Doctors** mit Containern erst *nach* bestandener mobiler Prüffreigabe. | Level-1-Werkstätten erhalten Kurz-Einweisung für **Erst-Diagnose & Fahrzeug-Sicherung**. |
| **Post-SOP**<br>*(Exit-Pfad)* | Paralleler Aufbau der regulären Stufe-2/3-Struktur (Welle 1–3) im Hintergrund. | **Exit-Meilenstein (`SOP + 6 bis 9 Monate`):** Ablösung des Bypass-Betriebs erst nach erfolgreichem Hub-Audit & bestandenen Prüfverfahren. |
