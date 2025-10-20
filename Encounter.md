# Allgemeines zum Fall

Wir bilden Fallinformationen auf 3 Ebenen ab: Einrichtungskontakt, Abteilungskontakt, Versorgungsstellenkontakt

## Wann ignorieren wir Nachrichten

1. Fallnummer fehlt - es kommt vor, dass es noch keine Fallnummer gibt (z.b. Geplante Aufnahmen).
2. Zielperson ist eine Begleitperson `PV1-2 == H`
3. PID fehlt `PID-2` ist leer

## Hl7 v2 Felder

| FHIR property                                  | Mapping Inhalt                                                                    | HL7v2 Quelle                                                                                                                                                                                                                       |
|------------------------------------------------|-----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Encounter.type                                 | 	Kontakt-Ebene / Kontaktart                                                       | `PV1-2.1` Patient class und `MSH.9.2` Nachrichtentyp                                                                                                                                                                               |
| Encounter.status	                              | Status des Falls - Inhalt hängt von Kontaktebene ab                               | Relevante Felder Enlassungszeitpunkt `PV1-45.1`; `MSH-9.2` -> Storno/Update/Anlage;                                                                                                                                                |
| Encounter.class	                               | Kontaktklasse                                                                     | `PV1-2.1` Patient class                                                                                                                                                                                                            |
| Encounter.period.start                         | 	Fall.Einrichtungskontakt.Beginndatum                                             | `PV1-44.1` Aufnahmezeitpunkt; `ZBE-2.1` Bewegunsbeginn                                                                                                                                                                             |
| Encounter.period.end                           | 	Fall.Einrichtungskontakt.Enddatum                                                | `PV1-45.1` -> Enlassungszeitpunkt; `ZBE-3.1` Ende der Bewegung                                                                                                                                                                     |
| Encounter.serviceType	                         | Fachabteilung(-disziplin) nur Abteilungskontakt und Versorgungsstellenkontakt     | Falls vorhanden bevorzugt `PV1.39.1` nutzen. Sonst muss über Fachabteilungskürzel oder Kostenstelle `PV1-3.X` abgeleitet werden.                                                                                                   |
| Encounter.reasonCode                           | 	Fall.Einrichtungskontakt.Aufnahmegrund                                           | `PV2-3.1` Bst.: `01^KH-Behandlung,(Schlüssel 1 GSG) vollstat.^301`                                                                                                                                                                 |
| Encounter.extension:Aufnahmegrund	             | Aufnahmegrund                                                                     |                                                                                                                                                                                                                                    |
| Encounter.hospitalization.dischargeDisposition | 	Fall.Einrichtungskontakt.Entlassungsgrund beachte hier auch zugehörige Extension | `PV1-36.1` (1. & 2. Stelle) + `PV1-41.1` (3. Stelle)                                                                                                                                                                               |
| Encounter.diagnosis.condition	                 | Referenz auf Diagnose                                                             | **siehe Abschnitt unten**                                                                                                                                                                                                          |
| Encounter.diagnosis.use.coding                 | Diagnose(-sub)typ                                                                 | **siehe Abschnitt unten**                                                                                                                                                                                                          |
| Encounter.hospitalization.admitSource	         | Fall.Einrichtungskontakt.Aufnahmeanlass                                           | `PV1-4` Aufnahmeart Bsp: `R^^HL7~01^Normalfall^301`                                                                                                                                                                                |
| Encounter.location	                            | Kontaktort - Mapping Logik                                                        | `PV1-3.1`-> Station;`PV1-3.2`-> Raum; `PV1-3.3`-> Bett;  `PV1-3.4` -> Institut/Chefarzt/Fachabteilung/Funktionsstelle; `PV1-3.5`-> Institut/Chefarzt/Betriebsstätte;  `PV1-3.6`-> Kostenstelle; Bsp: *ST1^R1^B2^INN^138289^939393* |	
| Encounter.location.physicalType	               | Kontaktort Art                                                                    | jeweils `PV1-3.1`-> Station;`PV1-3.2`-> Raum; `PV1-3.3`-> Bett;                                                                                                                                                                    |
| Encounter.subject	                             | Referenz Patient                                                                  | PID-2.1                                                                                                                                                                                                                            |
| Encounter.identifier                           | Aufnahmenummer und Identifikator                                                  | PV1-19.1                                                                                                                                                                                                                           |
| Encounter.serviceProvider                      | Verantwortliche Organisationseinheit                                              | `PV1-3.1`-> Station;`PV1-3.6`-> Kostenstelle; Krankenhaus IK Nummer                                                                                                                                                                |

