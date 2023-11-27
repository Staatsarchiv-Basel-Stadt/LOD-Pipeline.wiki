### Schema der URI

```
https://ld.bs.ch/Event/[id]
```
**27.11.2023: Noch nicht umgesetzt**

[Abfragebeispiel](https://ld.staatsarchiv.bs.ch/sparql/#query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+rico%3A+%3Chttps%3A%2F%2Fwww.ica.org%2Fstandards%2FRiC%2Fontology%23%3E%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0A%0ACONSTRUCT+%7B%3Fs+%3Fp+%3Fo%7D%0AWHERE+%7B+GRAPH+%3Chttps%3A%2F%2Fld.bs.ch%2Fgraph%2Fais-metadata%3E+%0A++++%7B%0A++++%3Fs+a++rico%3AActivity+%3B%0A+++++++%3Fp+%3Fo+.%0A++++%7D%0A%7D%0ALIMIT+200&contentTypeConstruct=text%2Fturtle&contentTypeSelect=application%2Fsparql-results%2Bjson&endpoint=https%3A%2F%2Fld.staatsarchiv.bs.ch%2Fquery&requestMethod=POST&tabTitle=Query+2&headers=%7B%7D&outputFormat=rawResponse)

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`rico:Activity` | als Klasse für alle im Datenset dokumentierten archivischen Ablieferungen verwendet | Modul "Ablieferungen" des Archivsystems

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`rico:name ` | string | Ablieferungsnummer bestehend aus Jahr und Laufnummer | DE:JAHR_LAUF_NR
`rico:identifier` | string | Identifier der Ablieferung | DE:ID_NR
`rico:type` | string | Typologisierung der Ablieferungen gemäss interner Regeln | DE:TYP, DE:SUBTYP
`rico:hasActivityType ` | URI | Gemäss lokalen Aktivitätstypen, immer `stabs-act:Ablieferung` | -
`rico:agentOrActivityIsTargetOfProvenanceRelation` | string | Name der aktenbildenden Stelle | DE:AKTENBILDENDE_STELLE
`rico:date` | string | Laufzeit der abgelieferten Akten | DE:ZEITRAUM_PERIODE
