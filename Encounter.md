# Allgemeines zum Fall

Wir bilden Fallinformationen auf 3 Ebenen ab: Einrichtungskontakt, Abteilungskontakt, Versorgungsstellenkontakt

## Hinweis FHIR Store

Wir nutzen *Conditional Create* in unserer Logik.
Bei einer Neuverarbeitung der Rohdaten müssen alte Ressourcen zuvor gelöscht werden.

## Wann ignorieren wir Nachrichten

1. Fallnummer fehlt - es kommt vor, dass es noch keine Fallnummer gibt (z.b. Geplante Aufnahmen).
2. Zielperson ist eine Begleitperson `PV1-2 == H`
3. PID fehlt `PID-2` ist leer
4. Nachricht beschreibt Abwesenheit `MSH.9.2` hat `A21` (Beginn) oder `A22` (Ende)

## Hl7 v2 Felder

| FHIR property                                  | Mapping Inhalt                                                                    | HL7v2 Quelle                                                                                                                                                                                                                              |
|------------------------------------------------|-----------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Encounter.type                                 | 	Kontakt-Ebene / Kontaktart                                                       | `PV1-2.1` Patient class und `PV2-3.1` Aufnahmegrund 1u. 2 Stelle sowie `PV1-4.1`                                                                                                                                                          |
| Encounter.status	                              | Status des Falls - Inhalt hängt von Kontaktebene ab                               | Relevante Felder Entlassungszeitpunkt `PV1-45.1`; `MSH-9.2` -> Storno/Update/Anlage;                                                                                                                                                      |
| Encounter.class	                               | Kontaktklasse                                                                     | `PV1-2.1` Patient class <br>   `TS` = teilstationär; `NS` = nachstationär; `UB` = Untersuchung und Behandlung; `O` = ambulant; `I`= stationär; `E` = Notfall; `VS` = vollstationäre Behandlung; `H` = Begleitperson;   `V` = vorstationär |
| Encounter.period.start                         | 	Fall.Einrichtungskontakt.Beginndatum                                             | `PV1-44.1` Aufnahmezeitpunkt; `ZBE-2.1` Bewegungsbeginn                                                                                                                                                                                   |
| Encounter.period.end                           | 	Fall.Einrichtungskontakt.Enddatum                                                | `PV1-45.1` -> Entlassungszeitpunkt; `ZBE-3.1` Ende der Bewegung                                                                                                                                                                           |
| Encounter.serviceType	                         | Fachabteilung(-disziplin) nur Abteilungskontakt und Versorgungsstellenkontakt     | Falls vorhanden bevorzugt `PV1.39.1` nutzen. Sonst muss über Fachabteilungskürzel oder Kostenstelle `PV1-3.X` abgeleitet werden.                                                                                                          |
| Encounter.reasonCode                           | 	Fall.Einrichtungskontakt.Aufnahmegrund                                           | `PV2-3.1` Bst.: `01^KH-Behandlung,(Schlüssel 1 GSG) vollstat.^301`                                                                                                                                                                        |
| Encounter.extension:Aufnahmegrund	             | Aufnahmegrund                                                                     | `PV1-4.1`                                                                                                                                                                                                                                 |
| Encounter.hospitalization.dischargeDisposition | 	Fall.Einrichtungskontakt.Entlassungsgrund beachte hier auch zugehörige Extension | `PV1-36.1` (1. & 2. Stelle) + `PV1-40.1` (3. Stelle)                                                                                                                                                                                      |
| Encounter.diagnosis.condition	                 | Referenz auf Diagnose                                                             | **siehe Abschnitt unten**                                                                                                                                                                                                                 |
| Encounter.diagnosis.use.coding                 | Diagnose(-sub)typ                                                                 | **siehe Abschnitt unten**                                                                                                                                                                                                                 |
| Encounter.hospitalization.admitSource	         | Fall.Einrichtungskontakt.Aufnahmeanlass                                           | `PV1-4` Aufnahmeart Bsp: `R^^HL7~01^Normalfall^301`                                                                                                                                                                                       |
| Encounter.location	                            | Kontaktort - Mapping Logik                                                        | `PV1-3.1`-> Station;`PV1-3.2`-> Raum; `PV1-3.3`-> Bett;  `PV1-3.4` -> Institut/Chefarzt/Fachabteilung/Funktionsstelle; `PV1-3.5`-> Institut/Chefarzt/Betriebsstätte;  `PV1-3.6`-> Kostenstelle; Bsp: *ST1^R1^B2^INN^138289^939393*        |	
| Encounter.location.physicalType	               | Kontaktort Art                                                                    | jeweils `PV1-3.1`-> Station;`PV1-3.2`-> Raum; `PV1-3.3`-> Bett;                                                                                                                                                                           |
| Encounter.subject	                             | Referenz Patient                                                                  | PID-2.1                                                                                                                                                                                                                                   |
| Encounter.identifier                           | Aufnahmenummer und Identifikator                                                  | PV1-19.1                                                                                                                                                                                                                                  |
| Encounter.serviceProvider                      | Verantwortliche Organisationseinheit                                              | `PV1-3.1`-> Station;`PV1-3.6`-> Kostenstelle; Krankenhaus IK Nummer                                                                                                                                                                       |

