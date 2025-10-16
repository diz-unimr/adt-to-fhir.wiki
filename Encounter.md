|FHIR property|Mapping Inhalt|HL7v2 Quelle|
|---|---|---|
|Encounter.type|	Kontakt-Ebene / Kontaktart||
|Encounter.status	|Status des Falls - Inhalt hängt von Kontakteben ab| Relevante Felder Enlassungszeitpunkt `PV1.45.1`; `MSH.9.2` -> Storno/Update/Anlage; |
|Encounter.class	|Kontaktklasse||
|Encounter.period.start|	Fall.Einrichtungskontakt.Beginndatum|`PV1.44.1` Aufnahmezeitpunkt; `ZBE.2.1` Bewegunsbeginn|
|Encounter.period.end|	Fall.Einrichtungskontakt.Enddatum| `PV1.45.1` -> Enlassungszeitpunkt; `ZBE.3.1` Ende der Bewegung
|Encounter.serviceType	|Fachabteilung(-disziplin)||
|Encounter.reasonCode|	Fall.Einrichtungskontakt.Aufnahmegrund|
|Encounter.extension:Aufnahmegrund	|Aufnahmegrund||
|Encounter.hospitalization.dischargeDisposition|	Fall.Einrichtungskontakt.Entlassungsgrund beachte hier auch zugehörige Extension|`PV1.36.1` (1. & 2. Stelle) + `PV1.41.1` (3. Stelle)|
|Encounter.diagnosis.condition	|Referenz auf Diagnose||
|Encounter.diagnosis.use.coding|Diagnose(-sub)typ||
|Encounter.hospitalization.admitSource	|Fall.Einrichtungskontakt.Aufnahmeanlass||
|Encounter.location	|Kontaktort - Mapping Logik|`PV1.3.1`-> Station;`PV1.3.2`-> Raum; `PV1.3.3`-> Bett;  `PV1-3.4` -> Institut/Chefarzt/Fachabteilung/Funktionsstelle; `PV1-3.5`-> Institut/Chefarzt/Betriebsstätte;  `PV1-3.6`-> Kostenstelle;|	
|Encounter.location.physicalType	|Kontaktort Art| jeweils `PV1.3.1`-> Station;`PV1.3.2`-> Raum; `PV1.3.3`-> Bett;|
|Encounter.subject	|Referenz Patient||
|Encounter.identifier|Aufnahmenummer und Indentifikator||
|Encounter.serviceProvider| Verantwortliche Orgnisationseinheit