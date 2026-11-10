# Class Documentation - Staatsarchiv Basel-Stadt Linked Data Model

This document provides detailed documentation for all classes used in the Staatsarchiv Basel-Stadt linked data model.

## Table of Contents

1. [RiC-O Core Classes](#rico-core-classes)
2. [StABS-Specific Classes](#stabs-specific-classes)
3. [External Ontology Classes](#external-ontology-classes)
4. [Class Hierarchy](#class-hierarchy)

---

## RiC-O Core Classes

### rico:RecordResource

**Description**: The primary class for archival records. Represents any archival entity that is being described.

**URI**: `https://www.ica.org/standards/RiC/ontology#RecordResource`

**Subclasses in StABS Model**:
- `rico:Record`
- `rico:RecordSet`
- `stabs-rico:RecordHGB`

**Key Properties**:
- `rico:identifier` - Unique identifier (e.g., signature)
- `rico:title` - Title of the record
- `rico:note` - General notes
- `rico:conditionsOfAccess` - Access conditions
- `rico:conditionsOfUse` - Use conditions
- `stabs-rico:contains` - Content description (Enthaelt)
- `stabs-rico:content` - Content description (Inhalt)
- `stabs-rico:includes` - Inclusion description (Darin)
- `stabs-rico:ort` - Place information
- `stabs-rico:person` - Person information
- `stabs-rico:extentNote` - Extent comments

**Usage in StABS**: This is the base class for all Verzeichnungseinheiten (description units).

---

### rico:Record

**Description**: An individual record within a hierarchical structure.

**URI**: `https://www.ica.org/standards/RiC/ontology#Record`

**Superclass**: `rico:RecordResource`

**Usage in StABS**: Represents individual documents (Dokument) at the leaf level.

---

### rico:RecordSet

**Description**: A set of records with a common provenance, function, or other characteristic.

**URI**: `https://www.ica.org/standards/RiC/ontology#RecordSet`

**Superclass**: `rico:RecordResource`

**StABS-Specific Types** (via `rico:hasRecordSetType`):
- `stabs-rst:Archiv` - Top-level archive collection
- `stabs-rst:Abteilung` - Department
- `stabs-rst:Fonds` - Fonds
- `stabs-rst:Bestand` - Series/Group
- `stabs-rst:Serie` - File series
- `stabs-rst:Dossier` - File/Dossier
- `stabs-rst:BibRes` - Bibliographic resources

---

### rico:Agent

**Description**: An entity (person, family, or corporate body) associated with archival records.

**URI**: `https://www.ica.org/standards/RiC/ontology#Agent`

**Subclasses**: `rico:Person`, `rico:CorporateBody`, `rico:Family`

---

### rico:Place

**Description**: A geographic location.

**URI**: `https://www.ica.org/standards/RiC/ontology#Place`

---

### rico:Date

**Description**: A temporal entity representing a point in time or a period.

**URI**: `https://www.ica.org/standards/RiC/ontology#Date`

---

### rico:Instantiation

**Description**: A physical or digital manifestation of a record.

**URI**: `https://www.ica.org/standards/RiC/ontology#Instantiation`

**Subclasses in StABS**: Digital instantiations (IIIF, File Collections), Analogue instantiations (Films, Videos)

---

### rico:Identifier

**Description**: A unique identifier assigned to a record or other entity.

**URI**: `https://www.ica.org/standards/RiC/ontology#Identifier`

---

### rico:Extent

**Description**: A measurement of the physical or logical size of a record.

**URI**: `https://www.ica.org/standards/RiC/ontology#Extent`

**Specialization in StABS**: `rico:RecordResourceExtent`

---

### rico:Rule

**Description**: A rule governing access, use, or other aspects of archival records.

**URI**: `https://www.ica.org/standards/RiC/ontology#Rule`

---

### rico:Type

**Description**: A classification or category.

**URI**: `https://www.ica.org/standards/RiC/ontology#Type`

---

## StABS-Specific Classes

### stabs-rico:RecordHGB

**Description**: A specialized record type for the Historical Ground Book (Historisches Grundbuch - HGB).

**URI**: `https://ld.bs.ch/ontologies/StABS-RiC/RecordHGB`

**Superclass**: `rico:RecordSet`, `rico:RecordResource`

**Restriction**: Must have `rico:hasRecordSetType` = `stabs-rst:Dossier`

**Specific Properties**:
- `stabs-rico:houseNameBS` - House name in Basel-Stadt
- `stabs-rico:oldHousenumber` - Old house number (per 1862)
- `stabs-rico:owner1862` - Property owner in 1862

---

## External Ontology Classes

### dcterms:BibliographicResource
A bibliographic resource (from Dublin Core).

### premis:Representation
A representation of a digital object (from PREMIS).

### premis:File
A digital file (from PREMIS).

### premis:StorageLocation
A storage location (from PREMIS).

### ebucore:MediaResource, ebucoreplus:MediaResource
Audiovisual media resources.

### iiif:Manifest
An IIIF Presentation Manifest.

### skos:Concept, skos:ConceptScheme
SKOS vocabulary concepts.

---

## Class Hierarchy

```
rico:RecordResource
├── rico:Record
├── rico:RecordSet
│   └── stabs-rico:RecordHGB
└── (other specializations)

rico:Agent
├── rico:Person
├── rico:CorporateBody
└── rico:Family

rico:Instantiation
├── iiiif:Manifest
├── premis:Representation
├── ebucore:MediaResource
└── ebucoreplus:MediaResource

rico:Identifier
rico:Extent
├── rico:RecordResourceExtent
rico:Date
rico:Place
rico:Rule
rico:Type
```

---

*See [Property-Documentation](Property-Documentation) for property details*
*See [Vocabularies](Vocabularies) for vocabulary terms*
