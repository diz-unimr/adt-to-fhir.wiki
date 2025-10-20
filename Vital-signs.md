Wir nur für **lebende** (`PV1.36.1` != `07` alternative `PID-30` = `N`) Patienten erzeugt.

Anlage bei Aufnahme (A01), Verlegung (A02) und Entlassung (A03) -> `MSH-9.2`

| FHIR Property                                   | Beschreibung                     | HL7v2 Feld      |
|-------------------------------------------------|----------------------------------|-----------------|
| observation.subject.reference                   | Referenz auf Patient             | `PID.3.1`       |
| observation.encounter.reference                 | Referenz auf Fall *official use* | `PV1-19.1`      |
| observation.effectiveDateTime                   | Zeitpunkt der Beobachtung        | `EVN.2.1`       |
| observation.identifier                          | ID                               | `MSH.10.1`      |
| observation.valueCodeableConcept.coding[0].code | Kennung Lebend                   | fixed Value "L" |