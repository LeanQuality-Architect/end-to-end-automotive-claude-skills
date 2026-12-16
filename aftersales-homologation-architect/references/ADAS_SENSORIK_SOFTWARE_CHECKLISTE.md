# ADAS_SENSORIK_SOFTWARE_CHECKLISTE

Baustein 7 `aftersales-homologation-architect`, Modul M3. Kalibriertoleranzen und typgenehmigungsrelevante Eingriffe nach Reparatur. Alle Toleranzen, Zielwerte und Software-Sollstände stammen aus Herstellerdokumenten mit Dokument-ID. Im Skill sind keine Zahlenwerte hinterlegt.

## 1. Eingriffs-Kalibrier-Matrix

Zuordnung: welcher Eingriff löst welche Prüf- und Kalibrierpflicht aus. Die Pflicht je Fahrzeug stammt aus dem Herstellerleitfaden (Dokument-ID eintragen). Fehlt die Quelle, gilt die Pflicht als bestehend (`[OFFENER PRÜFPUNKT]`, strengere Annahme).

| Nr. | Eingriff | Geometrie-Nachweis vorab | Sensor-Kalibrierung | Software-Abgleich | Funktionsabnahme | Quelle (Dokument-ID) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| E1 | Strukturreparatur, Richten, Teilabschnitt | Karosserie-Vermessung | Pflicht, wenn Sensorlage betroffen oder unklar | Soll/Ist | Pflicht | |
| E2 | Achs-/Fahrwerkseingriff, Spur, Sturz | Achsvermessung | Pflicht für Kamera- und Radarsysteme je Vorgabe | Soll/Ist | Pflicht | |
| E3 | Frontscheibe (Kamera) | Einbaulage | Pflicht je Vorgabe | Soll/Ist | Pflicht | |
| E4 | Stoßfänger, Radarbereich, Lackierung, Zierteile im Strahlengang | Einbaulage, Dicke und Material je Vorgabe | Pflicht je Vorgabe | Soll/Ist | Pflicht | |
| E5 | Sensortausch (Radar, Kamera, Ultraschall, Lidar) | Einbaulage | Pflicht | Soll/Ist, Variantenkodierung | Pflicht | |
| E6 | Steuergeräte-Tausch oder Programmierung | n. a. | Pflicht je Vorgabe | Soll/Ist, Freischaltung nur über Backend | Pflicht | |
| E7 | Airbag-/Rückhalte-Sensorik (Beschleunigungssensoren, Crash-Sensoren) | Einbaulage | Initialisierung je Vorgabe | Soll/Ist | Pflicht | |
| E8 | Batterie-/Bordnetz-Eingriff mit Auswirkung auf Steuergeräte-Zustand | n. a. | je Vorgabe | Soll/Ist | Pflicht | |
| E9 | Software-Update oder Parameteränderung | n. a. | je Vorgabe | Soll/Ist, Freigabestand | Pflicht | |

## 2. Kalibrierprotokoll (Pflichtbeleg)

| Feld | Eintrag |
| :--- | :--- |
| HOM-ID / Auftrags-ID | |
| FIN-Hash | |
| Eingriff laut Matrix (E1 bis E9) | |
| Herstellerdokument für Toleranzen (ID, Stand) | |
| Kalibrierverfahren (statisch, dynamisch, kombiniert, je Vorgabe) | |
| Umgebungs- und Aufstellbedingungen (Ebenheit, Beleuchtung, Zielwand, Abstand je Vorgabe) | |
| Messmittel- und Kalibrierstandsgeräte-ID, Kalibrierstand | |
| Soll-Werte (Quelle) und Ist-Werte | |
| Ergebnis je Sensor: innerhalb Toleranz ja/nein | |
| Software-Stand Soll und Ist (Steuergeräte-Liste) | |
| Rolle/Kürzel Techniker, `Training-Order-ID` | |
| Datum | |

## 3. Reihenfolge-Logik (Poka-Yoke)

1. Karosserie-Geometrie bestätigt (Messprotokoll-Upload)
2. Achs-/Fahrwerksgeometrie bestätigt
3. Sensor-Einbaulage und Strahlengang bestätigt
4. Software-Soll/Ist abgeglichen
5. Sensor-Kalibrierung durchgeführt
6. Funktionsabnahme (Fehlerspeicher, Funktionstest je Vorgabe)

Das Portal öffnet einen Schritt erst, wenn der vorige Schritt mit Beleg abgeschlossen ist.

## 4. Typgenehmigungsrelevante Eingriffe

