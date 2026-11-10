# Property Documentation - Staatsarchiv Basel-Stadt Linked Data Model

This document provides detailed documentation for all properties used in the Staatsarchiv Basel-Stadt linked data model.

## Table of Contents

1. [RiC-O Core Properties](#rico-core-properties)
2. [StABS-Specific Properties](#stabs-specific-properties)
3. [External Ontology Properties](#external-ontology-properties)

---

## RiC-O Core Properties

### Object Properties

#### rico:isDirectlyIncludedIn / rico:directlyIncludes
Links records in the hierarchy (parent-child relationships).

#### rico:hasRecordSetType
Specifies the type of a Record Set. Values from `stabs-rst:` vocabulary.

#### rico:hasOrHadOwner
Indicates the owner of the Record Resource. Typically `https://ld.bs.ch/org/staatsarchiv`.

#### rico:isAssociatedWithDate
Links a record to an associated date.

#### rico:isAssociatedWithRule
Links a record to an access or use rule. Values from `stabs-acr:` and `stabs-crs:`.

#### rico:hasOrHadIdentifier
Links a record to an identifier.

#### rico:hasExtent
Links a record to its extent measurement.

#### rico:hasOrHadDigitalInstantiation / rico:hasOrHadAnalogueInstantiation
Links a record to its instantiations.

#### rico:isOrWasDigitalInstantiationOf / rico:isOrWasAnalogueInstantiationOf
Links an instantiation to the record it instantiates.

#### rico:hasCarrierType
Specifies the carrier type. Values from `stabs-crt:` or `rdact:`.

#### rico:hasRepresentationType
Specifies the representation type. Values from `stabs-rpt:`.

### Datatype Properties

#### rico:identifier
Unique identifier for the entity (e.g., SIGNATUR).

#### rico:title
Title or name for the entity (e.g., TITEL). Language-tagged as German.

#### rico:note
General note about the entity (e.g., ANMERKUNGEN).

#### rico:conditionsOfAccess
Conditions governing access (e.g., ZUGANGSBESTIMMUNGEN).

#### rico:conditionsOfUse
Conditions governing use (e.g., ZUGAENGLICHKEIT_NM).

#### rico:history
Administrative or biographical history.

#### rico:textualValue
The textual value of an identifier.

#### rico:quantity
The numeric quantity of an extent.

#### rico:normalizedDateValue
Machine-readable normalized date value (xsd:date).

#### rico:expressedDate
Human-readable date expression.

#### rico:physicalCharacteristicsNote
Notes about physical characteristics.

---

## StABS-Specific Properties

### stabs-rico:contains
Content description - "Enthaelt" (Contains). Subproperty of `rico:scopeAndContent`.

### stabs-rico:content
Content description - "Inhalt" (Content). Subproperty of `rico:scopeAndContent`.

### stabs-rico:includes
Inclusion description - "Darin" (Therein/Included). Subproperty of `rico:scopeAndContent`.

### stabs-rico:extentNote
Comment on extent - "Kommentar zum Umfang". Subproperty of `rico:note`.

### stabs-rico:ort
Place information. Should eventually be replaced with proper `rico:Place` entities.

### stabs-rico:person
Person information. Should eventually be replaced with proper `rico:Person` entities.

### stabs-rico:houseNameBS
House name in Basel-Stadt (for Historical Ground Book records).

### stabs-rico:oldHousenumber
Old house number (per 1862).

### stabs-rico:owner1862
Property owner in 1862.

### stabs-rico:hasFilmType
Links a film instantiation to its film type. Values from `stabs-fit:`.

### stabs-rico:hasOrHadArchivalType
Links a record resource to its archival type(s). Values from `stabs-art:`.

---

## External Ontology Properties

### dcterms:bibliographicCitation
Bibliographic citation for the resource.

### schema:url
URL of the IIIF manifest.

### rdfs:seeAlso
Indicates a resource that might provide additional information (DLS links, viewer URLs).

### skos Properties
- `skos:prefLabel` - Preferred label
- `skos:altLabel` - Alternative label
- `skos:note` - General note
- `skos:definition` - Definition
- `skos:related` - Related concepts
- `skos:inScheme` - Concept scheme
- `skos:topConceptOf` - Top concept in scheme

### premis Properties
- `premis:storedAt` - Storage location
- `premis:medium` - Medium/type of storage
- `premis:hasFormat` - Format

### ebucore Properties
- `ebucore:hasFormat` - Format
- `ebucore:hasVideoCodec` - Video codec
- `ebucore:hasColourSpace` - Color space
- `ebucore:aspectRatio` - Aspect ratio

### relSubType Properties
- `relSubType:isp` - "is part of"
- `relSubType:hsp` - "has part"

---

*See [Class-Documentation](Class-Documentation) for class details*
*See [Vocabularies](Vocabularies) for vocabulary terms*
