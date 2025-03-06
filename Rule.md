# Schema der URI

```
https://ld.bs.ch/ais/Rule/[id]
```

[Abfragebeispiel](https://ld.bs.ch/sparql/#query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+rico%3A+%3Chttps%3A%2F%2Fwww.ica.org%2Fstandards%2FRiC%2Fontology%23%3E%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0A%0ACONSTRUCT+%7B%3Fs+%3Fp+%3Fo%7D%0AWHERE+%7B+GRAPH+%3Chttps%3A%2F%2Fld.bs.ch%2Fgraph%2Fais-metadata%3E+%0A++++%7B%0A++++%3Fs+a++rico%3ARule+%3B%0A+++++++%3Fp+%3Fo+.%0A++++%7D%0A%7D&contentTypeConstruct=text%2Fturtle&contentTypeSelect=application%2Fsparql-results%2Bjson&endpoint=https%3A%2F%2Fld.bs.ch%2Fquery&requestMethod=POST&tabTitle=Query+2&headers=%7B%7D&outputFormat=rawResponse)

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`rico:Rule` | für sämtliche Regeln verwendet | Kontrollierte Einträge in entsprechenden Datenelementen oder implizite Regelwerke
`skos:Concept` | Parallele Modellierung in [SKOS](http://www.w3.org/2004/02/skos/core.html) | -


# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`rdfs:label` | Literal | Bezeichnung der Regel | Interne kontrollierte Vokabulare
`rdfs:seeAlso` | URI | Verweis mit weiteren Angaben zur Regel | -
`rico:hasOrHadRuleType` | URI | Typ der Regel | -
`rico:identifier` | Literal | Identifier der Regel | intern
`rico:issuedBy` | URI | Verweis auf regelsetzende Einheit (i.d.R. Staatsarchiv) | DE:ORGANISATIONSZUGEHOERIGKEIT / ISAAR(CPF): 5.3
`rico:title` | Literal | Bezeichnung der Regel | Interne kontrollierte Vokabulare
`skos:definition` | Literal | Erklärungen zur Regel | -
`skos:prefLabel` | Literal | Bezeichnung der Regel | Interne kontrollierte Vokabulare
`skos:topConceptOf` | URI | Verweis auf übergeordnetes `skos:Concept` (wo vorhanden) | Interne Vorgaben