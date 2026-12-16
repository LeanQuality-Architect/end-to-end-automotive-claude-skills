# NTF-AUDIT-PROTOKOLL (M3: NO TROUBLE FOUND)

**Fall-ID:** `[ID]` | **Datum:** `[TT.MM.JJJJ]` | **Fall:** `[0-KM | FELD]` | **Verknüpfter Befundbericht:** `[SCHADTEIL_BEFUNDBERICHT, Fall-ID]`  
**Auditor (Rolle, anonymisiert):** `[Auditor A]` | **Eintrittsgrund:** `[ ] Befundklasse C` | `[ ] NTF-Häufung`

---

## 1. EINTRITTSPRÜFUNG

* [ ] Befundklasse C im Befundbericht dokumentiert (Prüfplan vollständig fixiert, MSA bestanden)
* [ ] Symptom aus dem Befundbericht übernommen (Symptom ≠ Befund)
* **Prüfplan-Referenz:** `[Fixierungszeitpunkt aus Befundbericht §3]`
* **Aktueller NTF-Status:** `NTF-OFFEN`

---

## 2. NTF-ESKALATIONSLEITER (REIHENFOLGE VERBINDLICH)

| Stufe | Inhalt | Durchgeführt (Datum / Rolle) | Ergebnis (Messdaten, Einheit, `n`) | Reproduziert? |
| :--- | :--- | :--- | :--- | :--- |
| **1 Reprüfung unter Einsatzbedingungen** | Einsatzprofil, Temperatur, Spannung, Vibration, Zeit aus Fahrzeugdaten nachgestellt | `[…]` | `[…]` | `[ ] ja / [ ] nein` |
| **2 Gegenprobe** | Schadteil im Referenzaufbau betrieben, Fehlerbild am Neu-/Referenzteil geprüft | `[…]` | `[…]` | `[ ] ja / [ ] nein` |
| **3 Feld-/Fahrzeugrückverfolgung** | Fahrzeugdaten, Software-Stand, Freeze-Frame ausgewertet, ggf. Wiedervorstellung | `[…]` | `[…]` | `[ ] ja / [ ] nein` |
| **4 Übergabe an dmaic-root-cause-architect** | Nur wenn Stufen 1 bis 3 ohne Reproduktion und Symptom besteht oder sich häuft | `[…]` | – | – |

---

## 3. NTF-STATUS (STATUSMASCHINE)

| NTF-Status | Bedingung | Zutreffend |
| :--- | :--- | :--- |
| `NTF-OFFEN` | Prüfplan unvollständig oder Einsatzbedingungen nicht nachgestellt | `[ ]` |
| `NTF-REPRODUZIERT` | Fehler unter Einsatzbedingungen oder an Gegenprobe reproduziert → Rückkehr in M2 (Klasse A oder B) | `[ ]` |
| `NTF-GESICHERT` | Prüfplan vollständig, Einsatzbedingungen nachgestellt, Gegenprobe durchgeführt, MSA bestanden, keine Reproduktion | `[ ]` |

**NTF-Abschluss-Gate (alle Punkte Pflicht für `NTF-GESICHERT`):**
* [ ] Prüfplan vollständig abgearbeitet
* [ ] Einsatzbedingungen nachgestellt
* [ ] Gegenprobe durchgeführt
* [ ] Prüfmittel-MSA bestanden
* **Ergebnis:** `[ ] bestanden → NTF-GESICHERT` | `[ ] nicht bestanden → NTF-OFFEN`

---

## 4. URSACHENKLASSEN (ZERLEGUNG, NUR MIT BELEG)

| Klasse | Prüffrage | Beleg | Status-Tag | Rückkopplungsziel (optional) |
| :--- | :--- | :--- | :--- | :--- |
| **Diagnose / Werkstatt** | Prüfumfang ausreichend? Level korrekt? Leitfaden-Status (`TO-PRE-ID` im Verzug)? | Prüfschritt-Log, Leitfaden-Version: `[…]` | `[FAKT / UNBELEGTE HYPOTHESE]` | `workshop-readiness-architect`, `aftersales-tech-leap-architect` |
| **Labor-Prüfmethode** | Auflösung und MSA ausreichend? Einsatzbedingungen nachgestellt? | MSA-Nachweis, Prüfplan: `[…]` | `[FAKT / UNBELEGTE HYPOTHESE]` | M2 (Prüfplan nachschärfen) |
| **Intermittierend / Software** | Software-Stand? Freeze-Frame auswertbar? Fehler zeitabhängig? | Software-Version, Logdaten: `[…]` | `[FAKT / UNBELEGTE HYPOTHESE]` | `dmaic-root-cause-architect` |
| **Folgefehler** | Ursache an anderem Bauteil? Fehler am Ersatzteil wiederholt? | Gegenprobe, Wiederholfall-Daten: `[…]` | `[FAKT / UNBELEGTE HYPOTHESE]` | `dmaic-root-cause-architect` |
| **Anwender / Bedienung** | Nachweis durch Logdaten oder Bedienprofil, nicht Vermutung | Messdaten: `[…]` | `[FAKT / UNBELEGTE HYPOTHESE]` | M5 (Verursacher Kunde) |
| **Prozess / Abrechnung** | Pauschaltausch- oder Teiletausch-Strategie als Systemursache? **Fehlanreiz-Check:** Teiletausch gegenüber Diagnose im Vergütungssystem begünstigt (Vergleich der vergüteten Struktur „Diagnose ohne Tausch“ und „Diagnose plus Tausch“ je Teile-Fehlerklasse, Ist-Daten aus Baustein 4)? | Austauschhistorie, Vergütungsstruktur (Ist), Prüfschritt-Log: `[…]` | `[FAKT / UNBELEGTE HYPOTHESE]` | `workshop-readiness-architect` |

