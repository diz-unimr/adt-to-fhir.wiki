# Patient Mapping

## Patienten Zusammenführung

Durch eine ADT-A40 werden 2 Patienten Instanzen zusammengeführt.

Beispiel Hl7

```
MSH|^~\&|ORBIS|KH|SystemX|KH|20230912105234||ADT^A40^ADT_A39|12345678|P|2.5||123456789|NE|NE||8859/1
EVN|A40|202309121052||00000_123456789|XXXXX|202309121052
PID|1|1234567|1234567||Musterfrau^Maxi^^^^^L||19720115|F|||Musterweg 10&Musterweg&10^^Musterstadt^^12345^DE^L||^ ^ ^^^^^^^^^|||U||||||||||DE||||N
MRG|09876543|||09876543|||Musterfrau^Maxi^^^^^L
```

Da die Merge-Nachricht nur minimale Patientendaten mit sich trägt, um Datenverlust zu vermeiden, sind wir gezwungen
bestehende Ressourcen zu patchen.

Wir realisieren die Patienten Zusammenführung als Fhir Patch per `Patient.link.other.reference` mit dem Typ
`replaced-by`.

Auswerten einer ADT-A40

* PID-2 = ab dem Zeitpunkt der A40 Nachricht gültige PID
* MRG-1 = alte PID - Ressource bekommt Referenz zur neuen Ressource