# Logik

# Identifier und Referenzierung

## Encounter

Damit alle Ebenen angelegt, aktualisiert und storniert werden können, benötigen wir eindeutige Identifier auf allen
Ebenen.
Grundlage für die Identifier sind ZBE-1 Bewegungs-ID aus `ZBE-Segmenten`, diese erhalten im `use`-Attribut den Wert
`usual`.

Zusätzlich erhält jede Fallinstanz die Fallnummer als `official` Identifier, darüber lassen sich alle
Encounter-Ressourcen auf
einmal identifizieren.

| HL7-Feld | Beschreibung                                                            |
|----------|-------------------------------------------------------------------------|
| ZBE-1    | Eindeutige interne Nummer der Bewegung                                  |
| ZBE-2    | Zeitpunkt des Bewegungsbeginns                                          |
| ZBE-3    | Zeitpunkt des Bewegungsendes                                            |    
| ZBE-4    | Verarbeitungskennzeichen Erlaubte Werte sind INSERT, UPDATE und DELETE. |

**Einrichtungskontakt:** 
1. `usual`-Identifier `{$LOCAL_BASIS_SYSTEM}/encounter-admit-id/{ZBE-1}`

**Abteilungskontakt:** 
1. `usual`-Identifier `{$LOCAL_BASIS_SYSTEM}/encounter-department-id/{ZBE-1}`  
2. Referenz auf Einrichtungskontakt über `partOf` via `{$LOCAL_BASIS_SYSTEM}/encounter-admit-id/{ZBE-1}`

**Versorgungsstellenkontakt:** 
1. `usual`-Identifier `{$LOCAL_BASIS_SYSTEM}/encounter-caresite-id/{ZBE-1}`
2. Referenz auf Abteilungskontakt über `partOf` via `{$LOCAL_BASIS_SYSTEM}/encounter-department-id/{ZBE-1}`

# Diagnose Mapping

Alle Diagnosen sind grundsätzlich am Encounter Level 1 *Einrichtungskontakt* zu referenzieren und aktuell zu halten.
HL7 Nachrichten liefert in diesem Kontext immer einen vollständigen Datensatz.

## Hl7 v2 Felder

| DG1-Feld | Bedeutung                                                       | Encounter-Mapping                                                                                                                                                                |
|----------|-----------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1        | DG Segmentnummer der HL7 Nachricht                              | encounter.diagnosis.rank                                                                                                                                                         |
| 3.1      | Diagnose Code und Seitenlokalisation bzw. Diagnosesicherheit    | *hier nicht relevant*                                                                                                                                                            |
| 3.2      | Diagnose Bezeichnung                                            | *hier nicht relevant*                                                                                                                                                            |
| 3.3      | Code Version z.B. icd10gm2022                                   | *hier nicht relevant*                                                                                                                                                            |
| 5        | Zeitpunkt der Diagnosestellung                                  | *hier nicht relevant*                                                                                                                                                            |
| 6.1      | Diagnose Typ - Wertekatalog weiter unten                        | Encounter.diagnosis.use                                                                                                                                                          |
| 15.1     | Diagnose Priorität                                              | 1.x= Haupt- und 2.y= Nebendiagnose   wir mit Diagnose-Typ zu Encounter.diagnosis.use ausgewertet                                                                                 |                                                                                                                                           
| 16.23    | Kürzel der diagnostizierenden Fachabteilung                     | *hier nicht relevant* **TBD: Referenz im Abteilungskontakt anreichern für bessere Nachverfolgung**                                                                               |
| 20.1     | Diagnose-ID dient zur Identifizierung der Diagnose im BAR-Strom | Referenz auf Condition.identifier.value <br> Referenz Format:  `Condition?identifier=https://fhir.diz.uni-marburg.de/sid/condition-id\|<DG1-20.1>-<DG1-15.1>`  beachte Anmerkung |