### Aufnahmeart

`PV1-4.1` Kennung der Aufnahmeart

* `A` Unfall/Notarztwagen
* `E` Notfall ohne Einweisung
* `R` Normalaufnahme
* `U` Dringliche Aufnahme
* `C` Wahlfreie Aufnahme

### Aufnahmegrund

Mögliche Ausprägungen können im *Dokument Datenübermittlung nach § 301 Abs. 3 SGB V* unter Abschnitt *Schlüssel 1:
Aufnahmegrund* nachgeschlagen werden.

Für Fhir brauchen wir 1. u. 2. Stelle `PV2-3.1`
sowie 3. u 4. Stelle `PV1-4.1` (zweite Wiederholung in der 1. steht *Kennung der Aufnahmeart*) - zur Kontrolle kann
geprüft werden, ob `PV1-3.4` == `301`.

### Entlassung (dischargeDisposition)

Hier ist das *Dokument Datenübermittlung nach § 301 Abs. 3 SGB V* heranzuziehen.

1. Entlassfähigkeit `PV1-40` -> Entlassungs-/Verlegegrund 3. Stelle
    1. `1` = arbeitsfähig
    2. `2` = arbeitsunfähig
    3. `9` = nicht erforderlich
2. Entlassungsart `PV1-36`  -> Entlassungs-/Verlegegrund 1. u. 2. Stelle
    1. Werte siehe Datenübermittlung nach § 301 Abs. 3 SGB V §301

# Logik

Manche Nachrichtenarten des ADT Stroms enthalten weniger Informationen als andere.
Falls man FHIR Ressourcen immer per Update-As-Create aus den ADT-Nachrichten erzeugt können Datenverluste durch
Überschreiben Inhalten entstehen. Um Datenverluste zu verhindern, sind in wenigen Fällen Patches von Ressourcen
notwendig.

Bei genauer Betrachtung zeigt sich, dass das der Einsatz von Patches in den meisten Fällen unnötig ist.

Zusätzlich zu den Nachrichten Typen *A01*-*A53* ist das ZBE Segment essenziell für die korrekte Interpretation der
Inhalte.

| HL7-Feld | Beschreibung                                                            |
|----------|-------------------------------------------------------------------------|
| ZBE-1    | Eindeutige interne Nummer der Bewegung                                  |
| ZBE-2    | Zeitpunkt des Bewegungsbeginns                                          |
| ZBE-3    | Zeitpunkt des Bewegungsendes                                            |    
| ZBE-4    | Verarbeitungskennzeichen Erlaubte Werte sind INSERT, UPDATE und DELETE. |

* `INSERT` Wert im `ZBE-4` interpretieren wir als erstmalige Anlage eines Datensatzes mit der zugehörigen
  Bewegungskennung.
* `UPDATE` Wert im `ZBE-4` interpretieren wir als Änderung eines Datensatzes mit der zugehörigen Bewegungskennung.
* `DELETE` Wert im `ZBE-4` interpretieren wir als Löschung oder Stornierung eines Datensatzes mit der zugehörigen
  Bewegungskennung.

**Besonderheiten ZBE-4**
Nachrichten A11, A12, A13 sind Werte *INSERT* & *UPDATE* wie *DELETE* zu verstehen, es wird ein Storno durchgeführt. Eine
Stornierung einer Stornierung gibt es nicht, das wäre eine erneute Anlage mit einem anderen Nachrichtentyp.

