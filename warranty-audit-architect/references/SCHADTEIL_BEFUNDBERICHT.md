# SCHADTEIL-BEFUNDBERICHT (M2: VDA-LOGIK „SCHADTEILANALYSE FELD“)

**Fall-ID:** `[ID]` | **Datum:** `[TT.MM.JJJJ]` | **Fall:** `[0-KM | FELD]` | **Befundstelle:** `[Labor / Rolle]`  
**Analyst (Rolle, anonymisiert):** `[Analyst A]` | **VDA-Ausgabestand:** `[OFFENER PRÜFPUNKT]`

---

## 1. IDENTIFIKATION & CHAIN-OF-CUSTODY

| Feld | Wert |
| :--- | :--- |
| FIN-Hash / Baureihe | `[Hash]` / `[Code]` |
| Produktionsdatum / km | `[TT.MM.JJJJ]` / `[km]` |
| Einsatzprofil | `[Beschreibung / OFFENER PRÜFPUNKT]` |
| Teile-Nr. / ET-Bauzustand | `[Nr.]` / `[Bauzustand]` |
| Lieferant (anonymisiert) / Charge | `[Lieferant X]` / `[Charge]` |
| Altteil-ID | `[ID]` |

**Chain-of-Custody (Custody-Gate):**
* [ ] Entnahme dokumentiert (Ort, Zeitstempel, Rolle)
* [ ] Versand/Transport lückenlos (Siegel-/ID-Nachweis)
* [ ] Eingang gegen Begleitpapiere geprüft
* **Ergebnis:** `[ ] lückenlos` | `[ ] Lücke → Befund höchstens [HYPOTHESE]`

---

## 2. SYMPTOM (NICHT BEFUND)

| Feld | Inhalt | Status-Tag |
| :--- | :--- | :--- |
| Kundenaussage | `[Text]` | `[FAKT / HYPOTHESE]` |
| DTC / Freeze-Frame | `[Code / Werte]` | `[FAKT / HYPOTHESE]` |
| Ticket-ID | `[ID]` | – |
| Werkstatt-Level / Prüfschritte | `[L1–L3]` / `[Schritte laut Prüfschritt-Log]` | `[FAKT / OFFENER PRÜFPUNKT]` |
| Leitfaden-Status | `[Training-Order-ID / TO-PRE-ID / keiner]` | `[FAKT]` |

---

## 3. PRÜFPLAN (VOR PRÜFBEGINN FIXIERT, PRÜFPLAN-GATE)

**Fixiert am / von (Rolle):** `[TT.MM.JJJJ, hh:mm]` / `[Rolle]`

| Stufe | Prüfschritt | Prüfmittel | MSA-Nachweis | Einsatzbedingungen | Abbruch-/Eskalationskriterium |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2 Sichtprüfung | `[…]` | `[…]` | `[ ] ja / [ ] nein` | `[…]` | `[…]` |
| 3 Funktion / zerstörungsfrei | `[…]` | `[…]` | `[ ] ja / [ ] nein` | `[Temp., Spannung, Vibration, Zeit]` | `[…]` |
| 4 Zerstörende Analyse | `[…]` | `[…]` | `[ ] ja / [ ] nein` | `[…]` | `[…]` |

* [ ] Prüfplan vor erster Messung fixiert. Nachträgliche Kürzung unzulässig.

---

## 4. PRÜFABLAUF & MESSDATEN

| Stufe | Zeitstempel | Ergebnis / Messwert | Einheit | Prüfmittel | n | Status-Tag |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 Eingangsdokumentation (Fotos, Zustand) | `[…]` | `[…]` | – | – | – | `[FAKT]` |
| 2 Sichtprüfung | `[…]` | `[…]` | – | `[…]` | `[n]` | `[FAKT / HYPOTHESE]` |
| 3 Funktion / zerstörungsfrei | `[…]` | `[…]` | `[…]` | `[…]` | `[n]` | `[FAKT / HYPOTHESE]` |
| 4 Zerstörende Analyse | `[…]` | `[…]` | `[…]` | `[…]` | `[n]` | `[FAKT / HYPOTHESE]` |

**Zerstörungs-Gate (Stufe 4):**
* [ ] Stufen 1 bis 3 vollständig dokumentiert
* [ ] Freigabe erteilt (Rolle / Zeitstempel): `[…]`
* [ ] Rückstellmuster gesichert, soweit möglich

---

## 5. BEFUND

* **Befundklasse:** `[ ] A: Fehler bestätigt, Fehlerbild beschrieben` | `[ ] B: Fehler bestätigt, Ursache offen` | `[ ] C: Fehler nicht bestätigt (NTF)` | `[ ] D: Fremdeinwirkung`
* **Fehlerbild (nur Befund, keine Ursache):** `[Beschreibung mit Messdaten]`
* **Befund-Status:** `[ ] [FAKT]` | `[ ] [HYPOTHESE]`

**Sperren-Check (alle vier Pflicht für `[FAKT]`):**
* [ ] Prüfplan-Gate bestanden
* [ ] MSA-Gate bestanden
* [ ] Custody-Gate bestanden
* [ ] Zerstörungs-Gate bestanden (falls Stufe 4 durchgeführt)

---

## 6. WEITERFÜHRUNG & OFFENE PRÜFPUNKTE

* **Routing:** `[ ] M4 (Klasse A/B)` | `[ ] M3 (Klasse C, NTF-Status: NTF-OFFEN)` | `[ ] M5 (Klasse D, Nachweis [FAKT] Pflicht)`
* **Übergabekriterium an dmaic-root-cause-architect (M4, 4D):** `[ ] ja` | `[ ] nein`
* **`[OFFENER PRÜFPUNKT]`:** `[Liste]`

---

## 7. FREIGABE

**Befundbericht freigegeben (Rolle: Labor-/Analyseleitung):** `______________________`  
**Datum:** `______________________`
