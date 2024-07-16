### Schema der URI

```
https://ld.bs.ch/ais/Record/[id]/Old-Reference/[Signatur]
https://ld.bs.ch/ais/Record/[id]/Former-Reference/[Signatur]
https://ld.bs.ch/ais/Record/[id]/Former-StABS-Reference/[Signatur]
```

[Abfragebeispiel](https://ld.bs.ch/sparql/#query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+rico%3A+%3Chttps%3A%2F%2Fwww.ica.org%2Fstandards%2FRiC%2Fontology%23%3E%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0A%0ACONSTRUCT+%7B%3Fs+%3Fp+%3Fo%7D%0AWHERE+%7B+GRAPH+%3Chttps%3A%2F%2Fld.bs.ch%2Fgraph%2Fais-metadata%3E+%0A++++%7B%0A++++%3Fs+a++rico%3AIdentifier+%3B%0A+++++++%3Fp+%3Fo+.%0A++++%7D%0A%7D%0ALIMIT+200&contentTypeConstruct=text%2Fturtle&contentTypeSelect=application%2Fsparql-results%2Bjson&endpoint=https%3A%2F%2Fld.bs.ch%2Fquery&requestMethod=POST&tabTitle=Query+2&headers=%7B%7D&outputFormat=rawResponse)

[IdentifierTypes: Im Staatsarchiv verwendete spezielle Signaturtypen](https://ld.bs.ch/RiC/vocabularies/identifierTypes)

**WICHTIG**: Die aktuell gültige Signatur wird als Literal im [:Record](Record) unter `rico:identifier` ausgegeben.

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`rico:Identifier` | Klasse spezifische Signaturtypen | DE:ALTE_SIGNATUREN, DE:FRUEHERE_SIGNATUR, DE:FRUEHERE_STABS_SIGNATUR

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`rico:hasIdentifierType` | URI | Verweis auf lokal verwendete spezielle Signaturtypen (`stabs-idt`), enstprechen den verwendeten Datenelementen | -
`rico:isOrWasIdentifierOf ` | URI | Verweis zum zugehörigen Record | DE:ID_NR
`rico:textualValue` | Literal | Signatur | DE:ALTE_SIGNATUREN, DE:FRUEHERE_SIGNATUR, DE:FRUEHERE_STABS_SIGNATUR
