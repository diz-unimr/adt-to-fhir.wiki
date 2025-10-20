|FHIR property|Mapping Inhalt|HL7v2 Quelle|
|---|---|---|
|Encounter.type|	Kontakt-Ebene / Kontaktart|`PV1-2.1` Patient class und `MSH.9.2` Nachrichtentyp|
|Encounter.status	|Status des Falls - Inhalt hängt von Kontakteben ab| Relevante Felder Enlassungszeitpunkt `PV1-45.1`; `MSH-9.2` -> Storno/Update/Anlage; |
|Encounter.class	|Kontaktklasse|`PV1-2.1` Patient class|
|Encounter.period.start|	Fall.Einrichtungskontakt.Beginndatum|`PV1-44.1` Aufnahmezeitpunkt; `ZBE-2.1` Bewegunsbeginn|
|Encounter.period.end|	Fall.Einrichtungskontakt.Enddatum| `PV1-45.1` -> Enlassungszeitpunkt; `ZBE-3.1` Ende der Bewegung
|Encounter.serviceType	|Fachabteilung(-disziplin)||
|Encounter.reasonCode|	Fall.Einrichtungskontakt.Aufnahmegrund|`PV2-3.1` Bst.: `01^KH-Behandlung,(Schlüssel 1 GSG) vollstat.^301`|
|Encounter.extension:Aufnahmegrund	|Aufnahmegrund||
|Encounter.hospitalization.dischargeDisposition|	Fall.Einrichtungskontakt.Entlassungsgrund beachte hier auch zugehörige Extension|`PV1-36.1` (1. & 2. Stelle) + `PV1-41.1` (3. Stelle)|
|Encounter.diagnosis.condition	|Referenz auf Diagnose||
|Encounter.diagnosis.use.coding|Diagnose(-sub)typ||
|Encounter.hospitalization.admitSource	|Fall.Einrichtungskontakt.Aufnahmeanlass|`PV1-4` Aufnahmeart Bsp: `R^^HL7~01^Normalfall^301`|
|Encounter.location	|Kontaktort - Mapping Logik|`PV1-3.1`-> Station;`PV1-3.2`-> Raum; `PV1-3.3`-> Bett;  `PV1-3.4` -> Institut/Chefarzt/Fachabteilung/Funktionsstelle; `PV1-3.5`-> Institut/Chefarzt/Betriebsstätte;  `PV1-3.6`-> Kostenstelle; Bsp: *ST1^R1^B2^INN^138289^932411*|	
|Encounter.location.physicalType	|Kontaktort Art| jeweils `PV1-3.1`-> Station;`PV1-3.2`-> Raum; `PV1-3.3`-> Bett;|
|Encounter.subject	|Referenz Patient|PID-2.1|
|Encounter.identifier|Aufnahmenummer und Indentifikator|PV1-19.1|
|Encounter.serviceProvider| Verantwortliche Orgnisationseinheit|`PV1-3.1`-> Station;`PV1-3.6`-> Kostenstelle; Krankenhaus IK Nummer