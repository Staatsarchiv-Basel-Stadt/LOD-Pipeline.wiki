Frei verfügbare Inhalte des Archivsystems scopeArchiv des Staatsarchivs Basel-Stadt werden in ein RDF-basiertes Datenmodell konvertiert. Die darin publizierten Ressourcen sind unter der Basis-URL <https://ld.bs.ch/> referenziert. Das Datenmodell basiert auf der archivspezifischen Ontologie [Records in Context](https://www.ica.org/standards/RiC/ontology) des International Council on Archives. Hier werden dokumentiert:
* Die wichtigsten Klassen
* Die jeweiligen Eigenschaften (properties)
* Die Datenelemente des Quellsystems scopeArchiv
* Wo möglich, einen Verweis auf die Herkunft im Standard ISAD(G) und ISAAR(CPF)

# Verwendete Vokabulare

Präfix | Namespace IRI | Definition
--- | --- | ---
\- | <https://ld.bs.ch/ais/> | Namensraum für referenzierte Entitäten des Staatsarchivs (Data URI)
`admin` | <http://schema.ld.admin.ch/> | Namensraum des Swiss Confederation Linked Data Schema
`dcterms` | <http://purl.org/dc/terms/> | Namensraum für Dublin Core Terms
`owl` | <http://www.w3.org/2002/07/owl#> | Namensraum für OWL
`ric-dft`	| <https://www.ica.org/standards/RiC/vocabularies/documentaryFormTypes#> |	ICA RiC Documentary Form Types vocabulary namespace
`ric-rst` | <https://www.ica.org/standards/RiC/vocabularies/recordSetTypes#> | ICA Record Set Types vocabulary namespace
`rico` | <https://www.ica.org/standards/RiC/ontology#> | Namensraum der Records in Context-Ontologie
`schema` | <http://schema.org/> | Namensraum für schema.org
`skos` | <http://www.w3.org/2004/02/skos/core#> | Namensraum für SKOS
`stabs-act` | <https://ld.bs.ch/vocabularies/activityTypes> | Namensraum für lokal verwendete Aktivitätstypen (aktuell nur `stabs-act:Ablieferung`)
`stabs-ext` | <https://ld.bs.ch/vocabularies/extentTypes> | Namensraum für lokal verwendete Umfangsangaben
`stabs-idt` | https://ld.bs.ch/vocabularies/identifierTypes> | Namensraum für lokal verwendete Typen von Identifikatoren (v.a. Signaturtypen)
`stabs-rico` | <https://ld.bs.ch/ontologies/StABS-RiC/> | Namensraum für lokale Erweiterung von Records in Context
`stabs-rst` | <https://ld.bs.ch/vocabularies/recordSetTypes> | Namensraum für lokal verwendete Record Set Types
`stabs-tht` | <https://ld.bs.ch/vocabularies/thesaurusTypes> | Namensraum für lokal verwendete Thesauri-Typen
`xsd` | <http://www.w3.org/2001/XMLSchema#> | XML Schema namespace

# Verwendete Konzepte

* [:Agent](Agent): Klassen `rico:Agent` und `skos:Concept`
* [:Date](Date): Klassen `rico:Date` und Subklassen
* [:Event](Event): Klasse `rico:Activity`
* [:Identifier](Identifier): Klasse `rico:Identifier`
* [:Instantiation](Instantiation): Klasse `rico:Instantiation`
* [:Place](Place): Klassen `rico:Place` und `skos:Concept`
* [:Record](Record): Klasse `rico:RecordResource` mit den Subklassen `rico:RecordSet` und `rico:Record`
* [:rico:RecordResourceExtent](RecordResourceExtent): Klasse `rico:RecordResourceExtent` mit lokal verwendeten `stabs-ext`
* [:Rule](Rule): Klasse `rico:Rule`