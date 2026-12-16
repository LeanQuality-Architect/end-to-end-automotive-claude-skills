# HANDOVER-PAKET SICHERHEIT AN `aftersales-homologation-architect` (M4, SCHRITT 4G)

**Fall-ID / Sammel-ID:** `[ID]` | **Datum:** `[TT.MM.JJJJ]` | **Fall:** `[0-KM | FELD]`  
**Übergeber (Rolle):** `[Rolle]` | **Verknüpfte Dokumente:** `[Befundbericht, NTF-Audit-Protokoll, Verursacher-Matrix]`  
**Auslöser:** Fall-Weiche Achse 4 `BELEGT` (physisch nachgewiesener Befund, Vorsorgeprinzip)

---

## 1. AUSLÖSEPRÜFUNG

| Kriterium | Prüfung | Zutreffend |
| :--- | :--- | :--- |
| Befund `[FAKT]` | Befundklasse A bis D im Befundbericht dokumentiert, Chain-of-Custody bewertet, Prüfplan und MSA bestanden | `[ ]` |
| Verfahrensbezug belegt | Bezug zu freigegebenem Reparaturverfahren mit Verfahrens-Version und `CG-ID` belegt (Nachweisreferenz) | `[ ]` |
| Sicherheitsrelevanz | Einstufung nach Vorgabe der Produktsicherheit (`[OFFENER PRÜFPUNKT]`) | `[ ]` |

* Unbelegter Sicherheitsverdacht (Achse 4 `VERDACHT`) löst dieses Paket nicht aus, sondern den Eskalationshinweis an Produktsicherheit und Hotline (NH-16, `[OFFENER PRÜFPUNKT: Produktsicherheit / Legal]`).
* **Sicherheits-Übergabe-Gate:** Bei `BELEGT` bleibt der Fall in M4 blockiert (M5 gesperrt), bis dieses Paket erstellt ist.

---

## 2. FALL (ANONYMISIERT)

| Feld | Inhalt |
| :--- | :--- |
| **Fall-ID** | `[ID]` |
| **FIN-Hash** | `[Hash]` |
| **Fahrzeugstatus** | `[0-KM | FELD]` |
| **Rolle / Kürzel** | `[Rolle]` (keine Klarnamen) |

---

## 3. EVIDENZKETTE (SYMPTOM, BEFUND, URSACHE GETRENNT)

| Glied | Aussage | Status-Tag | Beleg |
| :--- | :--- | :--- | :--- |
| Symptom | `[…]` | `[FAKT / HYPOTHESE]` | `[…]` |
| Befund | `[…]` | `[FAKT]` | `[Befundbericht, Fall-ID]` |
| Ursache | `[…]` | `[HYPOTHESE]` bis zur bestandenen Deshalb-Probe | `[…]` |

* **Befund:** Befundklasse `[A / B / C / D]`, NTF-Status `[…]`, Prüfplan-Status `[…]`, MSA-Status `[…]`.

---

## 4. VERFAHRENSBEZUG & SICHERHEITSBEZUG

| Feld | Inhalt |
| :--- | :--- |
| **Verfahrens-Version** | `[…]` |
| **Werkstatt-Level und -Flag** | `[L1 / L2 / L3]` / `[L3-BODY / L3-HV-DRIVE / L3-EE-ADAS]` |
| **`CG-ID`** | `[…]` |
| **Gate-Status laut Baustein 7** | `[GESPERRT / ENTSPERRT-NR / ENTSPERRT-CAE / ENTSPERRT-HW / ZURÜCKGESETZT]` |
| **Sicherheitsbezug** | `[Crash-Struktur / Rückhaltesystem / HV / ADAS-Sensorik / D-Teil]` |

---

## 5. ALTTEIL

| Feld | Inhalt |
| :--- | :--- |
| **Altteil-ID** | `[…]` |
| **Chain-of-Custody-Status** | `[lückenlos / Lücke → höchstens HYPOTHESE]` |
| **Rückführ-Status** | `[…]` |

---

## 6. CONTAINMENT-HINWEIS (KEINE MASSNAHMENENTSCHEIDUNG)

* **Eskalationshinweis an Produktsicherheit und Hotline erfolgt:** `[ ] ja` | `[ ] nein` | `[ ] nicht erforderlich`
* Containment entscheidet die Produktsicherheit, nicht Baustein 5: `[OFFENER PRÜFPUNKT: Produktsicherheit / Legal]`.

---

## 7. RÜCKGABE-ERWARTUNG

* **Reset-Entscheidung:** Gate, Reset und Tag `[HYPOTHESE – HOMOLOGATION PRÜFUNG LÄUFT]` setzt `aftersales-homologation-architect`, nicht Baustein 5.
* **Mehrfach-Reset:** Bei Feldausfall zusätzlich Rückmeldung an `aftersales-tech-leap-architect` (`[HYPOTHESE – FELDAUSFALL PRÜFUNG LÄUFT]`). Beide Tags bleiben getrennt, die Rückkehr nach `[FAKT]` erfolgt je Grund mit physischem Nachweis.
* **Paralleles Paket:** `[ ] HANDOVER_DMAIC.md an dmaic-root-cause-architect` (technische Ursache).
* **Rückgabe von Baustein 7:** Gate-Entscheidung und Reset-Status (informativ), Prüfumfang-Hinweis für weitere Befundung.
* **`[OFFENER PRÜFPUNKT]`:** `[Liste]`

**Übergabe freigegeben (Rolle: Qualität/Warranty):** `______________________` | **Datum:** `______________________`