**Regel für encounter.diagnosis.use:** Die Hauptdiagnose wird hier als Chief Complaint (CC) kodiert, während die
Nebendiagnose als Comorbidity (CM) kodiert werden kann (siehe
auch [DiagnosisRole](https://simplifier.net/packages/hl7.fhir.r4.core/4.0.1/files/2999012)). Ausnahme sind
Aufnahme- (AD) und Entlassungsdiagnosen (DD) dazu muss zusätzlich Feld DG1-6.1 geprüft werden.

| Diagnosetyp im HL7 Strom | Bedeutung                         | FHIR CODE Diagnosis-role (*local code*) |
|--------------------------|-----------------------------------|-----------------------------------------|
| AD                       | Aufnahmediagnose                  | AD                                      |
| ED                       | Einweisungsdiagnose               | *ED*                                    |
| BD                       | Behandlungsdiagnose               | CC                                      |
| PO                       | Postoperative Diagnose            | post-op                                 |
| DD                       | DRG Diagnose                      | *DRG*                                   |
| AR                       | Abrechnungsdiagnose               | billing                                 |
| PR                       | Präoperative Diagnose             | pre-op                                  |
| EL                       | Entlassungsdiagnose               | DD                                      |
| ---                      | ---                               |                                         |
| FA                       | Fachabteilung-Aufnahmediagnose    | *FA*                                    |
| FB                       | Fachabteilung-Behandlungsdiagnose | *FB*                                    |
| FE                       | Fachrichtungsentlassungsdiagnose  | *FE*                                    |
| ---                      | ---                               | ---                                     |
| Aufn.                    | siehe AD                          | siehe AD                                |
| Einw.                    | siehe ED                          | siehe ED                                |
| Beh.                     | siehe BD                          | siehe BD                                |
| Entl.                    | siehe EL                          | siehe EL                                |
| FA Au                    | siehe FA                          | siehe FA                                |
| FA Be                    | siehe FB                          | siehe FB                                |
| FA En                    | siehe FE                          | siehe FE                                |
| Post                     | siehe PO                          | siehe PO                                |
| Präop                    | siehe PR                          | siehe PR                                |
| Asco                     | ASCO-Diagnose                     | *AS*                                    |
| DRG                      | sieh DD                           | siehe DD                                |
| Abr                      | sieh AR                           | siehe AR                                |

## Hinweise

1. **Referenz Diagnose** Priorität wird im ADT Strom als `1` übermittelt, wenn sie sie nur aus einem Code besteht. Im
   BAR Strom wird der erste Code allerdings immer mit `1.1` angegeben. Hier müssen wir auf das führende System BAR
   harmonisieren! Falls also Priorität als Ganzzahl übermittelt wird muss sie um `0.1` erhöht werden.
2. Diagnose(-sub)typ relevant sind hier `DG1-6.1` & `DG1-15.1`
    1. Diagnosetyp System `http://fhir.de/ValueSet/DiagnoseTyp` - hier muss das Profil beachtet werden. Thema ist im
       aktuellen Profil noch nicht final.
    2. Diagnosesubtyp System `http://fhir.de/ValueSet/Diagnosesubtyp` - hier muss das Profil beachtet werden. Thema ist
       im aktuellen Profil noch nicht final.
3. In einigen HL7 Nachrichten sind die Werte für Diagnosetyp unterschiedlich benannt, daher muss der Mapper bei
   Varianten unterstützen  
