# CRASH_HARDWARE_ENTSCHEIDUNGSMATRIX

Baustein 7 `aftersales-homologation-architect`. **Matrix-Status: ENTWURF.** Alle Kriterien (K1–K11) und Regeln (R0–R11) gelten erst nach schriftlicher Freigabe durch die Crash-Abteilung (Freigabe-ID, `[OFFENER PRÜFPUNKT]`). Bis dahin ist jedes Ergebnis ein `[HYPOTHESE]`-Vorschlag und entsperrt nichts. Keine Zahlenwerte, keine Norm-Zitate.

## 1. Zweck

Entscheidet je Reparaturverfahren, ob eine CAE-Simulation als Absicherung ausreicht oder ob die Crash-Abteilung eine physische Hardware-Absicherung fordert. B7 schlägt vor, die Crash-Abteilung entscheidet.

## 2. Absicherungsstufen

| Stufe | Absicherung | Typischer Gegenstand | Status-Tag des Ergebnisses |
| :--- | :--- | :--- | :--- |
| S0 | Nicht crashrelevant (Bestätigung) | Bauteil ohne Lastpfad-, Energieabsorptions-, Rückhalte- oder HV-Bezug | `[FAKT]` mit Bestätigungs-ID |
| S1 | CAE-Delta | Bekanntes, validiertes Fügeverfahren innerhalb eines hardware-korrelierten Modellbereichs | `[CAD-VORBEHALT]` |
| S2 | Prüfkörper (Coupon) | Neue oder geänderte Fügeverbindung, Werkstoffpaarung, Alterung, Schälung | `[FAKT]` mit Versuchsbericht-ID |
| S3 | Komponente oder Teilstruktur | Geänderte Steifigkeit, Geometrie oder Energieabsorption eines Bauteils | `[FAKT]` mit Versuchsbericht-ID |
| S4 | Schlittenversuch | Betroffene Rückhaltesystem-Umgebung, Sitz, Gurt, Airbag-Sensorik, Insassen-Kinematik | `[FAKT]` mit Versuchsbericht-ID |
| S5 | Gesamtfahrzeug-Crash | Veränderung des Gesamtlastpfads, Fahrgastzelle, kombinierte Effekte, ggf. mit Technischem Dienst | `[FAKT]` mit Versuchsbericht-ID |

## 3. Bewertungskriterien

Jedes Kriterium wird mit Ausprägung, Begründung und Quelle bewertet. Fehlende Quelle bedeutet `[OFFENER PRÜFPUNKT]` und löst die strengere Stufe aus.

| Nr. | Kriterium | Frage | Ausprägungen |
| :--- | :--- | :--- | :--- |
| K1 | Lastpfad-Bezug | Liegt der Trennschnitt oder die Reparatur in einem primären Lastpfad oder einer Energieabsorptionszone? | nein nachgewiesen / unklar / ja |
| K2 | Fahrgastzellen-Bezug | Ist die Fahrgastzelle oder deren Schnittstelle betroffen? | nein nachgewiesen / unklar / ja |
| K3 | Rückhaltesystem-Bezug | Sind Sensorik, Befestigung oder Kinematik von Gurt, Airbag oder Sitz betroffen? | nein nachgewiesen / unklar / ja |
| K4 | HV-Bezug | Ist Batteriegehäuse, Zellraum oder HV-Leitungsführung betroffen? | nein nachgewiesen / unklar / ja |
| K5 | Fügeverfahren-Neuheit | Ist Verfahren und Werkstoffpaarung im Serien- oder Reparaturumfang bereits freigegeben? | freigegeben mit Referenz / abweichend / neu |
| K6 | Werkstoff-Neuheit | Ist der Werkstoff in dieser Reparaturkonfiguration erprobt (z. B. Mischbau, hochfeste Güten, Gussstrukturen, Faserverbund)? | erprobt mit Referenz / unklar / neu |
| K7 | Geometrie- und Steifigkeitsänderung | Weicht das reparierte Bauteil gegenüber Serie in Geometrie, Steifigkeit oder Masse ab? | keine / unklar / ja |
| K8 | Modellkorrelation | Ist das CAE-Modell für diese Lastfälle, dieses Verfahren und diese Werkstoffe mit Hardware korreliert? | `[FAKT]` mit Referenz / unklar / nein |
| K9 | Wiederholbarkeit in der Werkstatt | Ist das Verfahren mit Werkstatt-Mitteln reproduzierbar und prüfbar? | belegt (Pilot, B4) / unklar / nein |
| K10 | Typgenehmigungs-Bezug | Berührt der Eingriff einen genehmigungsrelevanten Zustand? | nein nachgewiesen / unklar / ja (`[OFFENER PRÜFPUNKT: Homologation]`) |
| K11 | Serienbreite | Wie viele Varianten und Bauzustände sind betroffen? | eine / mehrere / Plattform |

## 4. Zuordnungsregeln (Entwurf, Freigabe Crash-Abteilung offen)