| Nr. | Prüffrage | Zuständig | Status |
| :--- | :--- | :--- | :--- |
| G1 | Verändert der Eingriff einen genehmigten Zustand (Sensorlage, Software-Version, Parameter, Fahrzeugdaten)? | Homologation | `[OFFENER PRÜFPUNKT]` |
| G2 | Sind Software-Stände und Parameter über ein freigegebenes Backend identifizierbar und nachvollziehbar? | IT / Software | `[OFFENER PRÜFPUNKT]` |
| G3 | Welche Anforderungen an Software-Updates und deren Nachweis gelten für das Fahrzeug (Rechtsgrundlage)? | Homologation / Legal | `[OFFENER PRÜFPUNKT]` |
| G4 | Welche Anforderungen an Cybersicherheit und Manipulationsschutz gelten für die Diagnose- und Programmierzugänge in der Werkstatt? | IT-Sicherheit / Legal | `[OFFENER PRÜFPUNKT]` |
| G5 | Ist eine Re-Zertifizierung oder Meldung an Genehmigungsbehörde / Technischen Dienst erforderlich? | Homologation | `[OFFENER PRÜFPUNKT]` |
| G6 | Sind Zugangsbeschränkungen für Diagnose- und Programmierzugang objektiv begründet und diskriminierungsfrei (Kfz-GVO-Bezug aus Baustein 2)? | Legal / Kfz-GVO | `[OFFENER PRÜFPUNKT]` (NH-14) |

Bis zur Klärung gilt: Eingriffe mit G1 "ja" oder "unklar" sind im Portal nur über das freigegebene Backend ausführbar, Eigenprogrammierung ist gesperrt.

## 5. Messunsicherheit und Fähigkeit

* Messmittel und Kalibrierstandsgeräte benötigen Fähigkeitsnachweis und Kalibrierstand. Verfahren und Grenzwert: Herstellervorgabe.
* Bezug MSA: Prüfplan-/MSA-Logik aus B5 (Labor) gilt entsprechend für Werkstatt-Messmittel; Anforderung `[OFFENER PRÜFPUNKT]`.
* Ein Ergebnis nahe der Toleranzgrenze wird als nicht bestanden behandelt, solange die Messunsicherheit nicht belegt ist.

## 6. Poka-Yoke

| Sperre | Riegel |
| :--- | :--- |
| HG-5 Kalibrier-Gate | Auftragsabschluss gesperrt ohne Protokoll, oder bei Wert außerhalb Toleranz |
| HG-5a Reihenfolge | Portal-Schritte nur nacheinander mit Beleg |
| HG-5b Messmittel | Messmittel ohne gültigen Kalibrierstand nicht auswählbar |
| HG-6 Software-Gate | Abschluss gesperrt, bis Soll/Ist-Abgleich im Backend erfolgt |
| HG-6a Zugang | Programmier- und Diagnose-Zugang nur mit gültiger `Training-Order-ID` und Rollenrecht |
| HG-10 Diagnose-vor-Tausch | Sensor- oder Steuergeräte-Teilefreigabe (E5, E6) nur mit Diagnose-Nachweis bei NTF-Risiko (Ergänzungspunkt EP-DIAG, Wirkung über Baustein 4 und 5) |
| HG-6b Rückgabe | Fahrzeug-Rückgabe im System gesperrt bei offener Funktionsabnahme |

## 7. Deshalb-Probe

| Kette | Rückwärtsprobe |
| :--- | :--- |
| Kalibrierung bestanden, deshalb ADAS korrekt | War die Geometrie vorher bestätigt und der Strahlengang unverändert (Lackierung, Zierteile)? |
| Werte in Toleranz, deshalb sicher | Ist das Messmittel fähig, die Messunsicherheit belegt und der Sollwert aus der aktuellen Herstellerversion? |
| Software aktuell, deshalb genehmigungskonform | Ist der Stand der freigegebene Stand für diese Variante und wurde er über das freigegebene Backend aufgespielt? |
| Kein Fehlerspeichereintrag, deshalb Funktion gegeben | Wurde die Funktion im Test (nicht nur im Speicher) bestätigt? |

## 8. Schnittstellen

* B3: Reparaturverfahren mit Auswirkung auf Sensorlage (Track A/B, CAE-Delta).
* B4: Portal-Sperren, Messmittel- und Werkzeug-Verwaltung, Training.
* B5: Feldfälle mit ADAS-Fehlfunktion, Diagnose-Nachweis-Gate.
* B2: Software- und Sensorik-Reifegrad.
