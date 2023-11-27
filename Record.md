### Schema der URI

```
https://ld.bs.ch/Record/[id]
```

[Abfragebeispiel](https://ld.staatsarchiv.bs.ch/sparql/#query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+rico%3A+%3Chttps%3A%2F%2Fwww.ica.org%2Fstandards%2FRiC%2Fontology%23%3E%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0A%0ACONSTRUCT+%7B%3Fs+%3Fp+%3Fo%7D%0AWHERE+%7B+GRAPH+%3Chttps%3A%2F%2Fld.bs.ch%2Fgraph%2Fais-metadata%3E+%0A++++%7B%0A++++%3Fs+a++rico%3ARecordSet+%3B%0A+++++++%3Fp+%3Fo+.%0A++++%7D%0A%7D%0ALIMIT+200&contentTypeConstruct=text%2Fturtle&contentTypeSelect=application%2Fsparql-results%2Bjson&endpoint=https%3A%2F%2Fld.staatsarchiv.bs.ch%2Fquery&requestMethod=POST&tabTitle=Query+2&headers=%7B%7D&outputFormat=rawResponse) (zeigt nicht alle dokumentierten Klassen und Eigenschaften)

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`rico:RecordResource` | als Superklasse für alle "Record-Ressourcen" verwendet | Sämtliche Verzeichnungseinheiten aus scopeArchiv
`rico:RecordSet` | als spezifische Klasse für alle "Record-Ressourcen", die ein Set beschreiben | Verzeichnungseinheiten der Verzeichnungsstufen "Archiv", "Abteilung", "Fonds", "Bestand", "Serie" und "Dossier"
`rico:Record` | als spezifische Klasse für alle "Record-Ressourcen", die ein Dokument beschreiben | Verzeichnungseinheiten der Verzeichnungsstufe "Dokument"
`stabs-rico:RecordHBG` | HBG-Record ist eine spezifische Subklasse von Record Set zur Beschreibung des Historischen Grundbuchs | Verzeichnungseinheiten der Stufe Dossier und des Formulars HBG

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`dcterms:isReferencedBy` | URL | Eintrag im öffentlichen Archivkatalog | -
`rico:conditionsOfAccess` | string | Zugangsbestimmungen | DE:ZUGANGSBESTIMMUNGEN
`rico:conditionsOfUse` | string | Benutzungsbedingungen | DE:ZUGAENGLICHKEIT_NM
`rico:hasInstantiation` | URI | Bezug zur Instanz von `rico:Instantiation`, falls vorhanden | -
`rico:hasOrHadMainSubject` | URI | Thematische Beziehung zu `:Place` oder `Agent` | -
`rico:hasProvenance` | string | Bezeichnung der Provenienzstelle | DE:AKTENBILDNER_PROVENIENZ_TEXT / ISAD(G): 3.2.1
`rico:hasRecordSetType` | URI | Verweis auf lokal verwendete Record Set-Typen (`stabs-rst`), entspricht den Verzeichnungsstufen des Staatsarchivs | DE:STUFE / ISAD(G): 3.1.4
`rico:history` | string | Geschichte (des Bestands, Archivs, der Provenienzstelle, etc.) | DE:ARCHIVGESCHICHTE, DE:VERWALTUNGSGESCHICHTE_BIOGRAFI / ISAD(G): 3.2.2, 3.2.3
`rico:identifier` | string | Signatur | DE:SIGNATUR / ISAD(G): 3.1.1
`rico:isAssociatedWithDate` | URI | Entstehungszeitraum | ISAD(G): 3.1.3
`rico:isOrWasIncludedIn` | URI | Verweis auf umfassenden bzw. diesen enthaltenden `:Record`, entspricht der übergeordneten Verzeichnungsstufe | DE:PARENT_ID / ISAD(G): 2.3, 3.1.4
`rico:resultsOrResultedFrom` | URI | Beziehung zur Ablieferung (`:Event`) | -
`rico:scopeAndContent` | string | Hauptinhalt und hervorzuhebender Inhalt | DE:DARIN, DE:ENTHAELT / ISAD(G): 3.3.1
`rico:title` | string | Titel | DE:TITEL / ISAD(G): 3.1.2
`rico:type` | string | Inhaltsart (Archivalienart) | DE:ARCHIVALIENART / ISAD(G): 3.1.5, 3.3.5 (?)
`stabs-rico:houseNameBS` | string | Hausname Basel-Stadt | DE:HAUSNAME_BS
`stabs-rico:oldHousenumber` | string | Alte Hausnummer | DE:ALTE_HAUSNUMMER
`stabs-rico:owner1862` | string | Eigentümer 1862 | DE:
