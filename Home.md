# Grundlagen

Frei verfügbare Inhalte des Archivsystems scopeArchiv des Staatsarchivs Basel-Stadt werden in ein RDF-basiertes Datenmodell konvertiert. Die darin publizierten Ressourcen sind unter <https://ld.bs.ch/> referenziert und bilden einen Named Graph (`https://ld.bs.ch/graph/ais-metadata`). Das Datenmodell basiert primär auf der archivspezifischen Ontologie [Records in Context v1.1](https://www.ica.org/standards/RiC/ontology) des International Council on Archives. Hier werden dokumentiert:

* Die wichtigsten Klassen
* Die jeweiligen Eigenschaften (properties)
* Die Datenelemente des Quellsystems scopeArchiv
* Wo möglich, einen Verweis auf die Herkunft im Standard ISAD(G) und ISAAR(CPF)

# Verwendete Ontologien und Vokabulare

Präfix | Namespace IRI | Definition
--- | --- | ---
\- | <https://ld.bs.ch/ais/> | Namensraum für referenzierte Entitäten aus dem Archivinformationssystem des Staatsarchivs (Data URI)
`admin` | <http://schema.ld.admin.ch/> | Namensraum des Swiss Confederation Linked Data Schema
`contentLocationType` | <http://id.loc.gov/vocabulary/preservation/contentLocationType> | Informationen über Ort und Art der Speicherung oder Aufbewahrung von digitalen und analogen Objekten
`dcterms` | <http://purl.org/dc/terms/> | Namensraum für Dublin Core Terms
`owl` | <http://www.w3.org/2002/07/owl#> | Namensraum für OWL
`rdfs` | <http://www.w3.org/2000/01/rdf-schema#> | Namensraum für RDF Schema
`relSubType` | <http://id.loc.gov/vocabulary/preservation/relationshipSubType/> | Definition von Beziehungen zwischen digitalen Objekten
`ric-dft`	| <https://www.ica.org/standards/RiC/vocabularies/documentaryFormTypes#> |	ICA RiC Documentary Form Types vocabulary namespace
`ric-rst` | <https://www.ica.org/standards/RiC/vocabularies/recordSetTypes#> | ICA Record Set Types vocabulary namespace
`rico` | <https://www.ica.org/standards/RiC/ontology#> | Namensraum der Ontologie Records in Context
`schema` | <http://schema.org/> | Namensraum für schema.org
`skos` | <http://www.w3.org/2004/02/skos/core#> | Namensraum für SKOS
`stabs-act` | <https://ld.bs.ch/vocabularies/activityTypes/> | Namensraum für lokal verwendete Aktivitätstypen (aktuell nur `stabs-act:Ablieferung`)
`stabs-ext` | <https://ld.bs.ch/vocabularies/extentTypes/> | Namensraum für lokal verwendete Umfangsangaben
`stabs-idt` | https://ld.bs.ch/vocabularies/identifierTypes/> | Namensraum für lokal verwendete Typen von Identifikatoren (v.a. Signaturtypen)
`stabs-rico` | <https://ld.bs.ch/ontologies/StABS-RiC/> | Namensraum für lokale Erweiterung von Records in Context
`stabs-rst` | <https://ld.bs.ch/vocabularies/recordSetTypes/> | Namensraum für lokal verwendete Record Set Types
`stabs-tht` | <https://ld.bs.ch/vocabularies/thesaurusTypes/> | Namensraum für lokal verwendete Thesauri-Typen
`xsd` | <http://www.w3.org/2001/XMLSchema#> | XML Schema namespace
`ebucore` | <http://www.ebu.ch/metadata/ontologies/ebucore/ebucore#> | Metadaten zur Beschreibung von audiovisuellen Medien
`ebucoreplus` | <http://www.ebu.ch/metadata/ontologies/ebucoreplus#> | Metadaten zur Beschreibung von audiovisuellen Medien

# Verwendete Konzepte

Konzept | Klassen | Bemerkungen
--- | --- | ---
[:Agent](Agent) | `rico:Agent` und `skos:Concept` | -
[:Date](Date) | `rico:Date` | -
[:Event](Event) | `rico:Activity` | nicht implementiert (07/2024)
[:Identifier](Identifier) | `rico:Identifier` | -
[:Instantiation](Instantiation) | `rico:Instantiation` | im Aufbau (12/2024)
[:Object](Files-and-Objects) | `premis:File`, `premis:StorageLocation`
[:Place](Place) | `rico:Place` und `skos:Concept` | -
[:Record](Record) | `rico:RecordResource` mit den Subklassen `rico:RecordSet` und `rico:Record` | -
[:rico:RecordResourceExtent](RecordResourceExtent) | `rico:RecordResourceExtent` mit lokal verwendeten `stabs-ext` | -
[:Rule](Rule) | `rico:Rule` | nicht implementiert (07/2024)
