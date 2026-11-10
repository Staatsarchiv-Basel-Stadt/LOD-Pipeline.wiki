# Staatsarchiv Basel-Stadt Linked Data Model

This wiki contains the **comprehensive documentation** for the Staatsarchiv Basel-Stadt Linked Data Model, which transforms archival metadata from the scopeArchiv system into RDF using the **Records in Context (RiC-O v1.1)** ontology.

## Quick Navigation

| Documentation | Description |
|---------------|-------------|
| [Data Model Overview](Data-Model-Overview) | High-level overview of the data model, ontologies, and structure |
| [Class Documentation](Class-Documentation) | Detailed descriptions of all classes used in the model |
| [Property Documentation](Property-Documentation) | Complete reference of all properties and their usage |
| [Vocabularies](Vocabularies) | Controlled vocabularies (Record Set Types, Archival Types, etc.) |
| [URI Patterns](URI-Patterns) | How entities are identified with persistent URIs |
| [Mapping Documentation](Mapping-Documentation) | How JSON source data is transformed to RDF |

## Data Model Foundation

The model is based on **Records in Context (RiC-O)**, an international standard by the International Council on Archives (ICA).

### Core Ontologies Used

| Prefix | Namespace | Description |
|--------|-----------|-------------|
| `rico` | `https://www.ica.org/standards/RiC/ontology#` | Records in Context - primary ontology |
| `rdf`, `rdfs`, `xsd` | W3C standards | RDF, RDF Schema, XML Schema |
| `skos` | `http://www.w3.org/2004/02/skos/core#` | Simple Knowledge Organization System |
| `dcterms` | `http://purl.org/dc/terms/` | Dublin Core Terms |
| `premis` | `http://www.loc.gov/premis/rdf/v3/` | PREMIS preservation metadata |
| `ebucore` | `http://www.ebu.ch/metadata/ontologies/ebucore/ebucore#` | EBU Core audiovisual metadata |
| `schema` | `http://schema.org/` | Schema.org |
| `iiif` | `http://iiif.io/api/presentation/3#` | IIIF Presentation API |

### StABS-Specific Extensions

| Prefix | Namespace | Description |
|--------|-----------|-------------|
| `stabs-rico` | `https://ld.bs.ch/ontologies/StABS-RiC/` | StABS extensions to RiC-O |
| `stabs-rst` | `https://ld.bs.ch/RiC/vocabularies/recordSetTypes/` | Record Set Types |
| `stabs-art` | `https://ld.bs.ch/RiC/vocabularies/archivalTypes/` | Archival Types |
| `stabs-ext` | `https://ld.bs.ch/RiC/vocabularies/extentTypes/` | Extent Types |
| `stabs-crt` | `https://ld.bs.ch/RiC/vocabularies/carrierTypes/` | Carrier Types |
| `stabs-fit` | `https://ld.bs.ch/RiC/vocabularies/filmTypes/` | Film Types |
| `stabs-idt` | `https://ld.bs.ch/RiC/vocabularies/identifierTypes/` | Identifier Types |
| `stabs-acr` | `https://ld.bs.ch/RiC/vocabularies/acRules/` | Access Rules |
| `stabs-crs` | `https://ld.bs.ch/RiC/vocabularies/crStatus/` | Copyright Status |
| `stabs-rpt` | `https://ld.bs.ch/RiC/vocabularies/representationTypes/` | Representation Types |
| `stabs-tht` | `https://ld.bs.ch/RiC/vocabularies/thesaurusTypes/` | Thesaurus Types |

## RDF Data Access

The published RDF data is available at:
- **Named Graph**: `https://ld.bs.ch/graph/ais-metadata`
- **Base URI**: `https://ld.bs.ch/ais/`
- **SPARQL Endpoint**: `https://ld.bs.ch/sparql`

## Legacy Documentation

Previous documentation pages (in German) are archived but remain accessible:
- [Agent (legacy)](Agent)
- [BibliographicResource (legacy)](BibliographicResource)
- [Date (legacy)](Date)
- [Event (legacy)](Event)
- [Identifier (legacy)](Identifier)
- [Instantiation (legacy)](Instantiation)
- [Files and Objects (legacy)](Files-and-Objects)
- [Place (legacy)](Place)
- [Record (legacy)](Record)
- [RecordResourceExtent (legacy)](RecordResourceExtent)
- [Rule (legacy)](Rule)
- [Beispielabfragen in SPARQL](Beispielabfragen-in-SPARQL)

---

*Documentation last updated: Based on current mapping files*
*Maintained by: Staatsarchiv Basel-Stadt*
