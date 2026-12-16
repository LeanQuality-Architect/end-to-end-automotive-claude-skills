# HOMOLOGATION_REGISTER_UND_HANDOVER

Baustein 7 `aftersales-homologation-architect`. Norm-Abgleich-Register, Gate-Register, Handover-Pakete B2 bis B5 (und B1), Berichtsgerüst, Privacy-Checkliste. Enthält bewusst keine Norm-, Regelungs- oder Gesetzeszitate. Alle Rechtsgrundlagen sind offen und gegen die Originalquelle durch die genannten Fachbereiche abzugleichen.

## 1. Norm-Abgleich-Register (vor dem ersten produktiven Einsatz)

| ID | Parameter | Stand im Skill | Zuständig | Status |
| :--- | :--- | :--- | :--- | :--- |
| NH-01 | Anwendbarer Typgenehmigungsrahmen und genehmigungsrelevante Eingriffe in der Reparatur | Keine Aussage | Homologation / Legal | `[OFFENER PRÜFPUNKT]` |
| NH-02 | Rolle und Beauftragung des Technischen Dienstes bei Hardware-Absicherung | Keine Aussage | Homologation | `[OFFENER PRÜFPUNKT]` |
| NH-03 | Crash-Lastfälle und Prüfumfänge je Stufe S2 bis S5 | Keine Aussage, nur Struktur | Crash-Abteilung | `[OFFENER PRÜFPUNKT]` |
| NH-04 | Matrix-Regeln R0 bis R11 und Kriterien K1 bis K11 (offen); Zulässigkeit eines reinen CAE-Deltas: entschieden am 2026-12-03, nur als Delta auf hardware-belegtem Basisverfahren, sonst keine Werkstatt-Freigabe; Qualifikations-Bindung (keine `TO-PRE-ID` bei S2 bis S5, HV-2, HV-3) | Entwurf | Crash-Abteilung | `[OFFENER PRÜFPUNKT]` |
| NH-05 | HV-Batterie: Sicherheits-, Dichtheits-, Isolations- und Brandschutzanforderungen, Grenzwerte | Keine Zahlen, nur Quellenpflicht | HV-Entwicklung / Hersteller | `[OFFENER PRÜFPUNKT]` |
| NH-06 | Transport und Lagerung beschädigter Batterien (Gefahrgut, Brandschutz) | Keine Aussage | Legal / Arbeitsschutz | `[OFFENER PRÜFPUNKT]` |
| NH-07 | ADAS-Kalibriertoleranzen je Fahrzeug und System | Keine Zahlen, nur Quellenpflicht | Hersteller / Entwicklung | `[OFFENER PRÜFPUNKT]` |
| NH-08 | Anforderungen an Software-Updates, Nachweis und Cybersicherheit bei Programmierzugang | Keine Aussage | Homologation / IT-Sicherheit / Legal | `[OFFENER PRÜFPUNKT]` |
| NH-09 | Definition und Teileliste D-Teile, Aufbewahrungsfristen | Keine Aussage | Konzern-Vorgabe / Legal | `[OFFENER PRÜFPUNKT]` |
| NH-10 | Datenschutz bei Rückverfolgung bis Fahrzeugebene (FIN-Hash, Speicherdauer) | Hash-Prinzip | Datenschutz / Legal | `[OFFENER PRÜFPUNKT]` |
| NH-11 | Haftungs-, Gewährleistungs- und Vertragsfragen bei gesperrten oder zurückgesetzten Verfahren (Werkstattverträge, Händlerverträge) | Keine Aussage | Legal | `[OFFENER PRÜFPUNKT]` |
| NH-12 | Zuordnung der Homologationsnachweise zu den RG-Stufen | Keine Aussage | B2, projektspezifisch | `[OFFENER PRÜFPUNKT]` |
| NH-13 | Neuer Status-Tag `[HYPOTHESE – HOMOLOGATION PRÜFUNG LÄUFT]` und Mehrfach-Reset-Regel in die Tag-Liste des MASTER_KONTEXT aufnehmen (Textvorschlag im Ergänzungspaket) | Vorschlag | Projektleitung Suite | `[OFFENER PRÜFPUNKT]` |
| NH-14 | Kfz-GVO-Bezug: Zugangsbeschränkungen für Diagnose-/Programmierzugang und Teilefreigabe-Sperren (objektive Begründung, Diskriminierungsfreiheit) | Keine Aussage | Legal / Kfz-GVO | `[OFFENER PRÜFPUNKT]` |
| NH-15 | Betrieb von Gate- und Portal-Sperren nach SOP + 6 Monate (Baustein 4 endet dort, B7 gilt bis EOP + 10 Jahre); Behandlung laufender Aufträge und ausgelieferter Reparaturen bei Reset | Keine Aussage | Service Engineering / Legal | `[OFFENER PRÜFPUNKT]` |
| NH-16 | Entscheidungsweg bei unbelegtem, sicherheitsrelevantem Verdacht (Produktsicherheit, Containment-Maßnahmen) | Keine Aussage | Produktsicherheit / Legal | `[OFFENER PRÜFPUNKT]` |
| NH-17 | Vergütungsstruktur Diagnose-AW und Teiletausch-AW, NTF-Risiko-Schwelle, Hotline-Reaktionszeit (Ergänzungspunkt EP-DIAG) | Keine Aussage | Vertrieb / Legal / Service Engineering | `[OFFENER PRÜFPUNKT]` |

