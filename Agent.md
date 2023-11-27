### Schema der URI
```
https://ld.bs.ch/Agent/[id]
```

[Abfragebeispiel](https://s.zazuko.com/7yfw5d) (zeigt nicht alle dokumentierten Klassen und Eigenschaften)

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`rico:Agent` | als Superklasse für alle "Agents" (Personen, Körperschaften) verwendet | Einträge aus dem Thesaurus "Personenbegriffe" und aus dem Modul "Partner" für abliefernde Stellen
`skos:Concept` | Einträge aus dem Thesaurus "Personenbegriffe" werden parallel in [SKOS](http://www.w3.org/2004/02/skos/core.html) modelliert | Einträge aus dem Thesaurus "Personenbegriffe"

Die Verwendung der Subklassen von `rico:Agent` (`rico:CorporateBody`, `rico:Family`, `rico:Person`) ist geplant.

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`rico:descriptiveNote` | string | Weiterführende Beschreibung der Person, Körperschaft oder Familie | DE:BESCHREIBUNG / ISAAR(CPF): 5.2
`rico:hasOrHadLocation` | string | Ort der Provenienzstelle | DE:ORT / ISAAR(CPF): 5.2.3
`rico:history` | string | Geschichte der Provenienzstelle | DE:GESCHICHTE / ISAAR(CPF): 5.2.2
`rico:isOrWasPartOf` | string | Zugehörigkeit der Provenienzstelle (Departement, Firma, etc.) | DE:ORGANISATIONSZUGEHOERIGKEIT / ISAAR(CPF): 5.3
`rico:isProvenanceOf ` | URI | Provenienzbeziehung der [Records](Record) | ISAAR(CPF): 6
`rico:name` | string | Name der Person, Körperschaft oder Familie | DE:PR_NAME / ISAAR(CPF): 5.1.2
`skos:inScheme` | URI | Zugehörigkeit zum Thesaurustypen | -
`skos:note` | string | Weiterführende Beschreibung der Person, Körperschaft oder Familie | DE:BESCHREIBUNG / ISAAR(CPF): 5.2
`skos:prefLabel` | string | Name der Person, Körperschaft oder Familie | DE:PR_NAME / ISAAR(CPF): 5.1.2