| Regel | Bedingung | Mindeststufe |
| :--- | :--- | :--- |
| R0 | K1 bis K4 und K10 alle "nein nachgewiesen", je mit Quelle | S0 |
| R1 | K5 freigegeben, K6 erprobt, K7 keine, K8 `[FAKT]`, K1 oder K2 "ja", hardware-belegtes `[FAKT]`-Basisverfahren vorhanden (Baustein 3) | S1 (nur als Delta gegen das Basisverfahren) |
| R2 | K5 abweichend oder neu | S2 |
| R3 | K6 neu oder unklar | S2 |
| R4 | K7 "ja" oder "unklar" bei K1 "ja" | S3 |
| R5 | K3 "ja" oder "unklar" | S4 |
| R6 | K2 "ja" mit K7 "ja", oder K11 Plattform mit K1 "ja" und K8 nicht `[FAKT]` | S5 |
| R7 | K4 "ja" | mindestens S3, Gate-Entscheidung zusätzlich im HV-Modul |
| R8 | K8 "nein" oder "unklar" bei jeder Regel, die S1 vorsieht | mindestens S2 |
| R9 | K9 "nein" oder "unklar" | Gate bleibt GESPERRT bis Pilot (B4) belegt |
| R10 | K10 "ja" oder "unklar" | Einbindung Homologation, Technischer Dienst `[OFFENER PRÜFPUNKT]`, Gate GESPERRT bis Entscheidung |
| R11 | Keine Regel trifft zu, oder K1 bis K4 bzw. K10 bleibt "unklar" ohne Auflösung (Auffangregel) | keine Stufe, Gate GESPERRT (fail-closed), `[OFFENER PRÜFPUNKT]` |

**Aufwärtsregel:** Die strengste durch eine Regel ausgelöste Stufe gilt. Kein Mittelwert, keine Gewichtung.

## 5. Einbindung des Technischen Dienstes

Ob und wann der Technische Dienst oder die Genehmigungsbehörde einzubinden ist, richtet sich nach dem anwendbaren Typgenehmigungsrahmen. Das ist keine Entscheidung von B7.

| Frage | Zuständig | Status |
| :--- | :--- | :--- |
| Ist der Eingriff genehmigungsrelevant? | Homologation / Legal | `[OFFENER PRÜFPUNKT]` |
| Ist ein Technischer Dienst zu beauftragen? | Homologation | `[OFFENER PRÜFPUNKT]` |
| Welche Prüfumfänge und Lastfälle gelten? | Crash-Abteilung mit Technischem Dienst | `[OFFENER PRÜFPUNKT]` |

## 6. Entscheidungsblatt (je Verfahren)

| Feld | Eintrag |
| :--- | :--- |
| HOM-ID | |
| Verfahrens-Version und Geltungsbereich | |
| K1 bis K11 (Ausprägung, Begründung, Quelle) | |
| Ausgelöste Regeln | |
| Vorgeschlagene Stufe (B7) | |
| Entscheidung Crash-Abteilung: Stufe | |
| Abstufung vom Vorschlag? Begründung | |
| Rolle/Kürzel der entscheidenden Stelle, Datum | |
| Nachweisreferenzen (Bericht-IDs, Tag) | |
| Reset-Trigger | |
| Matrix-Status | ENTWURF / FREIGEGEBEN (Freigabe-ID) |
| Werkstatt-Flag | L3-BODY / L3-HV-DRIVE / L3-EE-ADAS |
| Gate-Status | GESPERRT / ENTSPERRT-NR / ENTSPERRT-CAE / ENTSPERRT-HW |
| `CG-ID` | |

## 7. Deshalb-Probe

| Kette | Rückwärtsprobe | Ergebnis bei Nichtbestehen |
| :--- | :--- | :--- |
| CAE reicht, deshalb kein Versuch | Modell für genau diese Lastfälle und dieses Verfahren mit Hardware korreliert (K8)? | mindestens S2 |
| Verfahren freigegeben, deshalb S1 | Gilt die Freigabe für diese Werkstoffpaarung und diesen Bauzustand (K5, K6)? | mindestens S2 |
| Pilot erfolgreich, deshalb wiederholbar | Pilot mit regulären Werkstatt-Technikern, ohne Entwicklerunterstützung? | Gate GESPERRT, Rückkopplung B4 |
| Nicht crashrelevant, deshalb S0 | Ist die Nicht-Relevanz für K1 bis K4 und K10 je mit Quelle belegt oder nur nicht erkannt? | Auffangregel R11, Gate GESPERRT |
| Gate entsperrt, deshalb nur für qualifizierte Betriebe | Prüft das Portal das Werkstatt-Flag beim Aufruf und nicht nur bei der Teilebestellung? | Sperre unwirksam, Gate GESPERRT |
| Versuch bestanden, deshalb Gate frei | Prüfkörper-/Bauteilzustand identisch zum Werkstatt-Verfahren (Version, Werkzeug, Prozessdaten)? | Nachweis ungültig, Gate GESPERRT |

## 8. Poka-Yoke

* Gate-Status ist ein Systemfeld im Portal (B4), kein Dokumentvermerk.
* Verfahren, Leitfaden und Teilebestellung sind ohne ENTSPERRT-* nicht abrufbar.
* Entsperrung hängt an Verfahrens-Version. Eine geänderte Version setzt das Gate zurück.
* Abstufung ohne Begründungsfeld der Crash-Abteilung ist technisch nicht speicherbar.
* Fehlender oder nicht lesbarer Gate-Eintrag gilt als GESPERRT (fail-closed).
* Im Matrix-Status ENTWURF kann das Portal keinen Zustand ENTSPERRT-* aus der Matrix ableiten, nur aus einer Einzelentscheidung (`CG-ID`).
