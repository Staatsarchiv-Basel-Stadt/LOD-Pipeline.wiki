# Schema der URI

```sql
https://ld.bs.ch/ais/Instantiation/{id}-d01 -- für digitale Instanzen
https://ld.bs.ch/ais/Instantiation/{id}-a01 -- für analoge Instanzen
```

**Oktober 2024: Dokumentation in Überarbeitung parallel zur Implementierung (noch nicht abgeschlossen)**

[Abfragebeispiel](https://ld.bs.ch/sparql/#query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+rico%3A+%3Chttps%3A%2F%2Fwww.ica.org%2Fstandards%2FRiC%2Fontology%23%3E%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0A%0ACONSTRUCT+%7B%3Fs+%3Fp+%3Fo%7D%0AWHERE+%7B+GRAPH+%3Chttps%3A%2F%2Fld.bs.ch%2Fgraph%2Fais-metadata%3E+%0A++++%7B%0A++++%3Fs+a++rico%3AInstantiation+%3B%0A+++++++%3Fp+%3Fo+.%0A++++%7D%0A%7D%0ALIMIT+100&contentTypeConstruct=text%2Fturtle&contentTypeSelect=application%2Fsparql-results%2Bjson&endpoint=https%3A%2F%2Fld.bs.ch%2Fquery&requestMethod=POST&tabTitle=Query+2&headers=%7B%7D&outputFormat=rawResponse) 

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`rico:Instantiation` | Klasse sämtlicher Instantiationen | diverse Kriterien, noch zu definieren
`premis:Representation` | - | - | -
`premis:File` | - | - | -
`premis:StorageLocation` | - | - | -

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`rico:hasCarrierType` | URI | mit ["RDA Carrier Types" (`rdact`)](https://www.rdaregistry.info/termList/RDACarrierType/) zu spezifizieren. Für Online-Ressourcen verwende `rdact:1018`  | -
`rico:hasRepresentationType` | URI | noch undefiniert, kann mit ["RDA Media Types"](https://www.rdaregistry.info/termList/RDAMediaType/) spezifiziert werden | -
`rico:identifier` | Literal | Signatur | DE:SIGNATUR / ISAD(G): 3.1.1 (oder eigens kreierter Identifier)
`rico:isOrWasInstantiationOf` | URI | Bezug zu entsprechenden `rico:RecordResource` (falls Sub-Properties nicht verwendet werden) | -
`isOrWasDigitalInstantiationOf` | URI | für digitale Instantiationen Bezug zur entsprechenden `rico:RecordResource` | -
`isOrWasAnalogueInstantiationOf` | URI | für analoge Instantiationen Bezug zur entsprechenden `rico:RecordResource` | -
`rico:physicalCharacteristicsNote` | Literal | Beschreibung von bemerkenswerten Eigenschaften (Träger, Technik) | DE:PHYSISCHE_BESCHAFFENHEIT / ISAD(G): 3.4.3
`rico:title` | Literal | Titel | DE:TITEL / ISAD(G): 3.1.2