## 2. Gate-Register

| Gate | Name | Auslöser | Zustände | Setzt B4 im Portal |
| :--- | :--- | :--- | :--- | :--- |
| HG-1 | Klassifikation | Neues Verfahren | OFFEN, KLASSIFIZIERT | Anlage nur mit Klassifikation |
| HG-2 | Crash/Hardware | H3-Entscheidung | GESPERRT, FREIGABE-ANGEFORDERT, ENTSPERRT-NR, ENTSPERRT-CAE, ENTSPERRT-HW, ZURÜCKGESETZT | Verfahren, Leitfaden, Teilebestellung |
| HG-3 | Fügeverfahren | Prozessdaten, Werkzeug, Qualifikation | GESPERRT, ENTSPERRT | Auftragsschritte |
| HG-4 | HV | Quarantäne, Dichtheit, Isolation | GESPERRT, ENTSPERRT | Fahrzeug-Rückgabe |
| HG-5 | Kalibrierung | Protokoll, Toleranz | GESPERRT, ENTSPERRT | Auftragsabschluss |
| HG-6 | Software | Soll/Ist-Abgleich | GESPERRT, ENTSPERRT | Auftragsabschluss, Programmierzugang |
| HG-7 | D-Teile | Eintrag, Paarung | GESPERRT, ENTSPERRT | Auftragsabschluss, Scan |
| HG-8 | Rückkopplung | Belegter Befund aus Baustein 5, CAE-Delta-Reset aus Baustein 3 | AKTIV, AUSGELÖST | Automatische Rücksetzung von HG-2 (nur auf belegter Basis) |
| HG-10 | Diagnose-vor-Tausch | Teilefreigabe bei NTF-Risiko ohne Diagnose-Nachweis | Wirkung über Baustein 4 und 5 | EP-DIAG, v2.3.0 |
| HG-9 | Privacy | Klarname, Klartext-FIN | PRÜFUNG | Ausgabefreigabe |

Versionsbindung: Alle Gates beziehen sich auf Verfahrens-Version, Modell, Variante, Bauzustand. Eine Änderung eines dieser Felder setzt die Gates zurück.

## 3. Handover-Pakete

### 3.1 B7 → B4 (Gate-Status-Paket)

| Feld | Inhalt |
| :--- | :--- |
| HOM-ID, Verfahrens-Version, Geltungsbereich | |
| Gate-Status HG-1 bis HG-8 | |
| `CG-ID` und Stufe, Tag | |
| Auflagen (Werkzeug, Prozessdaten, Qualifikation als `Training-Order-ID`) | |
| Teile-Paarungen (ET, Bauzustand) | |
| Reset-Trigger | |
| Rückgabe erwartet: Pilot-Ergebnis, reale AW (`[FAKT]`) | |

Entscheidung über Freigabe und Sperre im ERP/Portal trifft B4 auf Basis dieses Pakets. B7 setzt die Sperre nicht selbst.

### 3.2 B5 → B7 (Feldfall mit Sicherheitsbezug, anonymisiert)

| Feld | Inhalt |
| :--- | :--- |
| Fall-ID, FIN-Hash | |
| Symptom, Befund, Ursache (strikt getrennt, Tag) | |
| Befundklasse, NTF-Status | |
| Verfahrens-Bezug (Version, Werkstatt-ID anonymisiert) | |
| Altteil-Status und Chain-of-Custody | |
| Sicherheitsbezug: Crash, HV, ADAS, D-Teil | |

