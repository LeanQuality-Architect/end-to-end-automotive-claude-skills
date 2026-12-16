# HANDOVER-PAKET AN `dmaic-root-cause-architect` (M4: DMAIC-PHASE 0 MIT 8D-SPIEGELFELD)

**Fall-ID / Sammel-ID:** `[ID]` | **Datum:** `[TT.MM.JJJJ]` | **Fall:** `[0-KM | FELD]`  
**Übergeber (Rolle):** `[Rolle]` | **Verknüpfte Dokumente:** `[Befundbericht, NTF-Audit-Protokoll, Verursacher-Matrix]`  
**Einstieg im Empfänger-Skill:** `PHASE 0: DEFINE`

---

## 1. ÜBERGABEKRITERIEN (MINDESTENS EINES ERFÜLLT)

| Kriterium | Prüfung | Zutreffend |
| :--- | :--- | :--- |
| Wiederkehrend / Cluster | Gleiches Fehlerbild an mehreren Fällen (Zahl `n` und Zeitraum aus Ist-Daten, Schwelle: `[OFFENER PRÜFPUNKT]`) | `[ ]` |
| Befundklasse B | Fehlerbild belegt, Ursache am Bauteil nicht ermittelbar | `[ ]` |
| Deshalb-Probe nicht bestanden | Falsifikation oder Physik/Logik offen | `[ ]` |
| `NTF-OFFEN` nach Eskalationsstufe 3 | Eskalationsleiter ohne Reproduktion, Symptom besteht | `[ ]` |
| Serienbezug unklar | Zusammenhang Lieferant, Serie-Entwicklung oder Werk nicht abgrenzbar | `[ ]` |

* **Übergabe-Gate:** Ist ein Kriterium erfüllt, bleibt der Fall in M4 blockiert, bis dieses Paket vollständig ist.

---

## 2. TEAM (8D D1: ANONYMISIERTE ROLLEN)

| Rolle | Funktion im Fall | Kürzel |
| :--- | :--- | :--- |
| Analyse/Labor | Befundung | `[Analyst A]` |
| Warranty/Qualität | Fallführung | `[Auditor A]` |
| Fachbereich | `[Konstruktion / Produktion / Werkstatt-Netz / Lieferantenqualität]` | `[Rolle]` |

* Keine Klarnamen (Privacy-Gate). Lieferanten und Kunden nur als „Lieferant X“, „Kunde X“.

---

## 3. Y-DEFINITION (8D D2, DMAIC: DEFINE)

| Feld | Inhalt |
| :--- | :--- |
| **Y (messbares Fehlermerkmal)** | `[Soll-Spezifikation vs. Ist-Abweichung in Zahlen]` |
| **Einheit / Prüfmittel** | `[…]` / `[…]` |
| **Baseline (Ist-Daten)** | Fallzahl `n`: `[…]`; Zeitraum: `[…]`; Fehlerrate: `[…]` |
| **Status-Tag** | `[FAKT / HYPOTHESE]` |

---

## 4. IS / IS-NOT (8D D2, AUS BEFUNDDATEN & STRATIFIZIERUNG)

| Dimension | IS (Fehler tritt auf) | IS-NOT (vergleichbar, tritt nicht auf) | Beleg |
| :--- | :--- | :--- | :--- |
| Baureihe / Variante | `[…]` | `[…]` | `[…]` |
| Teilenummer / Charge / Lieferant | `[…]` | `[…]` | `[…]` |
| Produktionszeitraum | `[…]` | `[…]` | `[…]` |
| Software-Stand | `[…]` | `[…]` | `[…]` |
| Werkstatt-Level / Markt | `[…]` | `[…]` | `[…]` |
| Einsatzprofil / km-Bereich | `[…]` | `[…]` | `[…]` |

* Vermengungen (z. B. Charge × Software × Werkstatt) sind benannt oder aufgelöst: `[ ] ja` | `[ ] offen`.

---

## 5. MSA-STATUS & EVIDENZKETTE (ERGÄNZUNG ZU D2)

**MSA-Status der Prüfmittel (aus Befundbericht):**

| Prüfmittel | MSA-Nachweis (Wiederholbarkeit/Vergleichbarkeit) | Status-Tag |
| :--- | :--- | :--- |
| `[…]` | `[ ] ja / [ ] nein` | `[FAKT / HYPOTHESE]` |

**Evidenzkette (offene Hypothesen markiert):**

| Glied | Aussage | Status-Tag | Beleg |
| :--- | :--- | :--- | :--- |
| Symptom | `[…]` | `[FAKT / HYPOTHESE]` | `[…]` |
| Befund | `[…]` | `[FAKT / HYPOTHESE]` | `[…]` |
| Ursache | `[…]` | `[UNBELEGTE HYPOTHESE]` | `[…]` |

* **Offene X-Hypothesen (zur Prüfung in dmaic Phase 2):** `[Liste, ohne Lösungsvorschläge]`

---

## 6. CONTAINMENT (8D D3: SOFORTSPERREN, KEINE URSACHENLÖSUNG)

| Sperre / Sofortmaßnahme | Wirkung | Technische Kopplung | Status |
| :--- | :--- | :--- | :--- |
| Teile-/Chargensperre | `[…]` | `[ERP / Portal]` | `[ ] aktiv / [ ] nicht erforderlich` |
| Sperrlager für Altteile | `[…]` | `[Lager-/Altteil-ID]` | `[ ] aktiv / [ ] nicht erforderlich` |
| Regress-Sperre | Lieferantenbelastung bis A3-Freigabe gesperrt | `[Abrechnungssystem]` | `[ ] aktiv` |
| Hotline-Pflichtfreigabe (bei `TO-PRE-ID`-Verzug) | `[…]` | `[Service-Portal]` | `[ ] aktiv / [ ] nicht erforderlich` |

* Containment ist technische Sperre, keine Lösung der Grundursache. Lösungsvorschläge sind erst in dmaic Phase 3 (IMPROVE) erlaubt.

---

## 7. RÜCKGABE-ERWARTUNG

* **Rückgabe von `dmaic-root-cause-architect`:** Freigegebenes A3-Protokoll nach EXIT-GATE 4.
* **Wirkung:** A3-Protokoll entsperrt die Regress- und Kostenzuordnung in M5 (Verursacher-Matrix und Regress-Dossier). Bis dahin bleibt die Regress-Sperre aktiv.
* **Rückkopplung bei Verfahrensausfall:** `[ ] aftersales-tech-leap-architect (Status-Reset [FAKT] → [HYPOTHESE – FELDAUSFALL PRÜFUNG LÄUFT])`
* **Paralleles Paket bei Sicherheits- und Verfahrensbezug (Fall-Weiche Achse 4 `BELEGT`):** `[ ] HANDOVER_HOMOLOGATION.md an aftersales-homologation-architect`. Baustein 1 klärt die technische Ursache, Baustein 7 entscheidet Gate und Reset. Mehrfach-Reset: Beide Tags bleiben getrennt.
* **`[OFFENER PRÜFPUNKT]`:** `[Liste]`

**Übergabe freigegeben (Rolle: Qualität/Warranty):** `______________________` | **Datum:** `______________________`
