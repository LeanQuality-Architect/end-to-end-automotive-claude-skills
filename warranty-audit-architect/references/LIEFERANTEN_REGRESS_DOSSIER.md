# LIEFERANTEN-REGRESS-DOSSIER (M5: REGRESS- & KOSTENABSICHERUNG)

**Fall-ID / Sammel-ID:** `[ID]` | **Datum:** `[TT.MM.JJJJ]` | **Fall:** `[0-KM | FELD]`  
**Lieferant (anonymisiert):** `[Lieferant X]` | **Teilefamilie / Teile-Nr.:** `[Nr.]` | **Charge(n):** `[…]`  
**Bearbeiter (Rolle):** `[Rolle]` | **Rechtsprüfung (Rolle):** `[Legal / OFFENER PRÜFPUNKT]`

---

## 1. REGRESS-SPERRE: CHECKLISTE (ALLE PUNKTE PFLICHT)

| # | Prüfpunkt | Beleg / Verweis | Status |
| :--- | :--- | :--- | :--- |
| 1 | Befund `[FAKT]` | Befundbericht `[Fall-ID]` | `[ ]` |
| 2 | Teil eindeutig Lieferant und Charge zugeordnet | Teile-Nr., Charge, Altteil-ID | `[ ]` |
| 3 | Chain-of-Custody lückenlos | Befundbericht §1 | `[ ]` |
| 4 | Deshalb-Probe bestanden (bzw. A3 freigegeben) | M4-Protokoll / A3-Referenz | `[ ]` |
| 5 | Vertragsbasis durch Legal geprüft | `[Prüfvermerk]` | `[ ]` |
| 6 | Kosten mit Ist-Beleg | Abschnitt 4 | `[ ]` |

* **Ergebnis:** `[ ] vollständig → Regress zulässig` | `[ ] offene Punkte → Regress-Sperre bleibt aktiv`
* Kein Teilregress auf Basis von Hypothesen.

---

## 2. EVIDENZKETTE (AUS M4)

| Glied | Aussage | Status-Tag | Beleg |
| :--- | :--- | :--- | :--- |
| Symptom | `[…]` | `[FAKT / HYPOTHESE]` | `[Ticket, DTC, Freeze-Frame]` |
| Befund | `[…]` | `[FAKT / HYPOTHESE]` | `[Befundbericht]` |
| Ursache | `[…]` | `[FAKT / HYPOTHESE]` | `[Messdaten, Physik/Logik]` |

**Deshalb-Probe:**
* [ ] Rückwärtsprüfung bestanden
* [ ] Falsifikation bestanden (Fälle mit X ohne Y geprüft, Y verschwindet bei Abstellen von X)
* [ ] Physik/Logik belegt

---

## 3. VERURSACHER-ZUORDNUNG

| Verursacher | Nachweis (`[FAKT]`) | Anteil |
| :--- | :--- | :--- |
| Lieferant | `[…]` | `[belegt / OFFENER PRÜFPUNKT]` |
| Serie-Entwicklung / Fahrzeugprojekt | `[…]` | `[belegt / OFFENER PRÜFPUNKT]` |
| Werk-Produktion | `[…]` | `[belegt / OFFENER PRÜFPUNKT]` |
| Werkstatt / Händler | `[…]` | `[belegt / OFFENER PRÜFPUNKT]` |
| Logistik | `[…]` | `[belegt / OFFENER PRÜFPUNKT]` |
| Kunde / Dritte | `[…]` | `[belegt / OFFENER PRÜFPUNKT]` |

* Anteile werden nicht geschätzt. Fehlende Aufteilung = `[OFFENER PRÜFPUNKT]`.

---

## 4. KOSTENBELEGE (NUR IST-WERTE)

| Kostenart | Beleg (Art / Nr.) | Betrag | Währung | Status-Tag |
| :--- | :--- | :--- | :--- | :--- |
| Teilekosten | `[Bestell-/Rechnungsbeleg]` | `[…]` | `[…]` | `[FAKT / OFFENER PRÜFPUNKT]` |
| Arbeitswerte (AW), real | `[Pilot-/Abrechnungsbeleg]` | `[…]` | `[…]` | `[FAKT / OFFENER PRÜFPUNKT]` |
| Logistik / Zoll | `[Transport-/Frachtbeleg]` | `[…]` | `[…]` | `[FAKT / OFFENER PRÜFPUNKT]` |
| Diagnose- und Analysekosten | `[Laborbeleg]` | `[…]` | `[…]` | `[FAKT / OFFENER PRÜFPUNKT]` |
| Folgekosten | `[Befundbericht, Beleg]` | `[…]` | `[…]` | `[FAKT / OFFENER PRÜFPUNKT]` |
| Ersatzmobilität | `[Mietbeleg]` | `[…]` | `[…]` | `[FAKT / OFFENER PRÜFPUNKT]` |

* **Beleg-Gate:** Position ohne Ist-Beleg ist nicht zuordenbar (`[OFFENER PRÜFPUNKT]`). Pauschale Ansätze sind unzulässig.

---

## 5. LIEFERANTEN-BETEILIGUNG & WIDERSPRUCHS-GATE

* **Gegenanalyse / Rückstellmuster (vertragsabhängig):** `[ ] vorgesehen` | `[ ] nicht vorgesehen` | `[OFFENER PRÜFPUNKT: QSV]`
* **Lieferanten-Stellungnahme eingegangen:** `[ ] ja, am [TT.MM.JJJJ]` | `[ ] nein`

**Widerspruchs-Gate (bei bestrittenem Befund):**

| Vergleichspunkt | Befund (intern) | Gegenbefund (Lieferant) | Abweichung |
| :--- | :--- | :--- | :--- |
| Prüfplan | `[…]` | `[…]` | `[…]` |
| Prüfmittel / MSA | `[…]` | `[…]` | `[…]` |
| Einsatzbedingungen | `[…]` | `[…]` | `[…]` |
| Messergebnis | `[…]` | `[…]` | `[…]` |

* **Entscheidung:** `[ ] Befund unter gleichen Bedingungen reproduzierbar → [FAKT]` | `[ ] nicht reproduzierbar → zurück zu M2 bzw. M4`

---

## 6. FRISTEN (FRIST-WÄCHTER)

| Frist | Quelle | Ablaufdatum | Warnung / Eskalation (Vorlaufzeit) |
| :--- | :--- | :--- | :--- |
| Regress-/Meldefrist | `[Vertrag / QSV / Legal]` | `[TT.MM.JJJJ / OFFENER PRÜFPUNKT: Legal]` | `[OFFENER PRÜFPUNKT]` |
| Verjährung | `[Legal]` | `[TT.MM.JJJJ / OFFENER PRÜFPUNKT: Legal]` | `[OFFENER PRÜFPUNKT]` |

---

## 7. WEITERFÜHRUNG & FREIGABE

* **Rückkopplung (optional):** `[ ] vda-kickoff-sla-architect (Lieferanten-SLA, wiederkehrendes Regress-Muster)` | `[ ] workshop-readiness-architect (Verursacher Werkstatt)`
* **`[OFFENER PRÜFPUNKT]`:** `[Liste inklusive Legal/QSV-Punkte]`

**Freigabe Regress (Rolle: Qualität/Warranty):** `______________________` | **Datum:** `______________________`  
**Freigabe Rechtsprüfung (Rolle: Legal):** `______________________` | **Datum:** `______________________`