## Automatisch generierte Besuchstage

Für die Abrechnung muss manchmal ein Besuchstag mit einer Prozedur oder Diagnose verknüpft werden. Manchmal muss dieser
Besuchstag speziell erzeugt werden, ins Besondere kommt dies bei Vor- und nachstationären Fällen vor. *automatischen
Besuchstagen* fehlt die Angabe eines Ortes via `PV1-3.*` damit lässt sich keine `Location` referenzieren und eventuelle
keine Fachabteilung ableiten, sollte der Fachabteilungsschlüssel fehlen.
Derzeit kann aus unserer Sicht auf eine Übernahme von *automatischen Besuchstagen* in unsere Forschungsdaten verzichtet
werden.

## Nachrichtentyp steuert Anlage

| ADT Typ                | Bedeutung                                             | Primär Ressource                            | Operation                                                                                                                                  | Bemerkung                                                                                                   |
|------------------------|-------------------------------------------------------|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| A01                    | (teil-)stationäre Aufnahme                            | alle                                        | **update-as-create**: Einrichtungs-, Abteilungs-, Versorgungsstellenkontakt, Patient, VitalSign-Observation                                |                                                                                                             |
| **A02**                | Verlegung                                             | Abteilungskontakt                           | **update-as-create**: Abteilungs, Versorgungsstellenkontakt, VitalSign-Observation <br><br> **conditional-create**: Einrichtungs, Patient  | IN und DG1 Segmente fehlen                                                                                  |
| **A03**                | Entlassung                                            | alle                                        | **update-as-create**: Einrichtungs-, Abteilungs-, Versorgungsstellenkontakt, VitalSign-Observatio <br><br> **conditional-create**: Patient | IN Segmente fehlen der Patient nur anlegen, wenn er fehlt.                                                  |
| A04                    | Meldung eines Besuchs                                 | Versorgungsstellenkontakt                   | **update-as-create**: Einrichtunggs-, Versorgungsstellenkontakt, Patient, VitalSign-Observation                                            | kein Abteilungskontakt da es nur ein Besuch ist. Die zugehörige ZBE-ID wir auch nie ein Ende Datum erhalten |
| A05                    | Voraufnahme eines Patienten                           | alle                                        | **update-as-create**: Einrichtungs-, Abteilungs-, Versorgungsstellenkontakt, Patient, VitalSign-Observation                                |                                                                                                             |
| A06                    | Fallstatuswechsel/-korrektur zu stationär             | Einrichtungskontakt                         | **update-as-create**: Einrichtungs-, Abteilungs-, Versorgungsstellenkontakt, Patient                                                       | Siehe auch Abschnitt `A06 & A07  Fallstatuswechsel`                                                         |
| A07                    | Fallstatuswechsel/-korrektur von stationär zu X       | Einrichtungskontakt                         | **update-as-create**: Einrichtungs-, Abteilungs-, Versorgungsstellenkontakt, Patient                                                       | Siehe auch Abschnitt `A06 & A07  Fallstatuswechsel`                                                         |
| A08                    | Änderung Fallinformation                              | alle                                        | **update-as-create**: Einrichtungs-, Abteilungs-, Versorgungsstellenkontakt, Patient, VitalSign-Observation                                |                                                                                                             |
| A11                    | Stornierung von A01 oder A04                          | Einrichtungs- und Versorgungsstellenkontakt | **delete** Einrichtungs-, Abteilungs-, Versorgungsstellenkontakt                                                                           | Abteilungskontakt wird ebenfalls gelöscht, da dies bei Anlage implizit erstellt wird.                       |
| A12                    | Storno einer Verlegung                                | Abteilungskontakt                           | **delete** Abteilungskontakt, Versorgungsstellenkontakt <br><br> **conditional-create**: Einrichtungskontakt, Patient                      | IN, DG1 Segmente fehlen, daher kein Update auf Einrichtungskontakt oder Patient.                            |
| A13                    | Storno einer Entlassung                               | Einrichtungskontakt                         | **update-as-create**: Einrichtungs-, Abteilungs-, Versorgungsstellenkontakt, Patient                                                       | Eigentlich nur wird nur Ende-Datum am encounter aller encounter Ebenen entfernt                             |
| A14                    | geplante Aufnahme (ambulant, vorstationär, stationär) | Einrichtungskontakt                         | **update-as-create**: Einrichtungskontakt, Patient, VitalSign-Observation                                                                  | DG1 fehlt, da neuer Fall unkritisch. <br>*Besonderheit: Fall-Nummer in PID-4 Segment*                       |
| A15                    | Geplante Verlegung                                    | -                                           | *ignorieren*                                                                                                                               |
| A16                    | Geplante Entlassung                                   | -                                           | *ignorieren*                                                                                                                               |
| A21                    | Beginn einer Abwesenheit                              | -                                           | *ignorieren*                                                                                                                               |
| A22                    | Beendigung einer Abwesenheit                          | -                                           | *ignorieren*                                                                                                                               |
| A27                    | Storno einer geplante Aufnahme                        | Einrichtungskontakt                         | **delete** Einrichtungskontakt                                                                                                             |
| A28                    | Anlage einer Person                                   | Patient                                     | **update-as-create**: Patient                                                                                                              |
| A29                    | Storno einer Person                                   | Patient                                     | **delete** Patient                                                                                                                         |
| A31                    | Änderung von Personendaten                            | Patient                                     | **conditional-create**: Patient                                                                                                            |                                                                                                             |
| A34                    | Zusammenführung von Personendaten                     | Patient                                     | siehe Patient                                                                                                                              |
| A40                    | Zusammenführung von Personendaten                     | Patient                                     | siehe Patient                                                                                                                              |                                                                                                             |
| A45                    | Änderung der Patientenzuordnung zu einem Fall         | Fehlermeldung                               | NOT-SUPPORTED & NOT-IMPLEMENTED                                                                                                            |
| A47                    | Änderung der Patientenzuordnung zu allen Fällen       | Fehlermeldung                               | NOT-SUPPORTED & NOT-IMPLEMENTED                                                                                                            |
| A50                    | Änderung der Fallnummer eines Falles                  | Fehlermeldung                               | NOT-SUPPORTED & NOT-IMPLEMENTED                                                                                                            |
| hier nicht aufgelistet | -                                                     | Fehlermeldung                               | NOT-SUPPORTED & NOT-IMPLEMENTED                                                                                                            |

