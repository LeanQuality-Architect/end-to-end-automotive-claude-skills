# D_TEILE_RUECKVERFOLGBARKEIT_CHECKLISTE

Baustein 7 `aftersales-homologation-architect`, Modul M4. D-Teile (dokumentationspflichtige Teile) und Rückverfolgbarkeit im Service. Definition, Teileliste und Aufbewahrungsfristen stammen aus der Konzernvorgabe (`[OFFENER PRÜFPUNKT]`). Keine Fristen im Skill. Privacy-Gate: FIN nur als Hash, Personen als `[Rolle / Kürzel]`, Lieferanten und Kunden anonymisiert.

## 1. Klärung der Grundlagen

| Nr. | Frage | Zuständig | Status |
| :--- | :--- | :--- | :--- |
| D1 | Verbindliche Definition D-Teil und Teileliste (Quelle, Stand) | Konzern-Vorgabe / Qualität | `[OFFENER PRÜFPUNKT]` |
| D2 | Rechtliche und vertragliche Grundlagen der Dokumentationspflicht | Legal | `[OFFENER PRÜFPUNKT]` |
| D3 | Aufbewahrungsfristen für Werkstatt- und Herstellerdaten | Legal / Datenschutz | `[OFFENER PRÜFPUNKT]` |
| D4 | Welche D-Teile sind zugleich sicherheits-, crash-, HV- oder ADAS-relevant? | B7 mit Crash-Abteilung | Zuordnung im H0 |
| D5 | Datenschutzrechtliche Bewertung der Rückverfolgung bis auf Fahrzeugebene | Datenschutz / Legal | `[OFFENER PRÜFPUNKT]` |

## 2. Datenmodell der Rückverfolgung

| Ebene | Pflichtfelder | Quelle |
| :--- | :--- | :--- |
| Teil | Teile-ID (Scan, z. B. 2D-Kennung), Ersatzteil-Bauzustand, Charge | Lieferant, ERP |
| Lieferkette | Lieferant (anonymisiert), Chargen-/Lieferschein-ID, Lager | ERP |
| Einbau | Werkstatt-ID (anonymisiert), FIN-Hash, Einbaudatum, Verfahrens-Version, Rolle/Kürzel Techniker | Portal |
| Prozess | Prozessnachweise (Anzugsdaten, Setzdaten, Kalibrierprotokoll-ID), `CG-ID` | Portal |
| Altteil | Altteil-ID, Rückführ-Status, Chain-of-Custody-Eintrag | B5-Kopplung |
| Ereignis | Feldfall-ID (anonymisiert), Reset-Status | B5, B7 |

## 3. Checkliste Werkstatt-Portal

| Nr. | Prüffrage | Poka-Yoke-Anforderung |
| :--- | :--- | :--- |
| P1 | Ist ein Auftrag mit D-Teil ohne vollständigen D-Teile-Eintrag abschließbar? | Nein, Systemsperre (HG-7) |
| P2 | Kann ein Teil ohne Scan oder mit freier Texteingabe erfasst werden? | Nein, nur Scan oder Auswahl aus ERP |
| P3 | Lässt das Portal ein Teil zu, das nicht zur freigegebenen Verfahrens-Version und zum Bauzustand passt? | Nein, Paarungsprüfung Teil und Verfahren |
| P4 | Kann ein bereits eingebautes Teil (Dublette) erneut gebucht werden? | Nein, Dublettensperre |
| P5 | Wird das Altteil eines sicherheitsrelevanten D-Teils vor Abschluss als zurückgeführt oder begründet nicht rückführbar erfasst? | Ja, Rückführ-Kopplung mit B5 |
| P6 | Ist der Prozessnachweis (Anzug, Setzen, Kleben, Kalibrierung) mit der Teile-ID verknüpft? | Ja, Pflichtfeldkopplung |
| P7 | Werden Teile aus gesperrten Chargen (Rückruf, Sperre B4) im Portal abgewiesen? | Ja, Chargen-Sperre aus ERP (Entscheidung B4) |
| P8 | Lässt sich im Feldfall die Kette Lieferant, Charge, Werkstatt, FIN-Hash vollständig abrufen? | Ja, Abfrage ohne Klarnamen |
| P9 | Sind Nachträge und Korrekturen mit Zeitstempel und Rolle protokolliert, ohne Löschung? | Ja, Audit-Log (nicht abschaltbar) |
| P10 | Ist Offline-Eingabe oder Nacherfassung im Portal technisch begrenzt? | Ja, Frist-Wächter, Details `[OFFENER PRÜFPUNKT]` |

## 4. Nicht anerkannte Maßnahmen

* "Werkstätten werden angewiesen, D-Teile zu dokumentieren" (organisatorisch).
* Papierlisten ohne Systemkopplung.
* Nachträgliche Sammelerfassung ohne Scan.
* Schulung als Ersatz für Systemsperre.

## 5. Rückverfolgungs-Test (Übung, Frequenz `[OFFENER PRÜFPUNKT]`)

| Schritt | Aufgabe | Erfolgskriterium |
| :--- | :--- | :--- |
| 1 | Zufälliges D-Teil wählen (anonymisiert) | Teile-ID liegt vor |
| 2 | Rückwärts: Werkstatt, FIN-Hash, Verfahrens-Version, Charge, Lieferant | Kette vollständig ohne manuelle Recherche |
| 3 | Vorwärts: alle Fahrzeuge der Charge | Liste vollständig |
| 4 | Gate-Abgleich: Verfahren und `CG-ID` der Einbauten | Gate zum Einbauzeitpunkt gültig |
| 5 | Ergebnis ohne Lücke bestanden, sonst `[AUDIT-BEFUND]` und Maßnahme (Stufe 1 bis 3) | |

## 6. Deshalb-Probe

| Kette | Rückwärtsprobe |
| :--- | :--- |
| Teil dokumentiert, deshalb rückverfolgbar | Ist die Kette bis zum Lieferanten ohne Lücke abrufbar und mit Altteil verknüpft? |
| Werkstatt ist geschult, deshalb korrekte Buchung | Gibt es einen technischen Riegel, der falsche oder fehlende Buchung verhindert? |
| Charge gesperrt, deshalb kein Einbau | Wird die Sperre im Portal beim Scan angewendet, auch bei Offline-Erfassung oder Altbestand? |
| Teil passt zum Fahrzeug, deshalb zum Verfahren | Ist die Paarung Teil, Verfahren, Bauzustand technisch geprüft? |

## 7. Schnittstellen

* B4: Portal-Sperre, ERP-Chargensperre, Werkstatt-Freigabe.
* B5: Altteil-Rückführung, Chain-of-Custody, Regress je Lieferant, Feldfälle.
* B2: Lieferanten-SLAs für Rückverfolgbarkeitsdaten.
* B6: optional Prozessaudit der Rückverfolgungskette.
