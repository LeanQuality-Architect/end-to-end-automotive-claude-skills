# HV_BEV_REPARATUR_HOMOLOGATION_CHECKLISTE

Baustein 7 `aftersales-homologation-architect`, Modul M2. Batteriegehäuse-Instandsetzung, Dichtheit, Isolation, Crash-Integrität. Alle Grenz- und Prüfwerte stammen aus Herstellervorgabe mit Dokument-ID (`[OFFENER PRÜFPUNKT]`, bis die Quelle vorliegt). Keine Norm-Zitate.

## 1. Reparaturklassen (Entwurf, Freigabe Fachbereich HV und Crash offen)

| Klasse | Gegenstand | Standardentscheidung | Gate |
| :--- | :--- | :--- | :--- |
| HV-0 | Gesamttausch Batterie | Austausch, kein Reparaturverfahren | HG-4 (Handling, Transport, Entsorgung) |
| HV-1 | Äußere Anbauteile (Unterfahrschutz, Abdeckungen ohne Dichtfunktion) | Reparatur oder Austausch je Vorgabe | HG-4 reduziert, Crash-Gate bei Lastpfadbezug |
| HV-2 | Gehäuse-Struktur (Wanne, Rahmen, Querträger, Crashelemente) | Nur mit Crash-/Hardware-Gate (K4 "ja", mindestens S3) | HG-2 und HG-4 |
| HV-3 | Dichtflächen, Deckel, Durchführungen, Druckausgleich | Nur mit Dichtheits- und Isolationsnachweis | HG-4 |
| HV-4 | Zellmodul- oder Zellebene | Ohne eigene Herstellerfreigabe ausgeschlossen, Austausch | gesperrt |

## 2. Schadensaufnahme und Triage

| Nr. | Prüffrage | Antwort | Nachweis |
| :--- | :--- | :--- | :--- |
| H1 | Fahrzeug im HV-sicheren Zustand (Freischaltung dokumentiert, Rolle/Kürzel Fachkraft)? | | `Training-Order-ID` |
| H2 | Sichtbare Verformung, Eindringung, Leckage, Verfärbung, Geruch, Temperaturauffälligkeit? | | Foto-/Messprotokoll-ID |
| H3 | Diagnose-Ergebnis des Batteriesystems (Fehlerspeicher, Isolationsüberwachung, Zellspannungsstreuung) gemäß Herstellervorgabe | | Diagnoseprotokoll-ID |
| H4 | Besteht Verdacht auf Zellschädigung? | ja: Quarantäne- und Austauschpfad | |
| H5 | Wurde der Schaden durch Crash, Unterbodenaufsetzer, Wassereintritt oder Brand verursacht? | | Befund |
| H6 | Ist die Reparaturklasse (HV-0 bis HV-4) mit Begründung eingestuft? | | |

**Quarantäne-Regel:** Bei H4 "ja" oder bei unklarem Befund wird das Fahrzeug im System als HV-gesperrt geführt. Entsperrung nur nach Diagnose- und Messnachweis (Poka-Yoke, kein Vermerk).

## 3. Nachweisliste je Reparatur (nur belegte Werte als `[FAKT]`)

| Nr. | Nachweis | Quelle des Sollwerts | Messmittel-ID | Ist-Wert | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| N1 | Dichtheit des Gehäuses (Prüfverfahren und Grenzwert) | Herstellervorgabe, Dokument-ID | | | |
| N2 | Isolationswiderstand und Potentialausgleich | Herstellervorgabe, Dokument-ID | | | |
| N3 | Geometrie und Passung des Gehäuses | Herstellervorgabe, Dokument-ID | | | |
| N4 | Fügeverbindungen am Gehäuse (Prozessdaten, Prüfung) | Verfahrens-Version | | | |
| N5 | Korrosionsschutz und Dichtmittel | Herstellervorgabe | | | |
| N6 | Druckausgleichselement und Entgasungsweg frei und unbeschädigt | Herstellervorgabe | | | |
| N7 | Sicherheitsfunktionen (HV-Interlock, Isolationsüberwachung, Abschaltung) funktionsgeprüft | Diagnose-Soll | | | |
| N8 | Crash-Integrität des Zellraums: `CG-ID` mit Stufe | Crash-Abteilung | | | |
| N9 | Thermisches Verhalten, Brandschutz (Auflagen aus Vorgabe) | Herstellervorgabe | | | |

