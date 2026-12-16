# TRENNSCHNITT_FUEGEVERFAHREN_CHECKLISTE

Baustein 7 `aftersales-homologation-architect`, Modul M1.1. Abstimmung von Trennschnitten und Fügeverfahren (Kleben, Nieten, Schweißen) mit der Crash-Abteilung. Alle Zahlenwerte stammen aus Herstellervorgabe oder freigegebenem Prüfplan mit Dokument-ID. Ohne Quelle: `[OFFENER PRÜFPUNKT]`.

## 1. Verfahrensdossier (Pflichtfelder H1)

| Nr. | Feld | Eintrag | Tag |
| :--- | :--- | :--- | :--- |
| 1 | Verfahrens-ID und Version | | |
| 2 | Modell, Variante, Bauzustand (Geltungsbereich) | | |
| 3 | Bauteil und Lastpfad-Zuordnung (Quelle) | | |
| 4 | Lage des Trennschnitts (Zeichnungsreferenz) | | |
| 5 | Ausbildung der Verbindung (Überlappung, Stoß, Verstärkung) | | |
| 6 | Fügeverfahren je Verbindung | | |
| 7 | Werkstoffpaarung je Verbindung | | |
| 8 | Ersatzteil-Bauzustand (ET-Nummer, Bauzustand) | | |
| 9 | Werkzeug und Prozessdaten (Quelle) | | |
| 10 | Zugänglichkeit in Werkstatt (Pilot-Nachweis B4) | | |
| 11 | Austauschweg als Rückfallebene vorhanden? | | |

## 2. Checkliste Trennschnitt

| Nr. | Prüffrage | Antwort | Nachweis | Tag |
| :--- | :--- | :--- | :--- | :--- |
| T1 | Liegt der Trennschnitt in einem freigegebenen Trennbereich der Herstellervorgabe? | ja / nein / unklar | Dokument-ID | |
| T2 | Ist die Lage zu Lastpfaden, Energieabsorptionszonen und Knotenpunkten von der Crash-Abteilung bewertet? | | Bewertungs-ID | |
| T3 | Sind Mindestabstände zu Fügestellen, Sicken, Ausschnitten, Verstärkungen aus Vorgabe belegt? | | Dokument-ID | |
| T4 | Sind angrenzende Systeme (Sensorik, Leitungen, HV, Kraftstoff- oder Kühlmittelführung) geprüft? | | | |
| T5 | Ist die Wärmeeinflusszone mit angrenzenden Klebstoffen, Dämmung, Beschichtungen abgestimmt? | | | |
| T6 | Ist der Korrosionsschutz nach der Reparatur mit freigegebener Systematik wiederhergestellt? | | | |
| T7 | Ist die Geometrie nach der Reparatur messbar und prüfbar (Messpunkte, Messmittel-ID)? | | | |

## 3. Checkliste Fügeverfahren

### 3.1 Kleben

| Nr. | Prüffrage | Nachweis |
| :--- | :--- | :--- |
| KL1 | Klebstoff, Chargen- und Haltbarkeitsbezug aus Herstellervorgabe | Dokument-ID |
| KL2 | Oberflächenvorbehandlung und Prozessfenster aus Vorgabe | Dokument-ID |
| KL3 | Aushärtung und Belastungsfreigabe aus Vorgabe, nicht aus Erfahrung | Dokument-ID |
| KL4 | Klebfugen-Prüfung (zerstörungsfrei, falls vorgesehen) mit Messmittel-ID | Prüfplan-ID |
| KL5 | Umgebungsbedingungen in der Werkstatt dokumentiert | Prozessdaten-Upload |

### 3.2 Nieten

| Nr. | Prüffrage | Nachweis |
| :--- | :--- | :--- |
| NI1 | Nietsystem, Werkstoffpaarung und Setzparameter aus Vorgabe | Dokument-ID |
| NI2 | Setzwerkzeug und Matrize freigegeben, Kalibrierstand | Werkzeug-ID |
| NI3 | Wiederverwendung von Setzpositionen ausgeschlossen oder geregelt | Dokument-ID |
| NI4 | Setzdaten werden erfasst und im Portal gespeichert | Prozessdaten-Upload |
| NI5 | Kombination Niet plus Klebstoff abgestimmt (Reihenfolge, Zeitfenster) | Dokument-ID |

### 3.3 Schweißen

| Nr. | Prüffrage | Nachweis |
| :--- | :--- | :--- |
| SW1 | Schweißverfahren je Werkstoff und Güte aus Vorgabe, Verbot bzw. Zulassung bei Mischbau und hochfesten Güten | Dokument-ID |
| SW2 | Wärmeeintrag und Abkühlführung aus Vorgabe | Dokument-ID |
| SW3 | Qualifikation des ausführenden Technikers als `Training-Order-ID` | ID |
| SW4 | Prüfung der Schweißverbindung (Sicht, zerstörungsfrei) mit Prüfplan-ID | Prüfplan-ID |
| SW5 | Schutzmaßnahmen angrenzende Systeme (Sensorik, HV, Brandschutz) | Dokument-ID |

### 3.4 Kombinationen und neue Verfahren

| Nr. | Prüffrage | Folge |
| :--- | :--- | :--- |
| KO1 | Verfahrenskombination in der Serie oder in freigegebener Reparatur vorhanden? | nein: Matrix K5 "neu", mindestens S2 |
| KO2 | Reihenfolge der Verfahren und gegenseitiger Einfluss (Wärme, Aushärtung) belegt? | unklar: `[OFFENER PRÜFPUNKT]`, Gate GESPERRT |
| KO3 | Reversibilität: Ist eine fehlerhafte Fügestelle zerstörungsfrei korrigierbar oder nur Austausch? | in Dossier Feld 11 eintragen |

## 4. Abstimmprotokoll Crash-Abteilung

| Feld | Eintrag |
| :--- | :--- |
| Teilnehmende Rollen (keine Klarnamen) | |
| Datum | |
| Bewertete Verbindungen und Schnitte | |
| Ergebnis je Verbindung: Stufe S0 bis S5 | |
| Auflagen an Verfahren (Prozessfenster, Prüfumfang, Werkzeuge) | |
| Offene Prüfpunkte | |
| `CG-ID` (nur nach Gate-Entscheidung) | |

## 5. Poka-Yoke

* Prozessdaten (Setz-, Schweiß-, Klebdaten) werden als Pflichtupload im Portal erfasst. Ohne Upload kein Auftragsabschluss (HG-3).
* Werkzeuge ohne gültigen Kalibrierstand (Werkzeug-ID) sind im Portal nicht auswählbar.
* Qualifikation nur über `Training-Order-ID` mit IT-Kopplung. "Schulung erfolgt" als Vermerk gilt nicht.
* Geänderte Klebstoff-, Niet- oder Schweißparameter setzen die Verfahrens-Version und damit das Gate zurück.

## 6. Deshalb-Probe

| Kette | Rückwärtsprobe |
| :--- | :--- |
| Fügeverbindung freigegeben, deshalb Festigkeit gegeben | Gilt die Freigabe für diese Werkstoffpaarung, diesen Aushärte- und Alterungszustand und diese Werkstatt-Bedingung? |
| Prozessdaten im Fenster, deshalb Verbindung in Ordnung | Ist das Fenster aus Versuchen mit genau diesen Parametern abgeleitet (Versuchsbericht-ID)? |
| Prüfung bestanden, deshalb sicher | Ist das Prüfverfahren für diesen Fehlermodus geeignet und das Messmittel fähig (Bezug MSA B5)? |
