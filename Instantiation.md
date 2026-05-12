# Schema der URI

```
https://ld.bs.ch/ais/Instantiation/{0}-fr01 (für frei zugängliche digitale Instantiationen)
https://ld.bs.ch/ais/Instantiation/{0}-vi01 (für Video)
https://ld.bs.ch/ais/Instantiation/{0}-fi01 (für Film)
https://ld.bs.ch/ais/Instantiation/{0}-an01 (für weitere analoge Instantiationen, nicht in Gebrauch)
```

[Abfragebeispiel](https://ld.bs.ch/sparql/#query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+rico%3A+%3Chttps%3A%2F%2Fwww.ica.org%2Fstandards%2FRiC%2Fontology%23%3E%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0A%0ACONSTRUCT+%7B%3Fs+%3Fp+%3Fo%7D%0AWHERE+%7B+GRAPH+%3Chttps%3A%2F%2Fld.bs.ch%2Fgraph%2Fais-metadata%3E+%0A++++%7B%0A++++%3Fs+a++rico%3AInstantiation+%3B%0A+++++++%3Fp+%3Fo+.%0A++++%7D%0A%7D%0ALIMIT+100&contentTypeConstruct=text%2Fturtle&contentTypeSelect=application%2Fsparql-results%2Bjson&endpoint=https%3A%2F%2Fld.bs.ch%2Fquery&requestMethod=POST&tabTitle=Query+2&headers=%7B%7D&outputFormat=rawResponse) 

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`rico:Instantiation` | Klasse sämtlicher Instantiationen | Sämtliche Records / RecordSets mit frei zugänglichen digitalen Dateien erhalten eine (digitale) Instantiation
`premis:Representation` | Klasse sämtlicher Instantiationen | Parallel mit PREMIS gefasst für Abbildung der Pfade
`iiif:Manifest` | Klasse der IIIF-Instantiationen | -

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`rdfs:seeAlso` | URI | Link auf den Web-Viewer für digitale Objekte | -
`rico:hasCarrierType` | URI | Verweis auf Trägermaterial / -typ gemäss <https://ld.bs.ch/RiC/vocabularies/carrierTypes/> | -
`rico:isAssociatedWithRule` | URI | Verweis auf Nutzungsregeln (bei frei zugänglichen digitalen Inhalten) | -
`rico:isOrWasAnalogueInstantiationOf` | URI | für analoge Instantiationen Bezug zur entsprechenden `rico:RecordResource` | -
`rico:isOrWasDigitalInstantiationOf` | URI | für digitale Instantiationen Bezug zur entsprechenden `rico:RecordResource` | -
`rico:hasCarrierType` | URI | mit ["RDA Carrier Types" (`rdact`)](https://www.rdaregistry.info/termList/RDACarrierType/) zu spezifizieren. Für Online-Ressourcen immer `rdact:1018`  | -
`rico:identifier` | Literal | `{id}-fr01` | DE:ID_NR (adhoc generierter Identifikator)
`rico:isOrWasInstantiationOf` | URI | Bezug zu entsprechenden `rico:RecordResource` (falls Sub-Properties nicht verwendet werden) | -
`rico:physicalCharacteristicsNote` | Literal | Beschreibung von bemerkenswerten Eigenschaften (Träger, Technik) | DE:PHYSISCHE_BESCHAFFENHEIT / ISAD(G): 3.4.3
`relSubType:hsp` | URI | "The object contains the related object when these are the same object category." | -
`schema:url` | URI | Verweis auf das IIIF-Manifest | -
`ebucore:hasFormat` | Literal | - | DE:FORMAT_VIDEO
`ebucoreplus:hasFormat` | Literal | - | DE:FORMAT_VIDEO
`ebucore:hasVideoCodec` | Literal | - | DE:CODIERUNG
`ebucoreplus:hasVideoCodec` | Literal | - | DE:CODIERUNG
`ebucore:hasColourSpace` | Literal | - | DE:FARBE_BILDBEARBEITUNG
`ebucoreplus:hasColourSpace` | Literal | - | DE:FARBE_BILDBEARBEITUNG
`ebucore:aspectRatio` | Literal | - | DE:BILDFORMAT_FILM
`ebucoreplus:aspectRatio` | Literal | - | DE:BILDFORMAT_FILM