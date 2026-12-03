# VERURSACHER- & KOSTEN-MATRIX (M5: ZUORDNUNG & ABSICHERUNG)

**Fall-ID / Sammel-ID:** `[ID]` | **Datum:** `[TT.MM.JJJJ]` | **Fall:** `[0-KM | FELD]`  
**Bearbeiter (Rolle):** `[Rolle]` | **Verknüpfte Dokumente:** `[Befundbericht, NTF-Audit-Protokoll, Regress-Dossier, A3 (falls vorhanden)]`

---

## 1. EINTRITTSPRÜFUNG

* [ ] Befund `[FAKT]` mit bestandener Deshalb-Probe **oder** freigegebenes A3-Protokoll aus `dmaic-root-cause-architect`
* **Verursacher-Hypothese aus Fall-Weiche (§1.D):** `[Lieferant | Serie-Entwicklung | Werk-Produktion | Werkstatt | Logistik | Kunde]`
* **Hypothese in M5:** `[ ] bestätigt` | `[ ] verworfen → neue Zuordnung`
* Ohne Eintrittsprüfung bleibt die Regress-Sperre aktiv.

---

## 2. VERURSACHER-MATRIX

| Verursacher | Auslöser / Abweichung | Nachweis-Pflicht (`[FAKT]`) | Nachweis vorhanden | Zuordnungs-Konsequenz | Verantwortlicher Bereich (Rolle) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Lieferant** | Teilefehler mit belegter Chargen-/Lieferantenzuordnung | Befund, Chain-of-Custody, Deshalb-Probe | `[ ]` | Regress-Dossier, Rechtsbasis durch Legal geprüft | `[Qualität Lieferant / Einkauf]` |
| **Serie-Entwicklung / Fahrzeugprojekt** | Konstruktions- oder Spezifikationsursache, späte Änderung (z. B. CAE-Delta, AEKO) | Ursache in Konstruktion/Änderung nachgewiesen | `[ ]` | Zuordnung zum Projektbudget (After-Sales-Kostenspalte im AEKO) | `[Fahrzeugprojekt]` |
| **Werk-Produktion** | Fertigungs-/Montageabweichung | Is/Is-Not aus `dmaic`, Prozessbezug belegt | `[ ]` | Interne Leistungsverrechnung, Rückkopplung an `dmaic-root-cause-architect` | `[Produktion / Qualität Werk]` |
| **Werkstatt / Händler** | NTF-Klasse „Diagnose/Werkstatt“ oder Reparaturfehler | Prüfschritt-Log, Leitfaden-Status, Reparaturdokumentation | `[ ]` | Abrechnungskorrektur (Rechtsbasis: Legal), Rückkopplung an `workshop-readiness-architect` | `[Händlernetz / Kundendienst]` |
| **Logistik** | Transport-/Lagerschaden | Eingangsdokumentation, Siegel-/Verpackungszustand | `[ ]` | Zuordnung an Logistikverantwortlichen | `[Logistik]` |
| **Kunde / Dritte** | Fremdeinwirkung (Befundklasse D) | Befund `[FAKT]` Klasse D | `[ ]` | Keine Gewährleistungszuordnung (Rechtsbasis: Legal) | `[Kundendienst / Legal]` |

* **Schwerpunkt 0-KM:** Werk-Produktion, Logistik, Händler-PDI. **Schwerpunkt FELD:** Lieferant, Serie-Entwicklung, Werkstatt.
* **Mehrfachverursachung:** Anteile werden nicht geschätzt. Fehlende Aufteilung = `[OFFENER PRÜFPUNKT]`.

---

## 3. KOSTEN × VERURSACHER (NUR IST-WERTE)

| Kostenart | Beleg-Pflicht | Quelle | Betrag | Währung | Zugeordnet an | Status-Tag |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Teilekosten | Teile-Nr., Rechnungsbeleg | ERP | `[…]` | `[…]` | `[Verursacher]` | `[FAKT / OFFENER PRÜFPUNKT]` |
| Arbeitswerte (AW), real | AW aus Werkstatt-Pilot / Abrechnungsbeleg | `workshop-readiness-architect` | `[…]` | `[…]` | `[Verursacher]` | `[FAKT / OFFENER PRÜFPUNKT]` |
| Logistik / Zoll | Transport-/Frachtbeleg | Logistik | `[…]` | `[…]` | `[Verursacher]` | `[FAKT / OFFENER PRÜFPUNKT]` |
| Diagnose- und Analysekosten | Laborbeleg | Labor / Controlling | `[…]` | `[…]` | `[Verursacher]` | `[FAKT / OFFENER PRÜFPUNKT]` |
| Folgekosten | Befundbericht, Beleg | Kundendienst | `[…]` | `[…]` | `[Verursacher]` | `[FAKT / OFFENER PRÜFPUNKT]` |
| Ersatzmobilität | Mietbeleg | Kundendienst | `[…]` | `[…]` | `[Verursacher]` | `[FAKT / OFFENER PRÜFPUNKT]` |

* **Beleg-Gate:** Position ohne Ist-Beleg ist nicht zuordenbar. Pauschale Ansätze und Schätzwerte sind unzulässig.
* **Zuordnungsprüfung:** Jede Kostenposition ist genau einem Verursacher oder einer belegten Aufteilung zugeordnet.

---

## 4. SAMMELAUSWERTUNG (WARRANTY-FORECAST NUR AUF IST-DATEN)

| Teilefamilie / Verursacher | Fallzahl `n` | Zeitraum | Belegte Gesamtkosten | Fälle mit Regress-Sperre | Wiederholmuster? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `[…]` | `[n]` | `[von–bis]` | `[…]` | `[n]` | `[ ] ja → Rückkopplung vda-kickoff-sla-architect` / `[ ] nein` |

* **Forecast / Rückstellung:** Nur aus Ist-Daten (Fallzahl `n`, Zeitraum, belegte Kosten je Fall). Fehlende Datenbasis = `[OFFENER PRÜFPUNKT]`, keine Annahmewerte.

---

## 5. POKA-YOKE-KOPPLUNG (SYSTEMISCHE BUCHUNGSSPERREN)

| Sperre | Auslöser | Wirkung | Status |
| :--- | :--- | :--- | :--- |
| **Regress-Sperre** | Checkliste im Regress-Dossier unvollständig | Lieferantenbelastung gesperrt | `[ ] aktiv / [ ] aufgehoben` |
| **Beleg-Gate** | Kostenposition ohne Ist-Beleg | Position nicht zuordenbar | `[ ] aktiv / [ ] aufgehoben` |
| **Frist-Wächter** | Frist läuft ab (Quelle: Vertrag/QSV/Legal) | Warnung, Eskalation an Fachbereichsleiter | `[ ] aktiv / [ ] nicht ausgelöst` |

---

## 6. OFFENE PRÜFPUNKTE & FREIGABE

* **`[OFFENER PRÜFPUNKT]`:** `[Liste: Anteile, fehlende Belege, Rechtsbasis, Fristen]`

**Freigabe Zuordnung (Rolle: Qualität/Warranty):** `______________________` | **Datum:** `______________________`  
**Freigabe Controlling (Rolle: Controlling):** `______________________` | **Datum:** `______________________`