### Unsupported Operations

Einige Nachrichtentypen dürfen mit bestimmten `ZBE-4` nicht übertragen werden, sollten diese doch auftauchen, so ist es
ein Fehler oder ein Hinweis auf eine *BREAKING CHANGE* der Schnittstellenspezifikation und sollte zum Abbruch der
Verarbeitung führen.
Die ungültigen Kombinationen lassen sich dadurch erklären, dass die entsprechende Verarbeitung durch einen anderen
Nachrichtentyp realisiert wird. Beispielsweise wird die Aufnahme `A01` über `A12` storniert.

**Folgende Kombinationen sind ungültig:**

| HL7 Nachrichtentyp | ZBE Verarbeitungskennzeichen |
|--------------------|------------------------------|
| A01                | DELETE                       |
| A03                | DELETE                       |
| A04                | DELETE                       |
| A05                | DELETE                       |
| A06                | DELETE                       |
| A07                | DELETE                       |
| A08                | DELETE                       |
| A14                | DELETE                       |
| A14                | UPDATE                       |
| A27                | INSERT                       |
| A27                | UPDATE                       |

### A02 Verlegung

Hier fehlen IN und DG1 Segmente.

*Primärer Output:* Neuer Abteilungskontakt

*Sekundär:*  Patient & Einrichtungskontakt

Lösung:

* Primärer: Ressource werden mit Request `Update-As-Create` erstellt.
* Sekundäre: Ressource werden mit Request `Conditional-Create` erstellt.
    * Sie werden angelegt, falls sie fehlen aber überschreiben keine Daten.
    * Eine Nachricht vom Typ Verlegung sollte keine anderen Änderungen enthalten, da in der Praxis ihr immer eine A08 (
      Update) vorangeht, die den alten Aufenthalt beendet.

### A03 Entlassung