Wirkung: Bei belegtem Verfahrensbezug (Fall-ID mit Nachweisreferenz) wird HG-2 `ZURÜCKGESETZT`, das Verfahren zusätzlich auf `[HYPOTHESE – HOMOLOGATION PRÜFUNG LÄUFT]` gesetzt. Baustein 3 führt parallel `[HYPOTHESE – FELDAUSFALL PRÜFUNG LÄUFT]` (Mehrfach-Reset). Rückkehr nach `[FAKT]` nur, wenn jeder Grund einzeln mit physischem Nachweis geschlossen ist. Unbelegter Verdacht: Eskalation an Produktsicherheit und Hotline-Pflichtfreigabe, kein automatischer Reset (NH-16).

### 3.3 B7 → B5 (Prüfumfang-Hinweis; den Prüfplan legt Baustein 5 selbst fest)

| Feld | Inhalt |
| :--- | :--- |
| Zu prüfender Fehlermodus (z. B. Fügeverbindung, Dichtheit, Kalibrierung) | |
| Gewünschte Befundung (zerstörend, zerstörungsfrei, Messung) | |
| Verfahrens-Version und Prozessdaten der Reparatur | |
| Referenz zu Versuchsbericht und `CG-ID` | |

### 3.4 B3 ↔ B7 (Track A/B und CAE-Delta)

| Richtung | Inhalt |
| :--- | :--- |
| B3 → B7 | Verfahrensdossier, Track (A: Kasko/Liegenbleiber, B: Tiefenstruktur), bestandenes Prüfverfahren, CAE-Ergebnis `[CAD-VORBEHALT]`, Korrelationsnachweis |
| B3 → B7 (Reset) | CAE-Delta-Reset: Gate `ZURÜCKGESETZT`, Watchdog bleibt bei Baustein 3 |
| B7 → B3 | Stufe, Gate-Status, Werkstatt-Flag, Nachweisanforderung |

### 3.5 B2 ↔ B7 (Reifegrad)

| Richtung | Inhalt |
| :--- | :--- |
| B2 → B7 | RG-Stand, Variantenumfang, Lieferanten-SLAs |
| B7 → B2 | Zeitbedarf für Hardware-Absicherung als Anforderung an RG-Plan, Gate-Neubewertung (kein Zahlenwert ohne Quelle) |

### 3.6 B7 → B1 (Handover DMAIC Phase 0)

Auslöser: Deshalb-Probe nicht abschließbar, wiederholter Gate-Reset ohne geklärte Ursache. Inhalt: Abweichungsbild (Y), Zeitverlauf, Gate-Historie, Nachweislage mit Tags. Rückkopplung: Abgeschlossenes A3-Protokoll entsperrt kein Gate ohne physischen Nachweis.

## 4. Berichtsgerüst (Homologations-Dossier)

1. Deckblatt: HOM-ID, Verfahrens-Version, Geltungsbereich, Datum, Rolle/Kürzel Verantwortliche
2. Klassifikation H0 mit Begründung
3. Verfahrensdossier H1
4. Matrix-Bewertung K1 bis K11, Regeln, Stufenvorschlag
5. Entscheidung Crash-Abteilung (`CG-ID`), Abweichungen vom Vorschlag
6. Domänen-Gates: HV, ADAS/SW, D-Teile
7. Nachweisverzeichnis (ID, Typ, Tag)
8. Offene Prüfpunkte mit Zuständigkeit
9. Gate-Status-Paket für B4
10. Reset-Trigger und Überwachung (H6)

## 5. Privacy-Checkliste

| Nr. | Prüfpunkt | Erledigt |
| :--- | :--- | :--- |
| 1 | Keine Klarnamen, Personen nur als `[Rolle / Kürzel]` | |
| 2 | FIN nur als Hash | |
| 3 | Lieferanten, Kunden, Werkstätten anonymisiert | |
| 4 | Keine Roh-Kundendaten in Berichten | |
| 5 | Versuchs- und Messdaten nur mit Dokument-ID | |
| 6 | Keine Norm- oder Gesetzeszitate ohne Originalabgleich | |
| 7 | Keine Zahlenwerte ohne Quelle | |
