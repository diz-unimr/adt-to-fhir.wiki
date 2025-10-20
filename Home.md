Details zum Mapping wie Codes, ValueSets, Systems, Kardinalitäten finden sich im aktuellen **Profil Fall**
unter [Übersicht über Versionen der Kerndatensatz‐Module
](https://github.com/medizininformatik-initiative/kerndatensatz-meta/wiki/%C3%9Cbersicht-%C3%BCber-Versionen-der-Kerndatensatz%E2%80%90Module)

Diese Beschreibung soll im Wesentlichen alle in unserer Schnittstelle relevanten HL7 Segmente und Felder benennen, die
notwendig sind um Informationen mappen zu können. Weiterhin soll hier ebenfalls auf lokale Besonderheiten oder mögliche
Fehlerquellen hingewiesen werden.


Wir mappen derzeit folgende Hierarchie

# Fall
Detailierte Beschreibung befindet sich unter [Encounter](https://github.com/diz-unimr/adt-to-fhir/wiki/Encounter)
## Einrichtungskontakt
Anlage bei Aufnahme des Patienten 
1. Referenz auf Organisation Krankenhaus
2. Referenz auf Patient
3. Referenz auf Fall Mutter (nur bei Geburt)
4. Referenz auf Hauptdiagnosen des Patienten

### Abteilungskontakte
Anlage bei Aufnahme und Verlegung des Patienten
1. Referenz auf Einrichtungskontakt
2. Referenz auf Patient
3. Referenz auf Organisation Fachabteilung

### Versorgungsstellenkontakte
Anlage bei jeder Bewegung des Patienten
1. Referenz auf Abteilungskontakte
2. Referenz auf Patient
3. Referenz auf Location

# Observation (Beobachtung)
## [Vitalstatus](./Vital-signs.md)
Bei Aufnahme, Verlegung und Entlassung
1. Referenz auf Patient
2. Referenz auf Fall

## Geburt
Anlage bei Geburt
1. Kopfumfang bei Geburt
2. Geburtslänge
3. Geburtsgewicht

