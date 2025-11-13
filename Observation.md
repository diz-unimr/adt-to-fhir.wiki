 
# [Vital Signs](https://github.com/diz-unimr/adt-to-fhir/wiki/Vital-signs)

Zu erstellen bei der Aufnahme und Entlassung: [FHIR Profil VitalstatusObservation](https://www.medizininformatik-initiative.de/Kerndatensatz/KDS_Person_V2025/MIIIGModulPerson-TechnischeImplementierung-FHIR-Profile-VitalstatusObservation.html)

FHIR Resource: Observation

# ADT Nachrichten Auslöser

* A01 Aufnahme
* A04 Meldung eines Besuchs - kann als Aufnahme fungieren
* A05 Voraufnahme (auch ambulant)
* A03 Entlassung (wenn PV1.36 !=07 => Patient lebt bei der Entlassung)

# Felder
observation.Status = final

observation.identifier.value = MSH.10

observation.subject -> Referenz auf Patient PID.2 (e.g. _Patient?identifier=https://fhir.diz.uni-marburg.de/sid/patient-id|1234567_)

observation.effectiveDateTime -> effectiveDateTime = ENV.2 erlaubt genaue Kodierung des letzten Lebendzeitpunktes, partielle Datumsangaben sind jedoch auch erlaubt. Enthält nicht den Todeszeitpunkt (siehe Patient.deceased[x])!

_Restlichen Felder siehe Profil - es sind Konstanten_

Notiz:
* PID-29 -> Zeitpunkt des Todes
* PID-30 -> `Y` falls Todesfall sonst leer


# Anforderung ADT Neugeborene
Der ADT Strom trägt bis jetzt noch unberücksichtigte Daten zu Neugeborenen. Da wir bereist jetzt dazu Forschungsanfragen erhalten haben, möchten wir diese ebenfalls erschließen.

## ADT Nachricht filtern
Relevant ist eine Nachricht wenn:
1. ZNG Segment vorhanden
2. ZNG.6 oder ZNG.7 einen Wert haben
    1. Es gibt oft Nachrichten, in den diese Felder leer sind (Grund unbekannt), um Datenverlust zu vermeiden, ist diese Prüfung wichtig.
3. PID-21 hat Werte und zwar mit Wiederholung -> Referenz auf Mutter Fall und PID


### Geburtstag
PID-7 trägt zusätzlich zum Geburtsdatum ebenfalls die *Uhrzeit*, diese muss ebenfalls berücksichtigt werden.
Da das Geburtsdatum in der Patient Resource keine Uhrzeit vorsieht, benutzen wir für den Geburtszeitpunkt die Extension [patient-birthtime](http://hl7.org/fhir/R4B/extension-patient-birthtime.html) nach Vorgabe aus [basisprofile-de](https://ig.fhir.de/basisprofile-de/stable/Ressourcen-Patient.html#Ressourcen-Patient-Geburtsdatum).

### Referenzen auf Mutter

Nach der [HL7 FHIR Empfehlung](https://www.hl7.org/fhir/patient.html#maternity) werden wir den *encountner der Mutter* mit Relation **partOf im Encounter des Neugeborenen** verknüpfen. *Nur auf Ebene des Einrichtungskontaktes (encouner.type.coding.code=="einrichtungskontakt").*

Hierbei wird das PID-21 Wiederholung wichtig:
* 1ter Eintrag im Feld PID-21[0].1 ist die Fallnummer, der Mutter bei Entbindung.
* 2ter Eintrag im Feld PID-21[1].1 (Wiederholung) ist die PID der Mutter

Encounter Referenz per Identifier `https://fhir.diz.uni-marburg.de/sid/encounter-admit-id|<PID-21[0].1>`

**Erklärung warum wir diese Variante wählen:**
Der Einrichtungskontakt des Säuglings zur Geburt ist einmalig identifizierbar. Dieser ist zeitlich gut von anderen Kontakten abgegrenzt. Die Mutter bleibt stehts als Referenz hinterlegt. Referenz auf Säuglinge ist auf Seite der Mutter Falldaten nicht immer vorhanden. Es ist also sicherer die Referenz vom Einrichtungskontakt des Säuglings herzustellen.

## Observation

System für SNOMED CT coding: `http://snomed.info/sct` **Version: `http://snomed.info/sct/900000000000207008/version/20240701`**

System für LOINC coding: `http://loinc.org` Version: `2.73`

### Neugeborenen Gewicht
Bitte nach Profil [VitalSignDE_Koerpergewicht](https://ig.fhir.de/basisprofile-de/stable/Ressourcen-Observation-Vitalparameter-Koerpergewicht.html)

| Index | Code      | System | Display                                                                                       |
|-------|-----------|--------|-----------------------------------------------------------------------------------------------|
| 0     | 29463-7   | LOINC  | Body weight                                                                                   |
| 1     | 8339-4    | LOINC  | [Birth weight Measured](https://simplifier.net/packages/de.basisprofil.r4/1.4.0/files/656809) |
| 2     | 27113001  | SNOMED | Body weight                                                                                   |
| 3     | 364589006 | SNOMED | Birth weight                                                                                  |


Wert aus ZNG.7 ist in Einheit Gramm! Im Profil wird Einheit Kilogramm vorgeschlagen, bitte hier vom Beispiel abweichen: `unit: gram` und `code: g` nutzen. Ist auch gültige UCUM Einheit und wir sparen uns die Umrechnung.

Identifier-Wert: HashWert aus `<Erster-LOINC-Code>+<Fallnummer>+<PID>` , Zeit Prefix: PID-7

System: `https://fhir.diz.uni-marburg.de/sid/observation-id`

### Neugeborenen Länge
Bitte nach Profil [VitalSignDE_Koerpergroesse](https://ig.fhir.de/basisprofile-de/stable/Ressourcen-Observation-Vitalparameter-KoerperlaengeKoerpergroese.html) mappen

ZNG.6 = länge

Identifier-Wert: HashWert aus `<Erster-LOINC-Code>+<Fallnummer>+<PID>` , Zeit Prefix: PID-7

System: `https://fhir.diz.uni-marburg.de/sid/observation-id`

*Coding:*

| Index | Code     | System | Display                         |
|-------|----------|--------|---------------------------------|
| 0     | 8302-2   | LOINC  | Body height                     |
| 1     | 89269-5  | LOINC  | Body height Measured --at birth |
| 2     | 50373000 | SNOMED | Body height measure             |


### Neugeborenen Kopfumfang
Profil eintragen: [Ressourcen-Observation-Vitalparameter-Kopfumfang](https://ig.fhir.de/basisprofile-de/stable/Ressourcen-Observation-Vitalparameter-Kopfumfang.html)

**Coding:**

| Code      | System | Display                                                                                                                               |
|-----------|--------|---------------------------------------------------------------------------------------------------------------------------------------|
| 9843-4    | LOINC  | [Head Occipital-frontal circumference](https://loinc.org/9843-4/)                                                                     |
| 169876006 | SNOMED | [Birth head circumference](https://browser.ihtsdotools.org/?perspective=full&conceptId1=169876006&edition=MAIN&release=&languages=en) |

Identifier-Wert: HashWert aus `<Erster-LOINC-Code>+<Fallnummer>+<PID>` , Zeit Prefix: PID-7
System: `https://fhir.diz.uni-marburg.de/sid/observation-id`

### Geburtsmodus
Information aus ZNG.4 ist redundant zum BAR Strom und wird hier ignoriert.

# Beispiel ADT HL7 v2.5
```
MSH|^~\&|ORBIS|LL|WEBEPA|KH|20251102212117||ADT^A08^ADT_A01|12332112|P|2.5||123788998|NE|NE||8859/1
EVN|A08|20251102212||11036_123456789|ZZZZZZZZ|20251102212
PID|1|9999999|9999999|88888888|Nachname^SäuglingVorname^^^^^L||20251102212|M|||Strasse. 1&Strasse.&1^^Stadt^^30000^DE^L~^^Stadt^^^^BDL||0000000000000^PRN^PH^^^00000^0000000^^^^^000000000000|||U|||||12345678^^^KH^VN~1234567^^^KH^PT||Stadt|N|1|DE||||N
PV1|1|I|KJMST042^BSP-2-2^^KJM^KLINIKUM^1234567|R^^HL7~01^Normalfall^11||KJMST042^BSP-1-1^^KJM^KLINIKUM^1234567||^^^^^^^^^L^^^^^^^^^^^^^^^^^^^^^^^^^^^BSNR||N||||||N|||88888888||K|||||||||||||||01|||1000|9||||20251102212|20251102212||||||A
PV2|||06^Geburt^11||||||20251102212|||Versicherten Nr. der Mutter 0000000000||||||||||N||I||||||||||||Y
DG1|1||Z38.0^Einling, Geburt im Krankenhaus^icd10gm2023||0000000000000|FA En|||||||||1|BBBBBB^^^^^^^^^^^^^^^^^^^^^^GEB||||12340005|U
DG1|2||Z38.0^Einling, Geburt im Krankenhaus^icd10gm2023||0000000000000|FA Be|||||||||2|BBBBBB^^^^^^^^^^^^^^^^^^^^^^KJM||||12340007|U
DG1|3||Z38.0^Einling, Geburt im Krankenhaus^icd10gm2023||0000000000000|Aufn.|||||||||1|BBBBBB^^^^^^^^^^^^^^^^^^^^^^GEB||||12340009|U
DG1|4||Z38.0^Einling, Geburt im Krankenhaus^icd10gm2023||0000000000000|FA Be|||||||||1|BBBBBB^^^^^^^^^^^^^^^^^^^^^^GEB||||12340001|U
IN1|1||000000000^^^^NII~Krankenkasse^^^^XX|Krankenkasse|Strasse 1&Strasse&1^^Stadt^^1000^DE^L||000000000000^PRN^PH^^^00000^0000000^^^^^000000000000||Krankenkasse^1^^^1&gesetzliche Krankenkasse^^NII~Krankenkasse^1^^^^^U|||||||Nachname^Vorname||19340101|Strasse. 1&Strasse.&1^^Stadt^^30000^DE^L|||H|||||||||F||||||||||||F|||||||||AndereStadt
IN2|1||||||||||||||||||||||||||||^PC^100.0||||DE|||N|||ev||||||||||||||||||||||||00000 0000000
ZBE|55555555^ORBIS|20251102212|20251102212|UPDATE
ZNG|1|N|N|Normal|L|48|3390|||Gesundes Neugeborenes
```
