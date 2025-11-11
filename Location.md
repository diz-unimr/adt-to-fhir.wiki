# Location Mapping

Der Standort eines Patienten wird wie folgt angegeben

| HL7       | Bedeutung                                                                                                                                                                     |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `PV1-3.1` | Station                                                                                                                                                                       |
| `PV1-3.2` | Raum                                                                                                                                                                          |
| `PV1-3.3` | Bett                                                                                                                                                                          |
| `PV1-3.4` | fehlt bei Ambulanz mit Bett; Institut bzw. Chefarzt (Besuchstage mit Ambulanz)/Fachabteilung (für vor-/nach- stationäre)/Funktionsstelle (Für Besuchstage an Funktionsstelle) |
| `PV1-3.5` | Institut/Chefarzt/Betriebsstätte                                                                                                                                              |
| `PV1-3.6` | Kostenstelle                                                                                                                                                                  |

Bsp: `ST1^R1^B2^INN^138289^939393`

Der Ort wird in 3 Instanzen abgebildet (Station, Zimmer, Bett)

## Kostenstelle

Falls ein lokales Mapping vorliegt, kann über die Kostenstelle eine weitergehende Zuordnung beispielsweise Typ ICU
realisiert werden.