Fall-Info ist vollständig. Es fehlen IN Segmente.
Daher wird bei dieser Nachricht der Patient nur mit `Conditional-Create` generiert. Update der Patientendaten ist hier
nicht vorgesehen.
Sollte der Patient verändert werden, so wird eine `A08` nachträglich geschickt.

### A04 Meldung eines Besuchstags

Die Bewegung wird systemseitig nur als *INSERT* gemeldet, aber in Gegensatz zu anderen Operationen nicht beendet.
** WORKAROUND:** Um eine abgeschlossene Kette von Besuchen/Aufenthalten zu haben, setzen wir im
Versorgungsstellenkontakt automatisch ein Endedatum, welches dem Beginn gleicht.

### A06 & A07  Fallstatuswechsel

Bei Statuswechsel/-korrekturen muss man differenziert vorgegangen.

Bei einem **Statuswechsel** muss der Einrichtungskontakt im Feld `encounter.class` unverändert verbleiben! Diese
Nachrichten-Arten
bilden die Prozesse der vor- und nachstationären Patientenversorgung ab. Bei einem Statuswechsel muss ein Update des
Einrichtungskontakts verhindert werden!
Die Korrektur hingegen soll den Einrichtungskontakt verändern.

Beim Statuswechsel soll der Einrichtungskontakt unverändert belassen bzw. dieser nur dann angelegt werden, falls er
fehlt.
Es werden lediglich neue Abteilungskontakte und Versorgungsstellenkontakte mit der entsprechenden Klasse anlegt.

Bei uns gibt es 2 **Fallstatuswechsel**

* vorstationär -->  stationär
* stationär --> nachstationär

Alle anderen Fallstatusänderungen sind Korrekturen!

Folgende Statusübergänge sind ungültig/nicht möglich:

* vorstationär -> teilstationär
* vorstationär -> ambulant
* teilstationär -> ambulant
* teilstationär -> stationär

Die Operationen werden durch folgende Nachrichtentypen realisiert:

* `A06` beschreibt den Wechsel von X zu *stationär*.

* `A07` beschreibt den Wechsel von *stationär* zu X.

**TODO Beispieldaten hinzufügen**

# Identifier und Referenzierung

## Encounter

Damit alle Ebenen angelegt, aktualisiert und storniert werden können, benötigen wir eindeutige Identifier auf allen
Ebenen.
Grundlage für die Identifier sind ZBE-1 Bewegungs-ID aus `ZBE-Segmenten`, diese erhalten im `use`-Attribut den Wert
`usual`.

Zusätzlich erhält jede Fallinstanz die Fallnummer als `official` Identifier, darüber lassen sich alle
Encounter-Ressourcen auf
einmal identifizieren.

**Einrichtungskontakt:**

1. `usual`-Identifier `{$LOCAL_BASIS_SYSTEM}/encounter-admit-id/{Fallnummer}`

**Abteilungskontakt:**

1. `usual`-Identifier `{$LOCAL_BASIS_SYSTEM}/encounter-department-id/{ZBE-1.1}`
2. Referenz auf Einrichtungskontakt über `partOf` via `{$LOCAL_BASIS_SYSTEM}/encounter-admit-id/{ZBE-1.1}`

**Hinweis**

Es wird ebenfalls der Fachabteilungsschlüssel benötigt.
Leider wird für ambulate Besuchstage (A04) keine Fachabteilung übermittelt, daher müssen wir über
Fachabteilungskürzel / Institutskürzel aus `PV1-3.4` und `PV1-3.5` auf den Fachabteilungsschlüssel nach §301 schließen.

**Versorgungsstellenkontakt:**

1. `usual`-Identifier `{$LOCAL_BASIS_SYSTEM}/encounter-caresite-id/{ZBE-1.1}`
2. Referenz auf Abteilungskontakt über `partOf` via `{$LOCAL_BASIS_SYSTEM}/encounter-department-id/{ZBE-1.1}`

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

# Referenz auf Location

Automatisch generierte Besuchstage erhalten keine Einträge, da keine Fachabteilung feststeht.

Jede Fall-Ebene ab Abteilungskontakt bekommt eine zugehörige `Location` Referenz.

* Abteilungskontakte -> Station
* Versorgungsstellenkontakte -> Zimmer/Raum, Bett oder Behandlungsort (bei amb. Besuchstagen)



