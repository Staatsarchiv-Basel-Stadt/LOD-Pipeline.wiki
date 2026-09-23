# Schema der URI

```
https://ld.bs.ch/ais/Record/[id]
```

[Abfragebeispiel](https://ld.bs.ch/sparql/#query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+rico%3A+%3Chttps%3A%2F%2Fwww.ica.org%2Fstandards%2FRiC%2Fontology%23%3E%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0A%0ACONSTRUCT+%7B%3Fs+%3Fp+%3Fo%7D%0AWHERE+%7B+GRAPH+%3Chttps%3A%2F%2Fld.bs.ch%2Fgraph%2Fais-metadata%3E+%0A++++%7B%0A++++%3Fs+a++rico%3ARecordSet+%3B%0A+++++++%3Fp+%3Fo+.%0A++++%7D%0A%7D%0ALIMIT+200&contentTypeConstruct=text%2Fturtle&contentTypeSelect=application%2Fsparql-results%2Bjson&endpoint=https%3A%2F%2Fld.bs.ch%2Fquery&requestMethod=POST&tabTitle=Query+2&headers=%7B%7D&outputFormat=rawResponse) (zeigt nicht alle dokumentierten Klassen und Eigenschaften)

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`rico:RecordResource` | Superklasse aller "Record-Ressourcen", explizite Verwendung | Sämtliche Verzeichnungseinheiten aus scopeArchiv
`rico:RecordSet` | als spezifische Klasse für alle "Record-Ressourcen", die ein Set beschreiben | Verzeichnungseinheiten der Verzeichnungsstufen "Archiv", "Abteilung", "Fonds", "Bestand", "Serie" und "Dossier"
`rico:Record` | als spezifische Klasse für alle "Record-Ressourcen", die ein Dokument beschreiben | Verzeichnungseinheiten der Verzeichnungsstufe "Dokument"
`rico:RecordPart` | keine Verwendung | -
`stabs-rico:RecordHGB` | HGB-Record ist eine spezifische Subklasse von Record Set zur Beschreibung des Historischen Grundbuchs | Verzeichnungseinheiten der Stufe Dossier und des Formulars HGB

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`rdfs:seeAlso` | URL | Eintrag im öffentlichen Archivkatalog (DLS) | -
`rico:conditionsOfAccess` | Literal | Zugangsbestimmungen | DE:ZUGANGSBESTIMMUNGEN
`rico:conditionsOfUse` | Literal | Benutzungsbedingungen | DE:ZUGAENGLICHKEIT_NM
`rico:hasExtent` | URI | Verweis auf verschiedende Instanzen von `rico:RecordResourceExtent`, siehe [RecordResourceExtent](RecordResourceExtent) | DE:ABSPIELDAUER, DE:LAUFMETER, DE:ANZAHL, DE:ANZAHL_DATEIEN, DE:DATENVOLUMEN_MB, DE:UMFANG_GESCHAETZT;
`rico:hasOrHadAnalogueInstantiation` | URI | Verweis auf analoge [Instantiationen](Instantiation), beschränkt auf Film und Video | abgeleitet aus DE:FORMAT_VIDEO und DE:FORMAT_FILM
`rico:hasOrHadDigitalInstantiation` | URI | Verweis auf digitale [Instantiationen](Instantiation) | File-Objects in Publikationspipeline
`rico:hasOrHadMainSubject` | URI | Thematische Beziehung zu `:Place` oder `Agent` | -
`rico:hasRecordSetType` | URI | Verweis auf lokal verwendete Record Set-Typen (`stabs-rst`), entspricht den Verzeichnungsstufen des Staatsarchivs | DE:STUFE / ISAD(G): 3.1.4
`rico:history` | Literal | Geschichte (des Bestands, Archivs, der Provenienzstelle, etc.) | DE:ARCHIVGESCHICHTE, DE:VERWALTUNGSGESCHICHTE_BIOGRAFI / ISAD(G): 3.2.2, 3.2.3
`rico:identifier` | Literal | Signatur | DE:SIGNATUR / ISAD(G): 3.1.1
`rico:isAssociatedWithDate` | URI | Entstehungszeitraum | ISAD(G): 3.1.3
`rico:isAssociatedWithRule` | URI | Verweis auf Regeln (`rico:Rule`), siehe [Rule](Rule) | -
`rico:isDirectlyIncludedIn` | URI | Verweis auf direkt enthaltendens `:Record`, entspricht der übergeordneten Verzeichnungsstufe | DE:PARENT_ID / ISAD(G): 2.3, 3.1.4
`rico:isOrWasSubjectOf` | URI | Record ist Thema von [bibliografischen Ressourcen](BibliographicResource) | -
`rico:note` | Literal | Anmerkungen | DE:ANMERKUNGEN
`rico:title` | Literal | Titel | DE:TITEL / ISAD(G): 3.1.2
`stabs-rico:contains` | Literal | Inhaltsbeschreibung bei allgemein gehaltenem Titel | DE:ENTHAELT / ISAD(G): 3.3.1
`stabs-rico:content` | Literal | Kurze Beschreibung des Inhalts von Bildern, Plänen und AV-Medien  | DE:INHALT / ISAD(G): 3.3.1
`stabs-rico:hasOrHadArchivalType` | URI | Verweis auf Archivalienarten des StABS (`https://ld.bs.ch/RiC/vocabularies/archivalTypes/`) | DE:ARCHIVALIENART
`stabs-rico:houseNameBS` | Literal | Hausname Basel-Stadt | DE:HAUSNAME_BS
`stabs-rico:includes` | Literal | Inhalte, die aufgrund des Titels nicht in dieser VE erwartet werden können | DE:DARIN / ISAD(G): 3.3.1
`stabs-rico:oldHousenumber` | Literal | Alte Hausnummer | DE:ALTE_HAUSNUMMER
`stabs-rico:ort` | Literal | Orte mit direktem Bezug zu einer Verzeichnungseinheit | DE:ORT
`stabs-rico:owner1862` | Literal | Eigentümer 1862 | DE:EIGENTÜMER_1862
`stabs-rico:person` | Literal | Personen mit direktem Bezug zu einer Verzeichnungseinheit | DE:PERSON

~~`rico:hasInstantiation`~~ | ~~URI~~ | ~~Bezug zur Instanz von `rico:Instantiation`, falls vorhanden~~ | -
~~`rico:hasProvenance`~~ | ~~Literal~~ | ~~Bezeichnung der Provenienzstelle~~ | ~~DE:AKTENBILDNER_PROVENIENZ_TEXT / ISAD(G): 3.2.1~~
~~`rico:resultsOrResultedFrom`~~ | ~~URI~~ | ~~Beziehung zur Ablieferung (`:Event`)~~ | -
