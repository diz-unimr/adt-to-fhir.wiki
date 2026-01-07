# Patient Mapping

# Mapping zu FHIR

| FHIR-Element                                                                  | ADT-Quellsegment(e)         | Erklärung                                                                                                                                                                                                                                                                                                                                                                                                             | Bemerkung                                                                                                                                                                      |
|-------------------------------------------------------------------------------|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Patient.identifier:versichertenId_GKV                                         | IN1-36                      | Siehe Basisprofil - Gesetzliche Krankenversichertennummer (10-stellige KVID). Es sei darauf hingewiesen, dass im 'Assigner'-Element die IKNR der ausgebenden Instiution eingetragen werden muss. Es handelt sich stets um die aktuelle Versicherungsnummer der PatientIn.<br> *System=http://fhir.de/sid/gkv/kvid-10*                                                                                                 | Haupteintrag wird identifiziert über PV1-21=K(assenpatient) IN1-22=1 oder IN1-22=H                                                                                             |
| Patient.identifier:versicherungsnummer_pkv                                    | IN1-36                      | Siehe Basisprofil - Private Krankenversichertennummer. Es handelt sich stets um die aktuelle Versicherungsnummer der PatientIn. <br> *system=https://fhir.diz.uni-marburg.de/sid/patient-pvk-id*                                                                                                                                                                                                                      | PV1-21=P(rivatpatient)                                                                                                                                                         |
| Patient.identifier:pid                                                        | PID-2                       | Siehe Basisprofil Organisationsinterner Patienten-Identifier (PID). Führende (MPI) ID der PatientIn. In Patient.identifier:pid.assigner ist eine Referenz auf die ausgebende Organization notwendig. Logische Referenz per IK-Nummer oder IHE Affinity Domain OID ist zulässig. <br> *System=https://fhir.diz.uni-marburg.de/sid/patient-id*                                                                          |                                                                                                                                                                                |
| Patient.identifier                                                            | Siehe Varianten             | Jegliche weiteren Identifier, falls GKV/PKV/PID nicht zutreffend ist.                                                                                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                |
| Patient.name                                                                  | PID-5.1 oder PID-6 (maiden) | Person.Name                                                                                                                                                                                                                                                                                                                                                                                                           | wenn PID-6 einen Wert hat werden 2 Namen generiert                                                                                                                             |
| Patient.name.given                                                            | PID-5.2                     | Person.Name.Vorname                                                                                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                                |
| Patient.name.family                                                           |                             | Person.Name.Familienname                                                                                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                |
| Patient.name.family.extension.nachname                                        | PID-5.1                     | Person.Name.Nachname                                                                                                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                |
| Patient.name.family.extension.vorsatzwort                                     |                             | Person.Name.Vorsatzwort                                                                                                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                |
| Patient.name.family.extension.namenszusatz                                    |                             | Person.Name.Namenszusatz                                                                                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                |
| Patient.name.prefix                                                           | PID-5.6                     | Person.Name.Präfix                                                                                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                |
| Patient.name.prefix.extension-prefix-qualifier                                |                             | Person.Name.ArtDesPräfix                                                                                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                |
| Patient.name.use                                                              | _Regel_                     | Person.Name.Geburtsname                                                                                                                                                                                                                                                                                                                                                                                               | official oder maiden                                                                                                                                                           |
| Patient.gender                                                                | PID-8                       | Person.Demographie.AdministrativesGeschlecht       (`W`                                                                                                                                                                                                                                                                                      \| `F` = weiblich; `U` = unbekannt; `O` \| `D` = divers; `M` = männlich) | [Beachte Extension](https://simplifier.net/packages/de.basisprofil.r4/1.0.0/files/397940)                                                                                      |
| Patient.birthDate                                                             | PID-7                       | Person.Demographie.Geburtsdatum                                                                                                                                                                                                                                                                                                                                                                                       | Patient.birthDate.extension:data-absent-reason                                                                                                                                 |
| Patient.deceased[x]                                                           |                             | Person.Demographie.VitalStatus.PatientVerstorben / Todeszeitpunkt                                                                                                                                                                                                                                                                                                                                                     | deceasedBoolean oder deceasedDateTime                                                                                                                                          |
| Patient.address                                                               | PID-11.1                    | Person.Demographie.Adresse                                                                                                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                |
| Patient.address.country                                                       | PID-11.6                    | Person.Demographie.Adresse.Land                                                                                                                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                |
| Patient.address.postalCode                                                    | PID-11.5                    | Person.Demographie.Adresse.PLZ                                                                                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                |   
| Patient.address.type                                                          | fixed:both                  | Miracum Profil fordert Wert                                                                                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                | 
| Patient.address.City + Patient.address.extension.Stadtteil (Bei Stadtstaaten) |                             | Person.Demographie.Adresse.Wohnort. Hinweis: Der Stadtteil ist nicht Bestandteil des VSDM-Datensatzes der Gematik. Andere Quellen konform zu §21 KHEntgG müssen eventuell hinzugezogen werden.                                                                                                                                                                                                                        |                                                                                                                                                                                |
| Patient.address.line                                                          | PID-11.1                    | Person.Demographie.Adresse.Staße                                                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                |
| Patient.maritalStatus                                                         | PID-16.1                    | Familienstand                                                                                                                                                                                                                                                                                                                                                                                                         | [Mapping Tabelle 0002](https://smilecdr.com/docs/hl7_v2x_support/table_definitions.html#0002) bzw. [FHIR v3.MaritalStatus](https://r4.fhir.space/valueset-marital-status.html) |
| Patient.multipleBirth[x]                                                      | PID-24 & PID-25             | Mehrlingsgeburt PID-24 --> multipleBirthBoolean <br>PID.25 --> multipleBirthInteger                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                                |
| Patient.link                                                                  | MRG.1.1                     |                                                                                                                                                                                                                                                                                                                                                                                                                       | _type=replaces_ oder _type=replaced by_ je nachdem von welcher Richtung man betrachtet.                                                                                        |

## Name

Beachte das PID-5 mehrfach wiederholt werden kann, bitte Reihenfolge aus HL7-Nachricht erhalten.

| PID Feld | FHRI Mapping                                    |
|----------|-------------------------------------------------|
| PID-5.1  | Patient.name.family                             |
| PID-5.2  | Patient.name:name.given                         |
| PID-5.4  | Patient.name:name.family.extension:namenszusatz |
| PID-5.5  | Patient.name:name.family.extension:vorsatzwort  |
| PID-5.6  | Patient.name.prefix                             |
| PID-5.7  | Patient.name.use  (siehe Regel unten)           |

Wenn PID-5.6 einen Wert hat so ist es ein akademische Titel -> dann ist auch *Patient.name:name.prefix.extension:
prefix-qualifier* mit dem Wert `AC` zu setzen.

**Regel zu "patient.name.use"**

Sollte ein anderer Wert als 'L','M','B' in PID-5.7 stehen, so ignorieren wir
den Eintrag.

| Wert PID-5.7 | FHIR use-Wert |
|--------------|---------------|
| 'L'          | official      |
| 'M'          | maiden        |
| 'B'          | maiden        |

## Versicherungsdaten

Für unsere Zwecke ist derzeit das `IN1` Segment relevant, Informationen des `IN2`-Segments werden derzeit ignoriert.

| HL7 Feld | Bedeutung                                                                                          | Bsp                       |
|----------|----------------------------------------------------------------------------------------------------|---------------------------|
| IN1-49.1 | Versicherungsnummer des Hauptversicherten                                                          |                           |
| IN1-36   | Versicherungsnummer des Hauptversicherten                                                          |                           |
| ----     | ---                                                                                                | ---                       |
| IN1.3.1  | IK der Krankenkasse\~VKNR 260911809\~12345\~der Krankenkasse\~Kürzel des BKHHAAR Kostenübernehmers | 260911809\~12345\~BKHHAAR |
| IN1-3.5  | Type Code~ Type Code~ Type Code                                                                    | NII\~NIIP\~XX             |

Relevant für `assigner.organization`:

* IN1-3.1 enthält das KIS-Kürzel der Kasse wenn IN1-3.5 = XX
* IN1-3.1 enthält die IK-Nummer wenn IN1-3.5 = NII (National Insurnace oranization Identifier)
* IN1.3.1 enthält die VK-Nummer wenn IN1-3.5 = NIIP (National Insurance Payor Identifier)

**2. Versicherungsart**

```
IN1-31 -> Art der Mitgliedschaft
Deutschland: M = Mitglied, F = Familienangehöriger, R = Rentner, P = Privat
```

**3. Kombination von IN1 und IN2 Segmente**
Segment IN1-22 gibt mit 'H' die Hauptversicherung an und mit 'P' Nebenversicherungen, bzw. alte Einträge.

Anzahl der eingetragenen Versicherungen schwankt meistens zwischen 1 und 4 (es git aber auf Fälle mit mehr
Kasseneinträgen z.B. 6). Die Einträge werden über IN1.1 durchnummeriert. Oft sieht man Eintäge wechselnd zwischen
_Familienangehöriger_ und _Mitglied_.

Grundsätzlich sind alle Kombinationen möglich, insbesondere privat- und gesetzliche Versicherung oder eine Kombination
aus Betriebskrankenkasse (Haupteintrag), Privatkrankenkasse (Nebeneintrag), gesetzliche Krankenkasse (Nebeneintrag).

**Beispiele mit 4 Einträgen**

- Privatkasse + Nebeneintrag

  ```
  IN1|1||123456789^^^^NII~P Privatkasse^^^^XX|Privatkasse Testpatientenverein|Strasse 1&Strasse&1^^Marburg^^35039^DE^L|||N|||||||||P||||||||||||M
  IN2|1||09876543|||||||||||||||||||||||||||^PC^0.0||||DE|||N||||||||||||||||||||||||||01234 56789
  ```
- Gesetzlich + Nebeneintrag
  ```
  IN1|2||88888888^^^^NII~YYY^^^^XX|= XXX Gesundheit |IK Strasse 2&IK Strasse&2^^Kassenstadt^^35000^DE^L||12121212122^PRN^PH^^^00121^001234^^^^^12121212122||Ersatzkassen^13^^^1&gesetzliche Krankenkasse^^NII~Kassen^1^^^^^U||||||10001|Altertestpatient^Anderevo||19700201|Strasse 1&Strasse&11^^Sonstwo^^35000^DE^L|||N|||||||||M|||||44444444444|||||||M||||||44444444444^^^^^^^0612
  IN2|2|44444444444|||||||||||||||||||||||||||^PC^0.0||||DE|||N|||||||||||||||||||||||||||06421 123
  ```
- Betriebs-/Rentnerkasse + Haupteintrag
  ```
  IN1|3|KV^KV-Abrechnung|555555555^^^^NII~44444^^^^NIIP~Betriebskasse XXX|betriebskasse XXX|||||XXX - Betriebskrankenkasse^05||||||5000|||||||H|||||||||R
  IN2|3|||||||||||||||||||||||||||||||||||N
  ```
- Selbstzahler + Nebeneintrag
  ```
  IN1|4||SELBST^^^^XX|SELBSTZAHLER|||||Sonstige^5^^^6&Selbstzahler^^NII~Selbstzahler^^NII~Sonstige^5^^^^^U|||||||Altertestpatient^Anderervo||19700201|Wolkengasse 1&Wolkengasse&1^^Rodgau^^63110^D^C|||N|||||||||P||||||||||||M
  IN2|4|||||||||||||||||||||||||||||^PC^0.0||||DE|||N||||||||||||||||||||||||||01234 56789
  ```

**4. Selbstzahler Segmente ignorieren**
Falls IN1.3.1 = 'SELBST' && IN1.31 = 'P' -> `Selbstzahler`

Diese Art von Segment enthält keine für uns auswertbare Information und soll ignoriert werden. Das gilt auch für das
zugehörige IN2 Segment.

**TODO: Prüfe erneut Nutzen und Einführung einer Kennzeichnung *Selbstzahler* und *Berufsgenossenschaftsversicherung*

Zu beachten:

1. IN1 & IN2 Segmente können mehrfach vorkommen und müssen ggf. alle geprüft werden. Hier auf Reihenfolge achten IN1-1
   und IN2-1 werden fortlaufend nummeriert.
2. Das erste IN1+IN2 Paar kann eine Berufsgenossenschaftsversicherung sein und kann auch als Hauptversicherung (
   IN1.22.1 = H) gekennzeichnet sein.
    * In diesem Fall ist aber IN1.49.1 (Versichertennummer leer!) - für Identifier damm weitere Segmente prüfen
3. Das erste IN1+IN2 Paar kann auch Selbstzahler sein -> *Dieses* Segment Paar ignorieren - ander IN1/IN2 Segmente
   auswerten.
4. Privatversicherung kann identifiziert werden an
    1. IN1.31 = P
    2. IN1.49.1 (Versicherungsnummer) hat einen Wert
5. Gesetzliche Versicherung kann identifiziert werden an
    1. IN1.31 = (M|F|R)
    2. IN1.49.1 hat einen *10-stelligen* Wert
6. Der Identifier.use ist für GVK ist 'official' aber für PKV 'secondary'

## Mehrlingsgeburt

* `PID-24` = J && `PID-25` hat Ganzzahl Wert --> Mehrlingsgeburt liegt vor
* Wert aus PID-25 (Geburtsreihenfolge) ist in `Patient.multipleBirthInteger` einzusetzen

## Patienten Zusammenführung

Durch eine ADT-A40 werden 2 Patienten Instanzen zusammengeführt.

Beispiel Hl7

```
MSH|^~\&|KIS|KH|SystemX|KH|20230912105234||ADT^A40^ADT_A39|12345678|P|2.5||123456789|NE|NE||8859/1
EVN|A40|202309121052||00000_123456789|XXXXX|202309121052
PID|1|1234567|1234567||Musterfrau^Maxi^^^^^L||19720115|F|||Musterweg 10&Musterweg&10^^Musterstadt^^12345^DE^L||^ ^ ^^^^^^^^^|||U||||||||||DE||||N
MRG|09876543|||09876543|||Musterfrau^Maxi^^^^^L
```

Da die Merge-Nachricht nur minimale Patientendaten mit sich trägt, um Datenverlust zu vermeiden, sind wir gezwungen
bestehende Ressourcen zu patchen.

Wir realisieren die Patienten Zusammenführung als Fhir Patch per `Patient.link.other.reference` mit dem Typ
`replaced-by`.

Anwendung:
Suche veralteten Patienten und setzt Verknüpfung auf neuen gültigen Patienten ein.

* PID-2 = ab dem Zeitpunkt der A40 Nachricht gültige PID
* MRG-1 = alte PID - Ressource bekommt Referenz zur neuen Ressource

# Logik für HL7 Nachrichtentypen
Um Datenverlust zu vermeiden, sollte sich Art der Anlage einer Patientenressource nach dem Nachrichtentyp richten.


| ADT-Typ | Art der Anlage     | Notiz                              |
|---------|--------------------|------------------------------------|
| A01     | Update-As-Create   |                                    |
| A02     | Conditional-Create | IN1, IN2, DG1 fehlen               |
| A03     | Conditional-Create | IN1 und IN2 fehlen                 |
| A04     | Update-As-Create   |                                    |
| A05     | Update-As-Create   |                                    |
| A06     | Update-As-Create   |                                    |
| A07     | Update-As-Create   |                                    |
| A08     | Update-As-Create   |                                    |
| A11     | ignore             | Storno                             |
| A12     | ignore             | Storno                             |
| A13     | ignore             | Storno                             |
| A14     | ignore             | Geplante Aufnahme                  |
| A16     | ignore             |                                    |
| A21     | ignore             | Anfang Geplante Abwesenheit        |
| A22     | ignore             | Ende Geplante Abwesenheit          |
| A27     | ignore             | Storno                             |
| A29     | Delete             | Löschen einer Person               |
| A31     | Conditional-Create | IN1 und IN2 fehlen                 |
| A34     | FHIR-PATCH         | siehe Patienten Zusammenführung    |
| A38     | ignore             | Storno A05                         |
| A40     | FHIR-PATCH         | siehe Patienten Zusammenführung    |
| A45     | NOT-IMPLEMENTED    | Sollte nicht vorkommen  -> Fehler  |  
| A47     | NOT-IMPLEMENTED    | Sollte nicht vorkommen  -> Fehler  |
| A52     | ignore             | Storno Anfang Geplante Abwesenheit |
| A53     | ignore             | Storno Ende Geplante Abwesenheit   |
| sonst   | NOT-IMPLEMENTED    | Sollte nicht vorkommen  -> Fehler  |

