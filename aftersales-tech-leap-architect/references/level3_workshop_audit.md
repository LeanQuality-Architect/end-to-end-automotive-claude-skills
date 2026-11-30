# LEVEL-3-KOMPETENZZENTRUM: INFRASTRUKTUR- & ZERTIFIZIERUNGS-AUDIT
**Zweck:** Verbindliches Abnahmeprotokoll (6 Dimensionen) zur Kfz-GVO-konformen Freischaltung der ERP-Teile- und Reparaturberechtigung.  
**Betrieb / Händler-ID:** `[Name / ID]` | **Markt / Cluster:** `[Land / A- oder B-Markt]` | **Auditor:** `[Name]` | **Datum:** `[TT.MM.JJJJ]`

---

## 1. ZUORDNUNG DER FÄHIGKEITS-FLAGS (POKA-YOKE-ROUTING)
*Kreuzen Sie die zu auditierenden Technologie-Flags an (getrennte Freigabe je Gewerk):*
* [ ] **`L3-BODY`:** Karosserie, Struktur, Vollaluminium, Materialmix, Gigacasting, CFK / Verbundwerkstoffe.
* [ ] **`L3-HV-DRIVE`:** Hochvolt-Speicher, 800V-Systeme, E-Antrieb, Thermomanagement.
* [ ] **`L3-EE-ADAS`:** Zentrale Rechnerarchitekturen, hochautomatisierte Sensorik & Kalibrierung.

---

## 2. 6-DIMENSIONEN-PRÜFKATALOG (JEDES KRITERIUM IST EIN HARD BLOCKER)

### Dimension 1: Bauliche & räumliche Infrastruktur
* [ ] **Kontaminationsschutz (`L3-BODY`):** Physisch abgetrennte Aluminium-/CFK-Arbeitskabine (Schutz vor Funkenflug, Faserstaub und Kontaktkorrosion durch Stahlstaub).
* [ ] **HV-Sicherheitsbereich (`L3-HV-DRIVE`):** Abgesperrter HV-Arbeitsplatz und feuerfester Quarantäneplatz im Außenbereich mit Zufahrtsmöglichkeit.
* [ ] **Hebe- & Richttechnik:** Hebebühnen mit freigegebener Traglast und baureihenspezifischen Aufnahmepunkten; Richtbank mit aktuellem Messsystem.

### Dimension 2: Arbeitsschutz & gesetzliche Auflagen
* [ ] **Explosions- & Staubschutz (`L3-BODY`):** Geprüfte ATEX-Absauganlage / Nassabscheider für Aluminium- oder CFK-Schleifstäube (gültiges Prüfprotokoll liegt vor).
* [ ] **Persönliche Schutzausrüstung (PSA):** Vollständige PSA für alle eingesetzten Techniker (Atemschutz, Lichtbogenschutz, isolierte HV-Handschuhe/Werkzeuge).
* [ ] **Brandschutz:** Metallbrandlöscher (Klasse D) bzw. HV-Löschkonzept vor Ort installiert und abgenommen.

### Dimension 3: Medien & Energieversorgung
* [ ] **Elektro-Infrastruktur:** Abgesicherte 400V-Starkstromanschlüsse für Impulsschweißgeräte / Induktionslöser / Heizmanschetten / HV-Ladetechnik.
* [ ] **Druckluftqualität:** Öl- und wasserfreie Druckluftversorgung (zwingend für Strukturkleben und Niet-Setzgeräte).

### Dimension 4: Sonderwerkzeuge, Füge- & NDT-Prüfmittel (Stufe B & C)
* [ ] **Pflichtausstattung vorhanden (Kauf oder gültiger Mietpool-Vertrag):**
  * `L3-BODY` (Fügetechnik): Freigegebene Setzgeräte für konventionelle Niete (Blind-/Stanzniet), Fließformniet-Setzgerät (FFN, falls nach Ausschlusskriterium freigegeben), MIG-/WIG-Impulsschweißgerät, Induktionslöser, Klebepistolen-System, temperaturgeregelte Heizmanschetten (für CFK/Klebstoff-Aushärtung).
  * `L3-BODY` (NDT-Prüfmittel): Zerstörungsfreie Prüfgeräte zur Mikroriss- und Delaminationsprüfung (z. B. Ultraschall-Phased-Array, aktive Thermografie) gemäß Reparaturleitfaden.
  * `L3-HV-DRIVE`: HV-Prüfadapter, Isolationsmessgerät, Hebetisch für Batteriespeicher.
  * `L3-EE-ADAS`: Hersteller-Diagnosesystem (aktuelle Software) + Kalibrierwand/Targets.
* [ ] **Kalibrierungsnachweis:** Alle mess-, prüf- und sicherheitsrelevanten Geräte verfügen über gültige Prüfplaketten.

### Dimension 5: Qualifikation & Dynamische Personal-Kopplung (Poka-Yoke)
* [ ] **Mindestbesetzung:** Mindestens **2 namentlich zertifizierte Techniker** für das jeweilige Flag (`L3-BODY` / `L3-HV-DRIVE` / `L3-EE-ADAS`) im Betrieb fest angestellt (Vertretungsregelung bei Urlaub/Krankheit).
* [ ] **Zertifikats-IDs im System hinterlegt:**
  * Techniker 1: `[Name]` | Zertifikats-Nr.: `[ID]` | Gültig bis: `[Datum]`
  * Techniker 2: `[Name]` | Zertifikats-Nr.: `[ID]` | Gültig bis: `[Datum]`
* [ ] **Automatische Sperr-Regel akzeptiert:** Dem Betrieb ist bekannt, dass das ERP-System bei Weggang des letzten zertifizierten Technikers (oder Ablauf der Rezertifizierung) nach **30 Tagen** automatisch den Bezug von Sperrteilen blockiert.

### Dimension 6: Ersatzteil-Logistik & Konservierung
* [ ] **Sachgerechte Lagerung:** Trockene, klimakontrollierte Lagerfläche für VCI-verpackte, KTL-grundierte oder feuchtigkeitsempfindliche Struktur-Ersatzteile und Klebstoff-Kits.
* [ ] **Gefahrgut-Handling (`L3-HV-DRIVE`):** Zertifizierter Lagerbereich und geschultes Personal für HV-Komponenten/Pyrotechnik.

---

## 3. AUDIT-ENTSCHEIDUNG & ERP-SYSTEMFREIGABE

* **Audit-Ergebnis:** `[ ] BESTANDEN (100 % erfüllt)` | `[ ] NICHT BESTANDEN (Nachaudit erforderlich)`
* **Freigeschaltete ERP-Flags:** `[ ] L3-BODY` | `[ ] L3-HV-DRIVE` | `[ ] L3-EE-ADAS`
* **Unterschrift Auditor:** `______________________` | **Unterschrift Betriebsleiter:** `______________________`
