### Schema der URI

```
https://ld.bs.ch/Record/[id]/Extent/[type-string]

[type-string] = linear-meters / number-of-units / number-of-files / volume-of-data / extent-approximative
```

[Abfragebeispiel](https://ld.staatsarchiv.bs.ch/sparql/#query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+rico%3A+%3Chttps%3A%2F%2Fwww.ica.org%2Fstandards%2FRiC%2Fontology%23%3E%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0A%0ACONSTRUCT+%7B%3Fs+%3Fp+%3Fo%7D%0AWHERE+%7B+GRAPH+%3Chttps%3A%2F%2Fld.bs.ch%2Fgraph%2Fais-metadata%3E+%0A++++%7B%0A++++%3Fs+a++rico%3ARecordResourceExtent+%3B%0A+++++++%3Fp+%3Fo+.%0A++++%7D%0A%7D%0ALIMIT+200&contentTypeConstruct=text%2Fturtle&contentTypeSelect=application%2Fsparql-results%2Bjson&endpoint=https%3A%2F%2Fld.staatsarchiv.bs.ch%2Fquery&requestMethod=POST&tabTitle=Query+2&headers=%7B%7D&outputFormat=rawResponse) (zeigt nicht alle dokumentierten Klassen und Eigenschaften)

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`rico:RecordResourceExtent`  | für sämtliche Umfangsangaben von `rico:RecordResource`-Instanzen | Sämtliche Verzeichnungseinheiten aus scopeArchiv

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`rico:isExtentOf` | URI | Verweis auf Record, dessen Umfang angegeben wird | DE:ID_NR
`rico:hasExtentType` | URI | Gibt den Typ der Umfangsangabe an, gemäss [spezifischem Vokabular `stabs-ext`](https://ld.bs.ch/vocabularies/vocabularies/extentTypes) | ISAD(G): 
`rico:quantity` | string (`xsd:decimal` oder `xsd:integer`) | Anzahl Laufmeter oder Datenvolumen (MB) | DE:LAUFMETER, DE:DATENVOLUMEN_MB, DE:ANZAHL_DATEIEN / ISAD(G):
`rico:descriptiveNote` | string | Beschreibung der Instanz (Typ) | -
`rico:hasUnitOfMeasurement` | URI | Masseinheit | immer `http://qudt.org/vocab/unit/M`
`rico:rico:textualValue` | string | Geschätzter Umfang in Textform | DE:UMFANG_GESCHAETZT