* Klassenzuordnung nur mit Beleg. Ohne Beleg bleibt die Klasse `[UNBELEGTE HYPOTHESE]`.
* Floskel-Verbot (§0, M4 4C): „Bedienfehler“, „Unachtsamkeit“, „Schulung nötig“ sind keine Ursachen.
* **Fehlanreiz-Check, Ergebnis:** `[ ] vorhanden` | `[ ] nicht vorhanden` | `[ ] nicht bewertbar` (fehlende Datenquelle = `[OFFENER PRÜFPUNKT]`). Bewertet wird das Anreizsystem, keine einzelne Werkstatt.

---

## 5. NTF-QUOTE (IST-DATEN, STRATIFIZIERT)

| Stratum | Fallzahl `n` | Davon NTF | Zeitraum | Anmerkung (Vermengung aufgelöst?) |
| :--- | :--- | :--- | :--- | :--- |
| Gesamt | `[n]` | `[n]` | `[von–bis]` | `[…]` |
| Nach Werkstatt-Level (L1/L2/L3) | `[n]` | `[n]` | `[…]` | `[…]` |
| Nach Baureihe | `[n]` | `[n]` | `[…]` | `[…]` |
| Nach Teilenummer | `[n]` | `[n]` | `[…]` | `[…]` |
| Nach Lieferant / Charge | `[n]` | `[n]` | `[…]` | `[…]` |
| Nach Software-Stand | `[n]` | `[n]` | `[…]` | `[…]` |

* **Auslöse-Schwelle NTF-Trigger:** `[OFFENER PRÜFPUNKT]` (nicht schätzen).
* **NTF-Trigger ausgelöst:** `[ ] ja → Eskalation an dmaic-root-cause-architect` | `[ ] nein`
* Die NTF-Quote ist keine Zielgröße. Reduktion nur über belegte Ursachenklassen. Kein Ranking und keine Steuerungsgröße je Werkstatt.

---

## 5A. DATENLIEFERUNG NTF-RISIKO-FLAG (SCHRITT 3F, AN BAUSTEIN 4)

| Teile-Fehlerklasse | NTF-Quote (Ist) | `n` | Zeitraum | Stratifizierung aufgelöst (Level, Software-Stand, Charge) |
| :--- | :--- | :--- | :--- | :--- |
| `[…]` | `[…]` | `[n]` | `[von–bis]` | `[ ] ja / [ ] offen` |

* **Schwelle für das Flag:** `[OFFENER PRÜFPUNKT]` (nicht schätzen).
* Datenlieferung, keine Entscheidung: Die Diagnose-vor-Tausch-Sperre im Portal setzt Baustein 4.
* **Stichprobe Diagnose-Log-Plausibilität** (Sequenz-Passung, zeitliche Konsistenz der Messwerte): Umfang `[OFFENER PRÜFPUNKT]`. Ein Befund daraus ist `[AUDIT-BEFUND]`.
* **Fehlanreiz-Befund belegt:** `[ ] ja → Rückkopplung an Baustein 4` | `[ ] nein`. Eine Lösung zur Vergütung wird nicht vorgeschlagen.

---

## 6. POKA-YOKE-SPERREN IN M3

| Sperre | Auslöser | Status |
| :--- | :--- | :--- |
| **NTF-Abschluss-Gate** | `NTF-GESICHERT` ohne vollständigen Prüfplan oder ohne Gegenprobe | `[ ] aktiv / [ ] nicht ausgelöst` |
| **Diagnose-Nachweis-Gate** | Garantieantrag für Teiletausch ohne dokumentierte Diagnose-Sequenz (Prüfschritt-Log) oder mit Prüfschritt-Log, das nicht zur Fehlerklasse des Teils passt (Sequenz-Passung gegen die freigegebene Diagnose-Sequenz aus Baustein 4) | `[ ] aktiv / [ ] nicht ausgelöst` |
| **NTF-Trigger** | NTF-Quote über Schwelle | `[ ] aktiv / [ ] nicht ausgelöst` |

---

## 7. WEITERFÜHRUNG & FREIGABE

* **Weiter zu:** `[ ] M2 (NTF-REPRODUZIERT)` | `[ ] M4 (NTF-GESICHERT, Ursachenklasse belegt)` | `[ ] Handover an dmaic-root-cause-architect (HANDOVER_DMAIC.md)`
* **Optionale Rückkopplung:** `[ ] workshop-readiness-architect (Diagnose, Datenlieferung NTF-Risiko-Flag, Fehlanreiz-Befund)` | `[ ] aftersales-tech-leap-architect (TO-PRE-ID-Verzug)`
* **`[OFFENER PRÜFPUNKT]`:** `[Liste]`

**Freigabe (Rolle: Labor-/Analyseleitung):** `______________________` | **Datum:** `______________________`