## 4. Anforderungen an das Crash-/Hardware-Gate für HV-Reparaturen

* K4 "ja" setzt mindestens S3 (Matrix Regel R7). Die Crash-Abteilung entscheidet, ob Komponentenversuch, Schlitten oder Gesamtfahrzeug erforderlich ist.
* Eine CAE-Absicherung allein (S1) ist für HV-2 nur zulässig, wenn die Crash-Abteilung die Korrelation des Modells für Zellraum-Intrusion und Gehäuseverformung belegt (`[FAKT]` mit Referenz). Sonst `[CAD-VORBEHALT]` und Gate GESPERRT.
* Belegt der Versuch nicht die Wiederherstellung des Originalzustands, lautet das Ergebnis Austausch (Doppel-Prämisse).

## 5. Logistik und Entsorgung

| Nr. | Frage | Status |
| :--- | :--- | :--- |
| L1 | Lagerung beschädigter Batterien (Brandschutz, Abstände, Überwachung) | `[OFFENER PRÜFPUNKT: Arbeitsschutz / Brandschutz]` |
| L2 | Transport beschädigter Batterien (Gefahrgutrecht, Verpackung) | `[OFFENER PRÜFPUNKT: Legal / Gefahrgut]` |
| L3 | Rücknahme, Entsorgung, Altteil-Rückführung (Bezug B5) | `[OFFENER PRÜFPUNKT]` |

## 6. Poka-Yoke

| Sperre | Riegel |
| :--- | :--- |
| HG-4a Quarantäne | Fahrzeug im System HV-gesperrt, bis Diagnose- und Messnachweis hochgeladen |
| HG-4b Dichtheit/Isolation | Fahrzeug-Rückgabe gesperrt ohne Messwert-Upload mit Messmittel-ID und Verfahrens-Version |
| HG-4c Qualifikation | HV-Auftragsschritte nur mit gültiger `Training-Order-ID` (für HV-2 und HV-3 keine vorläufige `TO-PRE-ID`, Vorschlag NH-04) |
| HG-4d Zellebene | Reparaturklasse HV-4 im Portal nicht anlegbar, nur Austauschauftrag |
| HG-4e Altteil | Batterie-Altteil nur mit Chain-of-Custody-Eintrag (B5) abgebbar |

## 7. Deshalb-Probe

| Kette | Rückwärtsprobe |
| :--- | :--- |
| Dichtheit bestanden, deshalb sicher | Ist das Prüfverfahren für diese Leckage-Art geeignet (Messmittel fähig, Prüfdauer und Umgebung gemäß Vorgabe)? |
| Isolationswert gut, deshalb sicher | Wurde der Wert unter den vorgeschriebenen Bedingungen gemessen und ist ein Schaden an Zellen, der den Wert nicht beeinflusst, ausgeschlossen? |
| Gehäuse repariert, deshalb Crash-Integrität wie neu | Liegt ein Versuch oder korreliertes Modell für genau diese Reparatur vor (`CG-ID`)? |
| Batterie läuft, deshalb unbeschädigt | Diagnose auf Zellebene und Befund H2 bis H5 belegt? |

## 8. Schnittstellen

* B5: sicherheitsrelevante Feldfälle an HV-Batterie und Altteil-Rückführung (Chain-of-Custody).
* B4: Portal-Sperren HG-4a bis HG-4e, Qualifikation, Werkzeug.
* B3: Verfahrens-Kandidat und CAE-Delta.
* B2: Reifegrad und Freigabeumfang im Zeitplan.
