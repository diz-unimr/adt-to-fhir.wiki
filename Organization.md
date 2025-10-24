# Organization Mapping
Organisationen werden auf mehreren Ebenen benötigt und bilden kleine Hierarchien.

* Das Krankenhaus 
  * Assigner am Patient Identifier (Patienten Nummer)
  * ServiceProvider am Einrichtungskontakt
  * Wird von den Organisationen der Fachabteilungen per `partOf` Referenziert
* Krankenkasse
  * Assigner am Patient Identifier (Krankenkassennummer)
* Fachabteilung
    * ServiceProvider am Abteilungskontakt
    * Bei Stationsressourcen vom Typ `location` wird die Fachabteilung per `partOf` referenziert

Genaue Zuordnung und Referenzierung ist Teil der FHIR-Profile.


**BEACHTE:**
* Keine Erzeugung für *automatisch generierte Besuchstage*, da hier die Fachabteilung fehlt.
`PV1.3.1 is empty and (PV1.3.4 or PV1.3.5 is empty)`