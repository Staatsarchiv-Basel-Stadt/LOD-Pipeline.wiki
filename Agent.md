# Schema der URI
```
https://ld.bs.ch/ais/Agent/[id]
```

[Abfragebeispiel](https://ld.bs.ch/sparql/#query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+rico%3A+%3Chttps%3A%2F%2Fwww.ica.org%2Fstandards%2FRiC%2Fontology%23%3E%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0A%0ACONSTRUCT+%7B%3Fs+%3Fp+%3Fo%7D%0AWHERE+%7B+GRAPH+%3Chttps%3A%2F%2Fld.bs.ch%2Fgraph%2Fais-metadata%3E+%0A++++%7B%0A++++%3Fs+a++rico%3AAgent+%3B%0A+++++++%3Fp+%3Fo+.%0A++++%7D%0A%7D%0ALIMIT+200&contentTypeConstruct=text%2Fturtle&contentTypeSelect=application%2Fsparql-results%2Bjson&endpoint=https%3A%2F%2Fld.bs.ch%2Fquery&requestMethod=POST&tabTitle=Query+2&headers=%7B%7D&outputFormat=rawResponse) (zeigt nicht alle dokumentierten Klassen und Eigenschaften)

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`rico:Agent` | als Superklasse für alle "Agents" (Personen, Körperschaften) verwendet | Einträge aus dem Thesaurus "Personenbegriffe" und aus dem Modul "Partner" für abliefernde Stellen
`skos:Concept` | Einträge aus dem Thesaurus "Personenbegriffe" werden parallel in [SKOS](http://www.w3.org/2004/02/skos/core.html) modelliert | Einträge aus dem Thesaurus "Personenbegriffe"

Die Verwendung der Subklassen von `rico:Agent` (`rico:CorporateBody`, `rico:Family`, `rico:Person`) ist geplant.

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`rico:generalDescription` | Literal | Weiterführende Beschreibung der Person, Körperschaft oder Familie | DE:BESCHREIBUNG / ISAAR(CPF): 5.2
`rico:hasOrHadLocation` | Literal | Ort der Provenienzstelle | DE:ORT / ISAAR(CPF): 5.2.3
`rico:history` | Literal | Geschichte der Provenienzstelle | DE:GESCHICHTE / ISAAR(CPF): 5.2.2
`rico:isAgentAssociatedWithAgent` | URI | Verweis auf siehe auch-Eintrag | DE:ID_NR
`rico:isOrganicOrFunctionalProvenanceOf` | URI | Verweis auf verbundene RecordResource (Auftraggeber) | DE:ID_NR
`rico:isOrWasMainSubjectOf` | URI | Verweis auf beschriebenen `rico:Record` (inverse Beziehung zu `rico:hasOrHadMainSubject`) | DE:ID_NR
`rico:isOrWasPartOf` | Literal | Zugehörigkeit der Provenienzstelle (Departement, Firma, etc.) | DE:ORGANISATIONSZUGEHOERIGKEIT / ISAAR(CPF): 5.3
`rico:isProvenanceOf ` | URI | Provenienzbeziehung der [Records](Record) | ISAAR(CPF): 6
`rico:name` | Literal | Name der Person, Körperschaft oder Familie | DE:PR_NAME / ISAAR(CPF): 5.1.2
`skos:altLabel` | Literal | Name des Eintrags unter Rolle "benutzt für" | DE:PR_NAME
`skos:inScheme` | URI | Zugehörigkeit zum Thesaurustypen | -
`skos:note` | Literal | Weiterführende Beschreibung der Person, Körperschaft oder Familie | DE:BESCHREIBUNG / ISAAR(CPF): 5.2
`skos:prefLabel` | Literal | Name der Person, Körperschaft oder Familie | DE:PR_NAME / ISAAR(CPF): 5.1.2
`skos:related` | URI | Verweis auf siehe auch-Eintrag | DE:ID_NR

